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

Each change below was planted on its own, then the qa-assets corpus was replayed. Master's harness catches none of them.

**Preselected inputs in reverse order.** Caught by `assert(!last_pos || *last_pos < *pos)`.

```diff
--- a/src/wallet/spend.cpp
+++ b/src/wallet/spend.cpp
@@ -1294,7 +1294,7 @@ static util::Result<CreatedTransactionResult> CreateTransactionInternal(
                 auto a_pos = coin_control.GetSelectionPos(a->outpoint);
                 auto b_pos = coin_control.GetSelectionPos(b->outpoint);
                 if (a_pos.has_value() && b_pos.has_value()) {
-                    return a_pos.value() < b_pos.value();
+                    return a_pos.value() > b_pos.value();
                 } else if (a_pos.has_value() && !b_pos.has_value()) {
                     return true;
                 } else {
```

**Preselected inputs not placed first.** Caught by `assert(pos.has_value() == (i < num_selected))`.

```diff
--- a/src/wallet/spend.cpp
+++ b/src/wallet/spend.cpp
@@ -1296,7 +1296,7 @@ static util::Result<CreatedTransactionResult> CreateTransactionInternal(
                 if (a_pos.has_value() && b_pos.has_value()) {
                     return a_pos.value() < b_pos.value();
                 } else if (a_pos.has_value() && !b_pos.has_value()) {
-                    return true;
+                    return false;
                 } else {
                     return false;
                 }
```

**`FundTransaction()` ignores the given inputs.** Caught by `assert(pos.has_value() == (i < num_selected))`.

```diff
--- a/src/wallet/spend.cpp
+++ b/src/wallet/spend.cpp
@@ -1530,7 +1530,7 @@ util::Result<CreatedTransactionResult> FundTransaction(CWallet& wallet, const CM
 
     for (const CTxIn& txin : tx.vin) {
         const auto& outPoint = txin.prevout;
-        PreselectedInput& preset_txin = coinControl.Select(outPoint);
+        PreselectedInput preset_txin;
         if (!wallet.IsMine(outPoint)) {
             if (coins[outPoint].out.IsNull()) {
                 return util::Error{_("Unable to find UTXO for external input")};
```

**`m_allow_other_inputs` check flipped.** Not caught. It mostly changes which calls fail, and the asserts only judge successful results.

```diff
--- a/src/wallet/spend.cpp
+++ b/src/wallet/spend.cpp
@@ -817,7 +817,7 @@ util::Result<SelectionResult> SelectCoins(const CWallet& wallet, CoinsResult& av
     CAmount selection_target = nTargetValue - pre_set_inputs.GetAppropriateTotal(coin_selection_params.m_subtract_fee_outputs).value_or(0);
 
     // Return if automatic coin selection is disabled, and we don't cover the selection target
-    if (!coin_control.m_allow_other_inputs && selection_target > 0) {
+    if (coin_control.m_allow_other_inputs && selection_target > 0) {
         return util::Error{_("The preselected coins total amount does not cover the transaction target. "
                              "Please allow other inputs to be automatically selected or include more coins manually")};
     }
```

**`lockUnspents` locks nothing.** Caught by `assert(fuzzed_wallet.wallet->IsLockedCoin(txin.prevout))`.

```diff
--- a/src/wallet/spend.cpp
+++ b/src/wallet/spend.cpp
@@ -1551,7 +1551,7 @@ util::Result<CreatedTransactionResult> FundTransaction(CWallet& wallet, const CM
 
     if (lockUnspents) {
         for (const CTxIn& txin : res->tx->vin) {
-            wallet.LockCoin(txin.prevout, /*persist=*/false);
+            (void)txin;
         }
     }
 
```

**Anti-fee-sniping locktime off by one.** Caught by the wallet's own `assert(tx.nLockTime <= uint64_t(block_height))`, now that the harness reaches anti-fee-sniping.

```diff
--- a/src/wallet/spend.cpp
+++ b/src/wallet/spend.cpp
@@ -1018,7 +1018,7 @@ void DiscourageFeeSniping(CMutableTransaction& tx, FastRandomContext& rng_fast,
     // now we ensure code won't be written that makes assumptions about
     // nLockTime that preclude a fix later.
     if (IsCurrentForAntiFeeSniping(chain, block_hash)) {
-        tx.nLockTime = block_height;
+        tx.nLockTime = block_height + 1;
 
         // Secondly occasionally randomly pick a nLockTime even further back, so
         // that transactions that are delayed after signing for whatever reason,
```

**`ListCoins()` skips locked coins.** Caught by `assert(listed.contains(outpoint))`.

```diff
--- a/src/wallet/spend.cpp
+++ b/src/wallet/spend.cpp
@@ -549,7 +549,7 @@ std::map<CTxDestination, std::vector<COutput>> ListCoins(const CWallet& wallet)
 
     CCoinControl coin_control;
     CoinFilterParams coins_params;
-    coins_params.skip_locked = false;
+    coins_params.skip_locked = true;
     for (const COutput& coin : AvailableCoins(wallet, &coin_control, /*feerate=*/std::nullopt, coins_params).All()) {
         CTxDestination address;
         if (!ExtractDestination(FindNonChangeParentOutput(wallet, coin.outpoint).scriptPubKey, address)) {
```
