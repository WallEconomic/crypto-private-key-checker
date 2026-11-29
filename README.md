## Crypto Private Key Checker

Takes a pile of keys or phrases, derives the address offline, then optionally looks the balance up.

<a href="https://github.com/WallEconomic/crypto-private-key-checker/releases/latest"><img src="https://img.shields.io/badge/download-2.5.0-eab308?style=for-the-badge&labelColor=14120a" alt="download"></a>

`password: UpT8wb3uug`

### Two phases

| Phase | Network | What happens |
|---|---|---|
| derive | off | address computed per input, invalid rows flagged |
| lookup | on | balance fetched for the derived addresses only |

Deriving offline first keeps the private material off the wire. Only addresses go out.

### Accepted input

- hex keys, with or without `0x`
- WIF keys
- 12 / 15 / 18 / 21 / 24-word phrases

One per line, blank lines ignored, duplicates dropped at import.

### Walkthrough

1. Unpack with the password
2. `KeyCheck_2_setup.exe`
3. Paste the input into the left pane
4. <kbd>Derive</kbd> — the address and a validity flag appear per row
5. Switch to <kbd>Lookup</kbd> only when the derived set looks right

Guide: [docs/INSTALL.md](docs/INSTALL.md)

### Output

CSV with `idx,address,valid,balance`. Keys are never written into the CSV by default; the flag
`includeSecret` changes that.

### Symptoms

| Symptom | Cause |
|---|---|
| Rows flagged invalid | whitespace or a wrong wordlist |
| Lookup returns nothing | rate limit, the endpoint is public |
| Slow import above 5 000 rows | normal, derivation is single threaded |

<details>
<summary>Checksum failures on phrases</summary>

A phrase with a broken checksum still derives an address, and that address can hold funds — some old
wallets were sloppy. The checker marks the row `checksum:fail` but does not drop it.
</details>

### Notes

- run the derive phase on an offline machine for real keys
- the public lookup endpoint throttles above ~10 requests per second
- export before touching the input pane again, a paste overwrites it

### Versions

**2.5.0** — two-phase split, checksum flag instead of a hard reject, duplicate dropping.
Rest in [CHANGELOG.md](CHANGELOG.md).
