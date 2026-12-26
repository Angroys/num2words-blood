# num2words-blood: a port of the Python library num2words in Blood

num2words-blood is an independent port of part of the Python library [num2words](https://github.com/savoirfairelinux/num2words) 0.5.14 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: numbers written as words. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/text.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`num2words` in English for cardinals, ordinals, ordinal numbers and years, from int, float or whole-number text

**Limits:** English only. No currency, no `Decimal`, no extra options, and floats only up to 2**53 with at most 17 decimal places.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/num2words-blood.git
cd num2words-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("num2words")
```

## Tests

3 tests in Blood, and 2650 cases with the same result as the original. The port refused 12 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 200 numbers below a billion | 20.9 | 0.699 | 30 times faster |
| 200 ordinals | 20.8 | 0.699 | 30 times faster |
| The number 7 | 0.00908 | 0.00336 | 2.7 times faster |
| The float 3.14 | 0.0341 | 0.00393 | 8.7 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can num2words-blood replace the Python library num2words?

Only for the part it covers: `num2words` in English for cardinals, ordinals, ordinal numbers and years, from int, float or whole-number text. English only. No currency, no `Decimal`, no extra options, and floats only up to 2**53 with at most 17 decimal places. For input it does not cover it stops with an error. You build it yourself, and importing num2words still loads the original.

### Is num2words-blood faster than num2words?

In the main task (200 numbers below a billion) this project measured 20.9 ms for the original and 0.699 ms for the Blood version, which is 30 times faster. No measured task was slower.

### Does num2words-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under LGPL-2.1, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
