# Simply Modernized Bitcoin Cryptography

dr-orlovsky | 2026-12-09 21:41:56 UTC | #1

There is a most non-obtrusive way to add modern cryptography to Bitcoin, without using consensus protocol to force users to take any of opinionated positions.

The list of changes is ultra-small:

* new P2MR with single leaf type 0xC0
* new SCHRINCSCHECK opcode
* new DECAF448ADD and DECAF448CHECK opcodes (doing Decaf448 Schnorrs)
* all other opcodes and rules from tapscript 0xC0 stay valid (including Secp256k1-related)
* no alignment, safety wires or other crazy covid-style shit to save people from themselves

People (wallets) decide which types of sigs are safe to use

![image|690x388](upload://4OKGbhgE91DOdQAD5UJBrZivBRn.png)

-------------------------

moonsettler | 2026-12-09 22:35:15 UTC | #2

Any reason not use the same CHECKSIG opcodes? In a new script/leaf version they can operate on different sized keys as well. Pubkey length can decide how the execution is routed internally.

-------------------------

cykros | 2026-12-10 00:42:10 UTC | #3

This design looks much more sensible. I'm not sure about the DECAF448 curve and what the implications of it are but the general design philosophy, modularity, and avoiding implementing a tripwire system are all much more in line with flexible and component based design.

P2MR even without any new signature type would be a worthwhile upgrade, and I don't take issue in general with adding SHRINCS or even another curve if it plays well with institutional custody hardware, and the math works for threshold keys. No system is worth anything if it won't be used, and this proposal seems to actually recognize that Bitcoiners aren't just going to adopt an address because they're told to, and allows them to have the choice of improving their security options without making it an all or nothing decision.

I would like to see some deeper analysis on the DECAF448 curve if only to see if it's one I'd opt into or not, but conceptually this hits the nail on the head.

-------------------------

iamveritas | 2026-12-10 07:08:09 UTC | #4

this correct solution embodies simplicity and freedom of choice, i luv it. #bitcoin ethos is preserved. onwards!

-------------------------

dr-orlovsky | 2026-12-10 07:31:48 UTC | #5

The same CHECKSIG opcodes are used for Secp256k1. For new signatures new opcodes are required

-------------------------

moonsettler | 2026-12-10 08:58:58 UTC | #6

Who set that requirement and why? (Unless you plan to backport the new signatures into taproot, but that hardly makes sense due to the vulnerable structure)

-------------------------

dr-orlovsky | 2026-12-10 09:50:47 UTC | #7

Sorry which requirement? Use of  dedicated op code per signature algorithm? Well, how you can do it differently? Or you proposing to collapse bitcoin script just to a single op code doing everything? :)

-------------------------

dr-orlovsky | 2026-12-10 09:52:17 UTC | #8

Decaf448 is the only option we have among existing curves which are (a) non-NSA and (b) above 256 bits and (c) still allow Shnorrs (for MuSig, FROST, PTLCs etc). Inventing new curve is much, much riskier.

-------------------------

moonsettler | 2026-12-10 10:56:03 UTC | #9

[quote="dr-orlovsky, post:7, topic:3459"]
Well, how you can do it differently?
[/quote]

It could be distinguished by pubkey size around here in the EvalChecksigTapscript in interpreter.cpp
```c++
    if (pubkey.size() == 0) {
        return set_error(serror, SCRIPT_ERR_TAPSCRIPT_EMPTY_PUBKEY);
    } else if (pubkey.size() == 32) {
        if (success && !checker.CheckSchnorrSignature(sig, pubkey, sigversion, execdata, serror)) {
            return false; // serror is set
        }
    } else {
        /*
         *  New public key version softforks should be defined before this `else` block.
         *  Generally, the new code should not do anything but failing the script execution. To avoid
         *  consensus bugs, it should not modify any existing values (including `success`).
         */
        if ((flags & SCRIPT_VERIFY_DISCOURAGE_UPGRADABLE_PUBKEYTYPE) != 0) {
            return set_error(serror, SCRIPT_ERR_DISCOURAGE_UPGRADABLE_PUBKEYTYPE);
        }
    }
```

Something like

```c++
    } else if (((flags & SCRIPT_VERIFY_DECAF448_SCHNORR) != 0) && (pubkey.size() == 56)) {
        if (success && !checker.CheckSchnorrSignature448(sig, pubkey, sigversion, execdata, serror)) {
            return false; // serror is set
        }
    } else {
```

-------------------------

dr-orlovsky | 2026-12-10 13:59:00 UTC | #10

But what benefit of re-using same op code? I see a clear disadvantage is a code complexity and additional bug vector.

-------------------------

moonsettler | 2026-12-10 15:00:45 UTC | #11

I don't see those few lines as "code complexity", from a language perspective opcode clutter is worse. I have some experience with adding new opcodes, it's not nearly as pretty. Other than that from a capability pov it makes no difference.

-------------------------

dr-orlovsky | 2026-12-10 15:12:46 UTC | #12

[quote="moonsettler, post:9, topic:3459"]
`if (((flags & SCRIPT_VERIFY_DECAF448_SCHNORR) != 0)`

[/quote]

What does this means at all? I see this as a clutter and a completely inobvious thing (comparing to op codes)

-------------------------

