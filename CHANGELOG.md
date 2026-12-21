# Changelog

Changes to the Stratum V2 specification, newest first, grouped by spec version (the version negotiated via `SetupConnection`, see [3.6.1](./03-Protocol-Overview.md#361-setupconnection-client---server)).

Each entry links the pull request that introduced the change and carries one severity label:

- `non-breaking`: e.g. wording refinements and clarifications.
- `soft-breaking`: e.g. message field renaming, changed RFC2119 key words.
- `hard-breaking`: e.g. message field addition or removal.

Entry format:

```
- YYYY-MM-DD [#N](https://github.com/stratum-mining/sv2-spec/pull/N) (`severity`): one-line summary.
```

Changes merged before this file was created are not listed here. They are available in the git history.

## Stratum V2 spec version 2

- 2026-12-21 [#271](https://github.com/stratum-mining/sv2-spec/pull/271) (`hard-breaking`): `OpenStandardMiningChannel`, `OpenExtendedMiningChannel` and `AllocateMiningJobToken` carry a `password` field after `user_identity`.
- 2026-12-21 [#271](https://github.com/stratum-mining/sv2-spec/pull/271) (`soft-breaking`): `AllocateMiningJobToken.user_identifier` is renamed to `user_identity`.
- 2026-12-15 [#260](https://github.com/stratum-mining/sv2-spec/pull/260) (`soft-breaking`): a server rejects shares it has already accepted, and does not assign a client a search space it has already searched.
