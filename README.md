# Blood Electrum

Native Blood 0.0.27, pre-alpha read-only Electrum protocol codec. Reuses Blood's standard SHA256, hex and JSON implementations rather than implementing new cryptography or JSON.

## Features

- Reversed SHA256 scriptPubKey hashes, using bytes (not addresses).
- Newline-framed JSON-RPC 2.0 requests for server.version, server.features, script balances, history, UTXOs and subscriptions.
- Strict response IDs, duplicate security-field detection, integer balance decoding including negative unconfirmed deltas, history, output list and genesis metadata.
- Decode initial subscription status and strict JSON-RPC 2.0 notifications (Electrum 1.4), including null status.
- Verify the ordered history digest against a subscription status, detecting changes in heights and rejecting duplicate transaction IDs. This is a consistency check, not proof of chain inclusion.
- Check the advertised genesis and SHA256 algorithm against an independently selected candidate, e.g. MAZA. Matching does not establish authenticity or distinguish chains sharing a genesis.

## Use and test

Install [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27). Clone the repository, run:

```sh
blood check
blood lint
blood test --engine vm
```

The executable tests in lib.blood demonstrate the API. Supply a trusted scriptPubKey and call script_hash(), script_request(), and decode_balance()/decode_history()/decode_unspent() on a matched reply. Example requests use explicit numeric IDs. Server feature matching must precede wallet use. A caller must separately authenticate the transport, verify headers/chain identity, bound network reads, manage request IDs and confirm the protocol negotiation. Never use these untrusted server claims as payment proof.

## Limits

No socket connection, subscription lifecycle/reconnect management, version-response negotiation, header/merkle proof verification, broadcasting, wallet keys, or Electrum server implementation yet. A complete response is limited to 64 KiB; history status calculation accepts at most 1024 rows and preserves server order. Notifications must identify an independently subscribed script in the caller's session. Source: [ElectrumX status/protocol documentation](https://electrumx.readthedocs.io/en/latest/protocol-basics.html). Native executable tests require Clang 16+; the actual tests here are Blood VM tests. No real node, blockchain download, or funds used. Upstream Blood cryptography/TLS is pre-alpha and unaudited; no production use.

## Specifications and ecosystem

- [Electrum protocol basics](https://electrumx.readthedocs.io/en/latest/protocol-basics.html)
- [Electrum protocol methods](https://electrumx.readthedocs.io/en/latest/protocol-methods.html)
- [Blood Crypto SDK](https://github.com/SamiAhmed7777/blood-crypto-sdk)
- [Blood Indexer](https://github.com/SamiAhmed7777/blood-indexer)
- [Blood Wallet](https://github.com/SamiAhmed7777/blood-wallet)

MIT license.
