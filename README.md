# bline_index

[![BloodPkg](https://bloodpkg.org/badge/ueberbrot/bline_index.svg)](https://bloodpkg.org/pkg/ueberbrot/bline_index/)

A Blood library that converts between byte offsets in a UTF-8 text and line and column positions, for parsers, linters and language servers.

> [!WARNING]
> **Do not use `bline_index` in production.**
>
> It is written in [Blood](https://github.com/anomalyco/blood), a new language that is not stable yet. The API can change without notice. Nobody has reviewed the security of Blood or `bline_index`.

## Install

```sh
blood pkg add github:ueberBrot/bline_index@v0.0.1
```

You need Blood 0.0.28. The library has no dependencies and needs no capabilities. It is tested on macOS and Linux, but not on Windows.

## Example

```blood
namespace examples.basic

test "convert between offsets and positions" {
    let text = "let a = 1\nlet 😀 = 2\n"
    let index = bline_index.Index.new(text)

    // The `=` in the second line. The emoji has 4 bytes and 2 UTF-16 code units.
    let offset = text.find("= 2")?
    let position = index.position(offset, .Utf16)?
    assert position == bline_index.Position { line: 1, column: 7 }
    assert index.offset(position, .Utf16)? == offset

    let line = index.line(position.line)?
    assert text[line.start..line.end] == "let 😀 = 2"
}
```

## API

```blood
pub fn Index.new(text: str) -> Index
pub fn Index.position(index: Index, offset: u64, unit: Unit) -> Position fails { Error }
pub fn Index.offset(index: Index, position: Position, unit: Unit) -> u64 fails { Error }
pub fn Index.offset_clamped(index: Index, position: Position, unit: Unit) -> u64
pub fn Index.line(index: Index, number: u64) -> Line fails { Error }
```

Build an index once, then look up many positions. The index does not keep the text. If the text changes, build a new one.

Lines and columns count from 0, as in the Language Server Protocol (LSP). `unit` is what a column counts:

| Unit | A column counts | `é` | `€` | `😀` |
|---|---|---|---|---|
| `.Utf8` | bytes | 2 | 3 | 4 |
| `.Utf16` | UTF-16 code units, the LSP default | 1 | 1 | 2 |
| `.Utf32` | code points | 1 | 1 | 1 |

- A line ends with `\n`, `\r\n` or a lone `\r`. The line break belongs to the line that it ends.
- A text that ends with a line break has an empty last line. An empty text has one empty line.
- `position` accepts each offset at the start of a character, and the length of the text.
- `line` returns where a line starts and ends, without its line break.
- A byte order mark counts as a character. If your editor does not count it, remove it first.

For positions from an editor, use `offset_clamped`. It never fails:

- A column after the end of the line gives the end of the line, before its line break.
- A line after the last one gives the end of the text.
- A column inside a character gives the start of that character.

## Errors

| Error | Cause |
|---|---|
| `OffsetOutOfRange { offset, last }` | The offset is after the end of the text. |
| `LineOutOfRange { line, last }` | The text does not have this line. |
| `ColumnOutOfRange { line, column, last }` | The column is after the end of the line and its line break. |
| `OffsetInsideCharacter { offset, start }` | The offset is between the bytes of a character. |
| `ColumnInsideCharacter { line, column, start }` | The column is inside a character. |

`last` is the greatest valid value, and `start` is the byte offset of the character.

## Memory

An index stores 16 bytes for each line and 8 bytes for each 64 bytes of text. If the text is not only ASCII, it stores 32 bytes more for each 64 bytes. There is always room for a line in every 32 bytes, so an index takes at least 5/8 of the size of the text. With shorter lines, spare room can double the part for the lines. A lookup allocates nothing.

## License

[ISC](LICENSE)
