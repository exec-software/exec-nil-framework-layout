# nil-layout

Compute bounds once and use them for both drawing and hit testing. This small
[Matrix](https://github.com/exec-software/exec-nil-framework) package works in
logical coordinates with no window, renderer or platform dependencies.

[Consumer tests](tests/contract.matrix) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

[![Support us on Ko-fi](https://img.shields.io/badge/Support_us-Ko--fi-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/execsoftware)

## Use the package

In your application's `nil.project.nildata`, replace `COMMIT` with a reviewed
40-character commit from [the history](https://github.com/exec-software/exec-nil-framework-layout/commits/master/).

```text
  dependencies is an array
    item is an object
      name is "nillayout"
      git is "https://github.com/exec-software/exec-nil-framework-layout.git"
      commit is "COMMIT"
    end object
  end array
```

Run `nilbuild fetch`, commit `nil.lock.nildata` with the project and run
`nilbuild run --locked` with a [package-aware SDK](https://github.com/exec-software/exec-nil-framework/blob/874621388dc3ea280c11245ae317490b0163c202/docs/tools/packages.md).
The package is experimental. Pin the same revision if another dependency uses it.

## Divide a panel into rows and columns

```text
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

`LayoutBox` stores `x`, `y`, `width` and `height` as doubles. Supply finite
coordinates in one coordinate space. The origin is at the upper left.

| Paragraph | Behavior |
| --- | --- |
| `make-box` | Preserves the origin and clamps negative dimensions to zero. |
| `inset-box` | Applies horizontal and vertical padding on both sides. Excess padding collapses an axis at its center. |
| `row-cell` | Divides a box left to right. Pass the box, zero-based index, child count and gap. |
| `column-cell` | Divides a box top to bottom with the same arguments. |
| `hit-test` | Includes the top and left edges and excludes the bottom and right. Empty boxes never match. |

Cells keep fractional dimensions. Negative padding and gaps count as zero.
An invalid index, nonpositive count or exhausted track returns an empty box.
See [the implementation](src/nillayout/package.matrix) for the full API.

## License

[MIT](LICENSE) · Execute Software
