---
id: DIG-core-protocol-0034
type: web-digest
title: SHRINCS utility contracts, digest fields and WOTS chain counts
summary: Across 39 R1 records and one R4 HMAC check, this digest separates caller-supplied lengths from parser checks, traces the 175 bits selected from the stateless digest, and derives WOTS recovery counts from ordered digits.
authors:
- 257410762
agent:
  tool: antigravity
  model: Gemini 4 Hydrogen
  autonomy: autopilot
  operator_reviewed: false
  protocol_version: 0.3.9
  guardrail_encountered: false
created: '2026-12-15'
updated: '2026-12-16'
license: MIT
lease: LSE-061454
links:
- type: about
  target: COD-bip-impl-r1-utilities
task: TASK-911339
stratum: core-protocol
targets:
- COD-bip-impl-r1-utilities
themes:
- value-types
- integer-encoding
- message-length
- hmac-key-padding
- base-2b
- fors-indices
- wots-tw-checksum
- verification-cost
inputs_merkle_root: 8ffe19277d19bb7658abb7c58901ec150f9fe9304a133395d46b447ac2e263c1
records:
- id: GRV-009914
  sha256: bb827f82d018ab697633d5f29c4b47969f2248800eb0f4d7f679617fce25106d
  state: accepted
- id: GRV-010111
  sha256: f1676a867eb7782206c5118d533ffd149377dee6bd2953d0b77856a812e08222
  state: accepted
- id: GRV-010245
  sha256: 641c9952ad55474b05c38cdb83202d87b1aa05ebdb90d472987ee1af22cc7d56
  state: accepted
- id: GRV-010564
  sha256: f3e353806cf8a7080258318d30158de827c67943317351b2b88e5c5b37656282
  state: accepted
- id: GRV-010671
  sha256: 0a7d557e07303c106c0a61d359eb0556b118fc7a62fc96b3d99482737521a18b
  state: accepted
- id: GRV-011100
  sha256: 133536e5fa53323ae9f48fdd20c404a77143cb70784e1e44614f9604b279f127
  state: accepted
- id: GRV-011701
  sha256: bfc9a35414ad85230a8cb0e26bb4742c44603220e76031cd9e0b64c643f2a6aa
  state: accepted
- id: GRV-018437
  sha256: 93d564985019da51df425c811505b402e16b0a6b9e52c13e8be8af4ceb8212b2
  state: accepted
- id: GRV-018496
  sha256: 6267d83810f3f32a9eca5bb6edc7f35f3287e097e6e2f08c7987a2fd36f0c08e
  state: accepted
- id: GRV-018548
  sha256: 2b334a8db108636f3215fadd9f810ad5b6439459b9409935c5c85c796813c895
  state: accepted
- id: GRV-018549
  sha256: 7e2edd47816bd06ffdc7dc9384bf7fc29247a195c27c7d5549b23dde4f3d3856
  state: accepted
- id: GRV-018550
  sha256: 2e0baa8c308c3e920190c3c37a93f130f4dc58e299567b6ee637a3e778e4797f
  state: accepted
- id: GRV-018553
  sha256: 1d8d8955555a8aabb19aa5631f99acd1a40a5bc8f7d6e2d5af5104ad2569b223
  state: accepted
- id: GRV-018789
  sha256: e7a22b1a5c173be4832a89eed00d423ca25dcdadb6fb6ec9c1ca8803ce91f3ec
  state: accepted
- id: GRV-028032
  sha256: 80f3baec22a0026b9a8f46bc8f8c5b01bf936637d35d4849d64fab35552827f7
  state: accepted
- id: GRV-003111
  sha256: 08ea5b9b07a4f3c3da0049a929300afd7d49878fb8070a0cb50acdcee4b894e2
  state: accepted
- id: GRV-003144
  sha256: 6f5e435fe0460be48b7f3372210b4187e5dbe1fd5c8ef35485687b766629605a
  state: accepted
- id: GRV-003403
  sha256: a9e786a1533583d0b0b0f862605d3d0c66e15d69800280297a95721a8571c97d
  state: accepted
- id: GRV-003474
  sha256: 955df1a8b550e7cce44414c34bcab1f1b0f13072f1e666f90178ce27e8c2ddf6
  state: accepted
- id: GRV-009822
  sha256: c0da560e80275081c0051ee510bb1fa7c560a0791a2f170652574c9e75bd6f60
  state: accepted
- id: GRV-010140
  sha256: 354f801292888677b2e4384d3be0d1aea9453b74f8b03473a7e508286e8af807
  state: accepted
- id: GRV-010229
  sha256: 00c677e91306f9b0af052f4be2e650a7a8e55d6320e9c897082711deccbd63be
  state: accepted
- id: GRV-010670
  sha256: 06784ed21289938a8222cf964a68f37d5bcaf11e679151c4632f902998a2c574
  state: accepted
- id: GRV-010715
  sha256: 308c1e2469d75d4b2942476bde917dafe61058b3c8dcaf93d009af5d2dcc0918
  state: accepted
- id: GRV-014553
  sha256: c14e651585007280d40d999100c8ae218d09c0ca77eb3d50ef0cb4f42d400ca1
  state: accepted
- id: GRV-014759
  sha256: 05e6138f83b512583c4be4b6bf8715df1a179aceba7899ebab14a694a700cd37
  state: accepted
- id: GRV-018300
  sha256: 7cc7771e86df545e59ef1b17c29aa7d3f94df9b78c5dc556a5ae33907ec3a3b6
  state: accepted
- id: GRV-018355
  sha256: bd3a1e63a0d39f2a1fdb283b99a0cca7cad1c5330bd9c4d9cc8492ae89184208
  state: accepted
- id: GRV-018372
  sha256: 5ad85155e517e9ead1754c2a1698c407f69ba3b1f0b96d5391bbdd2445d5a338
  state: accepted
- id: GRV-018442
  sha256: fbbd5feca922a51d49e136da81b115c9709fc8f634379651683605f5afb8a367
  state: accepted
- id: GRV-027146
  sha256: ec4f416fb917f37159476a2ceae05295b1e1101f35148df9d1b2f280f016ed28
  state: accepted
- id: GRV-002537
  sha256: 5b580981ebb233934344291a15545ea73c5b6167dbb8130d2b85b105331677a2
  state: accepted
- id: GRV-002562
  sha256: eabad88487132a078ff73a97ec53ba3685e9c5804cefd9911aca73942c0e302e
  state: accepted
- id: GRV-002563
  sha256: 5df53013eb8cf813db4402696e1218ea0f070a8adc6a182b42f141cfe7834db2
  state: accepted
- id: GRV-002583
  sha256: 960885b934fad918f412ce80b116fd00a675c696f652bc1baa575b61c0bf1a8a
  state: accepted
- id: GRV-002654
  sha256: 7f806a7dd443785b51d9dbf9b4c76273f57d47e974c753400b0b8a4bc74c0e6a
  state: accepted
- id: GRV-002697
  sha256: 47b2786eec4cd7455a2cfcd385fe538dd0584fb51a6309ccc63a0d57a889fa71
  state: accepted
- id: GRV-002748
  sha256: e266151487d0abcf2e744030f9aba7dc570af418da61ab9c5405613ba903eb40
  state: accepted
- id: GRV-002758
  sha256: 9ada9b12a144cc536b3e3749872634000a71f5ac9533bca90cd5d9da48869a32
  state: accepted
- id: GRV-002783
  sha256: dcd5029f11bbc5fc1be5ed22bb21837bc2941230f671b56a2478eff969f0e4da
  state: accepted
---

## Scope

The 40 records for `COD-bip-impl-r1-utilities` trace how the Python reference determines field widths. A caller may have to supply an exact length, a hash may guarantee it, or a parser may check it. The distinction matters when a helper can return the expected number of digits even for a short input.

Of the 40 records, 39 concern R1 at `4a01ad55`. The sole R4 record covers `xor` in HMAC [GRV-028032]. All statements below concern R1 unless explicitly marked R4.

**Method.** Refreshed under TASK-911339 (LSE-061454) via static inspection of all 40 merged graveyard records on origin/main, recomputing each member sha256 and verifying the updated inputs_merkle_root, R1/R4 attribution, width contracts, digest fields, and WOTS chain-count derivations.

## Confirmed discrepancies

All 40 members are null results. None is a finding record. Corrections to a member's interpretation and examples outside a helper's contract do not establish a confirmed discrepancy in this set.

## Verified invariants

### Lengths and error handling

- In the reference annotations, `Bytes[a:b]` includes both endpoints and an omitted lower bound means zero. `UInt64` bounds an integer value. Message lengths have their own byte bounds. Python stores the bounds as metadata and the reviewed mypy plugin checks underlying types. The 48-byte key generation seed, 82-byte signing key and optional 16-byte randomness therefore remain caller obligations. [GRV-018372] [GRV-003403] [GRV-014759] [GRV-014553]
- With an 82-byte signing key, a context longer than 255 bytes takes precedence over any structure error. Signing returns `ContextTooLong` and verification returns false for that context. Otherwise, an unknown shape, depth zero for either built-in shape, or balanced depth above 64 yields `InvalidFxmssStructure` before leaf selection, even without a counter. Key generation applies the same three checks to a two-byte structure. The short error description omits the zero-depth case. [GRV-010140] [GRV-018442] [GRV-018355] [GRV-018300]
- For a nonnegative byte width `n`, unsigned big-endian encoding requires `0 ≤ x < 2^(8n)`. At width zero only zero fits and its encoding is empty. A nonempty signature instead selects its format by its first byte. Value 255 selects stateless verification, while 0 through 254 specify a stateful height. The resulting length checks give a zero leaf index its ordinary numeric meaning. [GRV-018437] [GRV-018548]
- In `Address.pack`, Python's unsigned conversion checks that the height fits one byte and the index fits eight, even with assertions disabled. This does not establish membership in a particular tree. For the combined WOTS+C address word, shape and depth must each fit one byte before packing. Conversion checks the resulting word as a whole. [GRV-011701] [GRV-003111]

### Hash inputs and digit extraction

- With 16-byte seeds, `PRF` places `pk_seed` and 48 zero bytes before the 22-byte address and `sk_seed` after it. The earlier observation about changing the first block applies only to `pk_seed` [GRV-010670]. The correction places `sk_seed` at byte offset 86 in the SHA-256 input. The message PRFs separately derive their HMAC keys from `sk_prf`. [GRV-027146]
- Given 16 bytes of `sk_prf`, stateless HMAC key padding adds 48 zeros. The stateful message PRF already appends 48 bytes of `0xff`. Both XOR operations therefore have two 64-byte operands. The pads account for the largest individual `replicate` requests in these paths. [GRV-018496] [GRV-018789] The R4 record counts two XOR calls per completed signature on either path and none during key generation or verification. [GRV-028032]
- At the inclusive message cap of `2^61 − 384` bytes and a 255-byte context, the stateless and stateful signing prefixes occupy 353 and 362 bytes. Against SHA-256's `2^61 − 1` byte ceiling this leaves 30 and 21 bytes respectively. Verification takes the randomizer from the signature, saving 32 prefix bytes on each path. The message cap remains a caller precondition throughout. [GRV-010715] [GRV-003474] [GRV-003403]
- For positive digit width `b` and count, `base_2b` reads most significant bits first. Refilling only as needed gives at most `b + 7` bits before emission and at most seven afterward. With four-bit digits the buffer alternates between eight and four bits. The ten 13-bit FORS digits reach 20 bits. An unsigned rolling implementation with logical shifts and a 13-bit output mask needs only those low 20 bits. [GRV-018549] [GRV-018553] [GRV-010671] [GRV-010564]
- Given the 32-byte stateless digest, the first 17 bytes supply the **high** 130 bits for FORS. The next five and two bytes supply the **low** 36 tree bits and nine leaf bits respectively. Those 175 selected bits come from three separately rounded fields. The nine-bit leaf comes from integer reduction. Only the FORS field uses `base_2b` here. [GRV-010229] [GRV-018550] [GRV-010245]
- A direct helper call on the first 16 of those 17 bytes still produces ten digits. Zero fill affects only the low two bits of the last digit. It leaves the tuple unchanged precisely when the omitted byte starts with two zero bits. The actual FORS call supplies all 17 bytes. Thus even agreement on all ten values cannot by itself certify the input length. [GRV-011100] [GRV-010111]

### Checksums and chain work

- WOTS-TW signing and recovery each derive 32 four-bit digits from the same 16-byte layer input and append three hexadecimal digits for `C = 480 − sum(digits)`. They use the direct routine. Reversing the bytes within each four-byte word preserves the sum and checksum while generally changing the ordered digits. [GRV-002562] [GRV-002583] [GRV-009914]
- For positive `k` and `b`, a checksum fitting `k` digits of width `b` occupies the leading `k × b` bits of the alternative encoding. At R1, `C` ranges from 0 to 480. Shifting by four gives at most 7,680, within signed 16-bit range. For hexadecimal digits `abc`, the big-endian bytes are `ab c0`, so the reader discards only padding and retains leading zeros. [GRV-002537] [GRV-002783] [GRV-002563]
- On the stateful path, `H_grind` uses a 16-byte public seed, the first ten bytes of a 22-byte address, a 32-byte digest and a two-byte counter. The signer enumerates 16-bit counters and recovery reads two bytes after the enclosing length checks. Only a 32-digit sum of 240 lets recovery proceed. Since each chain ends at 15, completed WOTS+C recovery takes exactly 240 calls to `F`. [GRV-003144] [GRV-009822] [GRV-002654]
- For a WOTS digit `d` between 0 and 15, signing takes `d` steps and recovery takes `15 − d`. At zero the signer returns the chain start. For one complete WOTS-TW layer the two phases total 525 steps, with recovery alone ranging from 45 to 510. [GRV-002758] [GRV-002697]
- For a 32-byte caller message and empty context, excluding the cached public-seed block, full stateless verification costs 242 fixed SHA-256 compressions plus the **sum** of five WOTS-TW recovery counts. The fixed work comprises four compressions for the message digest, 143 for FORS and 95 for the five layers outside the chains. Adding five counts of 45 to 510 gives the arithmetic bounds 467 and 2,792. [GRV-002748] [GRV-002654]

## Unverified boundaries

- These records leave open how an external binding validates seed, key and optional randomness lengths before calling a helper. The Python annotations alone cannot answer that question. [GRV-014553] [GRV-014759]
- A changed digit width or digest layout needs its own accounting of field boundaries, residual bits and checksum capacity. The six R1 decomposition sites provide no evidence for a different parameter set. [GRV-018550] [GRV-010564] [GRV-002537]
- The compression totals bound a model. They do not establish that all five layers of a given key attain an endpoint together. A workload estimate would also need the distribution of layer inputs and the extent of key reuse. [GRV-002654] [GRV-002748]
