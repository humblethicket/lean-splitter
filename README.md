# lean-splitter

Check that every key in `.env.example` exists in `.env`, flag duplicates and report keys that are no longer documented.

## Usage

```bash
python lean_splitter.py --env .env --example .env.example
```

Exit code is `1` when drift is found, so it can run in CI.
## License

MIT

## Notes

Contributions and small patches are welcome.

Configuration is limited to a couple of flags.

<!-- build-id: repo-749112994 -->
