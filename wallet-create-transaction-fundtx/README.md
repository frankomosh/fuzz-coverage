# adding FundTransaction coverage to wallet_create_transaction

Branch: frankomosh/bitcoin `2026-12-fuzz-spend-fundtx` vs master `4832a03363`.
Corpus: qa-assets baa05e498d (Sat Sep 19 07:19:29 2026 +0200), replayed once on each side. Build: clang-20 coverage build (`-fprofile-instr-generate -fcoverage-mapping`, non-libFuzzer driver).

## Coverage of src/wallet/spend.cpp

| | lines | functions | branches |
|---|---|---|---|
| master | 65.31% | 29/40 | 51.94%      |
| this branch | 81.78% | 36/40 | 65.86% |

HTML report: [before](https://frankomosh.github.io/fuzz-coverage/wallet-create-transaction-fundtx/before/) · [after](https://frankomosh.github.io/fuzz-coverage/wallet-create-transaction-fundtx/after/) · per-function: [before](https://frankomosh.github.io/fuzz-coverage/wallet-create-transaction-fundtx/before-functions.txt) · [after](https://frankomosh.github.io/fuzz-coverage/wallet-create-transaction-fundtx/after-functions.txt)

## Hand-written mutants in src/wallet/spend.cpp

| Mutant | master harness | this branch |
|---|---|---|
| none (sanity) | survived | survived |
| preselected-input order reversed | survived | killed |
| preselected inputs not placed first | survived | killed |
| `FundTransaction()` ignores given inputs | survived | killed |
| `!m_allow_other_inputs` early exit flipped | survived | survived |
| `lockUnspents` locks nothing | survived | killed |
| anti-fee-sniping locktime +1 | survived | killed |
| `ListCoins()` skips locked coins | not run (master never calls `ListCoins()`) | killed |

Killed = replaying the corpus hits an assert. 
