# ebus-utility-meter-sim design

This document records the starting position, the gap between it and the current specification, and the decisions still open. It is written at scaffold time and should be revised as the emitter is built, not left to rot.

## The starting point

`examples/utility-meter` is a working single-file reference publisher, vendored from `python-sdk/examples/utility-meter` and refreshed from it on 2026-12-30 at upstream `0168eb5`, the last commit there to touch it. It publishes a complete utility-meter device, including a small HTTP endpoint that stands in for the utility's out-of-band backhaul for DOE envelopes and price schedules.

It is kept because it is the only working implementation of this device model and encodes real decisions worth preserving: the DOE and price properties as `json` values carrying a `$format` JSONSchema, validation of posted bodies before publish, and the HTTP shape for injecting utility signals at runtime.

It is **not** the supported entry point, and is not imported by the package. It targets an older revision of the specification (see below), and its architecture is a single script rather than a library a producer can drive.

The refreshed copy needs a newer `ebus-sdk` than this package declares, and that is the honest state rather than a defect to hide: it calls `Device.homie_domain()`, which first exists at 0.21.0, while the pin here is `>=0.20.1,<0.21`. Run as `./examples/utility-meter --config ...` it raises `AttributeError` when it reaches the advertiser, because the call is evaluated before `_start_advertiser`'s own `ImportError` guard can degrade gracefully; `--no-advertise` short-circuits it and the example starts, since `homie_domain` is the only SDK API it uses that the pin excludes. Its mDNS paths additionally want the `mdns` extra from 0.26.0, which is what supplies `ebus-service-discovery`. Nothing imports the example, so no gate here fails; raising the pin is part of building the emitter rather than a separate repair.

The refresh carried upstream's discovery and lifecycle work, which the emitter should adopt rather than reimplement (`UMSIM-boe`): broker discovery through `ebus-service-discovery`, where `rank_brokers` and `match_configured` mean a config that names a host never hands its credentials to a different broker; `_ebus._tcp` and `_device-info._tcp` advertising for framework requirement 6, with `--no-advertise` to suppress it; `stop()` and `homie_domain()` on the adapter; and a shutdown that publishes `$state=disconnected` before disconnecting.

This repo is the definitive utility-meter simulator. A clean emitter is built here on `ebus-devicekit`, `python-sdk/examples/utility-meter` is then removed, and the consumers that reach it by path are redirected to the supported entry point (`UMSIM-ux2`).

## Specification drift in the vendored reference

Measured against specification commit `4254526`, on the copy refreshed 2026-12-30:

| | Reference targets | Specification now |
| --- | --- | --- |
| Data model version | 0.3 | **0.6** |

Three minor revisions. The file move is closed: the refresh brought upstream's docstring correction, so the reference cites `devices/utility-meter.md` and is written against 0.3 of that document rather than citing the `data-models/` path that no longer resolves. Nothing here says the reference is wrong on the wire; it says nobody has checked it since 0.3, and the assumption should be that it is wrong somewhere until a drift audit says otherwise.

That audit is the first substantive task, and it should be mechanical rather than impressionistic: pin the capability versions (below), then diff what the reference publishes against what the current capability catalogs declare, property by property.

## Capability surface

Per `devices/utility-meter.md` 0.6, the device carries three capabilities always and five when the corresponding signal exists:

- **Always**: `info`, `meter`, `status`. These define what the device is.
- **When signalled or computed**: `grid`, `doe`, `price`, `demand`, `power-quality`.

There are no eBus-modelled child devices. Per-phase measurements are property-name suffixes (`-a`, `-b`, `-c`, `-n`); system aggregates carry no suffix. This is materially simpler than the distribution-enclosure tree `ebus-panel-sim` publishes, which is a parent with a device per circuit, lugs pair and DER.

### A specification inconsistency to resolve

`devices/utility-meter.md` 0.6 contains a contradiction worth filing upstream before building against it. The ASCII device tree in *Utility Meter Device* lists seven capabilities and omits `price`; the prose immediately below it reads "The latter five (`grid`, `doe`, `price`, `demand`, `power-quality`)", which counts `price` in. The prose and the registry agree with each other, so the tree is the likely error, but this repo should not silently pick one.

## Decided: consume the shared device layer from `python-devicekit`

Build this simulator on `ebus-devicekit` once it is published. `ebus-panel-sim`'s wire layer is being extracted into [`electrification-bus/python-devicekit`](https://github.com/electrification-bus/python-devicekit), `ebus-panel-sim` then migrates to consuming it, and this repo is its second consumer. The plan is that repo's `DESIGN.md`; the issue here is `UMSIM-4k8`.

The sequence runs in order, and as of 2026-12-30 it has barely started. The GitHub repository exists, created that day and public. There is no publish workflow and no claim on the PyPI name `ebus-devicekit`, which returns 404; the rename from `ebus-wire` is uncommitted in that checkout, whose `HEAD` still carries `src/ebus_wire/`; and `ebus-panel-sim` 0.12.0 still carries its wire layer in `src/ebus_panel_sim/wire/`. This repo is unblocked when `ebus-panel-sim` imports `ebus_devicekit` and its reference-capture goldens come out byte-identical, which is the evidence that the extraction moved no behavior.

What the first release is planned to give this repo: catalog-hydrated profile loading, including the per-phase pattern expansion that is this device's defining shape; the mapping descriptors; the graph builder; diff-only publishing; and `/set` routing with coverage checking. The bag-builder engine comes a phase later, after which this repo supplies a resolver table rather than writing a publish loop.

What stays here: the vendored spec catalogs and the pin in `.ebus-spec.json`. `ebus-panel-sim` and this repo are on different revisions of every capability both declare except `status`, so a catalog directory shipped from the library would force one spec pin on both consumers and make every spec reconciliation in either a release of the library. The resolver table stays here as well, and so does device lifecycle: `owned_client` and `will_for_root_id` are the workaround for [python-sdk#46](https://github.com/electrification-bus/python-sdk/issues/46), and two consumers wanting them is the argument for closing that issue rather than for vendoring them twice (`UMSIM-b4i`).

`ebus-devicekit`'s cap on `ebus-sdk` will pin this repo, because a library's cap binds every consumer. This repo's `>=0.20.1,<0.21` is the tightest of the three and is to be reconciled against the library's published cap once there is one.

### Superseded: build alone against `ebus-sdk`

Recorded 2026-08-07, superseded 2026-12-29. The decision was to copy nothing and to wait, revisiting once there was a real emitter here to compare against, which it named as the first moment two implementations exist rather than one plus a guess. That condition was overtaken rather than met: the simulators are a series rather than a pair, and an API that every later simulator inherits by default is a larger risk than an API derived from one implementation, so the seams are being settled with `ebus-panel-sim` now rather than discovered per consumer.

Three findings from that analysis stand, from six independent investigations of `ebus-panel-sim` with each recommendation attacked by two further reviewers on correctness and on cost.

**The wire layer is genuinely device-agnostic.** Its seven modules plus `exceptions.py` and `manifest.py` form a closed subgraph with exactly one panel-domain import, reachable only through `bag_builder.py`. This was proved rather than argued: the closure was copied out, an import hook was installed that raises on any `ebus_panel_sim` import, and a three-phase utility meter was driven through it successfully. A full migration in a scratch checkout came to `164 passed`, `mypy --strict` clean, with zero test-file edits and zero `emitter.py` edits. `python-devicekit`'s plan reaches the same boundary from the other side, and puts the panel coupling in four named places rather than throughout.

**The highest-value pieces are not simulator-common at all; they belong upstream.** The teardown and transport-ownership correctness (`_sdk_seam.py`) is an `ebus-sdk` gap, filed as [python-sdk#46](https://github.com/electrification-bus/python-sdk/issues/46): `Device` models three teardowns and implements one. The paho test harness in `tests/conftest.py` patches another package's internals, which makes the SDK its honest home. For these the rule of three does not apply, because what that rule prices is the cost of *creating* a shared home, and the home already exists. Waiting for a third simulator to reimplement `$state=lost` incorrectly is not a policy.

**`profile_loader`'s catalog hydration is this device's defining shape.** `_expand_pattern` implements per-phase suffix expansion (`-a`/`-b`/`-c`/`-n`) driven by the spec's own capability catalogs, and the SDK has no equivalent. In the experiment above, a meter profile that selected `voltage-a` by name alone had `datatype=float, unit=V` hydrated straight from the catalog. It was identified then as the piece to reach for first, and it is in `ebus-devicekit`'s first release.

## Still open

**Where the utility's signals come in.** The reference exposes an HTTP endpoint for DOE and price. Whether that belongs in the library, in an example, or in a separate driver is unsettled. It is the one part of this device that is genuinely inbound, and it should not be designed by accident.

**What "simulation" means for a revenue meter.** The reference measures nothing and varies nothing: `tick()` is a `pass` stub carrying a TODO, so every measurement stays at its configured value. Upstream's docstrings say so since the refresh, where the copy this repo started from described synthesis it never performed. Keeping that honesty is the right posture for a publisher reference, because a revenue meter is exactly the device someone might mistake for authoritative. Whether the emitter here drives measurements from a signal, and from what, is open.

## What this repo inherits deliberately

The packaging, CI, release and review conventions are copied from `ebus-panel-sim` rather than reinvented, including several that exist because something went wrong there:

- The wheel is asserted in `publish.yml`, because that package shipped four releases before anyone noticed its wheel had never built. The test suite reads the source tree and cannot catch it.
- `py.typed` ships from the first release, because shipping a `mypy --strict` package without the marker means consumers resolve it to `Any`.
- The version is single-sourced from `__version__`, and the publish workflow refuses a tag that disagrees with it.
- `CONTRIBUTING.md` carries a definition of done, because on a published package a deferred documentation fix is a second release.
