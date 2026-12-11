# Tiny RLE

A golfed Node run-length encoder in just 186 bytes.

Run it with `node main.ts`. It takes the first file it finds in `/input`, drops that file's opening line, and run-length encodes the rest of the body: each maximal run of the same character becomes its count followed by the character itself. The result lands in `/output` under the same name with a `.out` suffix.

For example, a body of `aaab` encodes to `3a1b` — three of one character, then one of the next.

Built for the [make.fun bounty](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e).

![badge](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)
