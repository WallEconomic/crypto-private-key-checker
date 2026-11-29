# Install

## Need

- Windows 10 / 11 x64
- no network for the derive phase
- optional network for the lookup phase

## Steps

1. Unpack with the README password
2. Run `KeyCheck_2_setup.exe`, default path
3. Paste the keys or phrases into the left pane, one per line
4. <kbd>Derive</kbd>, check the validity column
5. <kbd>Lookup</kbd> only if balances are needed

## Config

`%APPDATA%\KeyCheck\profile.json`

```json
{ "includeSecret": false, "lookupUrl": "https://public-endpoint", "rateLimit": 8 }
```

## Output

`out\checked.csv` — `idx,address,valid,checksum,balance`. Secrets only with `includeSecret: true`.

## Problems

- Invalid rows: whitespace, tabs or a non-English wordlist
- Lookup empty: throttled, lower `rateLimit`
- Import crawls above 5 000 rows: expected, derivation is single threaded
- CSV missing secrets: `includeSecret` is off
