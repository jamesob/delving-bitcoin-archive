# End-to-End Encrypted Payer Notes for LNURL-pay and BOLT12

4xvgal | 2026-12-08 09:57:48 UTC | #1

GM devs.

I'd like feedback on a draft bLIP for encrypting payer notes (LNURL-pay `comment`, BOLT12 `` `invreq_payer_note ``) so that only the recevier app can read them, not the custodial/swap operator running the LNURL server or receving node. 

Summary:
- Reuses NIP-44 v2 as-is (secp256k1, padded); no new crypto
- Receiver publishes a dedicated note key via a \`noteEncryption\`
  object in the LNURL payRequest, or an odd offer TLV for BOLT12
- Payload: "lnenc1:" || hex(ephemeral payer_pk) || ":" || nip44_payload
- No LNURL wire change; one odd TLV for BOLT12
- Threat model: passive (honest-but-curious) intermediaries only;
  TOFU pinning and an optional key signature, but active key
  substitution is explicitly out of scope

Questions I'd especially like input on:
1. Is the passive-only threat model useful enough in practice?
2. TLV type assignment for \`offer_note_encryption_pubkey\`
3. Whether the LNURL part should go in a companion LUD

Full draft: https://github.com/4xvgal/blip-private-payer-note/blob/461dee610db53dcad018ca563126d57ea6ae1651/bLIP-xx-E2EE-payer-notes-for-LNURL-pay-and-BOLT12.md

Summary video @btc++ privacy edtion : https://www.youtube.com/watch?v=aOQwmyvptXk

Thanks,

Jin.

-------------------------

