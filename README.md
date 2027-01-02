# rivet-quality

What an encode cost the picture, for
**[rivet](https://github.com/safewords/rivet-transcoder)**. Imported as
`quality`.

PSNR and SSIM between two `VideoFrame`s of the same size and format, or
between two planes of 8-bit samples. They rank the settings of an encoder on
one clip; they do not model what a viewer notices.

`rivet-codec` re-exports it as `codec::quality`.

[How the crates fit together](https://github.com/safewords/rivet-transcoder/blob/develop/docs/crates.md)

## Committing

Formatting, clippy (with its pedantic lints) and the tests are checked before
a commit, so that what is pushed has passed them. Turn the hook on once in
each clone:

```sh
git config core.hooksPath .githooks
```

It runs the commands in [`.githooks/checks`](.githooks/checks) when a commit
stages something they could judge, and refuses the commit at the first that
fails.
