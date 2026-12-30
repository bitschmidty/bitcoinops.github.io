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

_Note: authors and reviewers of this section may have worked on some of the
proposals it describes._

- **P-521 signatures:** Olaoluwa Osuntokun [posted][p521 del] to Delving
  Bitcoin an experimental library, libp521, for schnorr signatures,
  [BIP32][topic bip32]-style derivation, and [MuSig2][topic musig] on the NIST
  curve secp521r1 (P-521).
  Waystone and Hashstone, two competing proposals described below, differ on the
  signature size. [Waystone][waystone proposal] specifies 131 bytes, and the
  Hashstone [draft][bip c2] specifies 132 bytes, as libp521 does. BIP32's
  64-byte HMAC output is too small to hold a 66-byte scalar, so derivation has
  to change.

  On the Bitcoin-Dev mailing list Osuntokun [argued][p521 ml] for keeping a classical
  curve beside a post-quantum signature, so MuSig2, [threshold
  signing][topic threshold signature], and [adaptor signatures][topic adaptor signatures] could continue to be used. The curve proposed there has 384 bits and is not P-521. Osuntokun
  wrote that one possible explanation for the rush to move away from certain
  elliptic curves by some companies and government agencies is a rumored algorithm
  cutting elliptic-curve security from one half of the curve bits to one
  third, which would leave secp256k1 near 85 bits rather than 128.

  Brandon Black [wrote][hashstone ml] that P-521 verification costs about
  five times a secp256k1 verification while the witness is only a bit over
  twice as large. In the Hashstone draft, a P-521 check therefore uses up 201 bytes of the
  validation budget that [tapscript][topic tapscript] gives each input, instead
  of 50, [matching][bip c2 rationale] what each extra P-521 check adds to the
  witness. Black wrote that worst-case block validation time would still
  increase by 20% to 50% compared to a block full of secp256k1 schnorr checks,
  depending on the hardware and the C compiler.

- **SHRINCS signatures and wallets:** Discussion of SHRINCS, the hash-based
  scheme in [BIP363][bip363] (see [Newsletter #421][news421 shrincs] and the
  security analysis in [Newsletter #434][news434 shrincs]), continued on the
  size of its signatures and on whether a stateful path belongs in consensus.
  A stateful signature can be as small as 548 bytes when the signer can
  reliably store and update a counter. A stateless fallback under the same
  public key is 5,777 bytes. The stateful path can allow forgeries when any
  one-time key signs two different messages.

  Dustin Ray, of Anchorage, [argued][stateful ml] that relying on a counter is
  a poor fit for Bitcoin signers. Signers routinely copy and restore state:
  a second machine, a cloud restore, a cloned virtual machine, the
  same seed on two devices, or a crash between signing and saving the counter.
  The stateless fallback
  only solves this when the wallet knows its state is missing. A cloned wallet
  has state, but it could be the wrong state. Because the stateful signature
  is cheaper, Ray expects wallets to use it, including software that should
  not. Ray would rather see the effort go into smaller stateless signatures, but later [wrote][ray stateful] that LN nodes that already treat a rollback as fatal are the right users for stateful signing.
  In an earlier discussion, Pieter Wuille [wrote][wuille backup] that stateful
  signing is unsuitable for the vast majority of wallets, described the design
  in [Newsletter #435][news435 design] as a "migration to secp521r1, with
  SHRINCS backups", and did not oppose dropping the stateful path but also
  considered keeping it defensible.

  Jonas Nick [replied][nick stateful] to Ray that the stateful path may make
  [threshold signing][topic threshold signature] much more practical. A [prototype][shrincs mpc] by Paul Gerhart produced a stateless
  signature jointly among four parties in 152 seconds, assuming at least three
  are honest. Nick has not seen a practical stateless protocol with
  security against a dishonest majority for both key generation and signing.

  arbedout [described][crabs del] CRABS, a design that lets chosen groups of
  signers produce an ordinary SHRINCS signature under one public key, with no
  change to verification. It builds on an earlier scheme that needs a trusted
  dealer to hand out key material, and replaces the dealer with multiparty
  computation during key setup, so that routine stateful signing stays
  relatively cheap. The current work assumes an honest majority during that
  setup, and the post does not consider stateless recovery solved.
  A [related][prawns reply] threshold signing scheme for hash-based signatures,
  [PRAWNS][prawns paper], lets any authorized quorum
  sign using the same set of one-time keys instead of preparing separate keys
  for each group, but requires any two quorums to share at least one honest
  signer to prevent key reuse.

  Faycal [described][faycal del] rearranging the internal structure of SHRINCS's
  stateless signatures to make them about 11% smaller (5,131 bytes instead of
  5,777), while also slightly reducing the work needed to generate keys, sign,
  and verify. A full security analysis of the change has not been completed.

  Jeremy Rubin [estimated][sfsl del] that a 48-byte SHRINCS key, which allows
  both kinds of signature, uses less chain space than a 32-byte stateless-only
  key if at least about 0.33% of signatures use the 548-byte stateful form, but
  that also offering the stateless-only key has no such threshold.

  A SHRINCS key restored from backup can [only make][fruits del] the larger
  5,777-byte stateless signatures, since its signature counter must not be backed
  up.
  Sjors Provoost [posted][sjors sub] a draft for recovery subaccounts, so one
  seed can keep a stateful path after a restore. A restored device signs
  statefully only in a new subaccount of its own, and signs statelessly
  everywhere else.

  Developers of the Passport Prime hardware signing device [reported][passport del]
  optimized timings. Cached stateful signing was about 2.6
  milliseconds, and cached stateless signing about 4.65 seconds. Those
  stateful signatures were 660 bytes at depth 8 and 693 bytes at depth 10,
  larger than the 548-byte shallowest parameter in the draft.

- **`mr()` descriptors for pay-to-merkle-root:** Jean Pablo [posted][mr ml]
  a [draft BIP][mr bip] for an `mr()` [output script descriptor][topic
  descriptors] for [BIP360][] pay-to-merkle-root (P2MR). It takes a [BIP386][]
  script tree and no internal key, and the merkle root is the witness program.
  A tree can be a single leaf, because BIP360 no longer makes
  a depth-zero tree anyone-can-spend.
  Leaf
  versions other than the default (0xc0) have no syntax in BIP386. José Airosa
  [replied][airosa mr] with a draft in which the types of keys in a leaf
  determine its version, so a leaf containing a SHRINCS key uses a different
  version than one with only secp256k1 keys.
  Jean Pablo [wrote][pablo mr] that, for now, `mr()` should use only the default
  leaf version, and that any syntax for other versions should be added to `tr()`
  and `mr()` together.

  Jean Pablo also [posted][p2mr psbt del] a separate [draft BIP][p2mr psbt bip] that adds
  [PSBT][topic psbt] fields for P2MR leaf scripts and signatures, after finding
  that several existing parsers reject some P2MR inputs carried in the taproot
  fields. The draft covers only 32-byte x-only keys.

- **Urgency of moving off secp256k1:** Tim Ruffing [posted][ruffing urgent] to
  Delving Bitcoin an argument for quickly moving Bitcoin off secp256k1, after
  two AI labs claimed to have found weaknesses in widely used cryptography but
  published no details (see [Newsletter #435][news435 design]). Ruffing
  considers it plausible that there is a severe attack that does not need a
  quantum computer, that it could improve, and that it might require a large
  computation only once, after which breaking each key would be cheap. If breaking a
  key is also fast, hiding a public key behind a hash might not help, because an
  attacker could derive the private key before a spend confirms. Ruffing also
  wrote that the first public evidence of such an attack might be stolen coins.
  Pieter Wuille [agreed][wuille urgent], highlighting that any attack faster
  than the best generic ones would mean that elliptic curves have exploitable
  structure, so better attacks would likely follow. Sjors Provoost was [not
  convinced][provoost urgent] that the public statements call for moving
  quickly.

- **Multiple discussions about a Bitcoin cryptography upgrade:** several conversations
  examined proposals to prepare Bitcoin for a possible break of secp256k1 by
  adding a new segwit version 2 output type. The main proposals would support
  signatures on a larger elliptic curve and [quantum-resistant][topic quantum
  resistance] hash-based signatures. Other proposals covered features that could
  be added alongside the new output type.

  - **Waystone and Hashstone:** Pieter Wuille [posted][waystone del] Waystone,
    a revised version of the design summarized in [Newsletter #435][news435
    design], for the group behind that design. Two days later, James O'Beirne
    [posted][hashstone del] Hashstone, an alternative proposal that adds P-521
    to [Hashcover][hashcover del] (P2MR plus SHRINCS) after requests for a
    larger elliptic curve. 7d5x9
    [framed][fog waystone] the split between Waystone and Hashstone, writing that if a sudden large loss of
    secp256k1 security is plausible enough to plan for, then omitting a
    secp256k1-only path is logical. Hashstone's
    premise, as 7d5x9 [described][fog hashstone] it, is that, while no weakness is known, new signature schemes should be
    added and the scheme already trusted in Bitcoin should stay available even
    in new output types. Tim Ruffing [replied][fog reply] in favor of Waystone,
    writing that relying on small amounts being uneconomical to attack pushes
    complexity onto users instead of letting the cryptography handle it.

    Both proposals use [BIP360][] P2MR, [BIP363][bip363] SHRINCS, and schnorr signatures on
    P-521. Brandon Black, with Eric Voskuil, James O'Beirne, and the Hashstone
    working group, [wrote][hashstone ml] that the P-521 signing specification
    is still in draft and expected to change.

    - **Waystone:** Wuille [described][waystone proposal] one P2MR leaf type whose opcodes match
      [BIP342][] tapscript. Rather than the key length determining key type as in
      leaf version `0xc0`, a prefix byte on each public key selects the key type.
      The key types are a P-521 key, a SHRINCS key, a concatenation of those two
      in which the SHRINCS signature also covers the P-521 signature, and each
      of those three with a secp256k1 [BIP340][] key and signature added.
      No key type uses secp256k1 alone. Stack-element limits rise only for
      certain opcodes, to hold SHRINCS signatures. The new leaf script rules are
      added only as part of P2MR. The mandatory nothing-up-my-sleeve (NUMS)
      tripwire (triggered by a signature for a public key whose private key nobody is known to have) in the Newsletter
      #435 design, which set the expectation that P-521 spending might later be disabled, is removed. A SHRINCS backup leaf is still possible, but no
      longer required.

      - *Why drop the tripwire:* Wuille [noted][waystone tripwire] that a migration cannot proceed
        without adoption, and that the pushback on a mandatory tripwire was
        decisive. The revised goal is to make P-521 easy to adopt, on its own
        or together with secp256k1.
        An opt-in tripwire could be a
        later leaf or a separate change.
        Antoine Poinsot, one of the authors, [wrote][poinsot p521] that the
        strongest criticism of Waystone is that most of the economy would likely
        choose standalone P-521 keys, making P-521 a systemic risk as secp256k1
        is today. Without the tripwire, ending that reliance would require
        action from each user.

      - *Why there is no secp256k1-only key:* The group wrote that a proposal
        meant to introduce stronger cryptography fails if wide use of it still
        leaves Bitcoin relying on 256-bit elliptic curves. They also want the
        chain to show which funds have moved to the stronger assumptions. In
        their words, an address starting with `bc1z` would mean an output is safe
        against a weakened secp256k1.
        Poinsot [wrote][poinsot sham] that a stronger reason than onchain
        visibility is the risk of a "sham migration", in which users move to the
        new output type but keep a secp256k1-only path because that is easiest,
        so that addressing the risk to Bitcoin as a whole would take a second
        migration. Anthony Towns [suggested][towns wallets] pursuing the same
        goal through wallet standards instead of consensus rules, for example by
        defining [descriptors][topic descriptors] for hybrid signature checks
        but not for secp256k1 alone.

      - *Why these primitives:* The group [wrote][waystone p521] that P-521 is the largest
        standardized prime-field curve, and that the origins of its parameters
        are now known, so an intentional weakness is exceedingly unlikely. They
        also consider it impractical to choose parameters today for ML-DSA or
        other non-hash post-quantum schemes, especially on a short timeline.
        SHRINCS, they wrote, is designed so that its security rests only on
        SHA256.

      - *Why explicit hybrid keys:* The group [wrote][waystone hybrid] that requiring two signatures in script, or
        giving each scheme its own prefix and leaving the combination to the
        script, can make a spend's witness (but not its txid) malleable if the weaker signature breaks. An
        explicit hybrid with a stronger scheme avoids that for as
        long as the stronger scheme itself is non-malleable. In the P-521 and
        SHRINCS hybrid, the SHRINCS signature also covers the P-521 signature. The group also
        wrote that a single combined key is a smaller change when existing
        wallet logic is ported.

      - *Why P2MR:* The group wrote that segwit witness programs are limited to 40 bytes, and that
        non-segwit outputs cannot carry a witness. A taproot output requires a
        secp256k1 key, which prevents the output from being secured against a
        break in secp256k1 signatures. A longer witness program to use P-521 or
        another longer elliptic curve in a taproot-like construction would be a
        hard fork, or a new segwit-like soft fork with a new witness txid, new
        peer messages, and a new transaction serialization.

    - **Hashstone:** O'Beirne [described][hashstone philosophy] Hashstone as the smallest change that
      answers a possible failure of secp256k1, and argued that a weakened
      secp256k1 could still be useful, that P2MR is useful on its own, and that
      using SHRINCS or a larger curve should not force unrelated rules on the
      user.
      The drafts O'Beirne, Black, and Voskuil [posted][hashstone ml] three
      days later unify with libbitcoin's Post-AI Newly Integrated Crypto
      ([PANIC][panic news]) by adding a new leaf version (`0xc2`), available in
      both pay-to-taproot (P2TR) and P2MR, where secp256k1, P-521, and SHRINCS
      signatures all share a single set of signature checking opcodes. Leaf
      `0xc0` is available unmodified in P2MR as well. Key length still
      determines key type, and a script can require any combination of keys in
      any sequence. There are no explicit hybrid key types. O'Beirne
      [called][hashstone hybrid] Waystone's "needlessly complicated and
      constrained". The [draft][bip c2 reference] says a block that repeatedly hashes the
      6,000-byte stack elements allowed in leaf `0xc2` could take 22 seconds to
      validate on hardware without SHA256 acceleration, or 0.31 seconds with
      certain optimizations.

      - *Why keep standalone secp256k1:* O'Beirne's economical mode is a
        secp256k1-only leaf plus another leaf using P-521, SHRINCS, or both.
        If the address is not reused and its public keys are not otherwise revealed, the secp256k1 key is not exposed to a
        long-exposure attack (one on a public key known well before its coins are spent), an ordinary spend still uses a compact secp256k1 signature, and if secp256k1 does break, the user can spend via the
        other leaf. O'Beirne [wrote][hashstone k1] that existing layer-two protocols and wallets can
        move to the new output and add those leaves, and that keeping
        secp256k1 in the new type ensures a later soft fork cannot incidentally
        retire it by freezing output types described as old.
        Greg Maxwell [called][gm freeze] that last claim an error, and Matt
        Corallo [wrote][mc freeze] that a fork disabling secp256k1 spends would
        disable them in new outputs as much as in old ones.

      - *Spend-time choice:* Greg Maxwell [wrote][gm risk] that a user
        intentionally accepting a given risk is not a risk to the system, and
        that restricting the protocol is the wrong response to an education
        problem. Maxwell [wrote][gm spend] that wallets which do not depend on
        sharing an extended public key can hold several schemes and choose one
        when spending based on the risk and the feerate at the time.
        Matt Corallo had [argued][mc keys] that users could
        upgrade and be told they are safe without the precautions needed to keep
        their public keys private.

      - *Wallet defaults:* Hugo Nguyen, founder of Nunchuk, [described][hugo hs] an
        early mockup with three safety levels. The recommended default requires
        secp256k1 and P-521 on everyday spends, about 30% more costly than a
        secp256k1-only everyday spend, with a SHRINCS fallback. A
        lower-fee/safety level uses secp256k1 for everyday spends and keeps the
        SHRINCS fallback. A higher-fee/safety level puts all three signatures on
        every spend, about ten times the cost. The first two depend on avoiding
        address reuse and on keeping the wallet configuration private.

      - *P-521 public keys:* Nguyen wrote that Waystone omits
        standalone secp256k1 while allowing standalone P-521, and that P-521 is still an
        elliptic curve, so a classical break of that family, or a practical
        quantum computer, breaks both.

    - **Hidden keys:** Jordi [listed][jordi del] the ways wallet public keys
      that are hashed onchain still become known: watch-only extended keys,
      hardware signing device coordinators, custody and accounting exports, coinjoin,
      Lightning, and swaps.
      Protocols that
      aggregate keys, agree on shared keys, or verify signatures in advance need a redesign to keep
      public keys secret. Shinobi [wrote][shinobi del] that wallets need a way
      to learn balances without public keys in either proposal, and posted an
      LLM-generated draft for watch-only address export and address-indexed
      [PSBT][topic psbt] signing.


  - **Opt-in tripwires:**
    In [Hashcover and beyond][bb beyond], Brandon Black proposed three separate soft forks. The third adds
    opcodes that individual keys can opt in to. Spending a NUMS leaf for a key type trips that type from
    the next block.
    Each opcode then replaces a key of the tripped
    type with a dead key that never verifies. It must be followed directly by a
    checksig operation, so a trip can only make a spend fail and cannot make a
    previously failing script succeed.
    Black wrote that whether a weakened key is still secure enough
    depends on the output amount, the holding time, and the holder's risk
    tolerance, and that an opt-in check lets the holder reflect those details in
    their locking script.

    Miguel Medeiros [sketched][freestone del] Freestone: Hashstone plus an
    optional tripwire on a leaf.
    Only opted-in leaves
    are disabled, and SHRINCS leaves are unaffected.
    shafemtol's
    [Stonehedge][stonehedge del] adds standalone secp256k1 to Waystone with a
    tripwire that can be overridden at spend time.

    Yuval Kogman [considers][n trip] one broken NUMS point enough evidence for a
    mandatory trip, but sketched requiring many broken keys, with an earlier
    opt-in at one.

    Jeremy Rubin [proposed][utxo del] `OP_UTXOEXISTS`, which would let a script
    check that a particular output is still unspent. Someone could create an
    output, called a _canary_, that can only be spent by breaking a curve such
    as P-521. Users who opt in would add a check for the canary to their P-521
    spending path, which would stop working once the canary is spent. Towns's
    [SCRAM][scram del] works similarly but lists the outputs in the transaction
    itself, making the dependencies visible without executing any scripts.
    With either approach, a valid transaction [could later become
    invalid][utxo reply], though Rubin [argued][utxo rubin] this would be no
    worse than a reorg.

  - **RegScript language:** Jeremy Rubin [posted][reg del] an alpha of
    RegScript, a register-based language with a fixed working memory, as a new P2MR leaf version, and posted
    the same design to the [mailing list][reg ml]. Rubin referred to Great Script
    Restoration and [Simplicity][topic simplicity] as inspirations, and
    is seeking feedback and review.

  - **Golditree soft fork:** Maxim Orlovsky [posted][gold del] a set
    of draft BIPs, called [Golditree][gold site], for an alternative segwit
    version 2 output type. Like P2MR, its outputs commit only to a script tree.
    Instead of P-521, it adds schnorr signatures on Decaf448, which is built on
    a different large elliptic curve. Hash-based signatures are left
    to a later soft fork, on the assumption that quantum computers able to break
    elliptic curves will not arrive in the near term.

  - **Cross-input delegation, script compression, and `SIGHASH_NOFEE`:** Jeremy Rubin made several
    additional proposals.

    - *Input delegation:* Rubin [proposed][cisa ml] in a [draft BIP][cisa bip]
      letting one P2MR input authorize others in the same transaction, so that a
      large post-quantum signature does not have to be repeated for each input.
      Rubin later [named][rubin cigar] the technique Cross Input Grouped
      Authentication Reuse (CIGAR). Unrelated inputs, such as those in a
      coinjoin, cannot share a signature. Abubakar Sadiq Ismail
      [replied][ismail cisa] that, in its simplest form, spending this way can let others link a
      wallet's outputs, including ones not yet spent, and Rubin outlined a
      speculative version that would use zero-knowledge proofs to hide which
      input authorizes another.

    - *Compression:* Rubin [proposed][compress ml] optional LZ4 compression of
      tapleaf scripts in a P2MR witness, proposing it now because it is more
      efficient as part of an output-type change than as a later leaf version.

    - *NOFEE:* Rubin also [proposed][nofee del] having signatures commit explicitly to the transaction fee by default, with a `SIGHASH_NOFEE`
      signature hash (sighash) flag to keep today's behavior. Rubin argued that this makes both anyone-can-pay
      signatures and wallet fee handling safer and works with
      [ephemeral anchors][topic ephemeral anchors].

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
[p521 ml]: https://groups.google.com/g/bitcoindev/c/jDDOx4V9ABo/m/5tt6zdJGCQAJ
[hashstone ml]: https://groups.google.com/g/bitcoindev/c/rNeLHrAqaoY/m/89oapD8CAQAJ
[bip c2]: https://github.com/bitcoin-hashstone/bips/blob/hashstone/bip-tapscript-c2.md
[bip c2 rationale]: https://github.com/bitcoin-hashstone/bips/blob/hashstone/bip-tapscript-c2.md#rationale
[bip c2 reference]: https://github.com/bitcoin-hashstone/bips/blob/hashstone/bip-tapscript-c2.md#reference-implementation
[bip363]: https://github.com/bitcoin/bips/pull/2407
[news421 shrincs]: /en/newsletters/2026/09/04/#shrincs-draft-bip
[news434 shrincs]: /en/newsletters/2026/12/04/#shrincs-security-analysis
[stateful ml]: https://groups.google.com/g/bitcoindev/c/4jDUWQndNT8/m/gbqnFpM7AAAJ
[ray stateful]: https://groups.google.com/g/bitcoindev/c/4jDUWQndNT8/m/P8TpxbtdAAAJ
[wuille backup]: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/225
[nick stateful]: https://groups.google.com/g/bitcoindev/c/4jDUWQndNT8/m/5SllAiroAAAJ
[shrincs mpc]: https://github.com/pGerhart/SHRINCS-MPC
[crabs del]: https://delvingbitcoin.org/t/crabs-an-idea-for-dealerless-coalition-signatures-for-shrincs/3754
[prawns reply]: https://delvingbitcoin.org/t/crabs-an-idea-for-dealerless-coalition-signatures-for-shrincs/3754/4
[prawns paper]: https://eprint.iacr.org/2026/2142
[faycal del]: https://delvingbitcoin.org/t/reducing-the-stateless-shrincs-signature-size-constructions-trade-offs-and-open-research/3454#p-9767-h-11-mixed-layers-646-bytes-smaller-and-lower-across-all-measured-costssup2sup-2
[sfsl del]: https://delvingbitcoin.org/t/shrincs-sf-sl-key-review/3808
[fruits del]: https://delvingbitcoin.org/t/deriving-shrincs-keys-from-a-bip39-seed-phrase/3583
[sjors sub]: https://delvingbitcoin.org/t/shrincs-subaccounts-for-stateful-signatures-after-a-seed-restore/3666
[passport del]: https://delvingbitcoin.org/t/shrincs-signing-performance-on-hardware-wallets/3809
[mr ml]: https://groups.google.com/g/bitcoindev/c/4SIcEyQyOAM/m/ksuWaKLbCAAJ
[pablo mr]: https://groups.google.com/g/bitcoindev/c/4SIcEyQyOAM/m/U0kB0qC4CAAJ
[airosa mr]: https://groups.google.com/g/bitcoindev/c/4SIcEyQyOAM/m/xqbaWWmZCQAJ
[mr bip]: https://github.com/jeanpablojp/bips/blob/mr-descriptors/bip-mr.mediawiki
[p2mr psbt del]: https://delvingbitcoin.org/t/bip-draft-p2mr-fields-for-psbt/4051
[p2mr psbt bip]: https://github.com/jeanpablojp/bips/blob/00c46952accbf8228766054ecb7c7bf4f3bf8a46/bip-p2mr-psbt.mediawiki
[ruffing urgent]: https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588
[wuille urgent]: https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/29
[provoost urgent]: https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/85
[news435 design]: /en/newsletters/2026/12/11/#design-for-a-bitcoin-cryptography-upgrade
[waystone del]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789
[waystone proposal]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789#p-10792-proposal-2
[waystone tripwire]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789#p-10792-tripwire-1
[waystone p521]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789#p-10792-why-secp521r1-aka-p-521-4
[waystone hybrid]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789#p-10792-why-have-explicit-hybridized-key-types-6
[hashstone del]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835
[hashstone philosophy]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835#p-10999-philosophy-1
[hashstone hybrid]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835#p-10999-familiar-verification-opcodes-5
[hashstone k1]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835#p-10999-standalone-secp256k1-4
[fog waystone]: https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980#p-11595-waystone-1
[fog hashstone]: https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980#p-11595-hashstone-2
[poinsot p521]: https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980/37
[poinsot sham]: https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980/35
[towns wallets]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/143
[fog reply]: https://delvingbitcoin.org/t/waystone-in-the-fog-of-war/3980/2
[gm risk]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/72
[mc keys]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/103
[gm freeze]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/145
[mc freeze]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/5
[gm spend]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/118
[hugo hs]: https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/178
[jordi del]: https://delvingbitcoin.org/t/is-public-key-confidentiality-desirable-important-or-even-possible/3802
[shinobi del]: https://delvingbitcoin.org/t/querying-for-balances-without-public-keys/3858
[bb beyond]: https://delvingbitcoin.org/t/hashcover-and-beyond-a-three-tier-path-with-shrincs-bigger-curves-and-tripwires/3567
[freestone del]: https://delvingbitcoin.org/t/freestone-opt-in-tripwire-per-leaf-on-top-of-hashstone/3953
[stonehedge del]: https://delvingbitcoin.org/t/stonehedge-secp256k1-on-waystone-with-spend-time-optional-tripwire/3838
[n trip]: https://delvingbitcoin.org/t/tripwire-work-factor-and-two-phase-opt-in-then-mandatory-tripwire/3571
[utxo del]: https://delvingbitcoin.org/t/implementing-opt-in-tripwire-via-utxo-existence-op-utxoexists-canary-outpoints/3995
[scram del]: https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/100
[utxo reply]: https://delvingbitcoin.org/t/implementing-opt-in-tripwire-via-utxo-existence-op-utxoexists-canary-outpoints/3995/8
[utxo rubin]: https://delvingbitcoin.org/t/implementing-opt-in-tripwire-via-utxo-existence-op-utxoexists-canary-outpoints/3995/10
[hashcover del]: https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559
[panic news]: https://libbitcoin.org/news/#2026-12-22-panic-and-hashstone-unified
[reg del]: https://delvingbitcoin.org/t/regscript-a-formally-verified-register-based-bitcoin-script-upgrade-for-post-quantum-signatures/4052
[reg ml]: https://groups.google.com/g/bitcoindev/c/KV95p3uu6xY/m/liVW-F8gCgAJ
[cisa ml]: https://groups.google.com/g/bitcoindev/c/56J0xa4Ly20/m/zOA5RVkgCgAJ
[ismail cisa]: https://groups.google.com/g/bitcoindev/c/56J0xa4Ly20/m/LoV7-BbpCAAJ
[cisa bip]: https://github.com/bitcoin/bips/pull/2435
[rubin cigar]: https://groups.google.com/g/bitcoindev/c/56J0xa4Ly20/m/boDIHhcWAwAJ
[gold del]: https://delvingbitcoin.org/t/golditree-a-modular-non-coercive-soft-fork-proposal-for-hardening-bitcoin-cryptography-6-draft-bips-bip-54/3663
[gold site]: https://golditree.org/
[compress ml]: https://groups.google.com/g/bitcoindev/c/hA9Jr9Ak2sk/m/1gaRjOunCgAJ
[nofee del]: https://delvingbitcoin.org/t/sighash-nofee-safer-signatures-in-a-pqai-world/3916
