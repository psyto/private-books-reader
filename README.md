# private-books reader

A reader page for private payroll statements on Solana devnet.

A company pays salaries on [Privacy Rings](https://www.helius.dev/privacy) with the amounts and
recipients hidden, from its own key or from a [Squads](https://squads.so) smart account's vault.
It then proves in SP1, with its own keys only, every payment from its private balance, reading
each transaction from the shielded pool's own instruction data on chain, and records the statement
on Solana. A program checks the statement against the shielded pool's trees on chain:
every UTXO it relied on exists, and the balance left is still unspent.

This page is the reader's side. **Open: https://psyto.github.io/private-books-reader/**

- Enter a record address. The page reads it from public devnet RPC (no key, no server) and shows
  the totals the proof commits to, the checks done on chain, and when they ran.
- Drop the disclosure file the company gave you. The page hashes its rows in the browser and
  compares the hash with the one in the record: the per-person breakdown either is the proven one
  or is not. It also fetches each transaction the file names from devnet, hashes the shielded
  pool's instruction data in it (also inside a Squads call) and compares with the record: the
  transactions the proof walked are the ones that happened.

Devnet records to try, with their disclosure files in [`samples/`](samples/):

| | record | payments |
|---|---|---|
| company key, month 1: two deposits, a payment spending two UTXOs | `4LXWpdczureAnWGcJcjDA2HibFy6Jd1docxtj1irEPpe` | 5, total 5,150.50 test USDC, 349.50 left |
| company key, month 2: starts from month 1's remainder | `5Zv47fvcYkvWAqBP51mEAP15aCURyyXGP8rZ4DXPh4k5` | 1, total 10.00, 339.50 left |
| Squads vault (the vault pays, registers and signs through Squads) | `8sLUmuw9eUMRJKHvaxAWXn7Xg3mMJ2kjWaPwNhpsBtH7` | 4, total 425.00 test USDC |

Statements chain by period. The page walks a record's previous and next records and shows each
period: what it started with, paid and left, and whether it starts from the previous period's
remainder.

## What a record says

Record layout (program `2EAt5wrJ1RF27GL1GXEz9sN3Rqv1J9FmmwTVum6a8doW`, devnet): `PBATT007` | guest
vkey hash | 360 bytes of public values (ending with the count and hash of the transactions'
instruction-data hashes, the count and hash of the carried UTXOs and the previous record) | the
slot of the last on-chain check | the next record | the pool tree's next index at the last check
(boundary) | the previous record's boundary (floor).

- The proof was verified by the program when it was recorded, and the payer's address signed it.
- Every transaction was read from the pool's instruction data; every output was opened with the
  payer's viewing key and its hash recomputed; spent = paid + change; no payment goes to the payer
  itself.
- A later period was recorded only if the previous record was the same payer's, from the same
  proof program, mint and tree, already checked, had no next record yet, and its closing UTXOs
  are exactly this period's carried ones. The previous record then names this one as next, so a
  period cannot branch in two. Apart from the carried UTXOs, every UTXO of a period entered the
  tree after the previous period's check, so nothing spent earlier is counted again.
- When the check ran, the UTXOs were in the pool's tree, the closing UTXOs were unspent, and the
  keys matched the payer's user registry record.
- With the disclosure file's transactions matched on chain, no payment from the disclosed balance
  is missing and none is made up, as of the checked slot.

## Limits

- A prototype on devnet with a test token.
- The proof covers the balance the payer discloses. A payment funded only from a receipt it left out
  is not in the statement.
- The match with the chain's transactions is done here, by the reader, from devnet history: a
  program cannot read old transactions. Names in the disclosure file are the payer's labels; the
  proof commits each recipient's owner hash and amount.
- Earlier records (`PBATT003`, `PBATT004`) are not shown. Before a fix on 2026-12-19 the program let
  anyone write an account that looked like a record, and before guest version 4 the payment list
  was not tied to the chain's transactions. Both were found in review and fixed.
- "Unspent" holds at the checked slot. Anyone can send the check again; this page only reads.
