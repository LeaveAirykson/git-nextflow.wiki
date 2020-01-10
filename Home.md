# The Nextflow Model
* [The main branches](#the-main-branches)
* [The supporting branches](#the-supporting-branches)
* [Versioning releases](#versioning-releases)
* [Why did I build Nextflow?](#why-did-i-build-nextflow)

nextflow works similar to other known git workflows like GitFlow or OneFlow. It is based on the following principles:

1. There are two main branches (`main` and `next`).
2. There are 3 different types of supporting branches (`features`, `hotfixes`, `releases`).

## The main branches
- The main branches have an **infinite lifetime**.
- Per default the names are `master` and `develop`. You can change that inside your [configuration](https://github.com/LeaveAirykson/git-nextflow#default-configuration).

| `main` | `next` |
|---|---|
|Always reflects a production-ready state.|Always reflects a state with the latest staging changes for the next release.|

## The supporting branches

- Each of these branches have a specific purpose and differ only in their way they are being merged and the time when they are created.
- Unlike the main branches, these branches always have **a limited lifetime**, since they will be removed eventually.
- They all branch off and merge back from `develop`.
- You can change the prefixes inside your [configuration](https://github.com/LeaveAirykson/git-nextflow#default-configuration)

|Prefixes|`feature/*`|`release/*`|`hotfix/*`|
|---|---|---|---|
|**Purpose**|Used for creating new features and additions|Used only as a temporary branch while creating a release. has the shortest livetime.|Works the same way like a feature but will be merged with fast-forward option.|
|**Lifetime**|As long as needed to finish the feature.|only temporarily to create a changelog.|as long as needed to finish the hotfix.|
|**Merge type**|squash merge|normal merge|normal merge|

### Versioning releases
We use semantic versioning for the releases. The version number is prefixed with a `v` and has the format `vMAJOR.MINOR.PATCH` (for example: v1.5.10).

**Rules for Incrementation:**

- Increment `MAJOR` version when you make incompatible API changes.
- Increment `MINOR` version when you add functionality in a backwards-compatible manner.
- Increment `PATCH` version when you make backwards-compatible hotfixes.

# Why did I build Nextflow?

After some years of using GitFlow as a web developer I had to admit, while it showed me the right way to use a consistent workflow of creating features, hotfixes and releases, that it bloated my git history to an unreadable mess. The release cycles for the small web projects I worked on needed to be flexible and sometimes just implemented 2 to 3 small commits, without changing much. Due to the way GitFlow works I would spend a lot of time creating and merging branches into the final release and development branches. Use different prefixes for hotfixes, releases, patches, features, etc. It felt a little bit overcomplicated for these small things i worked on, so I was never fully satisfied.

At one point I stumbled upon [OneFlow](https://www.endoflineblog.com/oneflow-a-git-branching-model-and-workflow). A great workflow that tries to avoid these redundant tasks. I used it for some weeks and I appreciated the simplicity over GitFlow. The right thing for small web projects. I adapted the logic, extended it to my needs and created nextflow.


