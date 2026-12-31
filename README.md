# Money

A local-first single-currency personal ledger.

![Money in the browser](docs/preview.jpg)

## MVP contract

- Record income and expenses as integer cents, never floating-point money.
- Categorize entries and add an optional note.
- Show overall balance plus current-month income and spending.
- Delete incorrect entries and persist the ledger locally with AsyncStorage.
- Use EUR as the fixed ledger currency in this slice.
- No bank connection, budgeting engine, investment tracking, or exchange-rate conversion.

## Stored data

The AsyncStorage key predates this repository and stays, so that a stored ledger is not lost.

## Development

```sh
bun install
bun run start   # Expo development server
bun run verify  # tests, type check and web build
```

## License

[MIT](LICENSE)
