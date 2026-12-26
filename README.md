# Transliterate

Convert Honzi or Latin Cantonese into Jyutcitzi.

## Setup

```bash
pip install -e .
pip install -r transliterate/requirements.txt
```

## Usage

```bash
echo "喂，你好。" | python transliterate/transliterate.py -m ids
echo "baa1" | python transliterate/transliterate.py -m johab
echo "baa1" | python transliterate/transliterate.py -m johab_linear
```

| `-m` | Output |
| --- | --- |
| `ids` (default) | IDS sequences |
| `johab` | The composed commit: a seat, or the packed spelling, then the tone |
| `johab_linear` | The letters as Chinese characters |

A Latin token that `jczspec.parse` accepts is Jyutping. Anything else is an English word. English *r* is the onset `wl`. English *v* is `f`. An onset is at most three atoms.

`spec/` is the encoding data the encoder reads. It has to sit next to `jczspec/`.
