# nil-layout

Use one rectangle to draw a control and decide whether a pointer hit it.
`nillayout` is a [Matrix](https://github.com/exec-software/exec-nilf)
source package for computing insets, equal rows and columns, and hit targets.
The calculations run without a window, renderer, or platform library.

[Support Execute Software on Ko-fi](https://ko-fi.com/execsoftware)

## Divide a panel into four cells

The example below selects the top-right cell of a 320 × 160 panel. After
padding and an eight-unit gap, the cell starts at `(164, 12)` and measures
140 × 64. The point `(200, 30)` falls inside it, so the program prints `1`.

```matrix
book settings
read everything from nillayout

main returns override integer begin paragraph
    value panel is make-box with 0.0, 0.0, 320.0, 160.0
    value content is inset-box with panel, 16.0, 12.0
    value top-row is column-cell with content, 0, 2, 8.0
    value right-cell is row-cell with top-row, 1, 2, 8.0
    say hit-test with right-cell, 200.0, 30.0
    give 0
end paragraph
```

## Use the package

Install Git and a [NIL SDK with source package support](https://github.com/exec-software/exec-nilf/blob/874621388dc3ea280c11245ae317490b0163c202/docs/tools/packages.md).
Add this dependency inside the project object in `nil.project.nildata`.
If the project already has a `dependencies` array, add just the item.

```text
  dependencies is an array
    item is an object
      name is "nillayout"
      git is "https://github.com/exec-software/exec-nilf-layout.git"
      commit is "d5e7398b882fc7df8923f14294d84109a0122927"
    end object
  end array
```

Save the example as the project's entry file. With the SDK on your `PATH`,
run these commands from the application directory.

```sh
nilbuild fetch
nilbuild run --locked
```

Commit `nil.lock.nildata` with the application. The API is experimental.
Use the same revision throughout the dependency tree, including packages
such as [nil-displacer](https://github.com/exec-software/exec-nilf-displacer).

## Coordinate rules

A `LayoutBox` holds `x`, `y`, `width`, and `height` as doubles. Coordinates
increase to the right and down from the upper left. Supply finite values in
the same logical units for layout and pointer input.

| Operation | Behavior |
| --- | --- |
| `make-box` | Keeps the origin and clamps negative dimensions to zero. |
| `inset-box` | Applies horizontal and vertical padding to both sides. Excess padding collapses the affected axis at its center. |
| `row-cell` | Returns one cell from left to right. Pass the box, zero-based index, count, and gap. |
| `column-cell` | Uses the same arguments to select a cell from top to bottom. |
| `hit-test` | Includes the top and left edges and excludes the bottom and right, so adjacent cells never share a hit. |

Cells retain fractional sizes. Negative gaps and padding count as zero.
An invalid index, nonpositive count, or gap that consumes all the space
returns an empty box. Empty boxes never match a hit.

## Test the package

Package CI fetches the framework’s [pinned source units](docs/adr/0002-framework-checkout.md).
If you build from a framework clone, run `git submodule update --init --recursive`
in that clone after selecting a revision. This also works with single-tree
revisions such as the current pin.

From this repository, set `NIL_SDK` to the [pinned SDK](framework-revision.txt)
built with LLVM. The Python 3 test fetches the current Git commit into an
isolated cache and runs the [consumer](tests/contract.matrix) with both the
interpreter and native compiler.

```sh
python3 -B tests/test_package.py --sdk "$NIL_SDK"
```

[API source](src/nillayout/package.matrix) · [Contributing](CONTRIBUTING.md) · [Contributors](contributors.md) · [Security](SECURITY.md) · [MIT license](LICENSE)

## Source package

[Package NIL Layout with Djinn](docs/djinn.md).
