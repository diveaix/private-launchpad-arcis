# Private AMM v13 circuits (private swaps: listed pools, per-pool fee, two-pool hop)

Listed pools (`init_pair_v1`, `pair_add_v1`, `pair_remove_v1`), the account trades with a per-pool fee rate (`acct_swap_v8`, `acct_batch{2,4,8}_v8`) and the token-to-token trade through SOL (`acct_hop_v1`). Source: branch `m4/trading-accounts` of the private launchpad prototype, `amm-v5/encrypted-ixs` (batches by `scripts/gen-acct.mjs`). Prototype only: unaudited, devnet test use.

| Circuit | Bytes | SHA-256 |
| --- | ---: | --- |
| `acct_batch2_v8` | 6787705 | `36d70eaaf65226650e556a3a675c4cf95973d14114aa8a4fd6187242104d8047` |
| `acct_batch4_v8` | 8208997 | `ef061364458df13eec945f584ae0b7c788ff97f50e2a1946801329a5bfe53ec0` |
| `acct_batch8_v8` | 10999313 | `4c1eb51fe300d46caefcf544719c5a07575db45e8a5a41e3a5917e9935049c5e` |
| `acct_hop_v1` | 6791435 | `1249a79585678438765369198e8250cc8c05312bcede77da5108c83d3233fed1` |
| `acct_swap_v8` | 3791893 | `dc0d4afa75c084171152b9feb83fc3938ae0c55458f8ba4c2f2b2a4e3b15ec9d` |
| `init_pair_v1` | 63251 | `5208fecfb9ff10006dc10057a024973474879b88b1b9a8d19431c0e563d71f4e` |
| `pair_add_v1` | 325191 | `03e6290529a0a9008e870be9f583ea29a3f9c242127dd9d2f34decae1da3424e` |
| `pair_remove_v1` | 3179310 | `f7003294b1b2ea352e4d26458755b5e74c556c7a1268fb218ec2859c8afeb08a` |
