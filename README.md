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

Two devnet records to try, with their disclosure files in [`samples/`](samples/):

| | record | payments |
|---|---|---|
| company key, two deposits, a payment spending two UTXOs | `EQYnU2EdEhgmyPv29L5Cq4WWsKpZgiRVCjJBYDFL5XaR` | 5, total 5,150.50 test USDC |
| Squads vault (the vault pays, registers and signs through Squads) | `5c5S5cvPguz71TFfQc5jEv1XQt7cenBgMm2YkNYvDXaE` | 2, total 350.00 test USDC |

## What a record says

Record layout (program `2EAt5wrJ1RF27GL1GXEz9sN3Rqv1J9FmmwTVum6a8doW`, devnet): `PBATT005` | guest
vkey hash | 294 bytes of public values (ending with the count and hash of the transactions'
instruction-data hashes) | the slot of the last on-chain check.

- The proof was verified by the program when it was recorded, and the payer's address signed it.
- Every transaction was read from the pool's instruction data; every output was opened with the
  payer's viewing key and its hash recomputed; spent = paid + change; no payment goes to the payer
  itself.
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
