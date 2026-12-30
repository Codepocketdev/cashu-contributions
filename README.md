# Cashu Contributions

Reviews and pull requests by [@Codepocketdev](https://github.com/Codepocketdev) across the [cashubtc](https://github.com/cashubtc) organisation.

| | Count |
|---|---|
| PRs reviewed or commented on | 53 |
| Of those, merged | 30 |
| PRs authored | 12 |
| Authored PRs merged | 2 |
| Commits landed through maintainers | 1 |

## Reviews

| PR | Repo | Author | Status |
|---|---|---|---|
| [#3264](https://github.com/cashubtc/cdk/pull/3264) fix(wallet): match sync_proofs_state responses by Y | cdk | @thesimplekid | open |
| [#3248](https://github.com/cashubtc/cdk/pull/3248) fix(mint): let bolt11 quotes mint what was credited | cdk | @Hussman256 | open |
| [#3198](https://github.com/cashubtc/cdk/pull/3198) fix(cdk-cli): claim paid quotes in mint-pending | cdk | @comwanga | open |
| [#3153](https://github.com/cashubtc/cdk/pull/3153) fix(wallet): consider fees when selecting equivalent inactive proofs | cdk | @comwanga | open |
| [#3141](https://github.com/cashubtc/cdk/pull/3141) fix(wallet): fetch keys missing from the database when loading mint metadata | cdk | @wavebyrd | closed |
| [#3115](https://github.com/cashubtc/cdk/pull/3115) fix(cashu): ignore unknown fields in mint and melt method options | cdk | @thesimplekid | merged |
| [#3106](https://github.com/cashubtc/cdk/pull/3106) fix(wallet): avoid stranding reserved proofs when swap prepare fails | cdk | @Kelbie | merged |
| [#3088](https://github.com/cashubtc/cdk/pull/3088) fix(cashu): reject duplicate NUT-26 transport targets | cdk | @Muneerali199 | closed |
| [#3074](https://github.com/cashubtc/cdk/pull/3074) [Backport v0.18.x] fix(wallet): keep stored proof state when restoring | cdk | @thesimplekid | merged |
| [#3071](https://github.com/cashubtc/cdk/pull/3071) feat(ffi): edit parsed NUT-18 payment requests | cdk | @bansalayush247 | open |
| [#3070](https://github.com/cashubtc/cdk/pull/3070) feat(ffi)!: support custom and BOLT12 subscription updates | cdk | @bansalayush247 | open |
| [#3002](https://github.com/cashubtc/cdk/pull/3002) feat(mint): advertise the NUT-06 demo flag and method network | cdk | @robwoodgate | closed |
| [#2995](https://github.com/cashubtc/cdk/pull/2995) [Backport v0.18.x] fix(cashu): reject duplicate spending condition tags | cdk | @cdk-bot | merged |
| [#2988](https://github.com/cashubtc/cdk/pull/2988) fix(mint): keep the subscription backfill when a quote check fails | cdk | @amartya1523 | open |
| [#2987](https://github.com/cashubtc/cdk/pull/2987) fix(cashu): accept a null input_fee_ppk on a keyset | cdk | @amartya1523 | merged |
| [#2985](https://github.com/cashubtc/cdk/pull/2985) [Backport v0.18.x] Allow HTLC refunds with signature-only witnesses | cdk | @thesimplekid | merged |
| [#2968](https://github.com/cashubtc/cdk/pull/2968) fix(wallet): release the mint quote when recovery completes an issue | cdk | @amartya1523 | merged |
| [#2967](https://github.com/cashubtc/cdk/pull/2967) fix(wallet): don't let prepare_melt_proofs take over spent or reserved proofs | cdk | @amartya1523 | merged |
| [#2937](https://github.com/cashubtc/cdk/pull/2937) fix(fees): book the fee remainder on a keyset that charges a fee | cdk | @amartya1523 | merged |
| [#2935](https://github.com/cashubtc/cdk/pull/2935) fix(mint): return change on custom-method melt quote status | cdk | @amartya1523 | merged |
| [#2920](https://github.com/cashubtc/cdk/pull/2920) fix: handle SIGTERM gracefully in mintd and CLI listeners | cdk | @thesimplekid | merged |
| [#2918](https://github.com/cashubtc/cdk/pull/2918) fix(cdk-sql-common): guard the blind signature write on the stored state | cdk | @lorenzolfm | merged |
| [#2911](https://github.com/cashubtc/cdk/pull/2911) fix(signatory): check derived keys against the stored keyset id | cdk | @thesimplekid | merged |
| [#2907](https://github.com/cashubtc/cdk/pull/2907) feat(mint)!: select the keyset version explicitly | cdk | @thesimplekid | merged |
| [#2903](https://github.com/cashubtc/cdk/pull/2903) fix(mint): harden restore and expand recovery coverage | cdk | @thesimplekid | merged |
| [#2896](https://github.com/cashubtc/cdk/pull/2896) fix(wallet): receive an expired HTLC through its refund path | cdk | @amartya1523 | merged |
| [#2895](https://github.com/cashubtc/cdk/pull/2895) fix(mint): publish unspent inputs when a swap is rolled back | cdk | @amartya1523 | merged |
| [#2894](https://github.com/cashubtc/cdk/pull/2894) fix(cashu): fall back to the HTLC refund path when the receiver path fails | cdk | @amartya1523 | merged |
| [#2883](https://github.com/cashubtc/cdk/pull/2883) fix(cashu): do not write or accept an empty pubkeys tag | cdk | @robwoodgate | merged |
| [#2874](https://github.com/cashubtc/cdk/pull/2874) fix(cln): settle a failed xpay once no part can still pay | cdk | @macterra | open |
| [#2841](https://github.com/cashubtc/cdk/pull/2841) fix(wallet): release batch mint quotes when prepare fails | cdk | @amartya1523 | merged |
| [#2822](https://github.com/cashubtc/cdk/pull/2822) fix(wallet): keep stored proofs when a receive is compensated | cdk | @amartya1523 | open |
| [#2821](https://github.com/cashubtc/cdk/pull/2821) fix(wallet): scope active and pending melt quotes to the wallet's mint | cdk | @amartya1523 | closed |
| [#2800](https://github.com/cashubtc/cdk/pull/2800) Skip expired keysets when listing proofs and picking outputs | cdk | @crodas | closed |
| [#2786](https://github.com/cashubtc/cdk/pull/2786) fix(mint): reject reused outputs with 11003 on swap, mint and melt | cdk | @amartya1523 | merged |
| [#2785](https://github.com/cashubtc/cdk/pull/2785) fix(wallet): select swap send proofs by the denominations actually requested | cdk | @amartya1523 | merged |
| [#2765](https://github.com/cashubtc/cdk/pull/2765) fix(ffi): expose canonical normalized MintUrl | cdk | @j-kon | closed |
| [#2764](https://github.com/cashubtc/cdk/pull/2764) fix(wallet): correct receive recovery accounting | cdk | @comwanga | closed |
| [#2761](https://github.com/cashubtc/cdk/pull/2761) fix(sql): harden transaction cleanup | cdk | @thesimplekid | merged |
| [#2753](https://github.com/cashubtc/cdk/pull/2753) fix(wallet): unblind melt change with the blanks' keyset | cdk | @robwoodgate | merged |
| [#2721](https://github.com/cashubtc/cdk/pull/2721) fix(wallet): parse concrete BIP353 URIs without LNURL resolution | cdk | @asmogo | open |
| [#2699](https://github.com/cashubtc/cdk/pull/2699) fix(mint-rpc): prevent mint quote over-credit on force-paid | cdk | @comwanga | closed |
| [#2696](https://github.com/cashubtc/cdk/pull/2696) feat(wallet): add resumable seed recovery | cdk | @a1denvalu3 | merged |
| [#2683](https://github.com/cashubtc/cdk/pull/2683) refactor(wallet)!: remove the shared wallet trait | cdk | @thesimplekid | merged |
| [#2681](https://github.com/cashubtc/cdk/pull/2681) test: document and verify melt disable behavior contract | cdk | @MrishoLukamba | closed |
| [#2674](https://github.com/cashubtc/cdk/pull/2674) test(cashu): carry the NUT-13 v3 seed as 64 bytes | cdk | @robwoodgate | merged |
| [#2649](https://github.com/cashubtc/cdk/pull/2649) feat(cashu): transcript container types carry their section in the high nibble | cdk | @robwoodgate | closed |
| [#2641](https://github.com/cashubtc/cdk/pull/2641) Allow HTLC refunds with signature-only witnesses | cdk | @Arthur031221 | merged |
| [#2639](https://github.com/cashubtc/cdk/pull/2639) fix: return persisted wallet quote state after status checks | cdk | @asmogo | merged |
| [#2589](https://github.com/cashubtc/cdk/pull/2589) feat(mint-rpc): expose issued and redeemed totals by unit and keyset | cdk | @j-kon | closed |
| [#2530](https://github.com/cashubtc/cdk/pull/2530) Deliver NUT-18 payments over the configured transport | cdk | @crodas | merged |
| [#2499](https://github.com/cashubtc/cdk/pull/2499) fix(wallet): preserve exact recipient amounts after redemption fees | cdk | @thesimplekid | closed |
| [#1183](https://github.com/cashubtc/nutshell/pull/1183) feat: add NUT-XX transactions | nutshell | @robwoodgate | closed |

## Authored

| PR | Repo | Status |
|---|---|---|
| [#2991](https://github.com/cashubtc/cdk/pull/2991) fix(cdk-sqlite): open the database location that was named | cdk | closed |
| [#2915](https://github.com/cashubtc/cdk/pull/2915) test(wallet): cover HTLC receive preimage paths | cdk | open |
| [#2145](https://github.com/cashubtc/cdk/pull/2145) feat: add cdk-bark payment backend for Ark/bark | cdk | closed |
| [#1286](https://github.com/cashubtc/cashu-ts/pull/1286) test(wallet): cover a proofs-only transaction that settles to change | cashu-ts | closed |
| [#997](https://github.com/cashubtc/nutshell/pull/997) fix: add ORDER BY id to blind signatures and blinded messages melt queries | nutshell | closed |
| [#996](https://github.com/cashubtc/nutshell/pull/996) fix: update .env.example to reflect rate limiting enabled by default | nutshell | merged |
| [#524](https://github.com/cashubtc/cashu.me/pull/524) feat: add import backup button to welcome screen | cashu.me | open |
| [#523](https://github.com/cashubtc/cashu.me/pull/523) fix: handle non-ISO currency codes in formatCurrency without crashing | cashu.me | closed |
| [#521](https://github.com/cashubtc/cashu.me/pull/521) fix: disable seed backup checkbox until seed is revealed | cashu.me | open |
| [#520](https://github.com/cashubtc/cashu.me/pull/520) fix: skip welcome onboarding if wallet mnemonic already exists | cashu.me | open |
| [#312](https://github.com/cashubtc/Numo/pull/312) feat: show active mint name and balance on POS screen | Numo | closed |
| [#23](https://github.com/cashubtc/awesome-cashu/pull/23) Add Satoshi Pay wallet | awesome-cashu | merged |

## Landed through maintainers

| Contribution | Repo | Date | Credit |
|---|---|---|---|
| [Arkoor (intra-Ark) destination routing in get_payment_quote and make_payment](https://github.com/cashubtc/cdk-payment-processors/commit/08467c10a7e2d8a7a9a72ab2b809476b6a50f19d) | cashubtc/cdk-payment-processors | 2026-07-26 | Co-author. Written first in [my fork](https://github.com/Codepocketdev/cdk-bark-payment-procssor/commit/cb0cea33a678c1d43c28b8e907c123144a9da657) on Jun 27, 43 of the 45 changed lines are identical |
