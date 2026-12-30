# Changelog

## [Unreleased]

### Changed

- **Refreshed `examples/utility-meter` from upstream** at `python-sdk` `0168eb5`, the last commit there to touch it. The vendored copy had been taken at scaffold time and upstream had moved on: broker discovery now goes through `ebus-service-discovery` rather than a hand-rolled zeroconf listener, and ranks candidates so that a broker config naming a host never hands its credentials to a different broker; the meter advertises `_ebus._tcp` and `_device-info._tcp` with a `--no-advertise` flag to suppress it; the adapter gained `stop()` and `homie_domain()`; and Ctrl-C now publishes `$state=disconnected` before disconnecting instead of exiting on an unhandled interrupt. The docstrings also stopped claiming that `tick()` synthesises measurements, which it has never done in either copy. The example is still reference rather than a supported entry point, and nothing imports it.
- **Scoped the ruff pre-commit hooks to `src` and `tests`**, matching what CI checks. pre-commit passes filenames and identifies `examples/utility-meter` as Python by its shebang, so the unscoped hooks reached a file CI never sees and rewrote it: `ruff check --fix` applied pyupgrade rewrites and `ruff format` rewrapped it to this repo's line length rather than upstream's. The vendored reference is worth having only while `diff` against upstream shows upstream's changes, so it stays byte-identical and out of scope. The whitespace and end-of-file hooks still cover it, and pass.
- **Floor `ebus-sdk` at 0.20.1** (from `>=0.19,<0.20`), so the emitter is built against the SDK's own teardown API (`Device.declare_lost()`, `Device.stop(announce=False)`, added in 0.20.0) rather than approximating it, and picks up 0.20.1's publish-path thread-safety fixes. Nothing here publishes yet, so this is a floor for the work to come rather than a behaviour change.

### Added

- Repository scaffold: packaging (hatchling, single-sourced `__version__`, `py.typed`, PEP 639 licence metadata), CI on Python 3.11 and 3.14, tag-triggered PyPI publishing via trusted publishing, pre-commit running the same gates CI runs, and the shared paho-patching test harness. Conventions are copied from `ebus-panel-sim` rather than reinvented; several exist because something went wrong there, and `DESIGN.md` records which.
- `examples/utility-meter`: the pre-existing single-file reference publisher, vendored verbatim from the `ebus-sdk` examples tree as the starting point. It targets specification data model 0.3 while the current document is 0.6 and has moved to `devices/utility-meter.md`, so it is kept for reference rather than as a supported entry point. The drift audit is the first substantive task.
