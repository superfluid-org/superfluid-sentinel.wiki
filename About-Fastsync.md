# Background

Each sentinel needs to have an up to date view of the network to perform its job.
That network state is saved to a database file that can be used between restarts.

When starting a new sentinel instance, the sentinel will build the network state database from scratch using the provided RPC endpoint.

Building a state from scratch is not problematic, and arguably the most decentralized way of running a sentinel, but will consume more time and RPC resources.

If sentinel is connected to one third party node provider, this state building can quickly consume all the free-tier resources available to the user.


# Problem
- Time and resource consuming
- Drag sentinel operator to have a proper infrastructure of RPC nodes, or use third party node provider at non free-tier level.
- Breaking code changes may lead to a resync of network state.

## Terms

_Snapshot_ is a term to define one database file that is shareable between different sentinel instances running on the same network.

_Fast Sync_ is a term to define the feature that allows the sentinel to download the network state and compute the differences between snapshot generation and actual network state.

_InterPlanetary File System_ (IPFS) - File System used to store and retrieve snapshots data.

_Content Identifier_ (CID) - Content addressing in IPFS context.


# Fast Sync

Enables sentinel instance to retrieve a snapshot from external services, lowering the boot time and RPC node requirements.

By default `FASTSYNC` is enabled and if there is a public snapshot the sentinel instance will use it. 

All public snapshots are published on IPFS and CID is saved on `manifest.json` file along with the IPFS gateway to access the data file.

# Process of generating and publish snapshots

- Every two week new snapshots are published and pinned on the IPFS network. _(using scripts found in this repo)_
- A new manifest file is merged to IPFS_UPDATE branch of this repo, using a backend service to automate this step.
- Before a new release is made, the last IPFS_UPDATE branch is merged to the master branch, making the release package with the most updated information.

## Additional notes:

- On each breaking change of the database schema, the snapshots must be updated with the new schema.
- When a new release is published, the old snapshots will be unpinned from the IPFS network. If you want to freeze a specific snapshot version, please pin it.

