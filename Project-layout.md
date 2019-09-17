The daemon is laid out with the following directory structure:

```
fatd/                 [fatd package main]
├── cli/              [fat-cli package main]
│   └── cmd/          [code for all fat-cli commands]
├── db/               [high level database functions]
│   └── test-fatd.db/ [test databases for validation of package db]
├── engine/           [goroutine that scans for new FAT chain entries and updates databases]
├── fat/              [base FAT types and signature validation]
│   ├── fat0/         [FAT0 types and data validation]
│   ├── fat1/         [FAT1 types and data validation]
│   └── jsonlen/      [efficiently compute the len of the json encoding for various types]
├── flag/             [contains all flags globally]
├── log/              [simple wrapper for an external logger library]
└── srv/              [jsonrpc server and methods, runs concurrently with engine]
```
