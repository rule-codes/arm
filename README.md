# arm

Shared root namespace for Arm documents. It declares `ARM` and nothing else; a package named `arm-x` extends it with `ARM.X`.

## Laws

- `ARM` is an uninhabited namespace. A package named `arm-x` declares `ARM.X` beneath it and depends on this package.
