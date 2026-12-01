# Changelog

This file records the changes to `textinputsources-rs`.

## [Unreleased]

### Changed

- Require `doom-fish-utils` 0.5.

### Fixed

- The build script no longer adds the `usr/lib/swift/macosx` directory of the Xcode toolchain as an rpath. That directory does not contain the Swift runtime libraries. The build script still searches it for the static Swift compatibility libraries ([doom-fish/screencapturekit-rs#171](https://github.com/doom-fish/screencapturekit-rs/issues/171)).
- The README tells how to build an `x86_64` binary for macOS 12.0. With the default `x86_64` target, macOS 10.12, the binary loads the Swift runtime through `@rpath` and stops at launch ([doom-fish/screencapturekit-rs#171](https://github.com/doom-fish/screencapturekit-rs/issues/171)).

## [0.1.1] - 2026-10-26

### Fixed

- Build the Swift bridge with the default SwiftPM build engine and use its reported product directory.

## [0.1.0] - 2026-10-24

### Added

- `InputSource` owns the selected keyboard layout, input source, or ASCII-capable layout.
- Input source methods copy the ID, name, type, category, and Unicode layout data. They also report ASCII capability and keyboard input modes.
- `translate` uses a bounded UTF-16 result, explicit modifier options, and a caller-owned dead-key state.
- `keyboard_type` gets the hardware keyboard type.
- `KeyboardSelectionObserver` removes its notification registration on drop.
