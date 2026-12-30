# bline_index

## 0.0.1

### Patch Changes

- The first release.

  - `Index` converts between byte offsets and line and column positions.
  - Columns can count bytes, UTF-16 code units or code points.
  - `offset_clamped` accepts every position from an editor and never fails.
