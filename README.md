# CAMT.053 and MT940 sample bank statements

Made-up bank statement files for testing parsers and reconciliation, with the field-to-column mapping for each format. Amounts, references and accounts are invented (the IBANs are the standard documentation examples); a few counterparties are well-known vendors such as Stripe or Figma, used as names only.

| File | What it is |
| --- | --- |
| `camt053/camt053-v02.xml` | CAMT.053 (ISO 20022) statement, version .02: a Stripe payout credit and a debit |
| `camt053/camt053-v08.xml` | CAMT.053, version .08: a booked and a pending (`PDNG`) entry, nested party names |
| `mt940/mt940-sample.sta` | MT940 (SWIFT) file with two statements: German `?20` subfields and Dutch `/EREF/` codes |
| `reconcile/statement-november.xml` + `ledger-november.csv` | A month's CAMT.053 statement and the ledger to match it against |

Convert any of them to CSV in your browser, nothing uploaded: [CAMT.053 to CSV](https://try.milyo.app/camt053-to-csv/) · [MT940 to CSV](https://try.milyo.app/mt940-to-csv/). Match the November pair: [free matcher](https://try.milyo.app/).

## CAMT.053 → CSV columns

| CSV column | XML element | Notes |
| --- | --- | --- |
| `entry_ref` | `NtryRef` | Often empty. |
| `booking_date` | `BookgDt/Dt` or `BookgDt/DtTm` | The bank's own date, first 10 characters, no time-zone shift. |
| `value_date` | `ValDt/Dt` | Same rule. |
| `amount` | `Amt` | Always positive in the XML; a `DBIT` entry gets a minus sign. |
| `currency` | `Amt/@Ccy` | |
| `credit_debit` | `CdtDbtInd` | `CRDT` money in, `DBIT` money out. |
| `status` | `Sts` (.02) or `Sts/Cd` (.08) | `BOOK` is booked. Filter on it before totalling. |
| `bank_ref` | `AcctSvcrRef` | |
| `end_to_end_id` | `NtryDtls/TxDtls/Refs/EndToEndId` | Where a payout id may appear. |
| `remittance` | `RmtInf/Ustrd` | Several lines joined with a space. |
| `counterparty` | `RltdPties/Dbtr/Nm` (credit), `Cdtr/Nm` (debit) | In .08: `Dbtr/Pty/Nm`. |
| `additional_info` | `AddtlNtryInf` | |

Full guide: [CAMT.053 format explained](https://milyo.app/guides/camt053-to-csv/).

## MT940 tags

| Tag | Holds | Becomes |
| --- | --- | --- |
| `:20:` | Statement reference | Starts a statement |
| `:25:` | Account, often an IBAN | `account` |
| `:28C:` | Statement and sequence number | `statement` |
| `:60F:` / `:60M:` | Opening balance | Its currency applies to every line |
| `:61:` | One transaction | One row |
| `:86:` | Details for the `:61:` above | References, text, counterparty |
| `:62F:` / `:62M:` | Closing balance | Ends the statement |

Marks on `:61:`: `C` positive, `D` negative, `RC` (reversed credit) negative, `RD` (reversed debit) positive.

Full guide: [MT940 explained](https://milyo.app/guides/mt940-format/).

## License

CC0 1.0: use the files for anything, no credit needed.
