# private-books reader

A reader page for private payroll statements on Solana devnet.

A company pays salaries on [Privacy Rings](https://www.helius.dev/privacy) with the amounts and
recipients hidden, from its own key or from a [Squads](https://squads.so) smart account's vault.
It then proves in SP1, with its own keys only, the payments from its private balance (each output
opened and matched to a leaf of the pool's tree, amounts balanced), and records the statement on
Solana. A program checks the statement against the shielded pool's trees on chain:
every UTXO it relied on exists, and the balance left is still unspent.

This page is the reader's side. **Open: https://psyto.github.io/private-books-reader/**

- Enter a record address. The page reads it from public devnet RPC (no key, no server) and shows
  the totals the proof commits to, the checks done on chain, and when they ran.
- Drop the disclosure file the company gave you. The page hashes its rows in the browser and
  compares the hash with the one in the record: the per-person breakdown either is the proven one
  or is not.

Two devnet records to try, with their disclosure files in [`samples/`](samples/):

| | record | payments |
|---|---|---|
| company key, two deposits, a payment spending two UTXOs | `DS59A8mitNnRACisszwJerSRDEHncn1yx4P4cL3upAec` | 5, total 5,150.50 test USDC |
| Squads vault (the vault pays, registers and signs through Squads) | `HW6jGshmwdgiEWBmkE52GFAiAWpjUpM6noy89dkn6edd` | 2, total 350.00 test USDC |

## What a record says

Record layout (program `2EAt5wrJ1RF27GL1GXEz9sN3Rqv1J9FmmwTVum6a8doW`, devnet): `PBATT004` | guest
vkey hash | 260 bytes of public values | the slot of the last on-chain check.

- The proof was verified by the program when it was recorded, and the payer's address signed it.
- Every payment was opened with the payer's viewing key and matched to the UTXO hash on chain;
  spent = paid + change, for every transaction.
- When the check ran, the UTXOs were in the pool's tree, the closing UTXOs were unspent, and the
  keys matched the payer's user registry record.

## Limits

- A prototype on devnet with a test token.
- The proof covers the balance the payer discloses. A payment funded only from a receipt it left out
  is not in the statement.
- Each payment's outputs are matched to real leaves of the tree, but not yet bound to the pool
  transaction that spent the payer's UTXOs. A payer that knows other leaves' contents (its own
  earlier UTXOs and payments) could list a different set of payments that still balances. Found in
  review; closing it is the next step.
- Records written before 2026-12-19's fix (`PBATT003`) are not shown: the program then let anyone
  write an account that looked like one.
- "Unspent" holds at the checked slot. Anyone can send the check again; this page only reads.
