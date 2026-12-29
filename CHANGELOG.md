# Changelog

Every release of apogee-container, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

### Requirements

- Needs grav 1.24.0 or later, for variadic methods.

### Added

- `tag::<T>("a", "b")` puts T in several groups at once.
- `bench/container.grav`: benchmarks.

### Changed

- `scope()` no longer copies the root's eleven shared references: about 3 times as fast,
  also with several threads making scopes at once (each reference counted up and down on a
  counter they all share). Classes without constructor parameters are built without
  an extra array.

## 0.2.1 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- README: code examples are coloured on GitHub.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

Dependency injection for [Apogee](https://github.com/venomous-maker): bind what a type means once, then ask for it anywhere. Classes are built by wiring their constructors' parameters, interfaces included.
