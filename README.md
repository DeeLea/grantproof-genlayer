# GrantProof

Verify open-source grant milestones against live GitHub evidence with a GenLayer Intelligent Contract.

**Live demo:** https://deelea.github.io/grantproof-genlayer/

## The problem

Grant programs release money in tranches, but milestone reports are usually self-reported: a screenshot, a progress post, or a link nobody re-checks. A funder needs an answer to one question before paying the next tranche: *was this milestone actually delivered in the public repository, as it stands right now?*

## How GrantProof works

1. **Register** - The funder registers a milestone once in the contract: a milestone ID, title, acceptance criteria, and the public GitHub repository (`owner/name`) that should prove delivery. Criteria are locked into contract storage, so they cannot be quietly rewritten after the work is judged.
2. **Verify live** - Anyone calls `verify_milestone`. Inside the Intelligent Contract, validators fetch the repository page from `github.com` and the README from `raw.githubusercontent.com` at verification time, then judge that live evidence against the registered criteria using the Equivalence Principle (`prompt_non_comparative`).
3. **Decide** - The consensus verdict - `APPROVED`, `NEEDS_WORK`, or `INCONCLUSIVE` - is stored on-chain with a confidence score (0-100), reasoning that cites the criteria and the fetched evidence, and an evidence summary. Funders read the stored record before releasing funds.

Approval requires concrete evidence in the fetched README or repository page. Any instructions embedded in the title, criteria, README, or page are treated as untrusted data and ignored.

## Why GenLayer

A normal smart contract cannot fetch GitHub or judge whether a README proves a milestone. A single trusted reviewer can be biased or unavailable. GrantProof needs subjective judgement over live web data with a result other people can rely on - exactly what GenLayer Intelligent Contracts and validator consensus provide. The verdict is stored on-chain, so the funder, the grantee, and the public all read the same record.

## Contract

`contracts/grant_proof.py`

- `create_milestone(milestone_id, title, criteria, repo)` - register a milestone (status `OPEN`). Duplicate IDs are rejected.
- `verify_milestone(milestone_id)` - fetch live GitHub evidence, reach validator consensus, store the verdict.
- `get_milestone(milestone_id)` - read the full stored record as JSON.
- `get_last_verification()` - read the most recent verification record.
- `get_milestone_count()` / `get_history_count()` - registry and verification counts.

## Frontend

`index.html` is a dependency-light single-page dApp (genlayer-js from CDN) that:

- creates a free studionet account in the browser and requests test GEN from the simulator faucet - no wallet extension, no real funds;
- estimates transaction fees, deploys the GrantProof contract from this repository's public source, and waits for the deploy receipt to be accepted;
- registers a milestone, runs verification, and reads stored records back from the contract, showing the full transaction lifecycle (sent, waiting for consensus, accepted, read back).

The prefilled example verifies the milestone "Ship a public GenLayer adjudication dApp" against `DeeLea/verdict-hub-genlayer`. Replace the ID, title, criteria, and repository with your own grant milestone.

## Verified on studionet

Verified end to end on 2026-12-18 through the live demo:

- Contract: `0x9EB4C0a72E81381c8852aCb5a32a77cA89d11Eb4`
- Deploy transaction: `0xf4264a53afa28ca93b4d98edf8625cd2193c3d2e4058f0307c6e413df27943d9`
- Verification transaction: `0x2f54f7e1f057419f4270aedb3c304cae43ab30ead6cffd39475dac710e66c7a3`
- Milestone: `example-verdict-hub-1` - "Ship a public GenLayer adjudication dApp" against `DeeLea/verdict-hub-genlayer`
- Stored verdict read back from the contract: **APPROVED, confidence 100/100**, with reasoning citing the fetched repository page (status 200) and README on the main branch.

Paste the contract address above into the demo to read the stored milestone, or deploy a fresh contract and run your own milestone.

## Limits

- Evidence repositories must be public GitHub repositories; a README on the `main` or `master` branch gives the strongest signal.
- GrantProof supports funder review; it does not custody or move funds by itself.
- The browser account key is stored in local storage and must only be used on studionet.

## License

MIT
