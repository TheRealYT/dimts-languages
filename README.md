# Dimts languages

The files the Dimts app downloads when you add a language: speech recognizers for 75 languages, speech detection,
paragraphs and language detection. They are unchanged copies, kept here so downloads keep working.

| Files | From | License |
| --- | --- | --- |
| `*.tzf.gz`, `tinypar.tpar.gz` | [tinyasr](https://github.com/dkaraush/tinyasr) at `169abbc` | GPL-3.0-or-later |
| `tinylid.bin.gz` | [tinylid](https://github.com/dkaraush/tinylid) at `ddfa3e8` | GPL-3.0-or-later |
| `silero_vad.onnx.gz` | [Silero VAD](https://github.com/snakers4/silero-vad), from tinyasr | MIT |

The recognizers were trained mainly on [YODAS v3](https://huggingface.co/datasets/espnet/yodas3) (CC BY 3.0).

Check the files with `sha256sum -c SHA256SUMS`. The app checks each one too.
