# TeX Go Offline Packages

This directory contains the curated package assets published to the public
`GaloisExtension/texgo-offline-packages` GitHub Releases repository.

The app downloads only package files listed in `package-catalog.json`, verifies
their SHA-256 hashes, and installs them into Application Support for on-device
BusyTeX compilation.

## v1 package choices

- `lists-tables-core`: `enumitem`, `booktabs`, `multirow`, `bigstrut`, and
  `bigdelim` for common report list and table needs.
- `science-math-core`: `cancel` and `braket`, both small public-domain math
  helpers.
- `physics-compat`: popular LPPL physics/math shorthand package. It is useful, but not
  marked as recommended because it defines many broad commands and can conflict
  with some documents.

Sources:

- https://ctan.org/pkg/enumitem
- https://ctan.org/pkg/booktabs
- https://ctan.org/pkg/multirow
- https://ctan.org/pkg/cancel
- https://ctan.org/pkg/braket
- https://ctan.org/pkg/physics
