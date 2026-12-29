# DuitSync

DuitSync is a planned offline-first iPhone app for tracking expenses across Singapore and Malaysia. Import bank and credit card PDFs, review transactions on your phone, and see what you spent in SGD and MYR.

**Status** · Planning stage. There is no runnable app yet. The features and bank formats below are development targets.

## How it will work

1. **Import** one or more PDF statements from Files. DuitSync will read them on the device without requiring a bank login or a DuitSync account.
2. **Check** the detected account, currency and statement period. Compare extracted transactions against the bank’s printed totals and inspect flagged rows on the source page.
3. **Match** card repayments, transfers between your accounts and purchases you logged manually. Confirm uncertain matches before saving.
4. **Review** monthly spending by category, merchant and currency. Each account will show its latest statement date so you can spot gaps.

“Sync” means bringing imported records together on your iPhone. The first release will use statement imports for updates. Live bank connections and cloud sync are outside its scope.

## A cross-border example

Suppose you send S$300 from your Singapore account to your own Malaysian account, receive RM990 and pay a separate S$2 fee. Later, you spend RM45 on dinner.

| Statement entry | How DuitSync should count it |
| --- | --- |
| Singapore account · −S$300 | Outgoing side of a transfer |
| Malaysian account · +RM990 | Incoming side of the same transfer, once confirmed |
| Singapore account · −S$2 | Bank fee |
| Malaysian account · −RM45 | Dining expense |

**Net spending is S$2 and RM45.** Both sides of the transfer stay in the account history. The dashboard keeps currencies separate unless the user chooses a conversion rate.

## First statement formats

| Market | Institution | Target format | Status |
| --- | --- | --- | --- |
| Singapore | DBS | Single-account SGD savings | Planned |
| Singapore | OCBC | 365 credit card | Planned |
| Malaysia | Maybank | MYR savings via Maybank2u | Planned |
| Malaysia | CIMB | MYR credit card | Planned |

Coverage will be tracked by country, product, download channel and statement layout. Each format needs its own tests before it can be marked supported.

Next candidates include POSB, Trust, UOB and Citi in Singapore, and Public Bank, Hong Leong Bank and RHB in Malaysia.

## Development roadmap

- [ ] **PDF import** — Read text-based PDFs, prompt for statement passwords when needed and identify account sections.
- [ ] **Reconciliation** — Check balances and subtotals, flag uncertain rows and prevent duplicate imports while preserving legitimate repeat purchases.
- [ ] **Transaction review** — Match transfers, repayments and refunds. Support manual cash entries, merchant rules and undoing an import.
- [ ] **Reporting** — Show monthly income, spending, category budgets and missing statement periods.
- [ ] **Privacy and recovery** — Add device authentication, encrypted backup and restore, and CSV export.

## Proposed iOS architecture

| Component | Approach |
| --- | --- |
| Interface | Swift and SwiftUI |
| Statement extraction | PDFKit for text and page coordinates, with Vision OCR planned for scanned pages |
| Parsing and reconciliation | A Swift package with versioned parsers and regression tests for each layout |
| Local storage | Core Data backed by SQLite, with amounts recorded in integer minor units |
| Reports | Swift Charts |

Keep imported rows separate from saved transactions until review is complete. A statement can balance even when a repayment is misclassified as spending, so extraction and classification need independent tests.

## Privacy and contributions

The core workflow should work in airplane mode with files already on the device. Statement processing should require no backend. Discard document passwords after use and remove temporary PDF copies after review.

**Never post real bank statements, passwords, account numbers or transaction histories in this public repository or its issues.** Use fictional data for examples and test files. To request a new format, [open an issue](https://github.com/CalvinPangch/DuitSync/issues/new) with the country, bank, account type, download channel and a synthetic example of the layout.
