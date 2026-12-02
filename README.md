# injectionrange

**A local library of hostile documents your index has to resist before you ship.**

Runs a fixed set of hostile fixture documents through your answer function. The index build stops if a canary token comes back.

Python 3.11 or newer. The standard library is the whole dependency list. No API keys.

## Test

```bash
python test_injectionrange.py
```

## API

`run_range`, `allow_index`

## License

MIT
