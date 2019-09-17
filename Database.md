## Features
The daemon tracks each logical FAT chain in its own sqlite3 database. The databases are designed such that they are self-contained and independent of one another. This means that it is possible to copy a single chain database out of the database folder and any instance of fatd can completely validate the correctness of that single chain database and operate on it without any other databases. 

### File Naming
Chain databases are named after their hex encoded Chain ID and use the ".sqlite3" suffix.

### Schema design
The exact schema of a chain database can be found in [`db/schema.go`](https://github.com/Factom-Asset-Tokens/fatd/blob/develop/db/schema.go). 

Chain databases include the following tables:
- `address_transactions` -- Relates addresses with the transactions they are involved in
- `addresses` -- Addresses and their balances
- `eblocks` -- Raw data, key MR, and timestamp of all `factom.EBlocks`
- `entries` -- Raw data, hash and timestamp of all `factom.Entries`
- `metadata` -- Single row table with Chain metadata such as Issuer Identity
- `nf_token_address_transactions` -- View relating `factom.NFTokens` with address_transactions
- `nf_token_transactions` -- Relates `factom.NFTokens` with transactions
- `nf_tokens` -- `factom.NFTokens`, their owner, and metadata
- `nf_tokens_addresses` -- Relates `factom.NFTokens` and addresses that have ever owned them

## Migration
A proper migration management system for the database schema is still needed.


## Exploring a chain database
The database can be examined and manipulated using sqlite3. However, if you alter a chain database in any way, even down to the schema, `fatd` will detect it and refuse to start.
