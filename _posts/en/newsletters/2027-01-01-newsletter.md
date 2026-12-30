---
title: 'Bitcoin Optech Newsletter #437'
permalink: /en/newsletters/2027/01/01/
name: 2027-01-01-newsletter
slug: 2027-01-01-newsletter
type: newsletter
layout: newsletter
lang: en
---
This week's newsletter describes a draft BIP for FROST signing fields in PSBTs,
summarizes an ecash design that lets users withdraw their bitcoin without the
mint's cooperation, looks at a way to protect spends from quantum computers
without a soft fork, and links to a draft BIP for proving that a transaction and
its witness are in a block. Also included are our regular sections summarizing
proposals and discussion about changing Bitcoin's consensus rules, announcing
new releases and release candidates, and describing notable changes to popular
Bitcoin infrastructure software.

## News

- **Draft BIP for FROST signing fields in PSBTs:** Jean Pablo [posted][jp
  frost ml] to the Bitcoin-Dev mailing list and [Delving Bitcoin][jp frost
  delving] a [draft BIP][jp frost bip] that proposes three per-input
  [PSBT][topic psbt] fields for FROST [threshold signing][topic threshold
  signature] so that different implementations can sign the same PSBT.
  [BIP445][] specifies FROST signing (see [Newsletter #435][news435 frost])
  but defines no PSBT fields. The draft says the [MuSig2][topic musig] fields
  of [BIP373][] cannot carry a FROST signing session because every MuSig2
  participant signs and is identified by a public key, while in FROST a
  subset of participants signs and each is identified by an integer.

  The public nonce and partial signature fields follow BIP373. The third
  field lists the signers selected for an input, since BIP445 lets a
  coordinator collect nonces from more participants than will sign. The draft
  has no counterpart to BIP373's field for participant public keys because
  FROST signers must take the threshold, the number of participants, and the
  participants' public shares from their own storage. It specifies signing for
  taproot keypath spends only and includes test vectors and a Python reference
  implementation.

- **Ecash with a unilateral exit to Bitcoin:** m0wer [posted][licash del] to
  Delving Bitcoin a [paper][licash paper] and [code][licash repo] for Licash,
  an [ecash][topic ecash] design developed with Adam Gibson. An ecash issuer,
  called a mint, gives users tokens known as notes in exchange for bitcoin.
  Users can pay each other privately with notes but normally have to trust the
  mint to turn them back into bitcoin. Licash aims to let users withdraw their
  bitcoin even if the mint refuses to cooperate.

  To get that protection, a user locks bitcoin together with the mint in an
  onchain contract. The contract sets the most that the user can withdraw
  without the mint's cooperation, and the user still trusts the mint for any
  balance above that. It allows one such withdrawal, which must finish before
  the contract expires.

  To withdraw this way, the user publishes a claim onchain that identifies the
  notes and the amount requested. The contract pays that amount unless the mint
  responds in time with a lower one, for example because some notes were
  already spent. The user can accept the lower amount or dispute it. In a
  dispute, the mint must prove onchain that it does not owe more, or the
  contract pays the full claim plus a deposit from the mint. The user's wallet
  has to be online for each deadline.

  Licash builds on Gibson's Lichen (see [Newsletter #428][news428 lichen]) and
  checks the mint's proof using [BABE][babe del], without a soft fork. The
  software runs on the Mutinynet [signet][topic signet], and m0wer asked for
  feedback.

- **Quantum-resistant spending without a soft fork:** Benedikt Bünz
  [posted][pqsb del] to Delving Bitcoin a [paper][pqsb paper] and [code][pqsb
  repo] for _Practical Quantum Safe Bitcoin_ (PQSB), developed with Ben Fisch
  and the pseudonymous researcher gets. Hash-based signatures (see [Newsletter
  #386][news386 hash sigs]) are believed to stay secure if elliptic curve
  cryptography is broken, such as by a [quantum computer][topic quantum
  resistance]. However, a script cannot see the transaction it authorizes, so a
  thief could copy the secrets revealed in a pending spend into a different
  transaction.

  Earlier work such as Binohash (see [Newsletter #396][news396 binohash])
  showed how to tie such secrets to a specific transaction using Bitcoin's
  signature-checking opcode, `OP_CHECKSIG`, whose result depends on the
  transaction's contents. A PQSB script contains hashes of many secret numbers.
  To spend, the owner's software tries many versions of the transaction,
  changing details such as its locktime and sequence number but not who gets
  paid. This process, called _grinding_, stops when values calculated from one
  version land close to a few of the secret numbers, and only those few are
  published. By the authors' analysis, a thief who sees them would need to try
  far more versions to make them fit a different transaction.

  The authors estimate that grinding takes about 24 seconds on a laptop
  (compared to hours or more of GPU time for earlier schemes) using a version
  of PQSB that puts a script of nearly 10,000 bytes directly in an output.
  Nodes do not relay such nonstandard outputs by default, so its transactions
  must be sent directly to a miner. A second version uses a standard P2WSH
  output and relays normally, but is easier to forge while a spend is
  unconfirmed.

  Each address should receive only one payment, since every spend reveals some
  of its secrets. Spends also take up more than 1,000 vbytes. Bünz
  [described][pqsb stopgap] PQSB as "a stop gap not a long term solution".

- **Draft BIP for witness transaction inclusion proofs:** Jean Pablo
  [posted][witproof ml] to the Bitcoin-Dev mailing list a [draft BIP][witproof
  bip] for proving that a transaction, including its witness, is in a block.
  Ordinary merkle proofs check only the txid, which excludes [segwit][topic
  segwit] witness data such as signatures. A server could therefore give a
  light client an altered witness and the proof would still pass. The draft
  instead proves the witness transaction identifier (wtxid), which changes if
  the witness does. An Electrum developer requested such proofs for the
  wallet's LN support, and several projects have designed their own formats.

  Jean Pablo later [proposed][witproof del] keeping only one of the draft's two
  formats. In tests on mainnet blocks, it was about the same size as the other
  for one transaction and typically 30% smaller for ten.

## Changing consensus

_A monthly section summarizing proposals and discussion about changing
Bitcoin's consensus rules._

- **P-521 signatures:** Olaoluwa Osuntokun [posted][p521 del] to Delving
  Bitcoin an experimental library, libp521, for Schnorr signatures,
  [BIP32][topic bip32]-style derivation, and [MuSig2][topic musig] on the NIST
  curve secp521r1 (P-521). The repository includes machine-checked proofs of
  parts of the arithmetic. A scalar and a public key (elliptic curve point
  with parity bit) are 66 bytes each, and Schnorr signatures (a curve point
  and a scalar) are naively 132 bytes. One interesting property of P-521 is
  that six or seven bits in each 66-byte encoding are spare because 521 is
  not a multiple of 8. Because of this, signatures can be encoded in 131
  bytes, sharing one leading byte for the spare high bits and the point's
  parity. It's worth noting that [BIP32][topic bip32]'s 64-byte HMAC output
  is too small to hold a 66-byte scalar, so derivation has to change.

  On the Bitcoin-Dev mailing list he [argued][p521 ml] for keeping a classical
  curve beside a post-quantum signature, so [MuSig2][topic musig], threshold
  signing, and adapter signatures can potentially continue to be used. He
  wrote that one possible explanation for the rush to move away from certain
  elliptic curves by certain companies and government agencies is an algorithm
  cutting elliptic-curve security from one half of the curve bits to one
  third, which would leave secp256k1 near 85 bits rather than 128. At least
  one reply
  preferred going straight to post-quantum signatures with no larger elliptic
  curve.

  Tadge Dryja [posted][dryja p521] an encoding note on shorter hybrids of
  secp256k1 and P-521, separate from any soft-fork proposal. Placing a
  64-byte taproot-style Schnorr signature beside a 132-byte P-521 signature
  is a direct concatenation. Sending the hash challenge in place of the
  nonce point could shorten the P-521 signature to 98 bytes if a 32-byte
  challenge is safe, and the two curves could share that challenge. This is
  a different construction from the explicit hybrids in Waystone, below.

  Brandon Black [wrote][hashstone ml] that P-521 verification costs about
  five times a secp256k1 verification while the witness is only a bit over
  twice as large. In the Hashstone draft (see below) a P-521 check is charged
  201 bytes against the signature budget (serialized input witness size+50),
  the size of a bare public key, signature, and opcode, so a script that
  hashes keys may not always meet the budget in realistic cases. Even at that
  budget charge he measured a 20% to 50% increase in worst-case block
  validation time, depending on the hardware and the C compiler. On X he
  [compared][bb p521 x] several larger curves, and wrote that P-521's
  different structure and roughly 260-bit strength under Pollard's rho justify
  accepting a higher worst-case cost than past soft forks have. He estimated
  that a charge near 240 to 250 bytes would match the worst case verification
  cost of a block full of secp256k1 signatures.

  As of this writing no final specification for P-521 signatures in Bitcoin
  has been published. It is expected that one specification will be adopted by
  many soft fork proposals once it is published.

- **SHRINCS signatures and wallets:** Discussion of SHRINCS, the hash-based
  scheme in [BIP363][bip363] (see [Newsletter #421][news421 shrincs] and the
  security analysis in [Newsletter #434][news434 shrincs]), continued on the
  size of its signatures and on whether a stateful path belongs in consensus.
  A stateful signature can be as small as 548 bytes when the signer is able to
  reliably store and update a counter. A stateless fallback under the same
  public key is 5,777 bytes. The stateful path reveals its secret key when any
  one-time key signs more than once.

  Dustin Ray, of Anchorage, [argued][stateful ml] that relying on a counter is
  a poor fit for Bitcoin signers. Signers copy and restore state as a matter of
  course: a second machine, a cloud restore, a cloned virtual machine, the
  same seed on two devices, or a crash between signing and saving the counter.
  He compared it to ECDSA nonce reuse, which was fixed by deriving the nonce
  deterministically rather than by keeping a counter. The stateless fallback
  only solves this when the wallet knows its state is missing. A cloned wallet
  has state, but it could be the wrong state. Because the stateful signature
  is cheaper, he expects wallets to use it, including software that should
  not. He cited RFC 10033, which limits stateful hash-based signatures to
  narrow jobs such as firmware signing, and wrote that he would rather spend
  the bytes and always use stateless.

  Jonas Nick [replied][stateful ml] that the stateful path may be what makes
  threshold signing practical. A prototype by pGerhart produced a stateless
  threshold signature in 152 seconds, assuming at least three of four
  parties are honest. Nick has not seen a practical stateless protocol with
  security against a dishonest majority for both key generation and signing.
  Building the stateless root takes about 140 times as many SHA256
  compressions as the root of a four-signature stateful tree, and signing
  statelessly takes about 900 times as many compressions on average if that
  work is not cached. He agrees that isogeny signatures deserve work,
  because they can offer unhardened derivation and silent payments, but he
  would not propose SQIsign for deployment yet. He wrote that he has a hard
  time imagining Bitcoin on hash-based signatures alone.

  Faycal [measured][faycal del] two changes against the draft's own costs, a
  lifetime of 2^40 signatures and 16-byte hashes, counted in SHA256
  compressions. Rearranging the stateless layers, using the draft's fixed-sum
  one-time signature with radix 32 below and radix 16 above, produced a
  5,131-byte signature against the draft's 5,777. The resulting construction
  was lower on every measured cost. It departs from the FIPS 205 algorithm,
  and a full security analysis of the changes has not been completed. He also
  mentioned other potential optimizations for SHRINCS-like signing.

  Jeremy Rubin [asked][sfsl del] whether SHRINCS should offer stateless-only
  32-byte keys. He estimated that if even 0.3251% use signatures of the
  548-byte stateful form, the total chain space used justifies including the
  stateful option in all keys. If every stateful signature is the draft
  maximum of 4,615 bytes, the break-even is 1.4630% instead.

  21Fruits [wrote][fruits del] that the specification defines no derivation
  from a seed. Restoring the key does not restore the counter, which the
  specification forbids backing up, so a restored key signs only the
  5,777-byte fallback. On an ESP32-P4, using its SHA peripheral, key
  generation was about 0.70 seconds for the shallow UXMSS trees and about 1.94
  seconds for BXMSS 10. Most of the UXMSS time is the stateless root.

  Sjors Provoost [posted][sjors sub] a draft for recovery subaccounts, so one
  seed can keep a stateful path after a restore. A device that generated the
  seed uses a fixed subaccount. A device that received the seed draws 62 bits
  of its own path, signs statefully only there, and signs statelessly
  everywhere else. A spend from outside that subaccount announces the
  subaccount with a masked 12-byte `OP_RETURN` and sends change there. He
  described the draft as
  still rough, and an implementation in progress.

  Developers of the Passport Prime hardware wallet [reported][passport del]
  optimized timings on KeyOS 1.5.0. Cached stateful signing was about 2.6
  milliseconds, and cached stateless signing about 4.65 seconds. Those
  stateful signatures were 660 bytes at depth 8 and 693 bytes at depth 10,
  larger than the 548-byte shallowest parameter in the draft. Stateless
  signatures were 5,777 bytes. Verification was about 2.4 milliseconds
  stateful and about 14.4 milliseconds stateless.

- **`mr()` descriptors for pay-to-merkle-root:** Jean Pablo [posted][mr ml]
  a [draft BIP][mr bip] for an `mr()` [output script descriptor][topic
  descriptors] for [BIP360][] pay-to-merkle-root (P2MR). It takes a [BIP386][]
  script tree and no internal key. The merkle root is the witness program.
  The tree needs at least two leaves, because an earlier draft of BIP360 makes
  a depth-zero tree anyone-can-spend. Three of the seven positive construction
  vectors in BIP360 can be written as `mr()` and match the scriptPubKeys. Leaf
  versions other than 0xc0 have no syntax in BIP386, and a `rawleaf()`
  expression, which fametrano already has in btclib, would cover `tr()` and
  `mr()` alike. Hashed public keys, sketched earlier by Anthony Towns, matter
  for P2MR and for taproot, so he did not define them for `mr()` alone.
  `musig()` under `mr()` would need a change to [BIP390][]. José Airosa
  [replied][mr ml] with a draft in which the leaf version follows from the
  keys: a leaf whose fragments are `pk()`, `multi_a()`, or `sortedmulti_a()`
  and that contains a SHRINCS key becomes leaf 0xc2, and a leaf with only
  secp256k1 keys stays 0xc0. He wrote that he built the draft with a language
  model. JJay [asked][mr ml] how a backup would restore a 2-of-3 policy with a
  P-521 leaf for everyday spends and a separate SHRINCS leaf for recovery, and
  whether a future extension should write non-default leaf versions into the
  tree expression.

- **Waystone and Hashstone:** The design summarized in [Newsletter
  #435][news435 design] was revised twice in December. Pieter Wuille
  [posted][waystone del] Waystone for the group behind that design. Two days
  later, James O'Beirne [posted][hashstone del] Hashstone, [Hashcover][hashcover
  del] with P-521 added after requests for a larger elliptic curve. 7d5x9
  [framed][fog del] the split between Waystone and Hashstone, and wrote that
  he speaks for neither proposal. He wrote that if a sudden large loss of
  secp256k1 security is plausible enough to plan for, then omitting a
  secp256k1-only path is logical, providing an address type that indicates
  the output has no bare secp256k1-secured path. As noted in that thread,
  such an address still does not show that every output of that type is
  quantum-safe. Hashstone's
  premise is that, while no weakness is known, new signature schemes should be
  added and the scheme already trusted in Bitcoin should stay available even
  in new output types.

  Both proposals use BIP360 P2MR, BIP363 SHRINCS, and Schnorr signatures on
  P-521. Brandon Black, with Eric Voskuil, James O'Beirne, and the Hashstone
  working group, [wrote][hashstone ml] that the P-521 signing specification
  is still in draft and expected to change. The two proposals are expected
  to settle on the same signing rules for P-521 and for SHRINCS. They differ
  in where each signature type and each script type may be used.

  - **Waystone:** Wuille described one P2MR leaf whose opcodes match
    [BIP342][] tapscript, including `OP_CHECKSIG`, `OP_CHECKSIGVERIFY`, and
    `OP_CHECKSIGADD`. Rather than the key length determining key type as in
    leaf version `0xc0`, a prefix byte on each public key selects the type.
    The types are a P-521 key, a SHRINCS key, a concatenation of those two
    in which the SHRINCS signature also covers the P-521 signature, and each
    of those three with a secp256k1 [BIP340][] key and signature added.
    There is no secp256k1-only type. Stack-element limits rise only for
    certain opcodes, to hold SHRINCS signatures. The new leaf script rules are
    added only as part of P2MR. The mandatory nothing-up-my-sleeve (NUMS)
    tripwire and the expectation of a later disabling, both in the Newsletter
    #435 design, are removed. A SHRINCS backup leaf is still possible, but no
    longer required.

    - *Why drop the tripwire:* Wuille noted that a migration cannot proceed
      without adoption, and that the pushback on a mandatory tripwire was
      decisive. The revised goal is to make P-521 easy to adopt, on its own
      or together with secp256k1. He wrote that recent questions about
      smaller curves justify that priority. An opt-in tripwire could be a
      later leaf or a separate change. He pointed at a potential
      miner-triggered lockdown and at Anthony Towns's SCRAM.

    - *Why there is no secp256k1-only key:* The group wrote that a proposal
      meant to introduce stronger cryptography fails if wide use of it still
      leaves Bitcoin relying on 256-bit elliptic curves. They also want the
      chain to show which funds have moved to the stronger assumptions. In
      their words, an address starting with `bc1z` would mean an output is safe
      against a weakened secp256k1.

    - *Why these primitives:* The group wrote that P-521 is the largest
      standardized prime-field curve, which lowers the cost of adoption,
      and that the origins of its parameters are now known, so an
      intentional weakness is exceedingly unlikely. The extra margin over
      P-384 matters, they wrote, because a security assumption, once relied
      on, is very hard to remove. They consider ML-DSA and other non-hash
      post-quantum schemes not ready for deployment. A recent lattice result,
      and the youth of those schemes, make it impractical to pick parameters
      on a short timeline that are likely secure for a long time. SHRINCS,
      they wrote, is designed so that its security rests only on SHA256. Its
      stateless signatures are at most 5,777 bytes, smaller than the 7,856
      bytes for SLH-DSA-SHA2-128s, while SHRINCS otherwise matches the FIPS 205
      algorithms. As discussed above, a signer who can keep a counter can
      produce a stateful signature as small as 548 bytes.

    - *Why explicit hybrid keys:* Requiring two signatures in script, or
      giving each scheme its own prefix and leaving the combination to the
      script, can make a spend malleable if the weaker signature breaks
      (although this is not particularly material now that [signatures are
      segregated][topic segwit] and not part of the TXID). An
      explicit hybrid with a stronger scheme avoids that for as
      long as the stronger scheme itself is non-malleable, because the
      stronger signature covers the weaker scheme's signature. The group also
      wrote that a single combined key is a smaller change when existing
      wallet logic is ported, especially for wallets which do not use
      miniscript. They omitted ECDSA. Derivation would be custom anyway, and
      their early benchmarks show ECDSA verification slower than Schnorr.

    - *Why P2MR:* Segwit witness programs are limited to 40 bytes, and
      non-segwit outputs cannot carry a witness. A taproot output requires a
      secp256k1 key, which prevents the output from being secured against a
      break in secp256k1 signatures. A longer witness program to use P-521 or
      another longer elliptic curve in a taproot-like construction would be a
      hard fork, or a new segwit-like soft fork with a new witness txid, new
      peer messages, and a new transaction serialization.

  - **Hashstone:** O'Beirne describes Hashstone as the smallest change that
    answers a possible failure of secp256k1. He argued that a weakened
    secp256k1 could still be useful, that P2MR is useful on its own, and that
    using SHRINCS or a larger curve should not force unrelated rules on the
    user. The opening sketch gave SHRINCS its own opcode in tapscript (leaf
    `0xc0`). The drafts he, Black, and Voskuil [posted][hashstone ml] three
    days later unify with Voskuil's Post-AI Newly Integrated Crypto
    ([PANIC][panic news]) and move closer to Waystone by adding a new leaf
    version (`0xc2`) where secp256k1, P-521, and SHRINCS signatures all share
    a single set of signature checking opcodes. The Hashstone draft continues
    to use key length to determine key type, as in leaf `0xc0`. Leaf `0xc2`
    is made available on both pay-to-taproot (P2TR) and P2MR, and leaf `0xc0`
    is available unmodified in P2MR as well. A script can require any
    combination of keys in any sequence. There are no explicit hybrid key
    types. Leaf `0xc2` raises the stack item limit to 6,000 bytes, and the
    three reference implementations all support that stack item size without
    introducing new DoS vectors. Signature checking opcodes for each of the
    new key types get new sigops budget deductions: a stateful SHRINCS check
    is charged 160 and a stateless check 750. The P-521 charge
    is 201, as discussed above.

    - *Why keep standalone secp256k1:* O'Beirne's economical mode is a
      secp256k1-only leaf plus another leaf using P-521, SHRINCS, or both.
      If the address is not reused, the secp256k1 key is not exposed to a
      long-exposure attack, an ordinary spend is roughly the size it is
      today, and if secp256k1 does break, the user can safely spend via the
      other leaf. He wrote that existing layer-two protocols and wallets can
      move to the new output and add those leaves, and that keeping
      secp256k1 in the new type makes a later soft fork attempting to retire
      it by freezing output types described as old less likely. Black
      [described][bb three] three key types as easier to reason about when
      describing wallet policies. Sam Parker [wrote][sam way] that the
      request had been for ordinary secp256k1 spends while other branches
      exist, rather than for a secp256k1 signature added on top of a
      required signature from another scheme. He also [wrote][sam fog] that
      supporters of Hashstone (and Bitcoin users in general) are not agreed
      on how far secp256k1's security would have to fall before the key
      should be dropped, and that the proposal fits that range of risk
      assessments.

    - *Spend-time choice:* Greg Maxwell [wrote][gm risk] that a user
      intentionally accepting a given risk is not a risk to the system, and
      that restricting the protocol is the wrong response to an education
      problem. He [wrote][gm spend] that wallets which do not depend on
      sharing an extended public key can hold several schemes and choose one
      when spending based on the risk and the feerate at the time. He put the
      secp256k1 option on the same footing as the stateful SHRINCS option
      and as P-521 without secp256k1: each is safe only when the holder
      handles it as the scheme requires, and each should be available to a
      holder who wants it.

    - *Wallet defaults:* Hugo, founder of Nunchuk, [described][hugo hs] an
      early mockup with three safety levels. The recommended default requires
      secp256k1 and P-521 on everyday spends, about 30% more costly than a
      secp256k1-only everyday spend, with a SHRINCS fallback. A
      lower-fee/safety level uses secp256k1 for everyday spends and keeps the
      SHRINCS fallback. A higher-fee/safety level puts all three signatures on
      every spend, about ten times the cost. The first two depend on avoiding
      address reuse and on keeping the wallet configuration private. He wrote
      that most users stay on the default.

    - *P-521 public keys:* Hugo [wrote][hugo hs] that Waystone omits
      standalone secp256k1 while allowing standalone P-521. P-521 is still an
      elliptic curve, so a classical break of that family, or a practical
      quantum computer, breaks both. Shinobi [wrote][shinobi del] that the
      public-key exposure argument against standalone secp256k1 applies to
      standalone P-521 as well, whether the break is classical or quantum.
      Sam Parker [wrote][sam p521] that if a sudden loss of P-521 security is
      plausible enough to include SHRINCS, a bare P-521 key is not a secure
      design either.

    - *Hidden keys:* Jordi [listed][jordi del] the ways wallet public keys
      that are hashed on chain still become known: watch-only extended keys,
      hardware-wallet coordinators, custody and accounting exports, coinjoin,
      Lightning, and swaps. Watch-only and custody can move to pre-computed
      address lists to prevent premature public key exposure. Protocols that
      aggregate keys or check a key before payment need a redesign to keep
      public keys secret. Shinobi [wrote][shinobi del] that wallets need a way
      to learn balances without public keys in either proposal. He posted a
      LLM-assisted draft for watch-only address export and address-indexed
      [PSBT][topic psbt] signing. In a multiparty policy the draft either
      trusts the parties the keys are shared with, or uses hashed keys in
      tapscript, which can reveal one cosigner's key if another starts the
      spend and withholds a signature.


- **Opt-in tripwires:** Waystone removed the mandatory NUMS tripwire
  described in Newsletter #435. Wuille had [argued][pw tripwire] that the
  tripwire is not expected to fire. It records, in consensus, that a later
  soft fork disabling elliptic-curve-only spends of the new output would
  match an expectation users had already accepted, and that the property
  holds for the set of outputs rather than for one coin. He wrote that an
  opt-in tripwire would be adopted too narrowly to preserve that property.
  Waystone leaves any opt-in tripwire design for future work. Several such
  proposals follow.

  Brandon Black's third tier in [Hashcover and beyond][bb beyond] is an
  opcode placed immediately before `OP_CHECKSIG`, `OP_CHECKSIGVERIFY`, or
  `OP_CHECKSIGADD`. Spending a NUMS leaf for a key type trips that type from
  the next block. A later soft fork can also declare the type tripped without
  waiting for the NUMS spend. The opcode then replaces a key of the tripped
  type with a dead key that never verifies. It must be followed directly by a
  checksig operation, so a trip can only make a spend fail and cannot make a
  previously failing script succeed. An empty signature with a tripped key adds
  nothing with `OP_CHECKSIGADD`, so (for example) a threshold can be met by the
  other keys. He wrote that whether a weakened key is still secure enough
  depends on the output amount, the holding time, and the holder's risk
  tolerance, and that an opt-in check lets the holder reflect those details in
  their locking script. It can then be used to protect an heir or a cold wallet
  that cannot move quickly when the security of a scheme it relies on changes
  suddenly.

  Miguel Medeiros [sketched][freestone del] Freestone: Hashstone plus an
  optional tripwire on a leaf. secp256k1 and P-521 leaves work as in
  Hashstone, but a leaf may opt in to tripwire behavior. Only opted-in leaves
  are disabled, and SHRINCS leaves are unaffected. The address does not reveal
  the policy. He credited Wuille's later opt-in leaf, Maxwell's suggestion of
  flag bits in a P-521 key, shafemtol's Stonehedge, and a reserved bit Erick
  Cestari suggested on the Waystone thread. shafemtol's
  [Stonehedge][stonehedge del] adds standalone secp256k1 to Waystone. An
  ordinary signature is valid only before the trip. The trigger is an
  `OP_RETURN` that publishes a preimage, a tweak, and a signature for the NUMS
  point those define.

  0300dbdd1b [wrote][trip views] that the mandatory tripwire's purpose is to
  make a later disabling expected, that he opposes that version, but is open to
  an opt-in version. He would rather have a general way to invalidate a
  spending path, if one can be specified safely, and otherwise would rather
  have none. He pointed at earlier `OP_BEFOREBLOCKVERIFY` work and at
  objections to [`OP_EXPIRE`][news274 expire]: a transaction that is valid, and
  later invalid, as a function of block height. Josh Doman's input-triggered
  expiry (see [Newsletter #417][news417 expire]) avoids that free relay by
  expiring a spend when the parent confirms too late, so a child that was valid
  stays valid as the chain moves forward.

  nothingmuch [asked][n trip] whether one broken NUMS point is evidence enough
  for a mandatory trip. He still thinks one is the right number. For readers
  who want a higher bar, he sketched requiring many broken keys, with an
  earlier opt-in at one.

  Jeremy Rubin [proposed][utxo del] `OP_UTXOEXISTS`. A canary output locked
  to a NUMS point stays unspent while the discrete log is unknown. A script
  such as `<canary> OP_UTXOEXISTS OP_VERIFY <P-521 key> OP_CHECKSIG` then
  fails for every opted-in output once the canary is spent. He described
  mempool invalidation of every such unconfirmed transaction, the question
  of whether the check sees the block's transactions in order, and a
  suggested charge of 164 weight units so that 36-byte outpoints do not
  multiply UTXO lookups. josh [preferred][josh trip] a consensus version bit
  that makes a transaction invalid once the tripwire has fired, enforced in
  script by a dedicated opcode or by reading the version. Anthony Towns's
  [SCRAM][scram del], which Wuille also cited, puts up to 16 still-unspent
  outpoints in an `OP_RETURN` and checks them with `OP_CHECKSCRAMVERIFY`, so
  the dependency is named without executing those outputs' scripts. 0300dbdd1b
  [replied][utxo reply] that SCRAM and `OP_UTXOEXISTS` share the non-monotonic
  validity of `OP_EXPIRE`, and that he prefers a trip flag on the check itself
  or a revocation token that is spent in the ordinary way, so invalidation is a
  double-spend.

- **Other proposals similar to Hashstone and Waystone:** James O'Beirne
  [posted][hashcover del] Hashcover before P-521 was added: P2MR plus
  SHRINCS. The same philosophy as Hashstone is there: the smallest change that
  protects from a possible elliptic-curve failure. He called a mandatory
  tripwire a complex design and a step toward freezing coins, and wrote that a
  weakened secp256k1 might still secure layer-two protocols whose witnesses
  cannot grow to a SHRINCS spend.

  Maxim Orlovsky [posted][simple del] a short alternative he called a
  minimal modernization: P2MR with a single leaf version 0xc0, a SHRINCS
  check opcode, Decaf448 Schnorr opcodes, the rest of tapscript 0xc0
  including secp256k1, and no tripwire. Wallets choose the signatures.

  Michael18 [proposed][strict del] a stricter set that allows hybrids and
  standalone SHRINCS and disallows standalone secp256k1 and standalone P-521,
  then [wrote][strict later] that he prefers Hashstone, because forbidding only
  secp256k1 while leaving standalone P-521 is the less consistent rule.

- **Different proposals:** Jeremy Rubin [posted][reg del] an alpha of
  RegScript, a register-based language with a fixed working memory, and posted
  the same design to the [mailing list][reg ml]. He referred to Great Script
  Restoration and [Simplicity][topic simplicity] as inspirations, and wrote
  that he's seeking expert review of its resource limits. A SHRINCS verifier
  for one stateful parameter set fits in 193 bytes of RegScript, with a
  660-byte signature and an 891-byte witness. The stateless fallback fits in
  197 bytes of script, with a 5,777-byte signature and a 6,012-byte witness.

  Maxim Orlovsky [posted][gold del] Golditree, with a [mailing-list
  copy][gold ml] and a [site][gold site]. Six draft BIPs, five from LNP/BP
  and a pay-to-script-tree BIP co-authored with Giacomo Zucco, define an
  unspent segwit version-2 output that commits only to a 32-byte script-tree
  root. It drops taproot's annex and leaf version. The assumptions he stated
  are that a cryptographically relevant quantum computer does not arrive in
  2027, that Decaf448 raises classical elliptic-curve security to about 223
  bits with no hardness assumption beyond Curve448, and that key-prefixed
  Schnorr over tagged SHA256 keeps the properties Bitcoin uses from BIP340.
  The proposal rejects NIST P-384 and P-521. It includes no freeze height
  and no tripwire. A later stage, which he called Hashgrind, would add
  smaller hash-based signatures to the same addresses after review.

- **Proposed enhancements by Jeremy Rubin:** Jeremy Rubin made several
  additional proposals that he says could be combined with many of the high
  level proposals to improve the overall usability of a new output type.

  - *CISA:* He [proposed][cisa ml] cross-input delegation for P2MR: one input
    that spends a named merkle subtree can authorize later inputs in the same
    transaction, including inputs with other roots, without aggregating
    signatures. The specification is [linked][cisa spec] from that post, and a
    [BIP pull request][cisa bip] is also available. sadiq Ismail
    [replied][cisa ml] that revealing the shared branch lets anyone find other
    unspent outputs that use it, even when those outputs have different outer
    roots, and that separate spends of the branch link those outputs across
    transactions. He compared the loss of privacy to address reuse.

  - *Compression:* He [proposed][compress ml] optional LZ4 compression of
    tapleaf scripts in a P2MR witness. He proposes this now because it's more
    efficient as part of an output-type change than as a later leaf version. A
    [follow-up][compress del] on Delving Bitcoin says scripts still compress
    after macros, loops, or specialized opcodes, providing additional byte
    savings.

  - *NOFEE:* He also [proposed][nofee del] `SIGHASH_NOFEE`, a sighash flag
    that omits the exact fee. He argued that it makes anyone-can-pay
    signatures safer, makes wallet fee handling safer, and works with
    [ephemeral anchors][topic ephemeral anchors]. An alternative flag would
    commit to the sum of the input amounts, the sum of the output amounts, or
    both, which he described as less flexible.

## Releases and release candidates

_New releases and release candidates for popular Bitcoin infrastructure
projects.  Please consider upgrading to new releases or helping to test
release candidates._

FIXME:Gustavojfe

## Notable code and documentation changes

_Notable recent changes in [Bitcoin Core][bitcoin core repo], [Core
Lightning][core lightning repo], [Eclair][eclair repo], [LDK][ldk repo],
[LND][lnd repo], [libsecp256k1][libsecp256k1 repo], [Hardware Wallet
Interface (HWI)][hwi repo], [Rust Bitcoin][rust bitcoin repo], [BTCPay
Server][btcpay server repo], [BDK][bdk repo], [Bitcoin Improvement
Proposals (BIPs)][bips repo], [Lightning BOLTs][bolts repo],
[Lightning BLIPs][blips repo], [Bitcoin Inquisition][bitcoin inquisition
repo], and [BINANAs][binana repo]._

FIXME:Gustavojfe

{% include snippets/recap-ad.md when="2027-01-05 17:30" %}
{% include references.md %}
{% include linkers/issues.md v=2 issues="" %}
[jp frost ml]: https://groups.google.com/g/bitcoindev/c/oNNtHhP3X58
[jp frost delving]: https://delvingbitcoin.org/t/bip-draft-psbt-fields-for-bip-445-frost-signing/3720
[jp frost bip]: https://github.com/jeanpablojp/bips/blob/frost-psbt/bip-frost-psbt.mediawiki
[news435 frost]: /en/newsletters/2026/12/11/#bips-2070
[licash del]: https://delvingbitcoin.org/t/licash-ecash-with-a-unilateral-exit-to-bitcoin/3742
[licash paper]: https://github.com/lichenbtc-org/licash/blob/5c81a14307ae131188163e97e212a219792b5b9e/paper/licash.pdf
[licash repo]: https://github.com/lichenbtc-org/licash
[babe del]: https://delvingbitcoin.org/t/variable-payout-amounts-for-babe-as-applied-to-lichen/2963
[news428 lichen]: /en/newsletters/2026/10/23/#trust-minimized-exits-from-a-single-issuer-layer-2
[pqsb del]: https://delvingbitcoin.org/t/practical-quantum-safe-bitcoin/3228
[pqsb paper]: https://github.com/EspressoSystems/PQSB/blob/main/Paper/introspection-pqsb.pdf
[pqsb repo]: https://github.com/EspressoSystems/PQSB
[pqsb stopgap]: https://delvingbitcoin.org/t/practical-quantum-safe-bitcoin/3228/3
[news386 hash sigs]: /en/newsletters/2026/01/02/#hash-based-signatures-for-bitcoin-s-post-quantum-future
[news396 binohash]: /en/newsletters/2026/03/13/#collision-resistant-hash-function-for-bitcoin-script
[witproof ml]: https://groups.google.com/g/bitcoindev/c/TRghxgpNc94
[witproof bip]: https://github.com/jeanpablojp/bips/blob/witness-inclusion-proofs/bip-witness-inclusion-proofs.md
[witproof del]: https://delvingbitcoin.org/t/witness-transaction-inclusion-proofs-keeping-one-format/3886

[p521 del]: https://delvingbitcoin.org/t/exploring-p-521-for-bitcoin-bip-32-schnorr-and-musig2/3723
[p521 ml]: https://groups.google.com/g/bitcoindev/c/jDDOx4V9ABo
[dryja p521]: https://delvingbitcoin.org/t/shorter-combined-secp256k1-p-521-signatures/3493
[hashstone ml]: https://groups.google.com/g/bitcoindev/c/rNeLHrAqaoY
[bb p521 x]: https://x.com/reardencode/status/2136917464751415447
[bip363]: https://github.com/bitcoin/bips/pull/2407
[news421 shrincs]: /en/newsletters/2026/09/04/#shrincs-draft-bip
[news434 shrincs]: /en/newsletters/2026/12/04/#shrincs-security-analysis
[stateful ml]: https://groups.google.com/g/bitcoindev/c/4jDUWQndNT8
[faycal del]: https://delvingbitcoin.org/t/reducing-the-stateless-shrincs-signature-size-constructions-trade-offs-and-open-research/3454
[sfsl del]: https://delvingbitcoin.org/t/shrincs-sf-sl-key-review/3808
[fruits del]: https://delvingbitcoin.org/t/deriving-shrincs-keys-from-a-bip39-seed-phrase/3583
[sjors sub]: https://delvingbitcoin.org/t/shrincs-subaccounts-for-stateful-signatures-after-a-seed-restore/3666
[passport del]: https://delvingbitcoin.org/t/shrincs-signing-performance-on-hardware-wallets/3809
[mr ml]: https://groups.google.com/g/bitcoindev/c/4SIcEyQyOAM
[mr bip]: https://github.com/jeanpablojp/bips/blob/mr-descriptors/bip-mr.mediawiki
[news435 design]: /en/newsletters/2026/12/11/#design-for-a-bitcoin-cryptography-upgrade
[waystone del]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789
[hashstone del]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835
[fog del]: https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980
[bb three]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/12
[sam way]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/6
[sam fog]: https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980/28
[sam p521]: https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980/22
[gm risk]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/72
[gm spend]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/118
[hugo hs]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/178
[jordi del]: https://delvingbitcoin.org/t/is-public-key-confidentiality-desirable-important-or-even-possible/3802
[shinobi del]: https://delvingbitcoin.org/t/querying-for-balances-without-public-keys/3858
[pw tripwire]: https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485
[bb beyond]: https://delvingbitcoin.org/t/hashcover-and-beyond-a-three-tier-path-with-shrincs-bigger-curves-and-tripwires/3567
[freestone del]: https://delvingbitcoin.org/t/freestone-opt-in-tripwire-per-leaf-on-top-of-hashstone/3953
[stonehedge del]: https://delvingbitcoin.org/t/stonehedge-secp256k1-on-waystone-with-spend-time-optional-tripwire/3838
[trip views]: https://delvingbitcoin.org/t/some-thoughts-on-tripwire/3527
[news274 expire]: /en/newsletters/2023/10/25/#op-expire
[news417 expire]: /en/newsletters/2026/08/07/#input-triggered-transaction-expiry
[n trip]: https://delvingbitcoin.org/t/tripwire-work-factor-and-two-phase-opt-in-then-mandatory-tripwire/3571
[utxo del]: https://delvingbitcoin.org/t/implementing-opt-in-tripwire-via-utxo-existence-op-utxoexists-canary-outpoints/3995
[josh trip]: https://delvingbitcoin.org/t/implementing-opt-in-tripwire-via-utxo-existence-op-utxoexists-canary-outpoints/3995/7
[scram del]: https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/100
[utxo reply]: https://delvingbitcoin.org/t/implementing-opt-in-tripwire-via-utxo-existence-op-utxoexists-canary-outpoints/3995/8
[hashcover del]: https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559
[simple del]: https://delvingbitcoin.org/t/simply-modernized-bitcoin-cryptography/3459
[wash del]: https://delvingbitcoin.org/t/washstone-secp160k1-192k1-canary-wallets-for-pre-quantum-alignment/3942
[strict del]: https://delvingbitcoin.org/t/bitcoin-quantum-upgrade/3867
[strict later]: https://delvingbitcoin.org/t/bitcoin-quantum-upgrade/3867/5
[strict adam]: https://delvingbitcoin.org/t/bitcoin-quantum-upgrade/3867/4
[panic news]: https://libbitcoin.org/news/#2026-12-22-panic-and-hashstone-unified
[reg del]: https://delvingbitcoin.org/t/regscript-a-formally-verified-register-based-bitcoin-script-upgrade-for-post-quantum-signatures/4052
[reg ml]: https://groups.google.com/g/bitcoindev/c/KV95p3uu6xY
[cisa ml]: https://groups.google.com/g/bitcoindev/c/56J0xa4Ly20
[cisa spec]: https://jeremyrubin.github.io/regscript/guide/text/scoped-authorization-delegation.html
[cisa bip]: https://github.com/bitcoin/bips/pull/2435
[gold del]: https://delvingbitcoin.org/t/golditree-a-modular-non-coercive-soft-fork-proposal-for-hardening-bitcoin-cryptography-6-draft-bips-bip-54/3663
[gold ml]: https://groups.google.com/g/bitcoindev/c/eFSmJfBDeY0
[gold site]: https://golditree.org/
[compress ml]: https://groups.google.com/g/bitcoindev/c/hA9Jr9Ak2sk
[compress del]: https://delvingbitcoin.org/t/how-much-memory-should-bitcoin-validation-require/3974
[nofee del]: https://delvingbitcoin.org/t/sighash-nofee-safer-signatures-in-a-pqai-world/3916
