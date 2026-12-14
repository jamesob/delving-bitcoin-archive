# Can a compressed block archive reduce bandwidth during IBD?

bruce-104 | 2026-12-14 12:25:47 UTC | #1

Hi everyone,

I've been looking at compression for historical block downloads.

On a 519-block regtest chain, a compressed archive cut downstream traffic by **about 30%**. At 32 Mbit/s, it reduced median time to full validation by **13–17%** compared with a direct Bitcoin Core peer.

I tested a local helper that fetches historical blocks in groups of ten, decompresses them and sends ordinary `block` messages to [unmodified Bitcoin Core](https://github.com/bitcoin/bitcoin/commit/65800c81b1aa85d1e5f4b0a9d515891d38cc1d15). Core still handles chain selection and validation. To isolate the effect of compression, I also tested the same mirror serving uncompressed blocks.

Median seconds to full validation at **32 Mbit/s**, with three interleaved trials per configuration and latency emulated on loopback.

| Start | RTT | Direct Core | Raw mirror | Zstd mirror | Time saved vs Core |
|----|----|----|----|----|----|
| Genesis | 20 ms | 4.763 | 4.944 | 3.981 | **16.4%** |
| AssumeUTXO | 20 ms | 4.883 | 4.947 | 4.048 | **17.1%** |
| Genesis | 100 ms | 7.222 | 7.139 | 6.271 | **13.2%** |
| AssumeUTXO | 100 ms | 7.141 | 7.219 | 6.135 | **14.1%** |

The Zstd mirror beat both alternatives in all 12 rounds at 32 Mbit/s. At 256 Mbit/s and 20 ms RTT, it beat direct Core in only two of six rounds.

All 72 runs matched the final block and UTXO set hashes with `-assumevalid=0`. AssumeUTXO timing began with the height-299 snapshot active and included background validation.

Separately, four ten-block mainnet samples compressed by **18.6–36.0%** and decoded byte for byte. I haven't measured mainnet sync time.

The biggest issue was duplicate downloads. When ordinary peers were also connected, the helper sometimes fetched groups containing blocks Core had already requested elsewhere.

How could we preserve peer diversity and avoid that overlap without revealing individual block requests to the mirror?

I'd appreciate feedback!

Thanks,

Bruce

-------------------------

