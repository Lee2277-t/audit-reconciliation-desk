# Audit Reconciliation Desk (`audit-reconciliation-desk`)

[中文说明](README.md) · **English** · [Live Demo](https://lee2277-t.github.io/audit-reconciliation-desk/) · [Releases](https://github.com/Lee2277-t/audit-reconciliation-desk/releases)

Offline bilateral reconciliation tool for comparing **Accounts Receivable (AR)** and **Accounts Payable (AP)** per counterparty — computing net balances, flagging discrepancies, tolerance-matching pairs, and exporting structured Excel workpapers.

All calculations run 100% locally in your browser or portable Windows Electron app with zero uploads and zero network calls.

![UI preview](docs/preview.png)

## 3-Step Demo

![Built-in sample demo](docs/demo.gif)

## Key Features

- **Import**: Drag in Excel workbooks or paste `counterparty + amount` columns directly from Excel; supports multi-sheet selection (unchecked by default).
- **Direction detection**: Recognizes AR/AP by sheet/file name, explicit direction column, or single-direction table selection.
- **Tolerance matching & net balance**: Aggregates by counterparty, suggests tolerance matches, and computes net AR/AP (for sorting and confirmation prep — not legal offsetting).
- **Optional dimensions**: Aging buckets, multi-currency separation (no FX conversion), and multi-entity separation.
- **Audit-ready exports**: Excel workpaper with reconciliation notes, printable PDF view, snapshot diffing, and SHA-256 export checksums.
- **Two runtimes, one codebase**: Double-click `index.html` offline, or run the portable Windows x64 Electron build.

> This is a deterministic reconciliation helper, not an audit procedure or audit evidence. All conclusions require human review against source vouchers.

## Quick Start

```bash
# Browser: keep index.html, assets/, and vendor/ together and open index.html

# Development & regression tests
pnpm install --frozen-lockfile
pnpm test
pnpm start
pnpm dist:win
```

## License

[MIT](LICENSE) © 2026 LeeConstantine
