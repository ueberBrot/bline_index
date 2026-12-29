# bline_index

A Blood library that converts between byte offsets in a UTF-8 text and line and column positions, in both directions. You build an index once and then look up many positions. It is for parsers, linters and language servers.

## Install

```sh
blood pkg add github:ueberBrot/bline_index@v0.1.0
```

The library needs no capabilities and has no dependencies. It is tested with Blood 0.0.26 on macOS and Linux. Windows is untested.

## Example

This is [`examples/basic_tests.blood`](examples/basic_tests.blood).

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

## Behavior

```blood
pub fn Index.new(text: str) -> Index
pub fn Index.position(index: Index, offset: u64, unit: Unit) -> Position fails { Error }
pub fn Index.offset(index: Index, position: Position, unit: Unit) -> u64 fails { Error }
pub fn Index.offset_clamped(index: Index, position: Position, unit: Unit) -> u64
pub fn Index.line(index: Index, number: u64) -> Line fails { Error }
```

Lines and columns count from 0, as in the Language Server Protocol (LSP). Add 1 to each to show them to a person.

`unit` is what a column counts:

| Unit | A column counts | `é` | `€` | `😀` |
|---|---|---|---|---|
| `.Utf8` | bytes | 2 | 3 | 4 |
| `.Utf16` | UTF-16 code units, the LSP default | 1 | 1 | 2 |
| `.Utf32` | code points | 1 | 1 | 1 |

### Lines

- A line ends with `\n`, `\r\n` or a lone `\r`, as in LSP. Other separators, such as U+2028, do not end a line.
- A text that ends with a line break has an empty last line. An empty text has one empty line.
- `line` returns the byte offsets where a line starts and ends, without its line break.

### Offsets and positions

- `position` accepts each offset at the start of a character, and the length of the text. `offset` returns the same offset for the result.
- The line break belongs to the line that it ends. In `"ab\r\n"`, the `\r` is at column 2 and the `\n` at column 3.
- `offset_clamped` never fails. Use it for positions from an editor:
  - A column after the end of the line gives the end of the line, before its line break. LSP requires this. The column between `\r` and `\n` gives the offset of the `\r`.
  - A line after the last one gives the end of the text.
  - A column inside a character gives the start of that character.
- A byte order mark at the start of the text counts as a character. If your editor does not count it, remove it before you build the index. Offsets then count from the first byte after the mark.

### Errors

An error prints as a message with the wrong value and a valid one. Match on the variant in code:

| Variant | Meaning |
|---|---|
| `.OffsetOutOfRange { offset, last }` | The offset is greater than the length of the text. |
| `.LineOutOfRange { line, last }` | The text does not have this line. |
| `.ColumnOutOfRange { line, column, last }` | The column is after the end of the line and its line break. |
| `.OffsetInsideCharacter { offset, start }` | The offset is between the bytes of a character. |
| `.ColumnInsideCharacter { line, column, start }` | The column is between the bytes of a character, or between the two halves of its surrogate pair. |

`last` is the greatest valid value. `start` is the byte offset of the character.

### Cost

- `Index.new` reads the text once. The index does not keep the text, so build a new one when the text changes.
- An index stores 4 bytes for each line and 8 bytes for each chunk of 256 bytes. A chunk with a non-ASCII character takes 64 bytes more. Even the smallest index takes about 250 bytes.
- Spare capacity can add about 16 KB or an eighth. If the rest of a text is very different from its start, it can add up to 100 bytes for each line and 256 bytes for each chunk with a non-ASCII character.
- `position` goes straight to the chunk of the offset and searches only the lines that start there. `line` needs no search.
- `offset` and `offset_clamped` need no search if the text is ASCII, or if `unit` is `.Utf8`. Otherwise they search in the line, and they are slower for a very long line.
- A lookup does not read the text and does not allocate memory.
- From 2 GB on, a lookup also reads a few numbers for each 512 MB of the text before it.

## License

[ISC](LICENSE)
