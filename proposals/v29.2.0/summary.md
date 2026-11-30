# Overview

This proposal schedules a coordinated upgrade of the Cosmos Hub to Gaia `v29.2.0`.

Only prebuilt binaries are provided for this release.

**If the proposal passes, validators will be required to update the Cosmos Hub binary at the specified upgrade height.**

**This upgrade is state-breaking.**

## Highlights

- Add support for decoding ML-DSA-65 public keys and verifying ML-DSA-65 signatures in counterparty IBC headers.
- Add the `v29.2.0` upgrade handler to coordinate activation of the release at the approved upgrade height.
- Update Go from `1.26.10` to `1.26.11`.
- Update dependencies, including IAVL from `v1.2.6` to `v1.2.9`, `cosmossdk.io/client/v2` from `v2.0.0-beta.9` to `v2.0.0-beta.11`, and gRPC from `v1.84.0` to `v1.85.0`. The changelog lists the remaining dependency updates.

### State-Breaking Changes

IBC `07-tendermint` light clients can decode and verify counterparty headers whose validator sets include ML-DSA-65 public keys. Valid `MsgUpdateClient` and misbehaviour submissions involving these keys can now be processed successfully where they previously failed during decoding. This changes transaction execution and requires a coordinated upgrade.

## Release Details

- [Gaia releases](https://github.com/cosmos/gaia/releases)
- [v29.2.0 changelog](https://github.com/cosmos/gaia/blob/d2d63938b941fd38f6c62be3d10b02236603352a/CHANGELOG.md#v2920)
- [Upgrading guide](https://github.com/cosmos/gaia/blob/d2d63938b941fd38f6c62be3d10b02236603352a/UPGRADING.md)

# Upgrade Instructions and Verification

Please check the announcements in the established communication channels for release details and upgrade instructions.

Public verification keys and instructions for verifying Gaia release signatures are available in the [official Gaia release signing directory](https://github.com/cosmos/security/tree/main/release/gaia/signing).

# Voting

This expedited proposal has an initial voting period of **THREE DAYS**.

The following items summarize the voting options and what they mean for this proposal:

YES - You agree that the Cosmos Hub should be updated with this release.

NO - You disagree that the Cosmos Hub should be updated with this release.

NO WITH VETO - A `NoWithVeto` vote indicates that the proposal either (1) is deemed to be spam, i.e., irrelevant to Cosmos Hub, (2) disproportionately infringes on minority interests, or (3) violates or encourages violation of the rules of engagement as currently set out by Cosmos Hub governance. Veto thresholds and any deposit burning are governed by the chain's active governance parameters.

ABSTAIN - You wish to contribute to the quorum but formally decline to vote either for or against the proposal.
