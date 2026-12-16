# Expression Syntax

Beyond plain millisecond/hh:mm:ss timestamps and [chapter-based markers](usage#chapter-based-markers), timestamps can be calculated with expressions that reference other markers or chapters of the same movie or episode. Expressions start with `=`, and can be used anywhere a timestamp is entered, including bulk actions.

## Parts of an Expression

Sub-Expression|Meaning|Description
---|---|---
`M@`|Marker type|Sets the type of marker to add. Must directly follow the `=`, and is only allowed in start timestamps. `M` can be `I` for intros, `C` for credits, or `A` for ads (case-sensitive). When it's used, the marker type dropdown is locked to that type.
`MN[L]`|Marker reference|Reference an existing marker of type `M` (`M` for any marker type, or `I`/`C`/`A`), at index `N`, and location `L` (`S` for start, `E` for end). `N` starts at 1, and can be negative to count from the end, so `M-1` is the last marker. If `L` is omitted, it defaults to `E` in start timestamps and `S` in end timestamps, to help avoid overlap.
`ChN[L]`|Chapter reference|Reference a chapter at index `N` (starting at 1, or negative to count from the end), at location `L`. If `L` is omitted, it defaults to `S` in start timestamps and `E` in end timestamps.
`Ch(Name)[L]`|Chapter name reference|Reference a chapter by name. The name must be enclosed in parentheses, is case-insensitive, and must match the full chapter name: `Ch(Chap)` won't match "Chapter". Wildcards are supported (`*` for 0 or more characters, and `?` for exactly one character), so `Ch(End)` only matches a chapter named "End", but `Ch(End*)` matches both "End" and "Ending".
`Ch(/regex/[i])[L]`|Chapter regex reference|Like the above, references a chapter by name, but with a regular expression. Expressions are case-sensitive, unless the `i` flag is added (`Ch(/end/i)` matches both "end" and "End").
`ms`|Milliseconds|Add or subtract a number of milliseconds.
`hh:mm:ss.000`|Timestamp|Add or subtract a timestamp.

## Limitations

Expressions are limited to the following form:

<pre>
=[M@]Reference ± Time
</pre>

In particular, you can't:

* Use more than one marker or chapter reference: `=M1+M2`, `=Ch1+Ch2`, and `=M1+Ch1` aren't valid.
* Subtract a reference: `=1:00-M1` isn't valid.
* Create a negative timestamp from a reference. If chapter 1 starts at 0, `=Ch1S-1:00` isn't valid. However, `=-1:00` is valid, since it doesn't have a reference.

## Examples

Expression|Description
---|---
`=I1S`|Start of the first intro marker.
`=M-1`|The last marker, with an inferred start/end.
`=Ch1E`|End of the first chapter.
`=Ch(Chapter 1)S`|Start of the chapter named "Chapter 1".
`=Ch(op*)`|A chapter that starts with "op" (case-insensitive).
`=Ch(/^op/i)`|A chapter that starts with "op" (case-insensitive).
`=Ch(/Preview/)S`|The start of a chapter that contains "Preview" (case-sensitive).
`=C@Ch-1S + 1:00`|Create a credits marker 1 minute after the start of the last chapter.
`=1:00`|1 minute.
`=60000`|1 minute.

## Keyboard Shortcuts

The [editing shortcuts](usage#editing-shortcuts) work in expressions too, except that `-` and `=` are needed to type the expression itself, so they're replaced with `o` and `p` while the timestamp starts with `=`.
