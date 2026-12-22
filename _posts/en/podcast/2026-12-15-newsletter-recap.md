---
title: 'Bitcoin Optech Newsletter #435 Recap Podcast'
permalink: /en/podcast/2026/12/15/
reference: /en/newsletters/2026/12/11/
name: 2026-12-15-recap
slug: 2026-12-15-recap
type: podcast
layout: podcast-episode
lang: en
---
Mark "Murch" Erhardt, Gustavo Flores Echaiz, and Mike Schmidt are joined by
Craig Raw, mutatrum, and Jarol Rodriguez to discuss [Newsletter #435]({{page.reference}}).

{% include functions/podcast-links.md %}

{% include functions/podcast-player.md url="https://d3ctxlq1ktw2nl.cloudfront.net/staging/2026-11-15/439508414-44100-2-4991e4413fac4.m4a" %}

{% include newsletter-references.md %}

## Transcription

**Mike Schmidt**: Welcome everyone, Bitcoin Optech Newsletter #435 Recap.
We're going to talk about an update on the design for a potential upgrade to
Bitcoin's cryptography; we're going to talk about a draft BIP for canonical
descriptors; we also have a draft BIP for signing device messages, now BIP377;
a discussion of Stratum Local, which is for home miners and mining against
their own node; and then we have two monthly segments this week, because of
the holiday scheduling and our year-end review that is coming up this Friday,
so, we're going to talk about a few Client and service software updates as
well as our Stack Exchange segment today; and then, we'll get into a few
security releases in our Notable code segment.  This week, Murch, Gustavo and
I are joined by some guests, one missing, three here.  Craig, who are you and
what are you working on?

**Craig Raw**: Hi everyone, I'm Craig Raw, I build Sparrow Wallet.

**Mike Schmidt**: Mutatrum.

**Mutatrum**: Good evening, I'm Mutatrum, I'm working on Stratum Local,
ESP-Miner, and all kinds of mining-related stuff.

**Mike Schmidt**: Awesome, thanks for joining us.  And another first-time
guest, although I'm surprised that you're a first-time guest, Jarol, what are
you up to?

**Jarol Rodriguez**: Yeah, first time.  I'm Jarol, I work on several things on
Bitcoin Core, the famous QML GUI, coming soon.  I also work with the Cofund
guys on their Bitcoin vault, and today I'll be talking about RoundTable.

_Draft BIP for canonical descriptors_

**Mike Schmidt**: Awesome.  Well, thank you all for your time.  We're going to
go a little bit out of order, as we do.  We're going to jump to, "Draft BIP
for canonical descriptors".  Craig Raw is back, and we've got him for two
items.  We're going to talk about Sparrow in a moment.  We previously talked
in our #394 episode about descriptor annotations, and now we're going to talk
about canonical descriptors.  Craig, what is canonical and why do we need
canonical descriptors?

**Craig Raw**: Right.  So, I think you have to first consider why we need
descriptors at all, right?  And we have these things called descriptors to
describe our wallets.  It's kind of this universal language, which is actually
quite an unusual thing in the world of Bitcoin, because we have such
incredible fragmentation on a wallet technology level that having this kind of
universal language to say every kind of wallet at least modern wallet can be
described by a certain string, a certain set of characters, is a very powerful
thing.  So, building on that, I think, is one of the key pieces of standards
technology that wallet developers have to work on, and that's why every
upgrade to Bitcoin, every new kind of wallet, whether it's a silent payments
wallet, whatever kind of wallet it is, it needs to be in this system.
Otherwise, it's just sitting outside on its own and it doesn't really fit in
in any kind of meaningful way.  So, these descriptors are very important.

But they're also important for users because if, as is commonly known, or at
least I hope is commonly known, in a multisig, you don't just need two of your
three seeds in order to be able to spend your funds.  If you lose the one
seed, you also need the descriptor, and that gives you the public keys in
order to be able to create the spending script to create that unlocking script
that you need.  So, these descriptors have become a key part, along with BIP39
seed words, of a multisig backup.  And as a result, they are seen by users,
they are written down, transcribed onto metal perhaps, QR codes, all kinds of
things.  But they are very much a user-facing part of the wallet.  And as a
result, we have this kind of expectation that they are fairly user-friendly.
But it turns out that they're actually not, right?  Because the reality is,
particularly in multisig, that you can write the same wallet in a multiple of
different ways.  You can change the order of the keys, you can write it in
uppercase, lowercase, you can have different characters for the sort of
hardened derivations to indicate those.  There's all kinds of ways in which
you can write this thing.

So, what the BIP I'm proposing is about is really trying to create a
canonicalization of all of these different methods to say, well, if you are a
wallet complying with this BIP and you want to write out your descriptor, if
you do it in this way, then all the other wallets that comply with this BIP
will do it in the same way.  And what that means for users is they can then
take that part of their multisig backup and it's comparable.  So, without
needing a computer, which is something that you might not want to do, is to
enter your descriptor into a computer at that time, you can look at it as a
human being and say, this is the same thing as this other piece of software or
the same thing that someone else created; you can actually get a sense of
that.  And that's kind of the idea behind it, is really to make these very
important parts of our backups just a more usable kind of piece of the whole
setup.

**Mike Schmidt**: And what was feedback so far on the idea, the positive,
constructive, etc?

**Craig Raw**: Yeah, so I mean not a huge amount, but someone did ask, "Why
don't we just use the first address in the wallet", which seems like quite an
obvious thing to do.  But if you consider that actually, that really doesn't
work for a whole bunch of reasons, number one, you have to first calculate
using a computer what the first address is.  But in fact, you get silent
payments wallets where you can't even work out what the first address is,
because it depends on the inputs of the transaction that create that address.
So, there's a whole bunch of reasons why using the first address of the wallet
doesn't work.  But that was the main feedback today, thus far.

**Mike Schmidt**: Now, with a standard like this, you obviously have an idea
of who would implement it for it to really take hold.  Are there any signing
device vendors that have said that they're interested, or other software?

**Craig Raw**: Yeah, that's a great point.  A standard is only useful if it's
actually implemented.  And look, I don't have any great hopes that everyone's
going to jump on top of this, but I do believe that it is a basic usability
desire for people to have comparable things.  If we continue to rely on output
descriptors, then the users will eventually demand that they be more usable,
because why not?  If you can make them more usable and easier to use, then
that should happen.  I also think that quite a lot of the time, we are kind of
doing things as different wallets in the same way without really a standard.
So, everyone kind of derives down to the xpub level, and then you have the
chain and then the index after that.  That's a standard HD wallet, everyone's
kind of doing it, but there's nowhere that it says you must do it that way.
And this is kind of a way of saying, "If you're going to comply, here's how
you should do it".  So, in many ways, it's just putting into writing what a
lot of wallets are doing, and then adding a little bit on top saying, "Write
it in lowercase, use an h instead of an apostrophe", those little things which
might otherwise be to a developer, "Should I go this way or should I go that
way?  They kind of look the same".  This kind of gives them a bit of a
guidance.

**Mark Erhardt**: Okay, I want to give a little feedback.  I think that's a
great idea and I'm very happy that you're working on this.  I think I have an
idea where the address suggestion came from.  So, we had talked in our office
a little bit about whether it's possible to recognize that several different
descriptors express the same chain of addresses.  And that would happen, for
example, if you define it once from the main secret and once from the derived
lowest-level secret, from which the chain of addresses splits off, and so
that's, I think, one of the points where deriving the first address and
comparing them could be useful on top.  But I also agree that it would not
work for all descriptors, your silent payments example, for example, makes
sense there.

**Craig Raw**: Yeah, for sure.  I mean, BIP129 actually uses the first address
as well, I believe, which obviously in the limited case of multisig does work
and provides that kind of verification.  But of course, you need a computer to
be able to figure that out for the most part.  So, you can't necessarily --
well, you can't create a BIP129 round-one file by hand really, because you
have to be able to do that sort of work as actually a round-two file.

**Mark Erhardt**: Yeah, so I think all of your suggestions are maybe even
compatible to that.  So, you should use the h, you should use lowercase for
hexadecimal, sorted multi should be sorted, none of those seem controversial
to me.  They're just probably a good set of best practices.  And if you have a
computer, also look at the first two addresses and compare them.  Might be
compatible, slightly orthogonal.

**Craig Raw**: Yeah, I think so.  So, I mean you're quite right, I've really
tried to scope this so that it is not trying to do too much.  So, one of the
things it's not trying to be is like a wallet ID like, "This is the ID of my
wallet", because of various reasons that I've put in the doc.  So, it's really
about trying to say, if we have these things which humans are going to be
interacting with, let's do it in a way that they're easier for humans, so
humans can take two of them and compare them, right?  And that doesn't mean
that it's the be all and end all of making sure that that output descriptor is
correct for whatever need that you have it in, there's a lot more that goes
into that.  A lot of people have done a lot of other work on that.  But it is
trying to make this particular area of saying if there is a way of writing
this thing where there's multiple different ways and they all kind of seem the
same, here is the sort of standard way of doing it, so that you can at least
make a choice.  And then, if we all make the same choice, it just gets easier
for users.

**Mark Erhardt**: Sure.  If that's your scope, I totally agree, and I think
that's a great approach.

**Mike Schmidt**: Anything else on this item, Craig?

**Craig Raw**: No, I think that's it, just to encourage everyone to have a
look.  Most of the BIP is actually just trying to deal with little edge cases,
so it's a bit longer than I would have liked.  But that's unfortunately what
you get when you try and bring so many different things together.  But the
basics of it are pretty much as Murch said.  It's just the kind of standard
defaults that for the most part, we have been moving towards anyway.  So, it's
just really trying to put those down and then hopefully, we can get to a point
where all wallets are doing the same thing.

_Sparrow 2.5.7 adds testnet5 support_

**Mike Schmidt**: Craig, while we have you, we want to talk about Sparrow that
we cover later in the newsletter, Sparrow 2.5.7, and we highlighted the
testnet5 support, but there's some other goodies in there, and I didn't check
to see if there was another release since.  But maybe you want to walk us
through that release and anything else notable in there?

**Craig Raw**: Sure.  So, mostly a security and bug fix release.  It is the
most recent one.  I'd say the other major two features are upgrading the
bundled Tor.  So, as sometimes happens in the world of open source, the
previous maintainer of that particular library seems to have gone away, so I
had to take that on and upgrade the bundled Tor, which is now, I think, just a
point release from the most recent or so.  And then, secondly, some of the
previous work that I had done had actually slowed the wallet loading down, and
it was basically just doing additional verification work and it was doing it
in a way that particularly Electrs didn't like, so the Electrs server.  So, I
sort of worked on that and found ways in which it could be improved, which
seems to have been the main kind of user appreciation feature for this
particular release.

**Mike Schmidt**: Do you want to touch on the considerations around
SIGHASH_ALL and segwit v2 and higher in the context of PSBTs and silent
payments?

**Craig Raw**: Yeah, there's quite a lot.  I mean, that's a detailed topic.

**Mike Schmidt**: Can you give us a high level?

**Craig Raw**: So, I mean basically, the changes there are the sort of detail
that comes out of doing security reviews on the code and saying, well, we want
to make sure that people don't footgun themselves, right?  So, we don't apply
a sighash flag that they may not want.  We want to either make sure that they
can't do it or that if they do do it, that there are serious warnings in
place, because those are the kind of things that really can screw you over.
So, there's a very long list of those kinds of details.  But for example,
silent payments defines that you can't include a segwit v2 or higher input,
and if you do, then you're going to end up with a different address.  So, it's
little details like that which we don't have any of those really onchain yet,
no one's certainly able to create spending versions of them.  But
nevertheless, you need to prepare for that future.  So, it's kind of doing
work along those lines.

**Mark Erhardt**: Well, I have some nits to offload here.  So, obviously there
are multiple projects right now proposing to start using native segwit v2, so
I think that's what you're referring to with, "They're not onchain yet".  But
strictly speaking, sending to them is standard and spending from them is
non-standard ANYONECANSPEND.  So, I think some schmuck had been using
higher-level native segwit versions for data storage before the whole
OP_RETURN stuff, and mononaut had been posting about someone starting to clean
up those tens of thousands of native segwit outputs of higher versions
recently, so there might actually be a few onchain.

**Craig Raw**: Yeah, for sure.  Unlikely anyone's going to be spending from
them to a silent payment address at this point, but you're absolutely right,
Murch, they do exist, they're out there, and we should not include them when
we are working out our silent payment destination addresses.

**Mike Schmidt**: Anything else going on with Sparrow that you want to plug
here?

**Craig Raw**: Look, lots going on, but unless you want to dig through the
codebase, I think maybe let me not hog the air waves for too long.  There is
always more work to be done, but yeah, let's see what comes out in the next
release.

**Mike Schmidt**: Craig, we appreciate your time.  Thanks for joining us and
explaining these two items with us.  We appreciate it.

**Craig Raw**: Awesome.  Thank you.

**Mark Erhardt**: Actually, I have a question and maybe I'm jumping ahead of
the queue here, but given that we've been talking about a new output type a
lot in the past few weeks in the Bitcoin sphere, have you thought about that?
And if so, would you want to stay around for that one and then maybe we'll do
that next?

**Craig Raw**: Sounds good yes, let's talk.

**Mark Erhardt**: Cool, because well, we do need more input from wallet
developers on that one still.  We don't have that many of them in the working
group so far.

_Design for a Bitcoin cryptography upgrade_

**Mike Schmidt**: Okay, let's jump to it then, "Design for a Bitcoin
cryptography upgrade".  Murch, you're going to be our special guest for this
segment.  Yeah, Antoine posted to Delving Bitcoin a high-level design for a
new output type.  I think we touched on some of that, just due to the timing
of the podcast and whatnot previously.  I think it was a group of nine, which
is maybe now a group of ten, who wanted to produce this draft at the end of
January.  We already have the initial draft that has feedback.  We have a
second that's getting feedback at the moment.  Murch, I don't know if you want
to take us from the beginning and go through v1 or you just want to talk about
v2, or anything else?  I'll turn it over to you.

**Mark Erhardt**: Sure.  Let me maybe start at the scenario that we're trying
to address, and then we can talk a little bit about how we arrived at our
solution.  There have been some news items.  The NSA put out a statement that
elliptic curve cryptography may be impacted by some recent discoveries by
Anthropic and OpenAI.  We have hardly any more information than that.  There
are some numbers and maybe speculation posted in the New York Times, but
really there's not much to go on.  So, we're in a super-low-information
environment, but there seem to be indications that there may be some issue
with some elliptic curves, elliptic curves in general, or maybe a breakthrough
in cryptanalysis for elliptic curves, and there's a lot of smoke.  But it
might also be just something with pairing curves or specific constructions, or
whatever, that doesn't affect Bitcoin at all, but we just don't know right
now.  And if you are in a very low-information environment, you should look at
various different potential outcomes and prepare for any that are not
completely negligible, like reduce the worst-ness of the worst case.

So, our thinking is if there is some sort of security reduction of elliptic
curves and we don't find out more for several months and we don't do anything
now, we might see this be disclosed and we're swimming naked when the tide
goes out.  So, our choice is, let's propose something, put something in the
pipeline, work on a software patch that allows us to relatively quickly move
to stronger cryptographic assumptions.  We haven't introduced stronger
cryptographic primitives in 17 years.  The NIST actually removed the
recommendation of P-256, I think, in 2016, and that sort of just went by the
Bitcoin ecosystem without anybody really talking about it.  But yeah, we
heavily rely on elliptic curves being strong enough that we can enforce that
only owners of coins can spend coins.  And if elliptic curves turn out to be
weaker against some new form of attack than we thought, it might be possible
for other parties to appropriate funds.

So, designing for a scenario where 256 might not be reliable anymore, we are
proposing to move to stronger cryptographic assumptions.  More specifically,
we would like to introduce a higher-order curve, a curve with a higher bit
security with a SHRINCS fallback.  And the idea there is if we switch to a,
well, nominally, the security of a 256-bit curve, like the one that Bitcoin
uses currently now, secp256k1 would be 128 bits.  This is based on the
best-known attack, Pollard's rho, which is the square root of the bit's curve
security.  So, a 256-bit curve would have 128-bit security.  If we have
128-bit security, we're totally safe.  It gets sort of achievable around maybe
85 bits or so.  For nation states with ASICs that are just built for attacking
curves, if it goes below 80 or even below 70, basically small companies or
eventually even laptops can attack it.  There's also the concern some
cryptographic systems break in a way that first you have a huge
pre-computation, but when you've done that, all the singular key derivations
are very little work.  So, you basically break the system once and then
calculating the keys is very cheap.  If it were something like that, it might
be very quick to calculate specific keys, even for unconfirmed transactions.

So, thinking about all of these potential scenarios, seeing all the smoke and
not being able to rule out a fire, we're thinking 521-bit curve with north of
256-bit security nominally per the current assumptions would be a nice thing
to have, and that's what we are proposing.  Okay, that was a lot.  Any
thoughts or questions back so far?

**Mike Schmidt**: Well, that sort of covers, I think, you covered the
justification for the P-521.  Didn't get too much into SHRINCS, but we did
talk a little bit about that already.  But I think since we last spoke,
there's 256, but it's bundled; you can't have a 256 only, right?  So, maybe
it's worth commenting on that, since it seems like you mentioned there's smoke
if there is a bad fire.  It seems like you all are thinking in that regard;
cover the bases there.  But I guess the smoke, if it's not a fire or it's
contained in a garbage can or something, why not just 256-only leaves?

**Mark Erhardt**: Right, so that's been a very popular feedback, "Hey, why
can't I just do a leaf?"  Sorry, we should maybe say.  We're thinking about a
pay-to-merkle-root (P2MR) construction.  So, if you are familiar with
pay-to-taproot (P2TR), it has the same script tree tied to the output, but
there's no keypath, there's only script path.  And one of the most common
pieces of feedback we got is, "Why not allow having leaves with 256k1?"  And
our scenario is, we would like to offer an output that has stronger
cryptographic assumptions.  So, if you can make leaves that are only 256k1,
that is a migration from 256k1 to 256k1.  Yes, they're behind a hash and under
certain circumstances, when you have kept your public keys private and so
forth, that can help increase the security.  Like, if you have another leaf to
fall back to, you would never have to reveal it, if it had been secret to only
you before.  But we're generally relatively uncomfortable with the idea that
security hinges on people keeping their public keys secret.  That seems a
little iffy as an approach to us.

So, the minimum security that we would like to introduce is the new 521r1
curve with 256-bit security.  And we do think that there is a point to be made
that people who want to rely on the existing curve should be able to hybridize
it.  So, you could have the 256k1 signature required in addition to either
SHRINCS or 521.  And now, because you need both signatures and both have to be
valid independently, you get the additional security of both.  It's at least
as secure as 256k1 and at least as secure as 521r1.  So, yeah, that was our
update.  Our first update was to allow hybridization, as in allowing 256k1 on
top of one of the other schemes, but not alone.  And, well, I shouldn't talk
for the group, but I still think not having 256k1 would be my preference in
the new output type, simply because then we can say any output of this new
type, even if we don't know the script tree or the spending conditions or
anything about it, we know that any output of that type is at least as secure
as 521r1.  And that would make it easier to communicate about the output type
to all Bitcoin users, "Hey, if you're sending to v2 native segwit, it's safer
than the existing", and it makes it easier to see how much migration has
happened without caveating it, "Well, most of these are actually 256k1 under
the hood".  I have a strong preference, but if that's the thing that we have
to talk about for it getting activated, I'm willing to negotiate on that point
too.

Maybe the other thing that's come up in the context, or that we have proposed,
we proposed a way of retiring the new cryptographic assumption relying on the
new curve, with something we first called tripwire.  And tripwire kind of
threw people off, because it's not something an attacker stumbles on when he
rushes into your home at night.  But rather, it is sort of an ECC curve
availability check.  When the curve is completely toasted, as in someone has
publicly proven that they can derive a private key from a public key, then we
would be able to turn off a leaf type that only depends on 521 and not
SHRINCS.  And that way, Bitcoin as a system could maybe have an easier time
upgrading, in the future, away from 521 at least, if elliptic curves are
broken completely.  Also, I think that one is just a little harder to explain.
It's not entirely easy to see whether the theoretical game theory there
translates to practical game theory, so that one's also pretty negotiable.

**Mike Schmidt**: You said it was originally named tripwire.  Is there a
different name?

**Mark Erhardt**: It doesn't have a new name yet, but we've been told by tons
of people that tripwire was a terrible name.  As usual, we developers do great
jobs at naming things.

**Mike Schmidt**: Speaking of naming, does the proposal itself have a name?

**Mark Erhardt**: Well, we felt that we weren't that far into the proposal,
and it's still changing.  In our perception, we put out a first sketch of what
we're trying to design for and what our initial conclusions were, but we're
still processing feedback and working on another iteration that we want to put
forth.  So, we didn't want to put out our very first draft having spent a lot
of time on deciding what it should be named.  Also, other people are probably
better at naming it.  So, if people have some brilliant ideas, we're all ears.

**Mike Schmidt**: So, you mentioned some of the pieces of feedback that you've
gotten on your proposal.  Another way for the community or parts of the
community to provide feedback is to propose alternate proposals.  And I'm not
sure how much you or the working group have looked at those and what your
thoughts are on some of the more popular ones?

**Mark Erhardt**: Yeah, I think I've seen at least Hashcover, which is
proposed by a few other developers.  Their goal seems to be to provide the
smallest possible change and to keep 256k1 in.  They originally didn't have a
curve decided yet, but were also talking about adding a stronger curve.  There
was some pushback on the curve design, so they were evaluating whether 521 was
really the best choice.  And I saw pay-to-script-tree (P2ST) by Maxim
Orlovsky.  He very heavily favors Ed448, or decaf448, which is another curve
that has slightly less bit security, but would be faster in validation, I
think is the best argument for it, and it's not proposed by NIST.  So, for
anyone for whom the highest priority is to not use anything proposed by US
Government bodies, it's popular.  So, we've been looking a lot at curves.

I think due to the low-information environment, we would want to have the
highest bit security.  That would be one argument.  I would further say that
the 521 curve is based on a Mersenne prime.  So, it's a prime number that is
just one below a 2<sup>n</sup> power.  And this is 2<sup>13</sup>, I believe;
someone can correct me on that later.  So, anyway.  No, sorry, it's the 13th
Mersenne prime.  Anyway, it's a curve that has no special structure, except
being a Mersenne prime.  And because we don't know what the elliptic curve
attacks could be, we're thinking a curve with the least known structure would
be preferable.  So, Ed448 has a co-factor, and has this extra structure that
makes it faster to validate.  So, we feel that that might make it more
attackable to whatever was discovered.  Decaf448 removes the co-factor, but
that's a fairly obscure curve.  P-521 or secp251 -- sorry.  The name of the
curve is secp521r1 or P-521, and please forget that I said 251.  I think every
time I say secp, I want to say 256 after 17 years of conditioning, and I
apologize for confusing people that are already confused about this.  So,
P-521 has hardly any known structure.  Actually, Koblitz curves, like 256k1,
have a special structure that allows to use the GLV endomorphism, which makes
it faster to validate.

So, we, just came to the conclusion that 521, being extremely widely deployed
already, being standardized for, I think, almost 30 years, would be the most
conservative option.  We're simply choosing the most conservative option that
we can see.  And regarding the curve parameters, there were some discoveries
recently by, I believe, Anthropic a couple of months ago, where they pointed
out how the curve parameters were chosen.  And it was just a date in 1997 plus
a fairly standard cheap PRNG, I think.  So, it doesn't seem like someone had
put a ton of effort into grinding specific parameters.  We believe it's very,
very unlikely that the curve is backdoored in any way.  So, P-521 just seems
like the most conservative choice to us.  There are also a bunch of
implementations for Elliptic Curve Digital Signing Algorithm, ECDSA, already
for 521, which may make it much easier for people to also implement.  There
are examples to implement the curve correctly, even if they don't use any of
those libraries, even if we do schnorr on top instead of ECDSA, which we're
still investigating, benchmarking, and thinking about the trade-offs of.

So, anyway, there are a ton of little details that we're thinking about, we're
also talking a lot about the feedback we're getting, and I hope that we'll be
able to put forth a new version of our initial sketch soon.

**Mike Schmidt**: I know you were curious to ask Craig some feedback, and
maybe Craig has some comments for you, maybe Jarol, mutatrum, or Gustavo do.
So, I'll stop asking questions and you all can ask.

**Mark Erhardt**: Yeah, maybe let me ask.  So, SHRINCS obviously hasn't been
implemented by many wallets yet.  We've seen a couple signet wallets already
pump out SHRINCS support, very rudimentary, only for test networks.  I
perceive the enormous signatures, SHRINCS having just shy of 6-kB signatures
in the stateless version and 570-ish bytes.

**Jarol Rodriguez**: I think 572 on stateful, something like that.

**Mark Erhardt**: Yeah, I think 578, but yeah, just under 600 bytes for
stateful.  Stateful makes backups harder but is a lot cheaper, of course.  So,
I perceive SHRINCS maybe to be the heavier lift than a higher-order curve.
Tripwire doesn't seem that straightforward when you think about how it might
be implemented.  I was just wondering what the sort of first takes were from
the wallet developers here.

**Craig Raw**: I'll try and give you my thoughts.  Look, I think the first
thing is none of us can know what the second- and third- and fourth-order
effects of any change to the ecosystem are.  So, any of us, all of our views,
we have to be somewhat humble because we just don't know.  There's so many
effects that any change has, that it's very, very hard to predict.  But from a
building Sparrow point of view, a few thoughts come to mind.  One is for the
signing that Sparrow itself does.  So, a software wallet, I will of course not
be using the stateful version of SHRINCS, I'll be using the stateless version.
There's no way that a software wallet should be doing anything else in my
view.  So, that kind of removes that concern for me, which is actually quite
pleasant from a developing point of view.  I don't have to worry about trying
to back up that content, I'm just simply not going to do it, and I would
advise all software wallets not to do it.  So, with the large size of the
signatures, I think, the kind of back-up higher-order curve is important if
you look at the amount of blockspace that we have to work with.  And
certainly, seeing those charts in the last few days has definitely pushed that
to the fore of my mind.

In terms of which curve, I can only say probably at this point, I can't say
for sure, but based on what I'm seeing, it seems that Sparrow's default script
type will change for the first time since it was released, to the new type.  I
think that is probably what's going to happen.  And I think somewhat
controversially perhaps, that new change, that new default will not be a type
that depends on 256 alone.  I think that many people who are more advanced
want 256 for various reasons.  But my primary concern is for the uneducated
user, who simply wants to move to the secure thing and doesn't really care
about much more than that.  So, in terms of defaults, that's what I'm thinking
at this time.

**Mark Erhardt**: Sorry, may I ask a clarifying question?  Are you thinking
P-521, or a hybrid 256k1 plus P-521?

**Craig Raw**: I just don't know yet, is the honest truth.  I don't think I
need to make that call yet.  I think it's just one of those things that, well,
hopefully or not, we know more and we can make a better call closer to the
time.  But I think the other thing that maybe is important to think about is
from an ecosystem point of view.  If you can have definitive statements, like
saying 86% of Bitcoin outputs have moved to the new script type, and the new
script type does not depend on this, then you have confidence as an ecosystem,
and the market looks at that and says, "Here's a system that was able to
successfully move from one cryptographic standard to another".  But if you
start mixing things up, then you can't make that statement anymore.  And I
think that that's quite a powerful thing that you're giving up, because
ultimately, we do have to care about what the market thinks, it is important.
And so, yeah, that's just a thought on that.

Then, just one further thought.  A lot of people seem to be saying, "Well, I
want all the options", and then the wallet devs, they're all competing for
users and they can duke it out, and then let the winners win and let the
losers lose, and let it be in the hands of the wallet devs.  I think that is
not a great view.  The reality is we don't have that many wallets, certainly
not on the desktop anyway.  I've put five, coming on six years of my life into
this.  Many people say, "Oh, well, you can just spin up a new wallet".  But
it's really not that simple to develop the trust of the ecosystem to really
think deeply about the choices.  It's not something that somebody just sits
down in front of Claude and spins up in a month.  You're just not going to
have that kind of reach.

So, if you're going to have situations where wallet devs are being heavily
criticized, because they made this choice or that choice, and everyone's
flocking from one to the other, I think you're going to do quite a lot of
damage to the ecosystem.  That's not to say that I'm anti all choice or trying
to say I don't want to have any options, but I'm just trying to say, don't
make them; don't just say, "Oh, well, we're just going to defer everything to
the wallet devs, and we'll make our own call, and then we'll pick the wallets
that we want."  The reality is wallet devs have to make the calls on behalf of
their users, not on behalf of themselves, and certainly not on behalf of the
small number of advanced users who might want special things.  So, that's my
other thought, and I'll stop there.

**Mark Erhardt**: Thank you.

**Jarol Rodriguez**: I'll jump in here.  I don't have too many strong opinions
on this, but I'll give some feedback on doing stateful SHRINCS.  I made this
signet toy or SHRINCSnet toy, we'll say, multisig wallet, and definitely
managing the state is quite complex.  The amount of code to make that airtight
and fail closed in the case of a rollback or data loss, or anything like that,
is definitely complex.  I am optimistic that we can handle it as an ecosystem
and build out libraries, but it's definitely a shock at first; you now have to
manage the state in the wallet.  But it was doable, so I am optimistic on that
end.

**Mark Erhardt**: Actually, for both of you, I would like to ask back.  So, if
software wallets will probably forego using stateful SHRINCS at all, and only
larger operations that have in-house HSMs that can track state would even
consider it, is it better for the ecosystem to have stateful SHRINCS so that
the largest players can make smaller transactions and take less blockspace?
Or is it unfair to software wallets to have the more expensive fallback, while
more professional operations can have the cheap one?

**Craig Raw**: No, I've got no issue with stateful SHRINCS.  I think it's good
that the largest UTXOs and the most institutionalized UTXOs -- and whether we
like it or not, that is part of our ecosystem now -- can use the best
quantum-resistant tech that we have.  The fact that I should not be doing it
doesn't mean that others can't do it.  I don't see any reason why it shouldn't
be in there and I'm glad it's there, because the reality is most of the
bitcoin or most of the kind of modern bitcoin, as much as I would prefer it to
be otherwise, is controlled by the custodians who would presumably be using
it.  So, yeah, no issues.

**Jarol Rodriguez**: There's always a tug of war, we want miners to make the
most amount of fees, and stateless might be great for that.  Using my wallet,
I don't necessarily want to pay massive fees, so I want stateful.  So, there's
always a tug of war there.  I don't think it's necessarily unfair.  Your
wallet will make whatever decision it makes, whether it chooses to do stateful
and save you fees there, or use stateless and you have to pay more fees, and
you choose what wallet you want to opt into.  So, yeah, I mean we'll see how
it plays out.  But I think you'll have the choice to decide between do you,
"Want to use the safest option"?  And I put that in quotes because I imagine
people will have a sense of stateless is safer because of the state tracking,
nothing can go wrong; or choosing stateful and saving on fees.  So, it'll be a
choice.

**Mark Erhardt**: Also, the interesting thing is you can choose at spending
time.  But also, thinking about the end users, I'm not sure it is a choice I
would surface to them if I were designing a wallet.

**Jarol Rodriguez**: Yeah, that's true.

**Mike Schmidt**: Murch, I guess back to Craig's point, his initial comments
earlier were like, it's hard to know the second- and third-order effects.  And
Murch, your question was like, "Hey, is it unfair for individuals if the big
companies end up getting the discount of the stateful route?"  And it's quite
possible, right, that maybe this blows over or isn't as bad or doesn't happen
as soon, etc, and it ends up that the big players, they don't buy into the
risk that is involved with stateful, but they do want to show to the world
that they're super-secure.  So, they're using the stateless paths all the
time, spending a ton of money on fees, more than they needed to, while plebs
are able to sit in potentially their smaller elliptic curve.  So, to Craig's
point earlier, it's kind of hard to know.  I can see either of those, right?

**Mark Erhardt**: Yeah, absolutely.  It's so hard to predict how it'll get
used.  Or, for example, when we are talking about tripwire, the option that if
someone shows that they have broken the discrete log problem for the new
curve, the P-521 curve, so they literally were able to derive the private key
from a public key that nobody knew anything except the public key about, this
is, in my opinion, basically someone showing the death certificate of an
elliptic curve.  Being able to then use that as a sign to migrate off of that
curve and having that built into the design for making the next migration
easier from the get-go would be super-useful, if elliptic curves in general
are impacted.  But if it's some minor thing that everybody was just blowing
out of proportion, we'll sure look silly for all the extra complexity, right?
But on the min-max model, what is the worst thing that can happen and how do
we make that outcome less worse, I'd rather everybody thinks I was silly than
us not having the fallback for disabling a dead curve, right?  But yeah,
there's implementation complexity also there, will it get used if it's
optional, or all these questions that we've been pondering for a week now in
the ecosystem, but also in our working group.  Wouldn't it be nice to know how
everything plays out in a year or two to inform our decision now?

**Mike Schmidt**: Anything else we should talk about here?  I mean there's a
million things to talk about of course on this, and we're doing so online,
but, Craig, did you have something?

**Mutatrum**: So, I just wanted to bring up something that I saw.  I think it
was roasbeef, the CTO of Lightning Labs, that brought it up, this idea of
increasing the field size on secp256k1.  So, Murch, I know you said P-521 is
more standard and has more library support and that's why you guys went for
it, but is there any realistic path towards just increasing the field size of
the current elliptic curve in Bitcoin and using something like that?

**Mark Erhardt**: Sorry, you mean make a new curve that also follows the
Koblitz approach with 521?

**Mutatrum**: Exactly.

**Mark Erhardt**: Yes, so that was a very popular suggestion, because people
feel that, "Oh, we've always used the Koblitz curve and there's the meme that
Satoshi picked, to not pick something that NIST was recommending".  So,
obviously I don't know whether Mike Hearn's email is actually an email that
Satoshi sent.  But assuming that Mike didn't have a few hours to spend on
writing fake emails from Satoshi, Satoshi's point actually, when asked why he
picked that curve, was there wasn't a lot of information on how to pick a
curve, so he just picked one.  So, the whole thing about picking it because it
was not NIST-recommended is a meme and not based on anything we know he has
ever written.  So, Koblitz curves specifically have more structure that allows
the GLV endomorphism, which allows for some optimizations in validation speed.
And one of the things that we're worried about is that the AI researchers that
found an issue may have found an exploit based on more structure in the curves
than previously thought was possible.  So, the assumption for elliptic curves
is that there is no exploitable structure that is better than it being a group
which is a mathematical construct.  And if that is the case, it leads to there
not being a better black-box attack than Pollard's rho, and there is a proof
for that.

So, if there is an attack that is better than square root of n, so a 256-bit
curve having an attack that is better than 128-bit security, it means that the
group model assumption doesn't hold.  And that would likely mean that this is
just the first crack, and people that find out how it was attacked would be
able to optimize it further, and maybe elliptic curve security would
deteriorate pretty quickly over the following years after it becomes known.
So, basically, so far it's impossible to attack below square root of n.  But
if it were cube root of n, which is a popular theory among people that think
what might have been found, it would basically deny one of the main
assumptions regarding elliptic curve cryptography.  So, yeah, we don't know if
the Koblitz structure might be especially attackable; we don't know if
co-factors are relevant; we don't know if it's just pairing curves that have
some issue; we just don't know any details.  And therefore, doing a new
Koblitz curve, it's easy to make a curve.  It's difficult to be sure that we
can be confident in the new curve.

So, using an off-the-shelf, popular, widely-used curve that has been around
for 30 years, 30 years ago I think it would be a lot harder to brute-force
curve design for very, very well-hidden back doors.  I mean, 30 years ago our
modems made beeping sounds!  So, I think it would just add more time to this.
I don't share the NSA concern and I'd rather use a standard curve than a
home-cooked design.

**Mike Schmidt**: Craig, I saw you unmute briefly as if you wanted to say
something earlier.  I don't know if you do.

**Craig Raw**: No, I actually just wanted to agree with what Murch was saying
earlier.  I didn't actually have anything to add beyond what I've said.

**Mike Schmidt**: Well, I suspect we will have our eyes, as Optech and
bitcoiners, on this and we will have further discussions.  And Murch, you are
a forced guest on every podcast now, which is wonderful.  So, we have you to
enlighten us on the week's events, so we appreciate that.

**Mark Erhardt**: Thanks.  I do have to drop in 25 minutes, so we should
probably get to some other items!

_Draft BIP for a local mining protocol_

**Mike Schmidt**: We'll get moving.  All right.  Let's jump to, "Draft BIP for
a local mining protocol".  I'll let you introduce the motivation here,
mutatrum, but maybe walk through what you're getting at.  What problem did you
hit mining at home, and what does what you've come out with here, this Stratum
Local that you posted about on Delving Bitcoin, do about it?

**Mutatrum**: Yeah, thanks.  So, I've been a maintainer on ESP-Miner, the
Bitaxe firmware, for quite a while already.  And I always wanted to do
basically two things: connect the miner directly to the node without any
middleware; and have the freedom to add in multiple payouts or add some
graffiti on the scriptSig.  And basically, all the existing protocols, Stratum
v1 (Sv1) is locked down.  Sv2 is a bit more open but is quite complex.  And I
started experimenting with basically adapting ckpool to allow multiple payouts
in the handshake, but that's all very messy.  And basically, started
experimenting further and further combining the two.  Initially, the idea was
to have a parallel to the Mining IPC built into the Bitcoin node, but that's
sort of a very far-fetched idea.  I think Sv2 tried it, but that got shot down
because it's too many dependencies, too many new moving parts.

So, I started looking at what is all the information needed to go from the
node to the miner and back, and started building up a new protocol as simple
as possible, and landed on basically the Stratum Local proposal I posted
about, what is it, two weeks ago on Delving.  And the idea there is that the
protocol is completely open.  So, all the freedom you have within consensus on
what you can put in a coinbase transaction, everything is open.  So, if you
want to have 5,000 payouts, that's fine.  If you want to put OP_RETURNs in
there, that should be fine.  What you vote on soft forks, that should be open.
In theory or in practice, nothing should be locked down from the server by
default.  And the opposite side of that is that if you want to, you can lock
it down.  So, that's one of the properties of the protocol.

Basically, the other aspect is that nothing for the rest is decided except the
shape of the protocol itself.  And the result is very simple, the total
protocol is six messages.  I've implemented it in several different, both on
server sides as well as in miner sides, clients and servers, and basically
every implementation is sort of 2,000 lines of code.  Now, that's not a very
good metric, but well, it's a very limited set of small code changes to add
this to a node or to a mining firmware.  Yeah, that's basically the long story
short.

**Mike Schmidt**: We don't have as much of an eagle eye on the mining
ecosystem as we do more on the software side of things.  So, I'm curious, what
has reception been in those circles to the idea?

**Mutatrum**: Well, it's very early days.  One notable reception was Eric with
Libbitcoin.  Basically, I posted it on December 1, and December 2, he had it
merged in and working in Libbitcoin.  That was cool!  For the rest, there's
PRs open on all kinds of different projects.  The protocol, I think the
initial design was fairly close to home.  After the Libbitcoin one, I had a
few back and forths and had some protocol changes, but after that, the
protocol has been stable.  The spec is still in, how to say it?  Yeah, it's
still in, there's some changes there.  So, I'll just see where it goes from
here, try to get more exposure in different firmwares, in different servers.
What's probably good to add is what Libbitcoin made possible.

So, one of the other aspects of the protocol is that if a job is sent to the
miner, that job is completely self-contained.  So, there is no extra
information needed for the miner to switch to that job.  That's in contrast at
least to Sv1; in Sv2, I'm not 100% sure.  But what this makes possible is that
you have a seamless transition to multiple upstreams.  So, in the reference
implementation, I added some example components, and one of the components is
a router, and you can connect to multiple upstreams.  And depending on the
policy you want in that router, it sends the job to the miner.  And as an
example, I've connected one router to Bitcoin Core, Libbitcoin and also
rbitcoin, the Rust implementation.  And the miner is just interleaved mining
from jobs coming from those three different nodes.  It was sort of like a
test, "Okay, is everything interoperable?"  It's going from Rust to C++ to C,
and that all works basically seamlessly.  The miner doesn't even know or care
where it's coming from.

So, stuff like that, because the protocol is so simple and open and
self-describing, is probably the good term, that gives a lot of possibilities.
For example, you can have a router that selects the job that has the highest
payout or the lowest latency, or basically anything is possible if you want
it.  And that's sort of like a corner of the Stratum ecosystem that doesn't
really exist yet.  So, that's a niche where I wanted to sit in, and this came
out of it.

**Mike Schmidt**: There's probably a segment of our audience that is up for
tinkering or does do tinkering like this, and I'm wondering where you would
point them to, like where can they get started?  Obviously, we have the
coverage in Optech and the Delving post.  Is that the best place to sort of
gateway drug this, or do you have a website that you would point people to and
provide feedback?

**Mutatrum**: Yeah, so the Delving post, that has links to the repository
reference implementation.  I think yesterday or today, I created a tracking
issue for all the external PRs and stuff.  So, that's basically your jumping
board if you want to start playing with it.  I'm quite limited in hardware, so
I only have Bitaxes at home, so that makes testing on actual hardware quite
tricky.  I mean, I can adapt the code for open-source firmware, but if I don't
have hardware, then it's sort of like a stab in the dark.  So, people with
other hardware and open-source firmwares, I would be happy to assist in
getting them up and running and to get feedback.

_RoundTable multisig coordination protocol announced_

**Mike Schmidt**: Awesome.  We appreciate your time.  Thanks for jumping on
with us, mutatrum.  And if you have other things to do, we understand.  We
appreciate you hanging on though.  Okay, we're jumping all around the
newsletter.  Now we're going to go back down to the client services segment.
We're going to talk about, "RoundTable multisig coordination protocol
announced".  Jarol, talk about RoundTable.  Listeners are probably familiar
with the idea of multisig and maybe even having a coordinator, but maybe you
can pick up there and describe, what's the problem that you ran into or that
you see the ecosystem running into, and then how did you solve it?

**Jarol Rodriguez**: Yeah, working with Cofund on the Bitcoin vaults, we do a
lot of research into vaults and the coordinator of the stacks, etc.  If you
have a multisig, you kind of have two routes around ending up at a spend.  You
either have the PSBTs and you email them around, or you use a USB stick and
you pass that around and do it on your computer, or you have a coordinator
that's essentially like a server, so like, a company runs a server.  Liana has
their Liana Connect.  They run a server and then they act as a coordinator,
and they'll transport the PSBTs in their walled garden for the wallets to
coordinate.  We wanted to sort of move away from that, not need to have a
central garden.  The real research question here was, how can any wallet have
this native communication layer to pass around the PSBTs, encrypted, not need
a central server, not need an email around the PSBTs, and Nostr was a really
good platform for it for several reasons.  One, it's Bitcoin-style keys.  So,
you can get to an identity from a Bitcoin wallet quite easily through
different methods.  It persists data.  There's a lot of NIPs to do encrypted
data, and it's standardized.  All the public relays already support these
NIPs, so there's no special relays need to be deployed.  There already exists
that infrastructure.

So, I set out to build out this protocol.  It allows wallets to opt in right
into this sort of coordination stack.  You essentially enable the RoundTable
SDK.  Imagine it's like a narrow interface between your wallet, so your wallet
stays independent, but you implement like a narrow interface to receive events
from RoundTable and to be able to transport it.  You post things on a table.
I call it a table, but it's sort of this persistent place on Nostr where you
can post and receive Bitcoin artifacts from, like signed PSBTs.  You get this
table identity and the multisig through the formation protocol.  So, if you
think about how you already create a multisig, think about XYZ wallet, you
have a template, you put in the public keys.  You essentially still have that
UX, but it's done encrypted over Nostr, and you do like an ECDH exchange to
get a table key.  And that gives it its end-to-end encryption between wallets.
So, now, you have this table, you have the multisig, your wallet only makes an
outbound connection to the Nostr relay and subscribes to events from this
table.  So, the wallets aren't connecting to each other or anything fancy like
that.  You're only subscribing to events you'll receive from the relays you
agreed to.  And doing this, you basically get central-coordinator-style UX
without any central coordinator.

So, all of the wallets are a local coordinator.  They retrieve these events,
rebuild everything locally, and then just transport it through Nostr and
encrypt it.  We have a reference wallet at roundtable.getcofund.com.  Today,
we are also testing out this SDK.  I put it into Liana, I put it into Sparrow,
and also our vault at Cofund.  And we formed the wallet with Cofund, Liana,
Sparrow, and we did a spend on mainnet, coordinating this over Nostr.  So,
we're testing out this SDK and the wallet isolation layer.  We would like it
to sort of become a standard.  That'll be a group project.  It needs a lot of
review.  There's a Delving post for it, so welcome any feedback on the GitHub
and on Delving for this.

**Mike Schmidt**: Really cool.  What's the reception been outside of the group
that's been sort of prototyping this and working on it?  I know it's been a
short period of time, maybe you haven't gotten any yet.

**Jarol Rodriguez**: Yeah, I've gotten some feedback from people who have
made, let's say, other services where you get a signing room.  And so, of
course, this is a much better UX than sort of creating a one-time signing
room.  So, a lot of good feedback there, a lot of welcome reception on this.
Some feedback is on making it more private, OHTTP relay to connect to the
relay, stuff like that.  But still gathering feedback from people.

**Mike Schmidt**: It's cool to see this.  I remember when Nostr was first
bubbling up in the Bitcoin ecosystem, and the idea that you could have, I
forget what they call it, like, message types, or whatever, that were of
different types made a lot of sense to me for Bitcoin-y stuff or the coinjoin
coordination, payjoin stuff, whatever, that maybe that could be a home for
that.  So, you guys have done this here with multisig coordination, which is
great to see.

**Jarol Rodriguez**: Yeah.  And Marmot and White Noise, they've kind of shown
you can do that end-to-end encryption communication at scale on Nostr over
public relays.  And RoundTable does that for your wallet and for coordination.

**Mike Schmidt**: Where would you point people to who are curious to play
around with this?

**Jarol Rodriguez**: Yeah, check out the GitHub at cofund-org/roundtable.  You
can get to there by going to the link, roundtable.getcofund.com.  And then, of
course, you go to Delving, look up RoundTable and there'll be one post there
that I've got to do some follow-up comments on.

**Mike Schmidt**: Awesome.  Jarol, thanks for joining us.  We appreciate you
hanging on for over an hour to get to talk about your item.  Cool project.

**Jarol Rodriguez**: Thank you.

_Draft BIP for signing device messages_

**Mike Schmidt**: Cheers.  Okay, we're going to hop back to the News section
for our last news item, which we sort of punted on, because we were hoping
Pyth could make it, but he cannot.  So, I do have some notes here, so I'll
take a crack at it.  Gustavo, Murch, feel free to jump in and correct me or
augment what I'm saying.  This item, "Draft BIP for signing device messages",
this is from Pyth, as I mentioned, from Wizardsardine.  That's the group that
works on the Liana wallet.  He posted to the Bitcoin-Dev mailing list.  This
is a draft BIP with number BIP377.  And the idea behind this BIP is to
standardize on one binary format for the messages that go between your wallet
software and a hardware signing device.  And what problem is he trying to
solve here?  Well, the PSBT carries the transaction and that's the standard
format for passing around an unsigned or partially signed transaction.  But
there's a little bit more back and forth that goes around with this.  There's
getting xpubs off the device, registering a descriptor, checking an address
against the device's screen, getting signatures back.  And according to Pyth,
today's formats that are available don't cover things like miniscript, BIP388
wallet policies, MuSig2 or silent payments.  And so, this BIP essentially
gives all those messages some single encoding to be able to use those
messages, to pass those messages around.  I'll pause there.  Murch, did you
get a chance to look at this one, or Gustavo?

**Mark Erhardt**: Yeah, I think I had looked at it about a month ago.  I think
this basically echoes what Craig said about his BIP proposal.  We are looking
at something that a lot of different wallet softwares are doing, that a lot of
different hardware wallet or hardware signer manufacturers are thinking about,
and everybody has a solution for this.  They are basically designing the same
thing.  So, someone writing up some best practices and also collecting the
feedback from everyone to converge on one way of doing it shouldn't be that
controversial.  It would probably get adopted, maybe not immediately because
people already have other solutions, but in the near term, a few years or so.
Eventually, everybody would be like, "Oh, we're putting out a new firmware
version and let's do it like the standard", then it's plug and play with every
wallet and it's plug and play with every hardware signer.  And, yeah, it
strikes me as the sort of thing where if someone just writes up one good
enough idea, everybody's going to start using it, and that's the best kind of
standard.  Well, I haven't thought about whether it's the best kind of
standard; it's a good kind of standard!

**Mike Schmidt**: Yeah, it's too bad we couldn't have Pyth on to talk about
this at the time that Craig was around, because Craig was actually a reviewer
of this discussion and provided some feedback.  Yeah, Craig reviewed it.  He
objected to the first motivation line, but he also said that he does agree
that that BIP covers some real gaps.  So, I think Pyth reworked the
motivation.  But I guess I'm just paraphrasing both of them here.  Gustavo or
Murch, anything else you think we could shim in on this?

**Mark Erhardt**: I'm sure Pyth would love more feedback from other people
that have implemented some sort of communication protocol between hardware
signers and their software.  And yeah, so I'm looking at the people that
maintain multisig setups or provide services that are based on it, or wallet
developers that integrate with multiple different hardware signers, or people
that write firmware for hardware signers.  I think that's the audience.
Here's something that you guys could look at.

**Mike Schmidt**: All right, good call to action to wrap it up.  I'm going to
jump back down.  Changes to services and client software.  Murch, are you
hanging on for a minute or are you dropping?  Four minutes, four minutes,
everybody!  All right, let's see if we can finish up this newsletter in four
minutes.

**Mark Erhardt**: That seems ambitious!

**Mike Schmidt**: Yeah, just announce the titles of everything and then we're
done.  "Ledger Bitcoin app 2.6.0 adding BIP322 message signing".

**Mark Erhardt**: Sorry, if you want to do any Bitcoin Stack Exchange or
Bitcoin Core or BIP stuff, that might make sense.  I'll probably not have
anything to say about anything else.

_Should a miniscript inheritance policy use a relative or absolute timelock?_

**Mike Schmidt**: Okay, yeah, we can do these after you drop.  There are, I
think, was it three Stack Exchange that I found last week?  Okay, "Should a
miniscript inheritance policy use a relative or absolute timelock?"  Murch,
go.

**Mark Erhardt**: Obviously, a relative, because if you have an absolute
timelock, you'd have to make a new descriptor each time that timelock is
approached.  So, the idea here is you want to bequeath your bitcoin in case
something happens to you.  So, you set up your wallet in a way that you can
use the keypath with P2TR, for example, or in the future, P2MR version; you
have a high-level leaf, like low-depth leaf that you can easily spend from;
and then, there's a fallback path that your heirs share in some way and it
becomes active, say, a year after your UTXO was created.  So, making that
relative means if the year approaches for any UTXOs, you spend those UTXOs and
they're locked for another year.  If it's an absolute timelock, you have to
create a new descriptor each time at the timeout.

_Shamir seed backup: SLIP39 (Trezor) vs splitting a BIP39 seed into encrypted shares?_

**Mike Schmidt**: Next question, "Shamir seed backup: SLIP39 (Trezor) vs
splitting a BIP39 seed into encrypted shares?"  You got that one off the top
of your head too, Murch?

**Mark Erhardt**: I don't have an opinion on that, sorry.

**Mike Schmidt**: Okay.  Well, the person answering this pointed out that
SLIP39 is a standard, it has different implementations, and obviously any
custom scheme would depend on whatever tool created it.  But then, the plain
Shamir secret sharing of a BIP39 would return a different seed without error
if you had, like, a wrong share, I think, was the main thing to point out
there, whereas the SLIP39 has identifier, threshold, index and importantly, a
checksum, so that you can detect the errors before those shares are combined.

**Mark Erhardt**: I agree.  If there's a standard and instructions how to do
it properly that's been written up, that's probably at least something you
should look at before you roll your own scheme, especially for wallet backups;
I would always try to.  That's my alarm!

_Is it possible to only accept incoming connections from full nodes?_

**Mike Schmidt**: Okay, you want to do the last one real quick, "Is it
possible to only accept incoming connections from full nodes?"  This is in the
Bitcoin Core context.  So, can I only accept incoming connections?

**Mark Erhardt**: Not via configuration options that are implemented.  I think
it would probably be not that difficult to have a few lines that look at your
peers and disconnects the ones you don't want.  So, if you're comfortable with
editing Bitcoin Core and adding a couple of lines to add special behavior,
compiling it yourself, that's probably how you would need to go about it,
yeah.

**Mike Schmidt**: Okay.  Murch, we appreciate you hanging on.  We understand
if you have other things to do, you're free to drop this time!

**Mark Erhardt**: Bye-bye!

_Ledger Bitcoin app 2.6.0 adds BIP322 message signing_

**Mike Schmidt**: Okay I've got to scroll my notes back to where we were.
Okay, "Ledger Bitcoin app 2.6.0 adding BIP322 message signing", for real this
time.  Yeah, so BIP322, as a reminder, is that standardized way to sign
messages with any sort of Bitcoin address, so that you can prove that you can
control it or sign for it in some way.  And that can just be interesting proof
offline, it could be proof of reserves, things like that, that people have
used this historically for.  So, the Ledger app now supports that, including
for proof of reserves.  As part of this release, it also changes its MuSig2
signing so that nonces can be generated before the transaction is known.
Heads up, not in the newsletter, 2.6.0 is also the version that closes
Ledger's taproot signing bug.  I do believe that that happened after we
published on Friday, so that was not included.

Yeah, so Ledger disclosed the taproot signing bug last week.  Perhaps this
will be a news item in our regular newsletter, come January.  But if you are
using Ledger and signing many times, I think it's in the ballpark of 49 or 50
times, there is some leakage of information that can lead to loss of funds,
and has happened, last I saw, to the tune of 11 or 12 bitcoin.  And I think
that this is common in, I don't know exactly which of the NFT schemes on
Bitcoin that there's this common signing, and so disproportionately those
users have been affected.  But I think if you are using Ledger and you've
transacted a decent volume, you should look into this just to see if you are
affected.  There is a Ledger technical report which was put out today, and
then there's also a support advisory that they have on their website.
Gustavo, I don't know if you've been following this at all.

**Gustavo Flores Echaiz**: Yeah, totally.  So, it requires people to reuse
addresses.  This is why it's so important to never reuse an address, because
it requires you to produce multiple signatures for the same address and leave
coins behind, and those coins are the ones that are vulnerable.  And it's a
failure in the implementation of the nonce generation, when producing a
signature using this schnorr type of signatures.  The implementation is
different from traditional ECDSA signing.  So, the Ledger team made a mistake
when producing the nonces.  So, every signature sort of leaks some private
material that over a period of, let's say, 50 signatures, it accumulates
enough to produce a valid signature that would then allow an attacker to steal
the coins.  So, anybody that has reused a taproot address should move their
coins into a new address.  And everybody that uses Ledger's Bitcoin app should
update to the latest version to avoid this vulnerability.

**Mike Schmidt**: Yeah, exactly.  There was just, I think it was the lowest 6
bits were always the same, something like this.  So, every signature leaked a
little bit about the private key.  And so, once you accumulated enough
signatures from that same address, as Gustavo mentioned, then an attacker
could recover the key.  Yeah, and this is just all data available on the
blockchain.  This isn't some other attack.  So, yes, upgrade and then move
funds, is the recommendation.  Great.

_Passport Core firmware 2.4.0 adds miniscript support_

Next piece of software, Passport Core firmware 2.4.0 adding miniscript
support.  This is a signing device.  I don't recall if we've covered Passport
Core specifically on the show before, but yeah, they're a hardware signing
device.  With the version 2.4.0, you can now actually register a segwit
miniscript wallet policy, including the one similar, or I guess the same one,
that Liana uses, we mentioned earlier from the Wizardsardine folks.  And it'll
actually show you the spending path in sort of plain language, so you can
actually review on the device what you're agreeing to in terms of that policy.
An additional change in this version is that it adds the BIP322 message
signing specifically for taproot addresses.  And was there anything else?
Let's see.  Oh, from the release notes, it says it covers Liana-style single
key, multisig and inheritance wallets.  Wallet policies are included in the
device-encrypted backups.  So, a couple of little bits of details there.
Anything to add, Gustavo?  Good.

_Floresta 0.10.0 adds SwiftSync_

"Floresta 0.10.0 adds SwiftSync".  I think we've talked about Floresta before,
but it's a node built on Utreexo.  So, this will let your node validate
without storing the entire UTXO set.  It keeps this cool, small, cryptographic
summary instead.  I believe it's called an accumulator.  And in this release,
they add SwiftSync.  This was an idea from Ruben Somsen maybe last year at
some point, which you have sort of this hints file and it speeds up IBD in a
traditional sense.  And I think they're using it here for Utreexo as well,
which will speed up Utreexo/Floresta's initial sync as well.  Essentially, the
hints file sort of gives, for each output created during the sync, whether
that output is still unspent at the end or not.  And so, I guess, it can help
with read/writes then, what to keep and what to not.  We talked a little bit
more about that hints file in Floresta and Utreexo in Newsletter and
Podcast #423.  And a couple of other things, besides the SwiftSync, in this
release for Floresta is, it adds support for connecting to onion addresses; it
enables JSON RPC authentication by default; and it adds validation checks,
including enforcement of BIP68's relative timelocks.  You don't need the hints
file.  The node will fall back to normal sync if you don't have that.  And,
yeah, I think that's it.

_Exnode announced_

"Exnode announced".  This is the last one for our client and services section.
This is Bruno Garcia's Exnode, which is, "An experimental full node".  He gets
into why he wrote this with Elixir, which I won't get into.  It may be more
interesting for this audience that it's built against libbitcoinkernel from
Bitcoin Core out of the v32.1 release.  And so, you have this sort of
walled-off kernel logic and Bruno's building this Exnode with Elixir on top of
that, so the validation code is packaged up.  And I guess this is one of the
use cases for the libbitcoinkernel.  Bruno freely describes it as, "Mostly
AI-generated and not production-ready".  He just wants to experiment and
validate different architectural decisions, which is the motivation for this.
He says it's about 40,000 lines of Elixir and 1,500 lines of C.  Yeah, pretty
cool to see people doing this.  I know Antoine Riard has Backbone, which is
doing something similar, not in Elixir, but building a full node using
libbitcoinkernel, which is pretty cool that people are playing with this.
We'll see what catches on in the community and gets more of a production-ready
status, but I think it's cool to see people experimenting.

And that wraps up the news and the Q&A from the Stack Exchange and the client
and services segment, I think, although it jumped so out of order, I may have
lost myself.  But Gustavo, if I'm right, I think we can move to the Releases
and release candidates section?

_LDK v0.2.9_

**Gustavo Flores Echaiz**: Perfect.  Yeah, I think so, I'm pretty sure we
covered everything.  So, this week, we actually have a very packed Release and
release candidate section.  We have two releases from LDK: v0.2.9 and version
0.3 for the fifth RC of that series.  So, first, let's start with the LDK
v0.2.9.  This is a security release that was shipped last week for LDK.  So,
once again, it has found out about two different scenarios where there could
be a fund theft from an attacker, and there's also other DoS attacks and ways
a peer could bypass HTLC (Hash Time Locked Contract) limits.  So, definitely
users are recommended to upgrade as soon as possible to avoid all these
vulnerabilities.  So, the two that are potential for theft, one is related to
nodes that accept splices initiated by peers, and we're going to cover that
one in the Notable code section.

But first, let's talk about the one that hasn't been merged as an individual
PR, but it is present in this release.  So, this is a situation where a peer
that broadcast a revoked commitment transaction could then confirm one of its
HTLC timeout transactions by spending the HTLC with the payment preimage
instead of through the timeout path.  So, what does this mean?  Generally, a
peer would wait for the timeout for the HTLC CLTV to expire, before claiming
the HTLC.  This basically proves that the other peer cannot claim the HTLC.
However, you could always try to claim it through the preimage path, right?
So, both the receiver and the sender could claim it via the preimage path.  Of
course, the receiver always has the preimage, and the sender would only claim
it if the receiver had sent him the preimage, as in the regular Lightning
Protocol.  The problem here wasn't that the receiver used the preimage path.

The problem was that LDK simply was not expecting for the peer in the revoked
scenario to claim it like that.  So, it meant that LDK never replied with the
penalty transaction, because it simply wasn't expecting the peer to react this
way.  So, that means the peer keeps the value of the HTLCs it had offered.
And I want to be precise here, that when the peer broadcast the transaction
with the payment preimage path, that money remains timelocked.  So, LDK could
have reacted with the penalty transaction, it just didn't because it wasn't
expecting the user to use that specific spending path.

Now, I'm going to walk through the other scenario in more detail.  But yeah,
that's, let's say, the main one.  And the release also stops a peer from
burning channel value to fees on nodes using LDK's alpha async signing
feature, and also fixes several other DoS bugs that I said that we're going to
cover in a bit.

**Mike Schmidt**: Wow, it's rough out there.  Kudos to everybody burning the
midnight oil fixing these things.

_Eclair v0.14.9_

**Gustavo Flores Echaiz**: Yeah.  Well, the next one also has a vulnerability,
Eclair v0.14.9.  This is a security release, once again.  Users and operators
are recommended to upgrade as soon as possible.  So, this is a vulnerability
that allows a malicious channel peer to steal the value of pending HTLCs.  So,
this happens when the peer sends a shutdown message, so he's trying to
initiate a cooperative close, and Eclair has unsigned outgoing HTLCs.  The
peer sends that message, disconnects and reconnects right away.  Eclair will
fail the HTLCs back to the upstream peer, so not to the same peer, and will
trigger a force close, but it will fail to save the peer's revocation key for
the previous commitment.  So, now the initial peer which sent the shutdown
message and forced Eclair to trigger a force close, because of the HTLCs that
were unsigned there, Eclair will fail back those HTLCs to this upstream peer,
thinking that it has saved the revocation key so the peer could not cheat and
claim back those HTLCs, because the state has moved and Eclair is supposed to
have that revocation key.  However, this sequence of events makes Eclair not
save the revocation key, which means the downstream peer can simply broadcast
a revoked commitment state and Eclair simply doesn't reply.  So, Eclair cannot
penalize the peer for recovering the funds, and it loses both the HTLCs on one
side and the other.

This release also includes a BOLT12 fix we're going to describe below, and
multiple other bugs that can let a peer stop the node, force close a channel,
or prevent the node from restarting.

**Mike Schmidt**: I like how each one of those ones that you slip in at the
end would have been its own big thing that we talk about earlier in the year
or last year, and now they're just like, "Well, also, there's all these other
things".

_BTCPay Server 2.5.0_

**Gustavo Flores Echaiz**: A few weeks ago only!  Yeah, the size of these
vulnerabilities seems to actually be growing and it becomes harder to decide
which ones are the most important ones.  So, the next item is from the BTCPay
Server v2.5.0.  This is a new release.  The main change here is that it
removes payjoin support.  So, BTCPay Server had implemented payjoin v1, and
now support is removed.  We have an item on that specifically later.  Also, it
now requires at least one conf before settling an invoice paid onchain, even
if a user had decided on a setting that he was accepting unconfirmed payments.
BTCPay Server has now fully removed that optionality for the users.  Also, it
removes multiple cloud storage file backends, so operators using them must
move to local storage.  This is for, let's say, images or different content
related to your store.  You were previously given the option to upload it to a
cloud instance, and now you're forced to do it locally.  It's a simpler
out-of-the-box setup, but it also reduces the security surface and
maintenance.  That's probably one of the motivations of that change.

There's also multiple new settings to API keys in this new release.  So, for
example, you now have optional expiration dates, even path restrictions for
API keys, and API endpoints for installing and managing plugins.  So, that
that is probably like the most substantial new addition in this release,
because the other ones are more like security limitations or features being
removed, like payjoin v1.  An interesting thing about this release is that it
reports that 181 security advisory reports were closed since the previous
release, and also the BTCPay Server thanks the Anthropic open-source software
scanner program, because they've run the BTCPay Server in a designated and
isolated cloud instance, where they run multiple security tests and try to
find vulnerabilities in BTCPay Server in an isolated environment.  That's how
many of these bugs were found.

**Mike Schmidt**: Yeah, so I'll plug that for folks who also want in on that
scanning action.  It's on GitHub.  You go to Anthropic's GitHub, which is
actually "Anthropics" (with an s), and then there's an oss-scanner.  You can
open up a PR for your project, and I don't know exactly what the criteria is.
I think you have to be a maintainer and you have to agree to some things, or
whatnot.  But I think they'll accept you into the program, including projects
like BTCPay Server, and then they will run some of their scanning
infrastructure against your project and then disclose according to your
security file.  So, if you're listening and you want in on the action, go
check that out and see if you can get in.

_LDK v0.3-rc5_

**Gustavo Flores Echaiz**: Great stuff.  Now, we have two RCs.  The first one,
LDK v0.3-rc5.  So, we've been covering all of these RCs in all the
newsletters.  So, if anybody is interested in testing this one, it still
requires attention.  So, it fixes two problems that stopped some nodes
upgraded from v0.2 from starting.  It was affecting nodes that had a splice
waiting for signatures.  So, if you were in that specific state, you would
have had a hard time upgrading.  But now, you won't.  And the other affected
nodes, whose channel monitors held a queued HTLC failure written by either
v0.2.7 or v0.2.8.  So, very specific scenarios that have blocked the user from
upgrading are now fixed.

_Core Lightning 26.12rc4_

And the final release candidate item comes from Core Lightning 26.12rc4, which
by the way, I just noticed that this morning, finally, we got the official
release.  So, the RC item is a bit outdated because the full release is now
out, and we will probably cover that next week.  However, I'm still going to
mention what it included.  It fixed a regression included in Core Lightning
(CLN) 26.06.10, which occurred when after dropping an oversized gossip message
from a peer, the node stopped reading further messages from that peer
altogether.  So, that was clearly an issue and the connection then timed out
and was reestablished in a loop.  A user even reported that happening 13 times
per hour.  So, his node simply would drop connections and reestablish them
many times an hour.  That has now been fixed.  The RC also fixes fetchbip353
lookups of BIP353 payment instructions for domains whose DNSSEC configuration
is in the middle of changing signing algorithms.  That's particularly
important right now when there's so many internet upgrades being made because
of different risk considerations around signing algorithms.  That is relevant
to that discussion.

_Bitcoin Core #36506_

So, we start with the Notable code and documentation changes.  We have two
items from the Bitcoin Core repo.  The first one combines two PRs, #36506
and #36328.  Both of these fix several cases where one-parent-one-child (1p1c)
relay could stop propagating a CPFP fee bump.  So, there's multiple different
edge cases here, I don't want to go into too much detail.  It was really hard
to grasp at first, but they follow this order.  So, the first one is one where
the node assigned an orphan child's retry to one specific node that announced
it.  For example, I have two nodes that announced to me the same child.  I
will assign to a specific peer the retry of that orphan child.  However, if
that peer disconnects, I would have never retried that child, even though
another peer had already broadcasted that same child to me.  So, now the fix
is to not link the retry of that child to one specific peer because, for
example, if he disconnects, I would have stopped retrying.  Instead, the fix
is to now retry it with the second peer that also broadcasted that same
transaction.

There's two edge cases that look alike.  The second one and the third one
basically happen when I already have a parent in the mempool, and an attacker
or another peer sends me the same copy of the parent transaction, but with its
witness stripped.  Then, I would mark the txid as rejected.  However, both
transactions share the same txid; they have a different wtxid.  But Bitcoin
Core was tracking them via their txid.  So, it means that if the parent that I
already have in my mempool leaves the mempool because, for example, it just
gets evicted via a rule of the mempool, then I cannot redownload it, because
it will appear in my list of transactions that were rejected from my mempool,
or not accepted the first time.  So, that's a confusion that can happen if we
only mark them via their txid.  The fix is to look up the wtxid.  And the same
thing happened in reverse.  So, if the parent wasn't in the mempool yet,
receiving a witness-stripped copy could cancel the node's pending request to
fetch the real parent.

The fourth scenario requires a failed feerate check that discards a child.
So, for example there's a 1p1c package that fails the feerate check.  The node
threw away the child, even though another parent would have sufficed to pass
the check.  So, the right behavior shouldn't be to throw away the child, but
allow a peer to send a parent that, together with the child, doesn't fail the
feerate check.  And the final item, which is part of the second PR, is an
immediate mempool eviction.  So, if a package was accepted and then
immediately evicted because the mempool was full, not because something was
wrong with the package, the node wouldn't reconsider it, even if the child had
a higher feerate, until the next block.  So, the fix is to allow reconsidering
before the next block, because the child now has a higher feerate.

**Mike Schmidt**: Yeah, if I'm understanding correctly, the first PR that
fixed those scenarios that you mentioned, it sounds like it could be caused
deliberately by a peer as well.  So, it's not just necessarily like edge cases
in normal operation, but potentially a peer could contrive something in this
scenario.  So, obviously, that can lead to issues.

**Gustavo Flores Echaiz**: 100%.  I, as a malicious peer, can just grab a
transaction, remove its witness, broadcast it to you, and you would get
confused between the correct version with the witness and the wrong version
with the witness stripped.  So, yeah, some of these scenarios can happen by
accident, others can happen via a specific malicious peer.

_Bitcoin Core #36948_

So, now we jump into the next item, #36948.  So, this is a bug that was
affecting Bitcoin Core v32.1 when you are using assumeUTXO, you're running a
pruned node, and you also have either the -blockfilterindex or the
-coinstatsindex option enabled.  So, it requires all of these conditions.  So,
we covered in Newsletter #414 that there was a new check to ensure that the
indexes never persist state ahead of the UTXO set.  And that rule that was
added is that an index saves its progress only up to the chainstate's last
flush.  So, an index can never be ahead of what the chainstate has saved to
disk.  However, the problem was that when introducing that rule, there was
another rule beforehand that the index skipped saving whenever the reported
block was not yet on the index chain.  So, you can kind of see how those two
rules contradict, because the first rule is saying, "Never get ahead of the
other one", while the other rule is saying, "Don't save if the chainstate is
ahead of you", so one is saying the opposite of the other.

So, this meant that if the chainstate flushes with, let's say, block 900,000
but the index is only at two blocks beforehand, the index is not going to save
its state to the disk, which means that it never saves its state to the disk.
But because the node is pruned, it deletes all blocks.  So, now when, let's
say, restarting, specifically when assumeUTXO background validation finished,
the index restarted from its saved progress, but it had never advanced its
saved state on disk, so the node stopped with a fatal error.  The fix is to
remove the older check.  It doesn't make sense to require the index to have
the latest block of the chainstate to save to disk.  The index should freely
save to disk, even if it's behind the chainstate.

_Bitcoin Core #35433_

The next item from the Bitcoin Core repo again, #35433.  This is a clean-up PR
that deprecates the replaceable argument of ten wallet and raw transaction
RPCs, such as createrawtransaction, createpsbt, send, so everything that you
use to send a transaction.  Of course, we know why that is the case, because
since v28.0, full-RBF has become the default in Bitcoin Core.  So, this
argument simply has no more effect in the era of full-RBF.  It was only useful
before that, when the RBF signal was opt-in.  And we've covered in a previous
Newsletter #407 how other fields that had the same effect had become
deprecated.

_Eclair #3452_

The next item, Eclair #3452.  So, this is the one that I was mentioning about
BOLT12 in the Release section, when covering the release item of Eclair.  The
problem here is that an offer can let the payer buy several units of an item,
and the payer's invoice request states how many.  There were two problems
here.  First, I could request zero items and that obviously didn't make sense,
right?  And the BOLT12 rules explicitly require rejecting a quantity of zero.
So, that was just an implementation mistake on Eclair's part.  The other and
the bigger issue here was that the payer could request an extremely high
amount of units.  And when Eclair computed the invoice amount by multiplying
the price per unit by that quantity, it wouldn't check for overflow.  So, if I
was requesting, I don't know, trillions of quantities of your product, it
could overflow the invoice amount value.  So, Eclair could ask me to pay an
invoice for very little amounts.  And the merchant's software attached to
Eclair could see that the invoice was paid and maybe would try to deliver me a
quantity that was so high, it didn't make sense.  So, it means that Eclair
could potentially lose nearly all of its value of the delivered products,
let's say, in a digital product scenario; the digital product could just be
automatically delivered without realizing that the value had overflowed.

So, the fix here is for Eclair to reject such invoice requests, and also
reject the quantity of zero.  And also, I want to clarify that Eclair's
createoffer RPC cannot create offers that allow a quantity.  So, this was
exclusively an issue with the offers created by Eclair plugins.

_LDK #5803_

The next item, LDK #5803.  So, this is the other fund theft loss scenario of
the vulnerability of LDK.  So, this is a vulnerability that allows a malicious
splicing peer to steal the value of pending HTLCs.  Give me just one second.
I'm going to pull up notes specific to this one, because it's a bit complex.
Okay, so during a splice negotiation, LDK sends its signature for the new
commitment transaction before its ChannelMonitor, which is the component that
watches the chain and penalizes revoked commitments, has actually recorded
that commitment.  Previously, if the peer aborted the splice right after, LDK
forgot the negotiation, but the peer still held onto that signature.  So, then
the issue was that the peer could renegotiate the exact same splice
transaction, get it confirmed onchain, and it would broadcast the revoked
commitment from the first splicing attempt.  But LDK didn't ever record that
commitment because, like I mentioned earlier, the signature was sent before
the ChannelMonitor recorded the transaction, which means that later, even if
the commitment was revoked, the peer had renegotiated the same splice
transaction and would broadcast that old, revoked commitment.  And LDK,
because it didn't save it, would be unable to react, because it didn't have
the HTLC data saved for that commitment.

So, now the fix is for LDK to refuse renegotiating a splice transaction that
it has already signed for.  And this attack might seem familiar, because in
the last Newsletter #434, we covered exactly the same type of attack in a
different type of a transaction, but the same type of attack for the Eclair
repo.  So, now we are seeing how it could also be exploited in the LDK repo.
So, the fix, like I said, is for LDK to refuse renegotiating a splice
transaction that it had already signed for in an abandoned negotiation.  And
this only affects nodes that accept splices initiated by peers, which is
disabled by default.  So, most LDK nodes shouldn't be vulnerable to this
attack.

_LDK #5800 and #5801_

The next item combines two different PRs, #5800 and #5801.  So, once again,
this is something I mentioned earlier in the Release section.  These are two
ways a channel peer could bypass limits on the HTLCs it sends to LDK.  So, the
first one involves bypassing the limits on the number and total value of
incoming HTLCs.  Why?  Because it did not count HTLCs that LDK had removed,
but the peer had never acknowledged the removal.  By withholding that
acknowledgment, the peer could then add HTLCs beyond both limits.  So, for the
HTLC to be fully removed, both peers have to acknowledge it.  And in this
case, only LDK did, and assumed it had been removed, so it stopped counting it
in its limit, but the peer withheld that acknowledgement.

The second PR fixes the check that the channel opener can afford each new
HTLC.  So, if the opener raises the feerate and signs a commitment at the new
rate, the problem here, I don't know why, LDK kept checking new HTLCs at the
old rate until the opener acknowledged an earlier commitment with
revoke_and_ack.  So, by delaying that acknowledgement, the opener could add
HTLCs that left too little of its balance to pay the higher fees.  So, because
LDK is still thinking we're using the old fees, it is not applying the new fee
requirements for the channel reserve requirements.  So, it's simply that is
also another limit that gets bypassed.  But now, that has all been fixed.

_LDK #5788, #5787, #5786, #5784, and #5782_

The next item combines five different PRs, #5788, #5787, #5786, #5784,
and #5782.  These are multiple ways a channel peer could leave an LDK node
unable to restart.  So, when we were discussing earlier on about DoS fixes
included in this release, these are the different attacks we were talking
about.  So, I'm not going to go into detail, but the five cases kind of break
down like this.  The first one is a channel ID collision, which is an attack
that we've seen before actually in LDK.  So, this is not the first time
channel ID collisions are exploited in LDK.  So, if a peer opens a new channel
using the same channel ID as an old channel LDK had already closed and
archived, even without funding it, on restart, LDK mistakes the new channel
for the archived one and fails to load.  It simply gets confused because both
channels have the same channel ID, and it just fails to load forever.

The second case is a peer withheld a commitment_signed message it owes during
the splice until the node restarts.  After the restart, LDK goes ahead with
the splice and saves an HTLC without recording where that HTLC came from,
leaving corrupted state that breaks future restarts.  And then, the other
ones, I didn't cover them in detail, because they require very specific cases,
such as two asynchronous persistence bugs using LDK's asynchronous
persistence, which is still in beta, so it would only affect those users.  And
also, the fourth scenario requires a miner to confirm a non-standard
transaction.  So, once again, an unlikely scenario.

_LND #11713_

The next item, now we jump into the LND repo, so #11713, combined with five
other PRs that I'm not going to mention by number here, because we're starting
to just get lost on the numbers.  The point is that LND release builds now can
receive BOLT12 offer payments.  So, we've been covering for a while the
advancement towards full support of BOLT12 in LND, and this is a big
achievement.  So, earlier work could create offers and answer invoice requests
only in development builds, and LND could not settle the resulting payments.
But now, LND answers an invoice request without storing anything: the data
needed to settle the payment travels, inside the blinded path of course, and
the invoice is written to the database when the payment completes.  This is
disabled by default, of course, because it's still experimental, and also
because LND lacks a per-peer limit on invoice requests.  And it also requires
LND's new SQL database backend.  However, release builds still cannot pay
offers.  So, you can now receive offers in this specific type of build and
with the specific settings, but you still cannot pay offers.

_BTCPay Server #7899_

The next three items, first is from the BTCPay Server repo, and the last two
from the BIPs repository.  So, BTCPay Server #7899.  This is the one that I
was mentioning earlier in the Release section.  So, support for sending and
receiving payjoin payments v1 using BIP78 has been removed.  BTCPay Server
added this in 2020, so it's been six years.  The problem here was that there
was an issue that could lead to duplicate payments.  A customer who believed
the payment had failed could pay again, and the original transaction would
still get broadcasted later.  So, the author judged that a safe fix was too
complex to maintain, and also noted that many wallets have moved to payjoin
v2.  So, it was decided to remove support for it, instead of trying to
maintain a complex fix, and also because the industry has moved to the v2,
which is safer and not simpler to implement, but there's no requirement for,
like, a third-party server.

**Mike Schmidt**: Is there indication that they're going to support the async
in BIP77?

**Gustavo Flores Echaiz**: That's a great question.  There's no indication.
It could be that they decide to eventually.  He says, "We may revisit this
decision one day".  So, it's Nicolas Dorier, I think, the founder of BTCPay
Server himself, who took this decision.  But no, he doesn't explicitly say
that they're going to add v2 support.  They just say that they remove v1,
because they now consider it unsafe or too complex to maintain the fix.

**Mike Schmidt**: Well, I know they had announced many months ago that they
were just going to be heads down on clean-up and removing old stuff.  I guess
this isn't necessarily old stuff, but maybe just a little bit of baggage, and
just focused on clean up.  Maybe they implement down the road, it sounds like.

**Gustavo Flores Echaiz**: Precisely.  Let's hope so.  But yeah, for now, this
is the safe action to take.  I also want to add that the BTCPay Server item
also includes the PR, BIPs #2383.  So, that was merged to remove BTCPay Server
from the implementations that support payjoin v1.

_BIPs #2070_

So, the next two items are from the BIPs repo.  #2070, this is an interesting
one.  BIP445 has now been merged.  And this specifies the FROST protocol for
creating threshold signatures with BIP340 schnorr signatures.  So, I believe
we've probably covered FROST before, in Newsletter #315.  So, a while back,
more than two years ago, the first version of this idea was covered.  But it
has now been specified in a full BIP.  So, the way this works is that after a
setup in which n participants each receive a share of a key, any t of them can
jointly sign.  So, contrary to, let's say, this is sort of multisig for
schnorr signatures, right?  This is new and from my understanding, this is a
very limited version of the protocol for simply creating these types of
wallets and signatures and signing with them.  But it actually covers the
signing only.  Participants must first create the shared key with a separate
protocol, such as ChillDKG, which was covered in Newsletter #312, and from my
recollection, hasn't yet been standardized.  So, once again, I correct myself,
this BIP covers signing only.  FROST could also permit for some eventual,
like, rotation of keys that is also exempted from this BIP.

**Mike Schmidt**: Yeah, it's really cool to see this get merged.  And
obviously, it's quite a powerful construct to be able to do threshold signing
in a single-signature.  And yeah, this is only the signing part.  You
mentioned ChillDKG.  Obviously, the timing is unfortunate if AI is on the
verge of breaking these things, or whatnot, but obviously great to see.

_BIPs #2388_

**Gustavo Flores Echaiz**: Right.  Well, we'll see how that goes.  But yeah,
great to see the ideas have now been standardized into a full BIP.  So, the
last item #2388, this is actually interesting because it reverts a change to
BIP360, the P2MR proposal, that made an output with a single-leaf script tree
spendable by anyone who reveals that leaf.  That rule was meant to discourage
wallets from omitting a post-quantum or other fallback leaf, and we covered
this in Newsletter #411, so not so long ago; actually, in the middle of this
year, we covered how an update to BIP360 included that rule.  And the
intention here was to sort of discourage wallet implementers from omitting the
fallback leaf.  However, the PR author notes that wallet code reusing
taproot's tree construction could then accidentally create a single-leaf
output that miners could take.  So, it was just unsafe to have a specific path
that was ANYONECANSPEND.  So, now they've abated the proposal and they have
now removed it.  To finish, the leaf's script is now executed as in tapscript,
and the BIP notes that wallets and relay policy can still discourage
single-leaf trees without a consensus rule.

There's two other PRs that are also bundled in this item, #2232 and #2376,
which add the first test vectors for spending P2MR outputs, and the second one
fixes a test vector whose script could be spent without a signature.  And that
completes the section and the newsletter.  Thank you, Mike.

**Mike Schmidt**: The #2388, this last PR, it's a similar question around,
"Should consensus push wallets to include a fallback path", right?  It's very
similar to the tripwire-type discussion.  Obviously, a different mechanism,
but it's the same idea that should consensus be the thing that does that, or
is that up to the wallets to do.  Yeah, all right, big one today.  We want to
thank our guests who have dropped and our co-host who has dropped.  Thank you,
Craig, mutatrum, Jarol for joining this week.  Sorry, Pyth, you couldn't make
it.  Godspeed to Murch on his work, and thank you, Gustavo, for co-hosting and
going through the Releases and Notable code segment.  And we'll hear you all
next week for our big year-in-review podcast.  Cheers.

**Gustavo Flores Echaiz**: Thank you.

{% include references.md %}
