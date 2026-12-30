---
name: copper-component-design
description: >-
  Recipe book for implementing and optimizing copper-rs components — `CuSrcTask`,
  `CuTask`, `CuStatelessTask`, `CuSinkTask`, or `CuBridge`. Use when creating or changing a component
  under `components/` (or an app-local task): lifecycle, RON config, resources,
  `Freezable`, allocation-free SIMD-friendly algorithms, seeded randomness, and
  anytime tasks.
  All patterns are anchored to real crates in `components/`. Complements
  `copper-arch` (traits + macro overview), `copper-api-flavor` (the taste
  rules for user-facing traits), and `copper-coding-style` (derives, error
  handling, no_std). For the RON side of the wiring see `copper-ron-config`; for
  build/verify commands see `copper-workflow`.
---

# copper-rs — component design recipes

`copper-arch` gives you four component roles. This skill is the practical answer to
"I'm about to implement one — what does a real one look like?" — with citations to
the canonical crates so you can open them side-by-side.

Trait anchors (**do not re-derive here**, cite them):

- `CuSrcTask` / `CuTask` / `CuStatelessTask` / `CuSinkTask` and `Freezable` —
  `core/cu29_runtime/src/cutask.rs`
- `CuBridge` — `core/cu29_runtime/src/cubridge.rs`
- `Resources<'r>` model — `core/cu29_runtime/src/resource.rs` (canonical demo:
  `examples/cu_resources_test/src/resources.rs`)

Before writing anything new, read `copper-api-flavor` — the rules there (in-place
`&mut` outputs, `get_value` for enums, borrowed inputs, payload/`Tov` placement,
compile-time capabilities, single-layer status signaling, `CuTask` lifecycle) will get
enforced on review regardless of correctness.

## Cross-cutting checklist (applies to all four roles)

- `#[derive(Reflect)]` on the component struct is mandatory. Add
  `#[reflect(no_field_bounds, from_reflect = false, type_path = false)]` **only** when
  the struct is generic or holds opaque/FFI fields (e.g. `cu_mpu9250/src/lib.rs`,
  `cu_python_task/src/lib.rs`). Otherwise plain `#[derive(..., Reflect)]` (e.g.
  `cu_pid/src/lib.rs`).
- **For a stateless transform, implement `CuStatelessTask` and declare
  `kind: stateless_task` in RON.** Check this before writing a `CuTask` adapter.
  A pure function or a lookup using immutable calibration qualifies even when
  the struct holds configuration. Use `CuTask` when results depend on mutable
  history across CopperLists, as in the rate limiter below.
- `CuStatelessTask` needs no `Freezable` implementation. Copper provides its
  empty keyframe slot. An empty `impl Freezable` on a `CuTask` still leaves it
  scheduled as a regular task.
- `CuSrcTask`, `CuTask`, `CuSinkTask` and `CuBridge` require `Freezable`
  (`core/cu29_runtime/src/cutask.rs` and `core/cu29_runtime/src/cubridge.rs`).
  Use the defaults only when there is no state to restore.
- Payload types satisfy `CuMsgPayload` — see `copper-coding-style` for the derive
  set. Prefer reusing payloads from `components/payloads/cu_sensor_payloads/` when a
  standard type exists (IMU, image, point cloud) instead of inventing a new one.
- Check units before choosing payloads. Trace sensor and config values,
  calibration axes, channels, state and actuator commands. Ask about any
  ambiguous scale. Use `cu29-units` throughout and extend it for gaps
  (see **Physical quantities** in `copper-coding-style`). Test a known
  conversion through to the inspected output.
- Config extraction: `.get::<T>` for scalars, `.get_value::<T>` for anything
  structured or enum-shaped. See `copper-ron-config` for the rule.
- Borrow inputs the copperlist owns. Retain only the per-job state needed when work
  outlives it (`CuAnytimeTask::base`); see `copper-api-flavor`.

**Stamping `tov`.** `Tov` means the **physical time of validity** of a measurement —
when the phenomenon was true in the world, not when the code ran. Three rules:

- It lives on the `CuMsg` envelope (`pub tov: Tov` in `cutask.rs`; the enum —
  `None`/`Time`/`Range` — is in `core/cu29_clock/src/lib.rs`), never in the payload
  (api-flavor's payload/`Tov` placement rule).
- Only a source stamps it. A transform propagates the input's stamp —
  `output.tov = imu_msg.tov;` (`cu_ahrs/src/lib.rs`). Re-stamping with `ctx.now()`
  downstream silently replaces the measurement's time of validity with processing
  time.
- Even in a source, a bare `ctx.now()` is imprecise — by the time `process` runs,
  the sample is already older than the sensor's internal sampling plus the bus
  transfer. Stamp from the sensor's own clock where the driver exposes one:
  `cu_hesai/src/lib.rs` derives per-point times from the lidar packet's own
  timestamps and stamps `Tov::Range` over the sweep. Where no sample clock is
  available, `ctx.now()` is the accepted best-effort fallback —
  `cu_mpu9250/src/lib.rs` does exactly that.

## Task performance and determinism

- **SIMD before threads.** Make inner loops vectorizable; use Copper's
  `#[derive(Soa)]` for contiguous field arrays (`core/cu29_soa_derive/src/lib.rs`).
  Inspect optimized assembly for the target to verify vectorization before adding
  multithreading.
- **No heap allocation on the real-time path.** Encode capacities in const generics
  (`Task<const N: usize>`, `[T; N]`); initialize and reuse scratch storage before the
  loop. Bound lengths and handle capacity exhaustion. `Vec::push`/`extend` can allocate
  or reallocate when capacity is exceeded; runtime collection growth breaks timing
  guarantees. Audit payload operations too. A preallocated `CuMsg` can still receive
  a freshly allocated payload when `clone()` deep-copies a `Vec` or `String`.
  Borrow the input for computation and write the result into bounded storage.
- **Seed randomness.** Inject explicitly seeded `CuRng` through
  `CuRngBundle`/`Resources` (`components/res/cu_rng/src/lib.rs`); no component-local
  PRNG or seed added to live messages solely for replay. Preserve equivalent RNG
  progress in `freeze`/`thaw` when it affects later outputs; a seed alone cannot
  resume a stream mid-run.
- **Yield converging work.** If an algorithm can publish a usable result before
  convergence, consider `CuAnytimeTask`: `base` publishes an initial result; each
  bounded `refine` preserves the best-so-far output and reports quality/status.
  Let RON `anytime:` policy set `time_budget_ms`, `max_refines`, and `quality_target`
  so the runtime stops at sufficient quality and frees compute for other tasks.
  Budget checks occur **between calls**; bound `base` and every `refine`.
  See `core/cu29_runtime/src/cutask_anytime.rs`,
  `components/tasks/cu_rrt_star/src/lib.rs`, and
  `examples/cu_anytime_rrt_star/copperconfig.ron`.

## `CuSrcTask` — sensors, data origins

Skeleton (adapted from `components/sources/cu_mpu9250/src/lib.rs`):

```rust
#[derive(Reflect)]
#[reflect(no_field_bounds, from_reflect = false, type_path = false)]
pub struct MySource<SPI, D> {
    driver: MyDriver<SPI, D>,       // hardware handle
    #[reflect(ignore)] cfg: MyCfg,  // opaque cfg struct
}

impl<SPI, D> Freezable for MySource<SPI, D> {}   // stateless: default is fine

impl<SPI, D> CuSrcTask for MySource<SPI, D>
where SPI: SpiBus<u8>, D: DelayNs,
{
    type Resources<'r> = MyRes<SPI, D>;
    type Output<'m>   = output_msg!(ImuPayload);

    fn new(cfg: Option<&ComponentConfig>, res: Self::Resources<'_>) -> CuResult<Self> {
        let settings = cfg.map(|c| c.get_value::<MyCfg>("settings")).transpose()?.flatten()
            .unwrap_or_default();
        Ok(Self { driver: MyDriver::new(res.spi.0, res.delay.0, &settings)?, cfg: settings })
    }

    fn start(&mut self, _ctx: &CuContext) -> CuResult<()> { self.driver.whoami() }

    fn process<'o>(&mut self, _ctx: &CuContext,
                   new_msg: &mut Self::Output<'o>) -> CuResult<()> {
        let raw = self.driver.read()?;
        // tov: prefer the sensor's own sample time — see Stamping `tov`
        // (cu_mpu9250 itself has no sample clock and falls back to ctx.now())
        new_msg.tov = Tov::Time(raw.sample_time);
        new_msg.set_payload(ImuPayload::from(raw));
        Ok(())
    }
}
```

**Lifecycle hooks in real sources:**

| Hook | Common use | Example |
|---|---|---|
| `new` | config parse + driver construction | `cu_mpu9250/src/lib.rs` |
| `start` | one-shot hardware validation (WHO_AM_I, calibration) | `cu_mpu9250/src/lib.rs` |
| `preprocess` | non-blocking readiness poll before `process` (streaming APIs) | no source in the tree uses it today; `cu_aligner` (task) and `cu_msp_bridge` (bridge) show the pattern |
| `process` | required — read hardware, `set_payload`, set `tov` | all sources |
| `postprocess` | update counters/stats not on the RT path | rare |
| `stop` | release fd / detach hardware | `cu_v4l`, `cu_vlp16`, `cu_rp_encoder` |

**Message shape:** `type Output<'m> = output_msg!(T);` for single, `output_msg!((A, B))`
for tuples. Always write via `&mut Self::Output<'o>`; **never** return payload by value
(api-flavor's in-place `&mut` output rule).

**Resources:** declare via the `resources!` macro (`cu_mpu9250/src/lib.rs`), then
extract handles in `new` (`res.spi.0`). Bind them from RON with
`resources: { spi: "board.spi0", ... }` — see `copper-ron-config`.

**Foot-guns**

- Blocking reads in `process` will drag the whole RT loop. Use `preprocess` to poll
  readiness and only `process` when data is ready.
- Forgetting `new_msg.tov = ...` leaves downstream tasks with a stale/`None` timestamp.
- Stamping `tov = ctx.now()` records when the driver ran, not the physical time of
  validity — stamp from the sensor's clock when the driver exposes one; `ctx.now()`
  is only a last-resort fallback (see **Stamping `tov`**).
- Tucking a timestamp into the payload struct instead of the envelope violates
  api-flavor's payload/`Tov` placement rule — `Tov` lives on `CuMsg`, never in the payload.

## `CuStatelessTask` — stateless transforms

Use `Reflect + Send + Sync`. The runtime can overlap different CopperLists.
Keep `preprocess`, `process` and `postprocess` deterministic through `&self`,
including any shared state they reach. Only `start` and `stop` need exclusive
access after construction. Write directly into the provided output.

```rust
#[derive(Reflect)]
struct Double;

impl CuStatelessTask for Double {
    type Resources<'r> = ();
    type Input<'m> = input_msg!(f32);
    type Output<'m> = output_msg!(f32);

    fn new(_: Option<&ComponentConfig>, _: ()) -> CuResult<Self> {
        Ok(Self)
    }

    fn process(&self, _: &CuContext, input: &Self::Input<'_>,
               output: &mut Self::Output<'_>) -> CuResult<()> {
        output.tov = input.tov;
        if let Some(&x) = input.payload() {
            output.set_payload(2.0 * x);
        } else {
            output.clear_payload();
        }
        Ok(())
    }
}
```

Exercise the generated graph with `(id: "double", type: "Double", kind: stateless_task)`.
See `core/cu29/tests/stateless_task.rs`, its RON fixture and `copper-ron-config`.

## `CuTask` — stateful transforms

This scalar rate limiter illustrates the lifecycle in
`components/tasks/cu_ratelimit/src/lib.rs`. Its `i32` payload copies inline.

```rust
#[derive(Reflect)]
pub struct ScalarRateLimit { interval: CuDuration, last: Option<CuTime> }

impl Freezable for ScalarRateLimit {
    fn freeze<E: Encoder>(&self, e: &mut E) -> Result<(), EncodeError> { self.last.encode(e) }
    fn thaw<D: Decoder>(&mut self, d: &mut D) -> Result<(), DecodeError> {
        self.last = Decode::decode(d)?; Ok(())
    }
}

impl CuTask for ScalarRateLimit {
    type Resources<'r> = ();
    type Input<'m>    = input_msg!(i32);
    type Output<'m>   = output_msg!(i32);

    fn new(_cfg: Option<&ComponentConfig>, _r: Self::Resources<'_>) -> CuResult<Self> {
        Ok(Self { interval: CuDuration::from(1_000_000_u64), last: None })
    }

    fn process<'i, 'o>(&mut self, ctx: &CuContext,
                       input: &Self::Input<'i>, output: &mut Self::Output<'o>) -> CuResult<()> {
        let Some(&sample) = input.payload() else { output.clear_payload(); return Ok(()); };
        let now = ctx.now();
        if self.last.map_or(true, |t| now - t >= self.interval) {
            output.set_payload(sample);
            output.tov = input.tov;
            self.last = Some(now);
        } else { output.clear_payload(); }
        Ok(())
    }
}
```

**Multi-input** (`components/tasks/cu_aligner/src/lib.rs`):

```rust
type Input<'m>  = input_msg!('m, f32, i32);   // tuple: (&CuMsg<f32>, &CuMsg<i32>)
type Output<'m> = output_msg!((CuArray<f32, N>, CuArray<i32, M>));
```

Index inputs by position: `input.0.payload()`, `input.1.payload()`.

**Stateful tasks that need real `Freezable`:**

- `cu_pid/src/lib.rs` — integral, last_error, elapsed, last_output
- `cu_ratelimit/src/lib.rs` — last tov
- `cu_peer_range_accumulator/src/lib.rs` — sample slot array
- `cu_aligner` — alignment buffer

Round-trip mutable history that affects later outputs through `freeze` and
`thaw`. Recreate immutable configuration and calibration from the same
inputs during replay. See `copper-debug-replay`.

When several structs each freeze a few named fields, the app-local
`impl_freezable_fields!` macro in `examples/cu_runtime_matrix/src/lib.rs` is a
copyable pattern (it is private to that example, not an SDK export).

**Foot-guns**

- Caching an input in `self` between cycles (api-flavor's no-cached-inputs rule).
  Re-read the input in each `process`.
- Not calling `output.clear_payload()` when suppressing output — stale payload leaks
  into the next cycle.
- Multi-rate inputs without a `cu_aligner`-style buffer produce mis-timed fusions.
- `deserialize_into` when `get_value("key")` would do — the whole `ComponentConfig`
  rarely maps 1:1 to one struct.

## `CuSinkTask` — actuators, terminal endpoints

Skeleton (from `components/sinks/cu_rp_gpio/src/lib.rs`):

```rust
#[derive(Reflect)]
pub struct RPGpio { #[reflect(ignore)] pin: LinuxOutputPin }

// `Owned<T>` takes no lifetime — only `Borrowed<'r, T>` does (`resource.rs`)
pub struct GpioResources { pub pin: Owned<LinuxOutputPin> }
// impl ResourceBindings<'r> for GpioResources { ... }

impl Freezable for RPGpio {}

impl CuSinkTask for RPGpio {
    type Resources<'r> = GpioResources;
    type Input<'m>    = input_msg!(RPGpioPayload);

    fn new(_cfg: Option<&ComponentConfig>, res: Self::Resources<'_>) -> CuResult<Self> {
        Ok(Self { pin: res.pin.0 })
    }

    fn process<'i>(&mut self, _ctx: &CuContext, input: &Self::Input<'i>) -> CuResult<()> {
        let Some(cmd) = input.payload() else { return Ok(()); };
        if cmd.on { self.pin.set_high(); } else { self.pin.set_low(); }
        Ok(())
    }
}
```

**Lifecycle hooks that show up in real sinks:**

- `new` claims the hardware handle from `Resources`.
- `start` opens/validates the device (e.g. `cu_zenoh_sink/src/lib.rs` opens the
  Zenoh session; `cu_rp_sn754410/src/lib.rs` enables the PWM outputs).
- `process` writes the payload — usually a small match on the command variant.
- `stop` closes fds / releases the handle.

A sink with no replay state can use `impl Freezable for MySink {}`. If a
buffered queue affects subsequent outputs, save it in `freeze` and restore
it in `thaw`.

**Foot-guns**

- Blocking on a slow write (serial, network) stalls the RT loop; consider a background
  thread + ringbuffer if the sink can tolerate a small queue.
- Silently swallowing write errors — surface them via `CuError::new_with_cause`.

## `CuBridge` — bidirectional external transports

A bridge is **not** a source+sink pair. It owns a single transport session
(serial port, Zenoh session, CAN bus) and multiplexes Tx and Rx over that session in
one lifecycle. Trait: `cubridge.rs`.

Channel enums are declared via macros (`cubridge.rs`):

```rust
tx_channels! { state => StateMsg, [publish_empty] cmd => CmdMsg = "motor/cmd" }
rx_channels! { feedback => FeedbackMsg = "sensor/feedback", status => StatusMsg }
```

Each macro generates a typed channel enum plus a descriptor list. The RON side
declares matching channels — see `copper-ron-config`'s bridge section.

Skeleton (from `components/bridges/cu_msp_bridge/src/lib.rs`):

```rust
impl<S, E> CuBridge for CuMspBridge<S, E>
where S: SerialLike, E: MspError,
{
    type Tx = TxChannels;
    type Rx = RxChannels;
    type Resources<'r> = MspResources<S>;

    fn new(cfg, tx_channels, rx_channels, res) -> CuResult<Self> { /* wire session */ }
    fn preprocess(&mut self, _ctx: &CuContext) -> CuResult<()> {
        self.poll_serial()   // drain incoming bytes into pending batches
    }
    fn send<'a, P>(&mut self, ctx, ch, msg) -> CuResult<()> { /* match ch, transmit */ }
    fn receive<'a, P>(&mut self, ctx, ch, msg) -> CuResult<()> { /* pop batch → msg */ }
}
```

Cycle shape: `preprocess()` → `send()` × N → `receive()` × M → `postprocess()`.
`preprocess` is where transport-level I/O usually happens — a poll of the socket, a
drain of the serial buffer — so `send`/`receive` are cheap dispatches.

**When to reach for a bridge (vs. writing a matched source + sink pair):**

- Shared transport handle (a single Zenoh session, one serial port).
- Correlated bidirectional messaging (request/response batches — see MSP).
- Wire-format concerns spanning both directions (codec, framing).

Otherwise, an unrelated sensor input and command output are cleaner as a source and a
sink.

**Bridges in the tree worth reading:**

- `cu_msp_bridge` — request/response batching over serial, resource-backed.
- `cu_zenoh_bridge` — config-only, no hardware resources; `stop` closes the session.
- `cu_crsf` / `cu_bdshot` — protocol-heavy embedded transports.
- `cu_ros2_bridge`, `cu_iceoryx2_bridge` — external middleware.

**Foot-guns**

- Doing transport polling inside `send`/`receive` instead of `preprocess`. That
  couples per-channel dispatch to I/O timing.
- Not flushing pending buffers on `stop` — messages disappear on shutdown.
- Runtime channel type mismatches: `send`/`receive` do `downcast_ref`/`downcast_mut`
  (`cu_msp_bridge/src/lib.rs`); a mismatch is a codegen bug, not a bridge bug.
- Forgetting that bridges default `run_in_sim: true` (RON side; `config.rs`).
  If a real transport shouldn't run under sim, set it explicitly.

## Cross-cutting patterns table

| Concern | Source | Task | Sink | Bridge |
|---|---|---|---|---|
| Config parse | `get_value` in `new` | same | same | same + per-channel `config` |
| Resources | typical (hardware) | usually `()` | typical (hardware) | optional (session may be config-only) |
| I/O offload | `preprocess` polls readiness | upstream buffer | `preprocess` flush (rare) | `preprocess` drains transport |
| Stateful `freeze` | rare | common (filters, counters) | rare | common (pending batches) |
| Handle held in `self` | driver / fd | filter state | pin / port | session / parser |
| Where payload lives | `cu_sensor_payloads` or local | reuse or local transform type | local | batch/enum wrapper |

## Payload placement

- **Central** (`components/payloads/cu_sensor_payloads/src/lib.rs`): IMU, image, point
  cloud — reuse when a standard shape fits.
- **Local**: single-purpose payloads (`RPGpioPayload`, PID output). Keep them in the
  same crate as the component that authors them.
- **Handle-based**: large buffers wrap `CuHandle<CuSharedMemoryBuffer<u8>>` (see
  `CuImage`) to avoid per-cycle copies.
