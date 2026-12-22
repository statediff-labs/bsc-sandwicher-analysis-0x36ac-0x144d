# BSC Good Will Alliance Bypass Dossier: The `0x36accdfa8f` / `0x144d395b` Sandwich Empire (`267.4 Days` · `51.3M Blocks` · `$912,039` Extracted)

> **Audit Window:** `2026-03-28 15:22 UTC` (`blk 89,249,872`, exact deploy of `0x36accdfa8f`) → `2026-12-21` (`blk 140,578,600`) — **`51,328,729` BSC mainnet blocks (`267.4 days`)**.
> **Attribution Standard:** 100% of all `180,426` sandwich blocks reconciled with **`0` undetected bribe blocks**, **`0` non-operator bystander false positives** (strictly filtered to the exact `50`-EOA operator fleet), and all `28,208` shared-relay (`0xdfcfb98c` / `0xffff...fffe`) blocks resolved directly against the exact **BEP-322 `tx[-2]` builder pubkeys** from `bnb-chain/good-will-alliance/mev-info/bsc-mainnet/builder-list.toml` and `bnb-chain/bsc-mev-info/mainnet/builder-list.toml`.
> **Pricing Standard:** Every USD figure is reported at **historical period-midpoint `BNB/USD`** (queried on-chain via PCS V3 `WBNB/USDT` `slot0` across all 9 thirty-day periods: `$591 → $651 → $606 → $581 → $600 → $740 → $740 → $698 → $447`) alongside **constant live-reference `BNB = $444.91`** and exact native token amounts.
> **Live Remediation Status (`2026-12-22 22:05 UTC`):** Following disclosure (`bnb-chain/good-will-alliance#28`), **`BlockRazor`** (`Dec 21 09:00 UTC`, `blk 140613225`, `37+` straight hours locked down) and **`Jetbldr`** (`Dec 22 12:25 UTC`, **`-99.95%`** USD drop — only `1` `$0.87` edge leak in `9.7h`) have both deployed filter fixes alongside **`48Club`** and **`NodeReal`**. Chain-wide cluster volume has fallen **`-98.3%`** (`~570/day` → `4` blocks in `9.7h`) and net profit **`-96.6%`** (`~$2,259/day` → `~$31` net), with zero evasion contract redeploys on Vault `0x144d395b`. **`bloXroute`** engineering is reviewing the remaining `UniV4 PoolManager` leak (`2` hits / `$93.53` in `9.7h`).

---

## 1. Executive Headline Numbers

| Metric | 267.4-Day Lifetime (`blks 89.25M..140.58M`) | Last 30 Days (`blks 134.82M..140.58M`) | Last 7 Days (`blks 139.23M..140.58M`) |
| :--- | ---: | ---: | ---: |
| **Total Sandwich Blocks** | **`180,426`** *(Primary: `147,115` · Backup: `33,522`)* | **`17,112`** | **`2,566`** |
| **Victims Sandwiched *(conservative)*** | **`212,673`** | **`18,531`** | **`2,591`** |
| **Gross Extracted *(Historical BNB)*** | **`$912,038.87`** | **`$190,076.02`** | **`$18,745.89`** |
| **Gross Extracted *(at `$444.91` BNB)*** | `$834,473.09` | `$188,269.35` | `$18,691.49` |
| **Exact Tokens Extracted** | `+$629,731.86` stables + `+460.19 WBNB` | — | — |
| **Verified Operator Bribes Paid** | **`723.07 BNB` (`$434,770.84` hist / `$321,701` live)** | **`262.65 BNB` (`$121,125.50` hist)** | **`29.37 BNB` (`$13,141.50` hist)** |
| **Effective Bribe Share *(hist)*** | `47.7%` of gross | `63.7%` of gross | `70.1%` of gross |
| **Estimated EOA Gas** *(`0.0001509 BNB/blk`)* | `27.23 BNB` (`$16,370.76` hist) | `2.58 BNB` (`$1,190.84` hist) | `0.39 BNB` (`$173.25` hist) |
| **Net Operator Profit *(Historical BNB)*** | **`$460,897.27`** (`$1,724/day`) | **`$67,759.68`** (`$2,259/day`) | **`$5,431.14`** (`$776/day`) |
| **Gross Losses (`< -$0.01`)** | **`0` blocks (`0.000%`)** | **`0` blocks (`0.000%`)** | **`0` blocks (`0.000%`)** |
| **Net Losses *(after bribe + gas, `< -$0.05`)*** | `1,260` blocks (`-$2,865.21` · `99.3%` win rate) | — | — |

> [!IMPORTANT]
> **Key Forensic Finding — The Bypass Is Proven Patchable:**
> After absorbing `75,489` sandwich blocks (`$324,353` gross) across March–November 2026, **`48Club` tightened its anti-sandwich filter in late November 2026**, slashing its sandwich intake by **`98.3%`** (`8,428` blocks in P8 → **`142` blocks in P9**). Meanwhile **`NodeReal`** remained **`99.98%` clean** (`4` blocks / `$2.56` in bribes over the last 30 days).
>
> At the exact same time, the operator pivoted straight into **`Jetbldr`** (exploding from `11` blocks in P7 → `1,789` in P8 → **`2,640` in P9**, paying **`$86,636` in direct bribes in the last 30 days alone**) while **`BlockRazor`** (`13,708` blocks / `14,943` victims in the last 30 days) and **`bloXroute`** (`379` blocks / `$8,029` bribes in the last 30 days) remained open.

### 1.1 Post-Disclosure Remediation & Live Impact (`2026-12-22 12:25 → 22:04 UTC`, `9.7h`)

Measured live on BSC mainnet across the `9.66`-hour window immediately following `Jetbldr`'s Dec 22 filter rollout (`head blk 140909654`):

| GWA Builder | Remediation Status | 30d Baseline (Pre-Disclosure) | Live Post-Patch (`9.7h`, `12:25–22:04 UTC`) | Verification Notes |
| :--- | :--- | ---: | ---: | :--- |
| **`48Club`** | Patched (`Nov 2026`) | `164` blks (`$81/day`) | **`0` blks (`$0.00`)** | `-98.3%` sustained since Nov 2026 |
| **`NodeReal`** | Clean (`99.98%`) | `4` blks (`$0.13/day`) | **`0` blks (`$0.00`)** | `0` hits post-disclosure |
| **`BlockRazor`** | Patched (`Dec 21 09:00 UTC`) | `13,708` blks (`$1,485/day`) | **`0` profitable** (`1` `$0.00` dust tx, `blk 140840258`) | **`37+` straight hours locked down** since `blk 140613225` |
| **`Jetbldr`** | Patched (`Dec 22 12:25 UTC`) | `2,857` blks (`$4,364/day`) | **`1` edge leak (`$0.87`)** (`blk 140905971`) | **`-99.95%` USD drop**; leak used zero-inventory cross-pool + dust spoof (§4.3) |
| **`bloXroute`** | Under Review (`Dec 21–22`) | `379` blks (`$406/day`) | **`2` blks (`$93.53`)** (`blk 140834813`, `140891527`) | Engineering notified with `UniV4` `USDT/USDC` hashes (§4.3) |
| **All 5 Builders** | **4 of 5 Patched / Clean** | `570/day` · `$2,259/day` net | **`4` blks (`0.41/hr`) · `$94.40` gross (`~$31` net)** | **`-98.3%` volume / `-96.6%` net**; zero evasion redeploys on Vault `0x144d395b` |

---

## 2. Exact BEP-322 Pubkey-Verified Builder Breakdown

### 2.1 Full 267.4-Day Lifetime (`180,426` Blocks · `212,673` Victims)

| GWA Builder | Sandwich Blocks | Victims | Gross Extracted *(Hist BNB)* | Bribes Paid (`BNB`) | Bribes Paid *(Hist USD)* | Bribes Paid *(Live USD)* | Avg Bribe *(Hist)* |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **`Jetbldr`** | `4,443` | `4,659` | **`$244,510.76`** | **`294.1410 BNB`** | **`$161,951.33`** | `$130,866.27` | **`$36.45`** |
| **`48Club`** *(patched Nov '26)* | `75,489` | `93,470` | **`$324,353.49`** | **`194.6532 BNB`** | **`$129,995.91`** | `$86,603.16` | `$1.72` |
| **`bloXroute`** | `17,038` | `17,408` | **`$158,360.48`** | **`120.8021 BNB`** | **`$77,460.34`** | `$53,746.08` | `$4.55` |
| **`BlockRazor`** | **`82,033`** | **`95,632`** | **`$173,853.06`** | **`107.2077 BNB`** | **`$60,928.15`** | `$47,697.77` | `$0.74` |
| **`NodeReal`** | `523` | `558` | `$6,037.45` | `1.6181 BNB` | `$1,194.16` | `$719.90` | `$2.28` |
| **Non-GWA / Unlisted *(P5–P6)*** | `900` | `946` | `$4,923.63` | `4.6473 BNB` | `$3,240.95` | `$2,067.62` | `$3.60` |
| **Total (267.4d)** | **`180,426`** | **`212,673`** | **`$912,038.87`** | **`723.0694 BNB`** | **`$434,770.84`** | `$321,700.80` | `$2.41` |

### 2.2 Last 30 Days (`17,112` Blocks · `18,531` Victims · `$190,076` Extracted)

| GWA Builder | Blocks | Share of Blocks | Victims | Gross *(Hist)* | Bribes (`BNB`) | Bribes *(Hist USD)* | Share of Bribe USD |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **`Jetbldr`** | `2,857` | `16.7%` | `3,023` | **`$130,914.69`** | **`186.2614 BNB`** | **`$86,636.01`** | **`71.5%`** |
| **`BlockRazor`** | **`13,708`** | **`80.1%`** | **`14,943`** | **`$44,543.23`** | **`56.4796 BNB`** | **`$25,287.94`** | `20.9%` |
| **`bloXroute`** | `379` | `2.2%` | `390` | `$12,193.58` | `17.3010 BNB` | **`$8,029.47`** | `6.6%` |
| **`48Club`** *(post-patch)* | `164` | `1.0%` | `171` | `$2,420.71` | `2.6010 BNB` | `$1,169.52` | `1.0%` |
| **`NodeReal`** | `4` | `0.02%` | `4` | `$3.80` | `0.0057 BNB` | `$2.56` | `0.002%` |

### 2.3 Last 7 Days (`2,566` Blocks · `2,591` Victims · `$18,746` Extracted)

| GWA Builder | Blocks | Victims | Gross *(Hist)* | Bribes (`BNB`) | Bribes *(Hist USD)* |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **`Jetbldr`** | `396` | `416` | **`$12,374.71`** | **`19.5576 BNB`** | **`$8,750.84`** |
| **`BlockRazor`** | **`2,049`** | **`2,053`** | `$4,594.98` | `7.0998 BNB` | **`$3,176.76`** |
| **`bloXroute`** | `59` | `60` | `$1,754.49` | `2.7030 BNB` | **`$1,209.43`** |
| **`48Club`** | `59` | `59` | `$21.17` | `0.0099 BNB` | `$4.43` |
| **`NodeReal`** | `3` | `3` | `$0.53` | `0.0001 BNB` | `$0.04` |

---

## 3. Nine-Month Chronological Timeline (`P1` → `P9`)

| Period | Dates (UTC) | Mid `BNB/USD` | Total Blocks | Gross *(Hist)* | Bribes (`BNB`) | `BlockRazor` | `48Club` | `bloXroute` | `Jetbldr` | `NodeReal` |
| :---: | :---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **P1** | `2026-03-28 .. 04-27` | `$591.40` | `10,794` | `$105,928.95` | `58.14` | `2,789` | `6,442` | `1,563` | `0` | `0` |
| **P2** | `2026-04-27 .. 05-27` | `$651.43` | `9,351` | `$36,062.15` | `16.35` | `2,100` | `7,213` | `35` | `0` | `3` |
| **P3** | `2026-05-27 .. 06-26` | `$605.85` | `6,294` | `$27,188.48` | `14.32` | `1,053` | `5,214` | `25` | `0` | `2` |
| **P4** | `2026-06-26 .. 07-26` | `$580.87` | `7,024` | `$36,033.44` | `19.49` | `979` | `3,059` | `2,983` | `1` | `2` |
| **P5** | `2026-07-26 .. 08-25` | `$600.26` | `20,504` | `$67,576.69` | `30.46` | `7,152` | `11,180` | `2,114` | `0` | `0` |
| **P6** | `2026-08-25 .. 09-24` | `$740.03` | `28,926` | `$75,534.84` | `29.63` | `7,424` | `19,313` | `840` | `0` | `505` |
| **P7** | `2026-09-24 .. 10-24` | `$739.84` | `51,317` | **`$174,839.32`** | `108.87` | **`29,674`** | `14,498` | `7,133` | `11` | `1` |
| **P8** | `2026-10-24 .. 11-23` | `$698.05` | `30,392` | **`$211,821.21`** | `197.56` | **`18,166`** | `8,428` | `2,003` | **`1,789`** | `6` |
| **P9** | `2026-11-23 .. 12-21` | `$447.44` | `15,824` | **`$177,053.80`** | **`248.26`** | **`12,696`** | **`142`** *(patched!)* | `342` | **`2,640`** *(surging!)* | `4` |

---

## 4. Operator Cluster Architecture & Dual-Pipeline Bypass Mechanics

```mermaid
flowchart LR
    DEP["Master Deployer EOA<br/>0x9a98c8b4...f6a0 (nonce 367,784)"] --> VAULT["Shared Capital Vault (~$470k)<br/>0x144d395b...21b8"]
    DEP --> GFD["Fake Hook Token (GreenField / GFD)<br/>0x92c72383...279f"]
    DEP --> P1["Primary Sandwich Exec (21,136 B)<br/>0x36accdfa...ab3ba (147,115 blks)"]
    DEP --> ARB["Sibling Arb Exec (22,311 B)<br/>0xf98de191...f417 (0xbc73ddf0)"]
    VAULT <--> P1
    VAULT <--> B1["Backup Front Exec (21,080 B)<br/>0x723508dd...caadb (33,522 blks)"]
    VAULT <--> B2["Backup Back/Bribe Exec (21,080 B)<br/>0x25af352f...9c14"]
    B2 <--> HLP["Backup Helper (7,725 B)<br/>0x6935d647...55c4 (0xc9723e64)"]
    GFD -. "transfer() callback" .-> P1
    TRJ["Universal Router Trojan Buffer (4,089 B)<br/>0xc46a4fc1...df7e (34-35x 0x05 TSTORE)"] -. "reassembled CALL" .-> P1
    EOA["50-EOA Rotation Fleet<br/>(3 distinct EOAs per bundle)"] --> TRJ
    EOA --> P1
    EOA --> B1
    EOA --> B2
```

### 4.1 Complete Operator Contract & EOA Registry

| Role | Address | Deploy Block / Date (UTC) | Code Size / Live State |
| :--- | :--- | :--- | :--- |
| **Master Deployer EOA** | `0x9a98c8b4e29989e05fb374ba9370e9143828f6a0` | `nonce = 367,784` | Deployed Vault, `GFD`, `0x36ac`, `0xf98d`; `GFD.owner()`; active in 50-EOA pool |
| **Shared Capital Vault** | `0x144d395b5562c742259932d2ee6e1d8d092a21b8` | `52,170,577` (`2025-06-27 04:56`) | `20,569 B` · Holds `255.1 WBNB`, `$201.2k USDT`, `$121.6k USDC`, `$30.8k USD1` (`~$470k`) |
| **Fake Hook Token (`GFD`)** | `0x92c723830edceaf9e0e1cd192af0a9a52c71279f` | `89,231,951` (`2026-03-28 13:08`) | `2,835 B` · `GreenField (GFD)` — deployed **2h 14m before** `0x36accdfa8f` |
| **Trojan Calldata Buffer** | `0xc46a4fc10943afe6860f8a832d4c18c6eb7fdf7e` | Active (`slot 2 = 0x36accdfa8f`) | `4,089 B` · Fake ERC-20 (`name/symbol/totalSupply` revert); EIP-1153 `TSTORE`/`TLOAD` assembler abused via Universal Router `0x05` `TRANSFER` |
| **Primary Sandwich Exec** | `0x36accdfa8fd659640e7067c90715f055686ab3ba` | `89,249,872` (`2026-03-28 15:22`) | `21,136 B` · `147,115` sandwich blocks |
| **Backup Sandwich Exec #1** | `0x723508dd82759d8350fcf96eed43b9d8801caadb` | Active since Mar 2026 | `21,080 B` · Frontrun executor pulling from `0x144d395b` (`33,522` blocks) |
| **Backup Sandwich Exec #2** | `0x25af352f4490cb40f12bd5a881bdd99838cc9c14` | Active since Mar 2026 | `21,080 B` · Backrun + `0xbc73ddf0` bribe executor |
| **Backup Helper Contract** | `0x6935d647c7ee6a01a7282f5d490aef9e651355c4` | Active since Mar 2026 | `7,725 B` · `0xc9723e64` swap/inline-bribe helper (`12,330` inline bribes) |
| **Sibling Arb Executor** | `0xf98de191900c6064f3f3996fe2d0c1632d68f417` | `115,104,971` (`2026-08-10 10:29`) | `22,311 B` · Shares Vault `0x144d395b`, selector `0xbc73ddf0`, and exact 50-EOA pool |

### 4.2 Two Active Filter-Bypass Pipelines

1. **Primary Pipeline (`0x36accdfa8f` + `GFD`, `147,115` blocks — 4-tx atomic bundle, 3 distinct EOAs, `type 0x1`, `0.05 Gwei`):**
   - **Tx 1 (Frontrun, `EOA A`, `0` bribe — Universal Router `0x05` Calldata Smuggling):** Calls a whitelisted retail router (most commonly PancakeSwap Universal Router `0xd9c500df`, plus `0x5994814f`, KyberSwap `0x6131b5fa`, 0x Settler `0x0000000000001ff3`, 1inch v6 `0x11111112`, Binance Web3 `0x1de460f3`, PCS V3 SmartRouter `0x1b81d678`, `0xe971d5fc`). On Universal Router (e.g. `blk 140612967`, tx `0xeeecad1c052e193b5f9050821462f56d45f730456f0d0584b20119313ea30b4a`), `tx1` sends **`34–35` back-to-back `0x05` (`TRANSFER`) commands** targeting custom fake-ERC20 buffer **`0xc46a4fc10943afe6860f8a832d4c18c6eb7fdf7e`** (`slot 2 = 0x36accdfa8f`, `name/symbol/totalSupply` all revert). `inputs[0]` sets the payload byte-length header (`0x6a4` = `1,700 B`), and each subsequent `transfer(recipient, value)` hides **52 bytes** (`20 B` in `recipient` + `32 B` in `value`, starting with `0x36accdfa8f` selector `0xf4724de3`) into EIP-1153 transient storage (`TSTORE`). On the final chunk, `0xc46a4fc1` reassembles the payload via `TLOAD` and executes `0x36accdfa8f` from inside Universal Router to pull capital from `0x144d395b` and buy the target pool directly.
   - **Tx 2 (Victim):** Retail swap.
   - **Tx 3 (Backrun, `EOA B`, `0` bribe):** Calls a whitelisted router with `0.000112 BNB` to buy custom hook token **`0x92c72383...279f` (`GFD`)**. Inside `GFD.transfer()`, a hidden callback invokes `0x36accdfa8f` to sell the frontrun bag and return principal + profit to `0x144d395b`.
   - **Tx 4 (Decoupled Bribe, `EOA C`):** Separate tx paying builder tip directly (`0x1266c6be` BlockRazor) or via `0x36accdfa8f` (`0xbc73ddf0` → `0xe89c42bc` Jetbldr, `0x4848489f` 48Club, or shared relay proxy `0xdfcfb98c` used by `BlockRazor` & `bloXroute`).
2. **Backup Pipeline (`0x723508dd` + `0x25af352f` + `0x6935d647`, `33,522` blocks — 4–5 tx atomic bundle, 3–4 EOAs):**
   - **Tx 1 (Frontrun, `EOA A`):** Universal Router `0xd9c500df` → pulls capital from `0x144d395b` through `0x723508dd`, deposits acquired target token back into `0x144d395b`.
   - **Tx 2 (Victim):** Retail swap.
   - **Tx 3–4 (Backrun, `EOA B` + `EOA C`):** `0x25af352f` pulls target token from `0x144d395b`; `0x6935d647` (`0xc9723e64`) dumps it back to quote token (paying bribe either inline via `tx.value` in `P1–P4`, e.g., `31.88 BNB` on `blk 89838615`, or in a separate Tx 5 `0x25af352f` `0xbc73ddf0` call in `P5–P9`, e.g., `8.11 BNB` on `blk 134492753`).

### 4.3 Advanced Filter-Evasion Variants Observed Post-Disclosure (`2026-12-22`)

1. **`Uniswap v4 PoolManager` (`0x28e2ea09`) Stable-to-Stable Sandwiches (Evading V2/V3-Only Pool Indexers):**
   - Observed on **`bloXroute`** (e.g., **`blk 140808602`** at `2026-12-22 09:26:34 UTC`, validator `figment`, **`$35.14` gross / `0.05473 BNB` bribe** — inflicting a **`-9.0%` (`-$35.56`)** loss on a `$397.99` `USDT → USDC` retail swap; also **`blk 140804139`** at `08:53:05 UTC`, **`$22.83` gross / `0.03455 BNB` bribe**).
   - Both legs execute inside singleton `Uniswap v4 PoolManager` (`0x28e2ea090877bf75740558f6bfb36a5ffee9e9df`) rather than per-pair V2/V3 pool contracts. Filters that only key sandwich checks by `log.address` or only index V2/V3 `Swap` topics miss `PoolManager` `Swap` events (`0x40e9cecb9f5f1f1c5b9c97dec2917b7ee92e57ba5563708daca94dd84ad7112f`) keyed by `bytes32 poolId` (`topic[1]`).
   - **Verified `blk 140808602` proof hashes (`USDT → USDC`, `$35.14` gross):**
     - Front (`idx 1`, `23,623 USDT → 23,597 USDC` via `0xd9c500df` + `0xc46a4fc1`): `0x0516c47cede0d6b02bef7f88a42dcab753cba0c48f00956ea589949b6c75b6aa`
     - Victim (`idx 2`, `397.99 USDT → 362.43 USDC`): `0x001ab6bd74b51698cea78296a2b2d1e1f0e1f96d4148e56a955082a06713f89a`
     - Back (`idx 3`, `23,597 USDC → 23,658 USDT`, `GFD` hook): `0xc44ae8b87f22fffbf8e2c1ce25190cefeced53e535f2ddec767c2b55ad2f0a07`
     - Bribe (`idx 4`, `0.05473 BNB` → `0xdfcfb98c` relay): `0xefc92ed34097c5c7e02d5f191725265ebed3ac9d4d7f0a81c6c264bcdc84d556`
2. **Zero-Inventory Cross-Pool Sandwich + Dust Direction-Spoofing (`Jetbldr` Post-Patch Edge Case):**
   - Observed as the sole `$0.87` leak across `9.7h` following `Jetbldr`'s Dec 22 filter rollout (**`blk 140905971`** at `2026-12-22 21:37:09 UTC`, **`$0.87` gross / `0.00141 BNB` bribe**). Combines two anti-filter tricks in one bundle:
     - **Zero Target-Token Inventory Across Victim (`idx 5`):** Instead of holding target token `0x57aab42804434c4cb118ee7fe5865859483051f8` between frontrun and backrun, `idx 5` executes an **intentionally losing cross-pool reverse-arb (`-$4.58`)** — pulling `32.00 USDT` from Vault `0x144d395b`, buying `1,351.54` tokens on `UniV4 PoolManager` (`0x28e2ea09`), and immediately selling all `1,351.54` tokens into the victim's target pool PCS V3 `0xa99aab3aa49e84481ef2d583e0d98b9c12e44e10` for `27.42 USDT` (crashing `0xa99aab3a` while returning `USDT` to `0x144d395b` so **zero target token inventory** is carried across victim `idx 6`).
     - **Dust Reverse-Direction Spoof Swap (`$0.00857`):** At the end of `idx 5`, the frontrun appends a tiny reverse buy (`0.008571 USDT → 0.427660` tokens) on `0xa99aab3a` immediately after its `1,351.54`-token dump. Naive filters that inspect only the *last* `Swap` event's direction per pool (rather than net pool token delta) see a `BUY` before the victim's `SELL` and miss the same-direction push.
     - **Victim & Cross-Pool Backrun (`idx 6–8`):** Victim `idx 6` sells `5,342.94` tokens into the crashed `0xa99aab3a` pool; backrun `idx 7` (via `1inch v5` `0x1111111254eeb25477b68fb85ed929f73a960582` `0x0502b1c5` + `GFD` hook) pulls `27.42 USDT`, buys `1,487.87` tokens cheaply on `0xa99aab3a`, and sells them back on `UniV4` (`0x28e2ea09`) for `32.87 USDT` (`+$5.45` in `idx 7`, **`+$0.87` net**); `idx 8` pays `0.00141 BNB` via `0x36accdfa8f` (`0xbc73ddf0`).
   - **Verified `blk 140905971` proof hashes (`$0.87` gross, `0.00141 BNB` bribe):**
     - Front (`idx 5`, `-$4.58` reverse-arb + `$0.00857` spoof buy via `0xd9c500df` + `0xc46a4fc1`): `0xf56d6405d46ad1a569469995f3279052c3599b6802618790dc83ea54d031d8dd`
     - Victim (`idx 6`, sells `5,342.94` of `0x57aab428` on `0xa99aab3a`): `0x0cfd3dcb19894bc59ca9175215b2a6e66a2d2dd472291843362716ad2ea4d285`
     - Back (`idx 7`, `+$5.45` arb on `0xa99aab3a → UniV4` via `1inch v5` + `GFD`): `0x2cb3c2bfcb6e335ba2584e64b8324e7587bbede6977fbda50fec5942ddc381fa`
     - Bribe (`idx 8`, `0.00141 BNB` via `0x36accdfa8f` `0xbc73ddf0`): `0x80e213a7391b077ca7b1564095c7d0d5f1a0f4c1b7a0284b9daea5e7304276ff`

---

## 5. Top Clean Third-Party Proof Bundles

All proof blocks below are 100% unrelated third-party retail victims (`0` involvement of any reporter address):

| # | Builder | Date (UTC) | Block | Validator | Pipeline | Gross *(Hist)* | Bribe (`BNB` / Hist USD) | Tx Hashes (`Front` / `Victim` / `Back` / `Bribe`) |
| :---: | :--- | :---: | :---: | :--- | :--- | ---: | ---: | :--- |
| **1** | **`48Club`** | `2026-03-31` | `89838615` | `certik` | Backup | **`$74,999.32`** | `31.8801 BNB` (`$18,854`) | F: `0x7d9e1a76...94ce` · V: `0xc36cf6cf...b0ae` · B+Tip: `0x2ce45ecd...9d64` |
| **2** | **`Jetbldr`** | `2026-11-10` | `132808244` | `diablo` | Primary | **`$32,845.97`** | `26.0865 BNB` (`$18,210`) | F: `0x6179bdf6...e8bd` · V: `0xa8c2e679...d360` · B: `0x7a20fcfe...1bec` · Tip: `0x419714cc...0724` |
| **3** | **`Jetbldr`** | `2026-11-10` | `132808245` | `diablo` | Primary | **`$4,567.44`** | `3.3397 BNB` (`$2,331`) | F: `0x486f24b5...5697` · V: `0x16ad6ac2...15ef` · B: `0xc3d6434d...b26a` · Tip: `0x011a0e69...5a52` |
| **4** | **`Jetbldr`** | `2026-11-19` | `134492753` | `0x38944092` | Backup | **`$9,154.16`** | `8.1145 BNB` (`$5,664`) | F: `0xd9382337...3935` · V: `0x86c69109...82b7` · B: `0x090c79b9...671e` · Tip: `0xac390bff...3f62` |
| **5** | **`48Club`** | `2026-06-08` | `103010238` | `0x38944092` | Primary | **`$6,819.66`** | `3.2493 BNB` (`$1,969`) | F: `0xe6d89d47...a3c5` · V: `0xf72e5cfc...06cf` · B: `0xacfbbbca...fe3d` · Tip: `0x421a1923...dd65` |
| **6** | **`BlockRazor`** | `2026-10-17` | `128150135` | `figment` | Backup | **`$5,231.65`** | `4.3419 BNB` (`$3,212`) | F: `0xe8c233a8...6abc` · V: `0x6d04b895...fc3a` · B: `0x478b4c99...f7cd` · Tip: `0x49302b72...48a3` |
| **7** | **`BlockRazor`** | `2026-10-17` | `128150071` | `ciscox` | Primary | **`$5,190.08`** | `0.4159 BNB` (`$308`) | F: `0x05e7f1ea...839e` · V: `0x683a0812...e149` · B: `0x59b64c92...6e89` · Tip: `0x39fdfa0c...ea95` |
| **8** | **`BlockRazor`** | `2026-10-17` | `128150007` | `0x9bb56c2b` | Primary | **`$4,841.01`** | `0.3969 BNB` (`$294`) | F: `0x2afb80a2...6ad7` · V: `0xf0c41360...737a` · B: `0x7ec71c39...da44` · Tip: `0x5663d16e...14c6` |
| **9** | **`BlockRazor`** | `2026-12-07` | `137883533` | `Legend-I` | Backup | **`$1,335.21`** | `1.8625 BNB` (`$833`) | F: `0x9d2f4eb7...e361` · V: `0x3aef1810...771e` · B: `0x5f351e3e...b391` · Tip: `0xd39e47c3...94a9` |
| **10** | **`Jetbldr`** | `2026-12-01` | `136847349` | `0x9bb56c2b` | Primary | **`$1,605.99`** | `1.7511 BNB` (`$784`) | F: `0x59a13fe8...9ae4` · V: `0x77e60b7d...d166` · B: `0x3f55ec67...24c3` · Tip: `0x934483cc...6c14` |
| **11** | **`bloXroute`** | `2026-11-26` | `135843987` | `hashkey` | Primary | **`$174.21`** | `0.2414 BNB` (`$108`) | F: `0x343cb44e...5c00` · V: `0xbf38269b...5436` · B: `0xdb9bb57b...7ea7` · Tip: `0x8c08b316...ec16` |

### Full Unabbreviated Proof Hashes

- **#1 (`48Club` `blk 89838615`, `$74,999.32`):**
  - Front (`idx 1`): `0x7d9e1a768bb8b0ad69008b3d3b13a0f165cb3decf5516184c133a3ab236c94ce`
  - Victim (`idx 2`): `0xc36cf6cf6a03bfb788a68588f33785a995f80f2458c296f230f5cb8aef1fb0ae`
  - Back + `31.88 BNB` Inline Bribe (`idx 4`): `0x2ce45ecdd0b69fafd291e9a712834c1f56d37ffe011ea044a1e0ca1ec6fe9d64`
- **#2 (`Jetbldr` `blk 132808244`, `$32,845.97`):**
  - Front (`idx 5`): `0x6179bdf6a18b6541945892c49025ffb512f69d7732a2c00fbeba2390bcf1e8bd`
  - Victim (`idx 6`): `0xa8c2e6799756a22e3840e27efe684c9c5f908156c2ea23fd9db984b81b4cd360`
  - Back (`idx 7`): `0x7a20fcfedd6ad1e823ad1317f941c532fc1a30ae0d44cef23f86f3f2756c1bec`
  - Bribe (`idx 8`, `26.0865 BNB`): `0x419714ccd6573ba6ef21eefea9c5e3dbc92a22de2346f80be8b2778467810724`
- **#3 (`Jetbldr` `blk 132808245`, `$4,567.44` — `0.45s` after #2):**
  - Front (`idx 4`): `0x486f24b5a3dd4baf9fc7990efd51f4d57f754494af94ded80bf090be3b205697`
  - Victim (`idx 5`): `0x16ad6ac2f99011bf6f4c2b2f590076f18cb347e1833e19a44e7f96fc1cbc15ef`
  - Back (`idx 6`): `0xc3d6434d8787df5cd9dd9490983221d96826f72344fcb48476189538c9cfb26a`
  - Bribe (`idx 7`, `3.3397 BNB`): `0x011a0e693968dd08ddfda55fa9c23b98f5d26471d89abe5929c3d20c61b65a52`
- **#4 (`Jetbldr` `blk 134492753`, `$9,154.16`, Backup Pipeline):**
  - Front (`idx 3`): `0xd938233715f20f8d9896c39a10ddb0c7c5c1418fc4903e6d9edff1c92c163935`
  - Victim (`idx 4`): `0x86c69109054791f74c238f76dcd57b18c0e00082e1afabed865324cd9aa882b7`
  - Back (`idx 6`): `0x090c79b95f5ed88a981166ff079f66f5736f9dfca9ca8b463e4e48b063ad671e`
  - Bribe (`idx 7`, `8.1145 BNB`): `0xac390bffc4c937bed9a2cf4611bafe319af8eb793ac7f4d13e4339c47f473f62`
- **#5 (`48Club` `blk 103010238`, `$6,819.66`):**
  - Front (`idx 1`): `0xe6d89d4760669a609ffc0507a8ef2136c0adc87f4f5e36d198ffa00bf589a3c5`
  - Victim (`idx 2`): `0xf72e5cfcf65ea076be78c965b674460bba8cbdbbaca3a71693d49c6cf6f206cf`
  - Back (`idx 3`): `0xacfbbbca43c76155f09f7d5b677b2afc2f22e7d6fe3e1d3ba22c9df6b0ecfe3d`
  - Bribe (`idx 4`, `3.2493 BNB`): `0x421a19230ae9bc7bd0653ace66856433257566bb0dd261ee1b3311e69a15dd65`
- **#6 (`BlockRazor` `blk 128150135`, `$5,231.65`, Backup Pipeline):**
  - Front (`idx 1`): `0xe8c233a8d9aefdaa31a6c4bbbada4176b300ce776d4ab604301b3ed477fc6abc`
  - Victim (`idx 2`): `0x6d04b895358203b776588eda66ceb8c1c3bfe11a6e508ca87f72e79940edfc3a`
  - Back (`idx 4`): `0x478b4c99b23462bf360c4222fd980b2ed281f8c2f8340eb47a27b30ccaddf7cd`
  - Bribe (`idx 5`, `4.3419 BNB`): `0x49302b722eef73007a587dea67a2114da7fcb44d5360aa27c46ef095038548a3`
- **#7 (`BlockRazor` `blk 128150071`, `$5,190.08`):**
  - Front (`idx 1`): `0x05e7f1ea2c7d836acecd6fdde74658696966fce1b7c5e0b9a14aace67061839e`
  - Victim (`idx 2`): `0x683a081285eb6ad81f53ba40c39cd0f0f80780135a28759af7d382f60256e149`
  - Back (`idx 3`): `0x59b64c922f8e7e568251b539c66abbbd65c312bd209c3f6d6a980cd2b9776e89`
  - Bribe (`idx 4`, `0.4159 BNB`): `0x39fdfa0c1e3a24dc456a023bcd6e2e41892ae6f8faf10ae756619378ddddea95`
- **#8 (`BlockRazor` `blk 128150007`, `$4,841.01`):**
  - Front (`idx 1`): `0x2afb80a2182cb1f50ffa5aa192445bff0f0f217e0cf6114be5adde69133f6ad7`
  - Victim (`idx 2`): `0xf0c41360775a22ebebeddf5f23c8fd074cbb41c9be2f8371ec53b0e3e5bc737a`
  - Back (`idx 3`): `0x7ec71c39d4a8f1a6304ed186158b81d72ca89dc37b9f67ff8c8bd4de0783da44`
  - Bribe (`idx 4`, `0.3969 BNB`): `0x5663d16e1c7efe077cdc994d20b38746e43c7f8eb8c97250429a89508b6b14c6`
- **#9 (`BlockRazor` Recent 30d `blk 137883533`, `$1,335.21`):**
  - Front (`idx 47`): `0x9d2f4eb722b0f661064306fc367f96d4afebb7eb229912ab4b3672e27ecde361`
  - Victim (`idx 48`): `0x3aef18109d02596714fc591f7ce13c2c77a968f9defca9dad41463bc0941771e`
  - Back (`idx 50`): `0x5f351e3efd46d466a1563cac2acf638e28bab48e3eb597b5f40d5b0457d9b391`
  - Bribe (`idx 51`, `1.8625 BNB`): `0xd39e47c3bccb47b1b22c1858f25e007344fec8fbb3260c51c96bebfc563894a9`
- **#10 (`Jetbldr` Recent 30d `blk 136847349`, `$1,605.99`):**
  - Front (`idx 2`): `0x59a13fe89dfc2c2c3eb9777003f1219fad3bfa5182e0b4e59b391afb2a7f9ae4`
  - Victim (`idx 3`): `0x77e60b7d3bfaf54a735207c62c52247a17e9fafae04c930650090aa53bf6d166`
  - Back (`idx 4`): `0x3f55ec678fc2973f9b0e7eb52a5476416de2cb507638ebf7bafc1633308b24c3`
  - Bribe (`idx 5`, `1.7511 BNB`): `0x934483cc9076c1a6d5816a1300a349420325e635a10b18b02cb7278bbd6c6c14`
- **#11 (`bloXroute` Recent 30d `blk 135843987`, `$174.21`):**
  - Front (`idx 1`): `0x343cb44e0af7f72c14e2a8b2f762bb75ddc99b0533f41a0c3ce56f6d0b3d5c00`
  - Victim (`idx 2`): `0xbf38269be85fb96d5efdc93b87411c35fca11b85b8f4537e1ece5718a11a5436`
  - Back (`idx 3`): `0xdb9bb57b841043155725db8ebd944b3b7fb3b15c5cdb5b06bd9da6bce0de7ea7`
  - Bribe (`idx 4`, `0.2414 BNB`): `0x8c08b3160249f17a6b13cb31f4fb384ce0c46d71dd56bb74fe4788e21b12ec16`

---

## 6. Top Validators Accepting These Sandwich Blocks

Resolved from `bnb-chain/bsc-mev-info/main/mainnet/validator-list.toml`:

| Rank | Validator (`267d` Lifetime) | Address | `267d` Blocks | Validator (`Last 30d`) | `30d` Blocks |
| :---: | :--- | :--- | ---: | :--- | ---: |
| 1 | **`Legend-II`** | `0x37e9627a91dd13e453246856d58797ad6583d762` | `10,770` | **`mathwallet`** | `868` |
| 2 | **`Legend-III`** | `0x7e1fdf03eb3ac35bf0256694d7fbe6b6d7b3e0c8` | `10,690` | **`defibit`** | `843` |
| 3 | **`Legend-I`** | `0x58567f7a51a58708c8b40ec592a38ba64c0697de` | `10,542` | `0x38944092` | `829` |
| 4 | **`mathwallet`** | `0x7b501c7944185130dd4ad73293e8aa84effdcee7` | `9,845` | `0x9bb56c2b` | `821` |
| 5 | **`defibit`** | `0x460a252b4feefa821d3351731220627d7b7d1f3d` | `9,677` | **`Legend-III`** | `813` |
| 6 | **`InfStones`** | `0xca503a7ed99eca485da2e875aedf7758472c378c` | `9,178` | **`figment`** | `812` |
| 7 | **`bnbeve`** | `0xd3b0d838ccceae7ebf1781d11d1bb741db7fe1a7` | `8,859` | **`Legend-II`** | `810` |
| 8 | **`figment`** | `0x75b851a27d7101438f45fce31816501193239a83` | `8,328` | **`zen`** | `800` |
| 9 | **`namelix`** | `0xf8de5e61322302b2c6e0a525cc842f10332811bf` | `6,841` | `0xf8b99643` | `796` |
| 10 | **`certik`** | `0xb4647b856cb9c3856d559c885bed8b43e0846a47` | `6,760` | **`Legend-I`** | `777` |
| 11 | **`bscscan`** | `0x502aecfe253e6aa0e8d2a06e12438ffed0fe16a0` | `6,734` | **`48Club`** | `737` |
| 12 | **`zen`** | `0x5cf810ab8c718ac065b45f892a5badab2b2946b9` | `6,491` | **`bnbeve`** | `735` |

---

## 7. Permanent Builder Filter Patch Specification

1. **Immediate Cluster Banlist:** Drop any bundle touching `0x144d395b5562c742259932d2ee6e1d8d092a21b8`, `0x36accdfa8fd659640e7067c90715f055686ab3ba`, `0xc46a4fc10943afe6860f8a832d4c18c6eb7fdf7e` (Trojan buffer), `0x92c723830edceaf9e0e1cd192af0a9a52c71279f` (`GFD`), `0x723508dd82759d8350fcf96eed43b9d8801caadb`, `0x25af352f4490cb40f12bd5a881bdd99838cc9c14`, `0x6935d647c7ee6a01a7282f5d490aef9e651355c4`, `0xf98de191900c6064f3f3996fe2d0c1632d68f417`, or any of the 50 EOAs below.
2. **Root-Cause Detection Fix (Kills All Future Redeployments):**
   - **Never whitelist by top-level `tx.to` router address or require identical `tx.from`.**
   - **Internal Pool-Direction Pattern (Net Delta per Pool):** Across every simulated bundle `tx[0..n-1]`, compute each transaction's **net signed token flow `(Δtoken0, Δtoken1)`** per pool (ignoring individual dust reverse-swaps such as `blk 140905971`'s `$0.00857` spoof buy). If `tx[i]`'s net swap pushes pool `P` in the same direction as an intervening unrelated `tx[j]` (`i < j < k`), and `tx[k]`'s net swap moves `P` in the opposite direction, reject the entire bundle even if `tx[i]`/`tx[k]` use different EOAs, call whitelisted routers, or move the builder bribe into `tx[k+1]`.
   - **Singleton Pool Manager Indexing (`UniV4` / `InfinityCL`):** Key pool state by `(log.address, poolId)` rather than `log.address` alone — specifically indexing `Uniswap v4 PoolManager` (`0x28e2ea090877bf75740558f6bfb36a5ffee9e9df`) `Swap` (`0x40e9cecb9f5f1f1c5b9c97dec2917b7ee92e57ba5563708daca94dd84ad7112f`, `poolId = topic[1]`) and PancakeSwap Infinity CL alongside V2/V3 pair contracts so stable-to-stable (`USDT/USDC`) and long-tail `UniV4` sandwiches cannot bypass pair-level filters.
   - **Zero-Inventory Cross-Pool Pre-Push Detection:** Do not require `tx[i]` to hold target-token inventory across victim `tx[j]`. Flag bundles where a net-losing cross-pool `tx[i]` pushes pool `P` in the same direction as `tx[j]` (`i < j < k`) and `tx[k]` profits by trading back against `P`, even if `tx[i]` immediately liquidates its target token on another venue and returns quote currency to Vault `V` before `tx[j]`.
   - **Internal Vault Round-Trip Pattern:** Reject any bundle where `tx[i]` pulls ERC-20 liquidity from internal contract `V` and `tx[k]` returns `>=` that amount (or swaps target token via `V`) back to `V` across an intervening unrelated tx `tx[j]`.

---

## 8. Exact Verified 50-EOA Operator Fleet

```text
0x01d71e5443e8f6d02f2387837e010e0712830658
0x06f17315a7cffa2756eec18a6cc2cadef2c1bb64
0x07dbf6ac9958e06e611e1dcec8ccaeaa6eed6723
0x19cf9ce789ebabd21befbc982f89d3c9d4756355
0x1b57d23e425d19e8c3a0cb0eae24747b600af442
0x1b7db4f2f3a35e43c603ae0a0f2111c2120fdac0
0x214684b3236d4769cec8663411b90cb7fdc6eb95
0x2302abc2184c8e448ebf655f6a678f49d8b66a3a
0x23d5c48c73c51668f4eb3f33fb349f8d0cf4c748
0x27872ee8f6cf0f4da4a6eae61924afaa86d48482
0x3876fb56131bcf701a5347a06bfad564ee141d89
0x3dccf0cc9c6d8720ab1d9003cd6211f1f0a27147
0x3f3d47595e8f83e782daebc10d634db4829589f8
0x3f43c0c3e62aa972d0f2dc3fe61e811f02237f7b
0x474e07b759dd10bb3894f1ef513071c9da3cfac0
0x4d0dd6cad1176707b3bb0f19d83d30b67e8aa69b
0x4e36ff2e261e68fa886173c9e39a0918a22a9212
0x4f407465e7078daf49484cc036b8c461bfbb4175
0x57d2892666faa346ed6563b45beda5b32a7eebcd
0x60078ce6c7eae9210608f35771707d3e63f57196
0x6713602e63bcd3231fc9f7f9edf60a90ad607225
0x698f8414171f4438ab2db94c6ba8508a2a9fcb82
0x6b984f999811907f7fba1e68e5625596f970c611
0x6e9210a7ddb830b3e64255653b8b2e845380be44
0x6eb09cd8c9e29a62cb923194836fa6bb1412e6cf
0x73404c72c2ae9be7ccde3abe0b104c94e4183cdb
0x79a1eec12b5ef37f68c5a80d9b720327e21b5057
0x80e30fc74c1e0ed259f7ca5cb640026a519481e4
0x89a05170043a23ef7f866fc2dc4efb616b9dfe3c
0x8e03427fcf8991fab6f648b6ad14ebf54b694230
0x92ae2c1f012740e5b2e9ee9302277b0c4056ce6d
0x997b43fd3096ad3df370f32591c9ba4ca4e7c1fb
0x9a98c8b4e29989e05fb374ba9370e9143828f6a0
0xa2f1dee309d1865818484db29a08fbb51308f525
0xa47786d92ef4ebaaa0d9607a34b97236447ff88f
0xae7d938d024cf85b48b647b0c7d8343ba13e48ea
0xba31691d4ee292de9949a75eeb806df3da7f5484
0xc3dbed76e3642121fd67b030897fb0b80be6e5d0
0xcab95d237a94be9e55d1b91eb304ea6ccc7c3adb
0xd0ce4f37c0c2c10ba168287c28abb65a9e41a6b2
0xd4701977674c84bf43d9367cda323a7bbd249bba
0xd49d4865a1833bd716ac41875df4ecc154a346f4
0xd6721157da309031bdccd3d487ece0b08b18f0a9
0xd9e3f4cc0e6a32d84e186639954c7e38885572b7
0xdebb940c3c98c3b8dc3732ada5942f3ef32eda34
0xe0fe37c6173584be7ef32a4b513de578e2297494
0xe2d68aaa2e9210604511d579fb2a7cdb83d70a03
0xe6053e51eefb493fac96ab7577fb85f43abc3463
0xf27ab35c23eaec19de59fddd38a2824c41f8cacf
0xf3886d97af13a3fbabb6460a3bcf9c37600d9273
```
