# haskell-halogen-bootstrap5

Bootstrap 5.3.2 classes and utilities for [`haskell-halogen`](https://github.com/Swordlash/haskell-halogen).

Classes extracted from <https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css>.

This is the Haskell counterpart of [`purescript-halogen-bootstrap5`](https://github.com/tonicebrian/purescript-halogen-bootstrap5); the exported identifier set is identical.

## Installation

`haskell-halogen-bootstrap5` is not on Hackage yet. Pin it from this repo (and the upstream `haskell-halogen`) in your project's `cabal.project`:

```
source-repository-package
  type: git
  location: https://github.com/tonicebrian/haskell-halogen-bootstrap5.git
  tag: <commit-sha>

source-repository-package
  type: git
  location: https://github.com/Swordlash/haskell-halogen.git
  tag: 29d7336e3c6f37485b19107338201fddcbf53a8e
```

Then add the library to your `build-depends`:

```
build-depends: haskell-halogen-bootstrap5
```

## Usage

Always import qualified — Bootstrap defines a `show` utility class, so unqualified import would shadow `Prelude.show`.

```haskell
import Halogen.HTML qualified as HH
import Halogen.HTML.Properties qualified as HP
import Halogen.Themes.Bootstrap5 qualified as B

view :: HH.HTML w i
view =
  HH.div [HP.classes [B.container, B.py5]]
    [ HH.button
        [HP.classes [B.btn, B.btnPrimary]]
        [HH.text "Click me"]
    ]
```

## Regenerating

The source of truth is `generator/bootstrap.min.css`. To regenerate the module after upgrading Bootstrap, see `generator/README.md`.

## License

Apache-2.0
