This page records a log of the team’s work, thinking, discussions, pains, joys, events, and experiences that happen on a daily basis. It’s supposed to be a kind of [Stream of consciousness](https://en.wikipedia.org/wiki/Stream_of_consciousness) that can later be searched, analyzed, reviewed in more formal retrospectives.

Rules:

* Log days in reverse chronological order, recent first

* When the stream is getting too big, such that github refuses to render do the following:

  * extract biggest logical section (half-year or quarter) out of this into a correspondingly named `Logbook-Year-Hn.md` or `Logbook-Year-Qn.md` page
  * update links on top of this page to make it easier to navigate
try to fix all links in the wiki at least
  * notify the team

* Move (and link) recurring sections to relevant dedicated pages.

* [September 2022](#september-2022)
* [August 2022](#august-2022)
* [July 2022](#july-2022)
* [June 2022](#june-2022)
* [May 2022](#may-2022)
* [April 2022](#april-2022)
* [March 2022](#march-2022)
* [2021](#2021)

# September 2022

## 2022-09-19

#### Mithril session

* We have planned the topics that will be showcased during the demo of the iteration:
  * SQLite migration
  * Genesis Certificate on the Certificate Chain
  * New Dev Blog section the documentation website
  * 10 signing SPOs on the `preview` network milestone
  * Release process under construction

* We have talked about the issue [Add auto pruning in stores#504](https://github.com/input-output-hk/mithril/issues/504) that is almost ready and should be merged shortly

* We have reviewed and discussed in depth the issue [Implement Release process#500](https://github.com/input-output-hk/mithril/issues/500):
  * Issue is completed, need to flesh it out in the form of a document?
  * Deployment of hosting environments is dependent on some work about deploying custom SPOs
  * Have a single version for all crates?
  * How to handle version for artifacts that do not change but get promoted?
  * References:
    * https://hackernoon.com/deployment-choice-code-promotion-vs-artifact-promotion
    * https://www.stevesmith.tech/blog/pipeline-antipattern-artifact-promotion/
    * https://github.com/clowdhaus/trunk-based-artifact-promotion
  * Informations about build number needs to be added (`version = sha1 + build number`)

* We have also discussed about the issue [Implement Certification of the Mithril Verification Keys in Signer/Aggregator#455](https://github.com/input-output-hk/mithril/issues/455):
  * We will create a poll inside "Discussions" tab in order to get a better understanding of how SPOs host their `preview` and `preprod` pools vs `mainnet` (`Core + Relay / with firewall rules`, `Core + Relay / No firewall rules`, `Core only`)
  * A first possible design to handle properly the certification is a `Proxy` version:
    
![Mithril](https://user-images.githubusercontent.com/5566665/191070223-cc1095c1-f5b0-42f3-8c07-3d121182504c.jpg)

  * A preferred design (that should be more adapted to the SPOs) is a `Async Validator` version:
    1. Signer creates key material to sign when crossing epoch threshold (the protocol initializer with its associated verification key)
    2. Validator calls signer when "ready" (on cron, or manually) and ask for key material to sign
    3. Validator uses hot KES keys to sign the key material and send it to the signer
    4. Signer can then start registration process once it has signed material

![Mithril (1)](https://user-images.githubusercontent.com/5566665/191070241-07d37290-faac-4178-9c19-8b29b97e580c.jpg)

* In the [Mithril Explorer](https://mithril.network/explorer/) we will display the security level (or probability of an adversarial party to create a fake certificate) on each snapshot (and provide the formula used to compute it when hovering the protocol parameters displayed)

## 2022-09-16

#### Mithril session

* We had talks about the issue [Add auto pruning in stores#504](https://github.com/input-output-hk/mithril/issues/504):
  * It appears that there was a bug in the `MemoryAdapter` were the `get_last_n_records` function retrieved the n last records sort by date of update instead of date of creation. This bug was fixed.
  * However, there was a bug in the implementation and in its test. We have discussed about how we could create some trait related tests that could help us spot such a problem easily (and also help qualify a new implementation of the traits is "correct")
  * We have also talked about how to handle the configuration of the retention length on the stores: if none is specified (as this is currently the case) full retention is applied, if a retention length is specified then this length is used to prune the stores

* We had some discussions about the discussion [Use CIP-22 as a way to identify SPOs when registering keys #507](https://github.com/input-output-hk/mithril/discussions/507):
  * The idea behind is the same as the one under implementation in the PR [New STM registration procedure #433](https://github.com/input-output-hk/mithril/pull/433):
    * Asking the owner of the pool to sign a message with its secret key in order to prove it owns this secret key
    * In `CIP-22`:
      * The message signed has no meaning and is randomly generated by the verifier of the ownership
      * The secret key used is the `VRF Secret Key` which is a hot non rotated key (but for which there is no Rust library available for signing/verifying)
    * In our proposal:
      * The message signed is the actual `Mithril Signer Verification Key`valid for `1` epoch
      * The secret key used is the `KES Secret Key` which is a hot rotated key (for which a Rust library is available, done by IOG at https://github.com/input-output-hk/kes)
  * The architecture of a Cardano SPO on the `mainnet` implies that:
    * A `Core Server` hosts a `Core` (or `Block Producing`) Cardano node, which is a `Full` node that has access to SPO hot secret keys and is isolated from the rest of the world (except that it is allowed to communicate with one or multiple associated `Relay` nodes) 
    * A `Relay Server` hosts a `Relay` Cardano node, which is a `Full` node which is accessible from other external Cardano node peers, but does not have access to the SPO secret keys
  * A naive setup for running a `Certified Mithril Signers` (`devnet` or `preview`) requires that the Mithril Signer node has access to:
    * An Aggregator that is external to the SPO infrastructure via a REST API (to send individual signatures)
    * The database of a local Cardano `Full` node via file system (to compute snapshot digests and stake distribution)
    * The SPO hot secret keys (and operational certificates) via file system (to compute the signature that certifies the SPO is genuine)
  * A more elaborated setup (`preprod` or `mainnet`) would probably require that we split the `Mithril Signer` in 2 parts:
    * A first part running on the `Core` server only responsible for signing the `Mithril Signer Verification Keys` (when requested by the other part)
    * A second part running on the `Relay` server and responsible for the rest of the Mithril protocol (registering with Aggregator, sending individual signatures, ...)
  * Here is a sketch of the naive setup:
![Mithril](https://user-images.githubusercontent.com/5566665/190671698-ef864166-56a4-4761-85d7-ee8bc7378915.jpg)
  * And a sketch of the real setup:
![Mithril (1)](https://user-images.githubusercontent.com/5566665/190671895-f4c69cff-30f4-4455-a636-3ccc06c4cc35.jpg)

## 2022-09-15

#### Mithril session

* As expected, `2` epochs after applying the fix on the Stake Distribution computation of issue `Stake distribution discrepancy` [#497](https://github.com/input-output-hk/mithril/issues/497), the Signers have been able to produce reliably individual signatures that are successfully registered on the Aggregator :muscle: 

* We have followed up on the merge of the issue `Deploy SQLite store adapter` [#475](https://github.com/input-output-hk/mithril/issues/475). We have made some fixes on the migrators. We have helped the SPOs who had hard times migrating some of their stores and everything looks good now :tada: 

* We have talked about a nice to have feature of **pruning** automatically the stores of the Signer/Aggregator nodes. This will be implemented shortly in this issue `Add auto pruning in stores` [#504](https://github.com/input-output-hk/mithril/issues/504)

* Also we have paired on the issue `Implement Certification of the Mithril Verification Keys in Signer/Aggregator` [#455](https://github.com/input-output-hk/mithril/issues/455). We are working on a plan to deploy smoothly the feature to the SPOs before activating it on the Aggregator, so that a transition window will be opened for SPOs to deploy the change on their Signer nodes. We will keep on pairing on this complex topic during this iteration

## 2022-09-14

#### Mithril session

* Following the merge of the issue `Stake distribution discrepancy` [#497](https://github.com/input-output-hk/mithril/issues/497), the stakes stores on GCP (Aggregator and Signers) are OK. We keep an eye on the list of signers in the Certificates from epoch `37` that should embed new Signers and the error rate on the individual signatures registration that should drop

* We have paired and merged the issue `Deploy SQLite store adapter` [#475](https://github.com/input-output-hk/mithril/issues/475) that activates the new `SQLite` data store:
  * The Aggregator and the Signers nodes running on GCP have been successfully migrated to use the new store adapter
  * We encountered a few difficulties when migrating the Aggregator stores. It appears that being able to qualify the migration on a testing environment would have been very helpful
  * We are expecting the SPOs to migrate their stores (as explained in this [dev blog post](https://mithril.network/doc/dev-blog/2022/09/14/sqlite-stores))

* We have have continued working on the `Release Process` setup:
  * A dedicated issue has been created `Implement Release process` [#500](https://github.com/input-output-hk/mithril/issues/500) and some tasks have been added to it
  * Here is the updated definition of the process:
    * We will use a common version (`semver`) for all the crates of the repository and for the GitHub release
    * All the nodes should be able to display the current version they are running
    * In case of a version mismatch, the Aggregator should return an error so that the Signer/Client nodes are updated regularly
    * We will work with GitHub environments to support deployments of versions on multiple environments
    * A new version `0.1.2` will have the following life cycle:
      * A commit `abc123` merged on `main` branch is deployed on `testing` environment named `testing-preview`
      * A commit `def456` tagged with `0.1.2-prerelease1` is deployed on `preprod` environment named `pre-release-preview`
      * A GitHub release `0.1.2` is created and linked with the `0.1.2-rc1` tag and marked as `pre-release`
      * A tag `0.1.2-prerelease1` is qualified and selected for release or rejected (and replaced by a `0.1.2-prerelease2` tag if necessary on a `ghj789`)
      * If the tag `0.1.2-prerelease1` is selected, a new tag is created and name `0.1.2` on the same commit `def456`
      * The GitHub release is linked to the `0.1.2` tag and marked as `release`
      * The commit `def456` with tag `0.1.2` is deployed to the `prod` environment named `release-preprod`
   * Some questions remain:
     * When to update `cargo.toml` crates version vs creation of the draft release on GitHub?
     * How to handle `merge lock` during qualification of a release candidate (with only `main` branch) (Use of feature flag?)
     * How to handle `Protocol Versions` smoothly (backward compatibility of messages w/ [`Avro`](https://avro.apache.org/) or equivalent solution?)
     * How to simplify the update process for the SPOs (with debian package for example)?
     * How to handle real SPOs on the `testing-preview` and  `pre-release-preprod` environments (vs key rotations, secret keys management, ...)?
   * The deployment schema is now:
![Image](https://user-images.githubusercontent.com/5566665/190104482-1dfe1344-b95b-499a-a973-8d9d442b1493.jpg)

## 2022-09-13

#### Mithril session

* We have reviewed and merged the issue `Stake distribution discrepancy` [#497](https://github.com/input-output-hk/mithril/issues/497):
  * The Stake Distribution should get back to normal `2` epochs after rebuilding the Signer
  * We will keep monitoring the GCP hosted Aggregator to check that the deployment goes well and does not prevent the Snapshot production. 
  * The SPOs should rebuild their Signer node (as explained in this [dev blog post](https://mithril.network/doc/dev-blog/2022/09/13/stake-distribution-retrieval))

* We have paired on the issue `Deploy SQLite store adapter` [#475](https://github.com/input-output-hk/mithril/issues/475) and finalized the steps to follow in order to smoothly migrate the Signer/Aggregator nodes stores. The `Use Sqlite datastore in Aggregator & Signer` [#477](https://github.com/input-output-hk/mithril/pull/477) should be merged tomorrow

* We have also worked on defining the `Release Process` for the Mithril Network:
  * We will use a common version (`semver`) for all the crates of the repository and for the GitHub release
  * All the nodes should be able to display the current version they are running
  * In case of a version mismatch, the Aggregator should return an error so that the Signer/Client nodes are updated regularly
  * We will work with GitHub environments to support deployments of versions on multiple environments
  * A new version `0.1.2` will have the following life cycle:
      * We will use a common version (`semver`) for all the crates of the repository and for the GitHub release
  * All the nodes should be able to display the current version they are running
  * In case of a version mismatch, the Aggregator should return an error so that the Signer/Client nodes are updated regularly
  * We will work with GitHub environments to support deployments of versions on multiple environments
  * A new version `0.1.2` will have the following life cycle:
    * A commit `abc123` merged on `main` branch is deployed on `testing` environment named `testing-preview`
    * A commit `def456` tagged with `0.1.2-prerelease1` is deployed on `preprod` environment named `pre-release-preview`
    * A GitHub release `0.1.2` is created and linked with the `0.1.2-rc1` tag and marked as `pre-release`
    * A tag `0.1.2-prerelease1` is qualified and selected for release or rejected (and replaced by a `0.1.2-prerelease2` tag if necessary on a `ghj789`)
    * If the tag `0.1.2-prerelease1` is selected, a new tag is created and name `0.1.2` on the same commit `def456`
    * The GitHub release is linked to the `0.1.2` tag and marked as `release`
    * The commit `def456` with tag `0.1.2` is deployed to the `prod` environment named `release-preprod`
    * Diagram of the release process is below:
![Mithril](https://user-images.githubusercontent.com/5566665/190088634-7ad1873a-48b8-4eeb-87e4-ca4a66c35d8b.jpg)

## 2022-09-12

#### Mithril session

* We have talked about the nearly ready to merge issue `Deploy SQLite store adapter` [#475](https://github.com/input-output-hk/mithril/issues/475):
  * How long do we keep the migration binaries available before decommissioning them? (From `2` to `4` weeks)
  * How to communicate with the SPOs about that breaking change and provide them with simple yet efficient documentation (This will be implemented inside a dedicated dev blog post)

* We have reviewed and merged the `Record 'contributing' Signers only in Certificate` [#495](https://github.com/input-output-hk/mithril/issues/495)

* We had discussions about the issue `Stake distribution discrepancy` [#497](https://github.com/input-output-hk/mithril/issues/497) that makes the `Stake Distribution` computation non deterministic and source of `A provided signature is invalid` error messages when a Signer submits individual signatures. In order to fix swiftly the problem, we have defined a plan:
  * **Solution 1**: Add a feature that makes the `Stake Store` retrieve always the same `Stake Values` until a better solution is found (worst case scenario; this will not be necessary, as we moved to Solution 2 directly)
  * **Solution 2**: Compute the `Stake Distribution` differently by gathering the Stakes from the previous epoch pool by pool (best solution for `testnet`; solution that is under development in the PR `Fix Stake Distribution retrieval` [#499](https://github.com/input-output-hk/mithril/pull/499))
  * **Solution 3**: Modify the `cardano-cli` so that it computes the stake distribution at the previous epoch (better solution for long term and `mainnet`; we will explore it in the future)
  * **Solution 4**: Package a custom developped cli in Haskell that will query the ledger state and retrieve the`Stake Distribution` of the correct epoch (good solution, but drawback is that we need to package/deliver several binaries at once)
 * Other solutions have been debated such as calling Haskell functions from Rust or using a third party chain indexer

* We have postponed the talks about the release process and we will resume them tomorrow during a dedicated session. 

* We have agreed that a relevant test case of Daedalus/Mithril would be to boostrap a `mainnet` archive with/without Mithril snapshot. This will require that we run a `mainnet` "test" environment. This will be part of our release/environments concerns/discussions

* Also, as we have been using the Cardano infrastructure (node/cli) quite a lot during our developments, we will organize a retrospective to give some feedback about it

## 2022-09-08

#### Mithril session

* The `Genesis Certificate` deployement worked as expected and new Snapshots are now available on the [Mithril Explorer](https://mithril.network/explorer/) :tada: 

* We have reviewed and paired on the PR `Use Sqlite datastore in Aggregator & Signer` [#477](https://github.com/input-output-hk/mithril/pull/477) of the issue `Deploy SQLite store adapter` [#475](https://github.com/input-output-hk/mithril/issues/475) with a main focus on the migration tool that is being built in order to migrate existing `JSON` stores to `SQLite`. We are at the stage of making the tool as easy to use as possible for the SPOs that will use it. Also we will create a `How to migrate stores` guide and a post on the dev blog that explains why and how use this tool. We should be able to merge next week

* We have also reviewed, paired and merged many fixes and improvements PR:
  * `Align signer & aggregator state machines logs` [#486](https://github.com/input-output-hk/mithril/pull/486)
  * `Update Genesis GCP infra` [#487](https://github.com/input-output-hk/mithril/pull/487)
  * `Fix auto create 'stores' directory in Signer` [#488](https://github.com/input-output-hk/mithril/pull/488)
  * `Add Pull Request Template` [#489](https://github.com/input-output-hk/mithril/pull/489)
  * `Upgrade dependencies & enhance makefiles` [#490](https://github.com/input-output-hk/mithril/pull/490)

## 2022-09-07

#### Mithril session

* The PR `Implement Real Genesis Certificate` [#438](https://github.com/input-output-hk/mithril/pull/438) has been merged and deployed successfully on the GCP Aggregator. However we had hard times to run the `genesis bootstrap` command. A fix is available in this PR `Update Genesis GCP infra` [#487](https://github.com/input-output-hk/mithril/pull/487). The first `Genesis Certificate` has been generated and saved successfully at epoch `29` of the `preview` network and we should see new `Certificates` produced as soon as the transition to epoch `30` has taken effect :tada: 

* We have also worked on the preparation of the migration from `JSON` to `SQLite` stores (which must take place on the Aggregator as well as the Signers), and have identified few options:
  * Add a specific command line in Aggregator/Signer to handle the migration
  * Handle the migration with dedicated scripts, which would be cumbersome and does not look like the best option
  * Add a new binary build in the cargo projects of Aggregator/Signer (that looks like the best option to take advantage of the CI and drop the code within a short time frame after release)

* Once we have migrated to `SQLite` our stores, we will move on the relational implementation of the stores. We will have to work on an upgrade mechanism that will automatically upgrade the database schema when required

* We had discussions about the `Signers` displayed in the `Certificates` of the Explorer:
  * We could display the stakes as `ADA` value or as `%age` of total stakes enrolled in the Mithril network
  * We could also display which Signers have their individual signatures included in the certificate

* We have added a new [`Dev Blog`](https://mithril.network/doc/dev-blog) on the documentation website. This will help handle communications with the SPOs regarding breaking changes, deprecated features, new versions release, ...

* We need to work on the release process in order to manage correctly the evolution of the network with SPO users. We have talked about the options and questions we have, and will address them in a dedicated session:
  * Rhythm of releases
  * Versioning of the crates vs the Github tags
  * Validation of the release candidates
  * Trunk based or Gitflow?
  * Packaging of the releases
  * Automatic updates?

#### Mithril Research/Engineering sync

* We have talked about the possible implementations of the optimization described in issue `Extend API to accept signature generation without Merkle path` [#161](https://github.com/input-output-hk/mithril/issues/161) and in PR `Switch blst` [#159](https://github.com/input-output-hk/mithril/pull/159#issuecomment-1111955469)

* We also talked about the way we could create more compact certificates by avoiding duplication of the common parts of the Merkle paths stored

* We have discussed the way we could provide a `Security Level` of the Chain on the Mithril Explorer, which relates to issue `Include probability of success for different parameters` [#48](https://github.com/input-output-hk/mithril/issues/48). Researchers will provide a formula based on `k`, `m`, and `phi_f` protocol parameters that can be used to compute a probability that an adversarial party produces a valid multi-signature

* We discussed about the evolution of the protocol parameters and Researchers will come back with proposed set of parameters that fits the number of Signers involved in the network

* Finally, we talked about the RFP regarding the understanding of the impact of the percentage of the stakes involved in the network vs the security level, as it appears that the paper assumption of 100% stakes involved is not realistic. Also some very different scenarios can occur when we think about only a share of the stakes involved: if 10% of stakes are involved in Mithril network and 10% of the stakes of the Cardano network are considered adversarial, do we consider that 100% (all the adversaries of Cardano) or 10% (the share of adversaries of Cardano) of the Mithril stakes are adversarial?

## 2022-09-06

#### Mithril session

* We have been reviewing and finalizing the PR `Implement Real Genesis Certificate` [#438](https://github.com/input-output-hk/mithril/pull/438). It is ready and will be merged tomorrow. Here are the operational implications:
  * Reset the `Certificate Chain` of the GCP hosted Aggregator
  * Bootstrap the `Genesis Certificate` on the GCP Aggregator
  * Requires that the SPOs recompile their Signer node (to handle faster registration), but previous version is compatible and will continue working

* Regarding the flakiness of the CI:
  * We attribute it to the way the `Stake Distribution` computed by the `cardano-cli`
  * The expected error rate on the CI is `~4%`. If this rate gets too high, we will have to deactivate the stake delegation feature of the test lab until we find a better solution

* We have also worked on the migration of the stores of the Aggregator/Signer to `SQLite` as in `Deploy SQLite store adapter` [#475](https://github.com/input-output-hk/mithril/issues/475). We still have a few issues to fix and we will also work on an automatic upgrade mechanism (especially on the Signer side) before merging

## 2022-09-05

#### Mithril session

* We have merged the issue `Deploy mithril demo infra on 'preview' network` [#457](https://github.com/input-output-hk/mithril/issues/457) (as well as the PR `Update Blake dependency` [#474](https://github.com/input-output-hk/mithril/pull/474)). The Aggregator hosted on GCP is now running on the `preview` network and producing snapshots :muscle: 

* We have debriefed about the previous session and the Certification of the Mithril Signer Verification Keys and we all agreed on the next steps discussed previously

* We have spent some time to dig in the Haskell code that makes the calculation of the stake distribution and we have found out that the `cardano-cli` provides the full precision on the stake distribution when the `--out-file` option is activated. An issue has been created to adapt the current implementation of the `Chain Observer` and take advantage of this option `Enhance Stake Distribution retrieval` [#480](https://github.com/input-output-hk/mithril/issues/480)

* :warning: We have also tried to understand the source of flakiness on the CI and we have noticed that the computation of the stake distribution may be responsible: 
  * We have noticed that even though we plugged all the Mithril nodes of the test lab on the same Cardano node of the `devnet`, the nodes retrieved different stake distributions during the same epoch
  * We have leaded another experimentation with stake delegation and we have clearly found that we could actually have different results during the same epoch
  * This is a problem as we are expecting:
    * The Stake Distribution to be computed for the previous epoch (and not the current epoch)
    * The Stake Distribution to be deterministically computed on all the nodes 
  * We will probably have to work on different implementations of the `Chain Observer`:
    * Propose an evolution of the `cardano-cli` that allows to target a specific epoch when computing the Stake Distribution
    * Investigate other technologies that allow to observe the evolution of the chain

## 2022-09-02

#### Mithril session

* We have talked about the incoming PR that include breaking changes:
  * `Move GCP Aggregator to 'preview' network` [#470](https://github.com/input-output-hk/mithril/pull/470)
  * `Update Blake dependency` [#474] (https://github.com/input-output-hk/mithril/pull/474)
  * `Use Sqlite datastore in Aggregator & Signer` [#477](https://github.com/input-output-hk/mithril/pull/477)
  * `Implement Real Genesis Certificate` [#438](https://github.com/input-output-hk/mithril/pull/438)
  * We will, at least, merge #470 and #474 at the same time: (Scheduled for Next Monday)
    * Requires that the SPOs recompile their Signer node, update the configuration (`NETWORK=preview` and `NETWORK_MAGIC=2`)
    * Involves a full reset of the Aggregator on GCP, and a manual intervention to produce new certificates
  * If possible, we will also merge #477:
    * Requires that the SPOs recompile their Signer node
    * Involves a full reset of the Aggregator on GCP, and a manual intervention to produce new certificates
  * When ready, we merge #438:
    * Transparent for SPOs
    * Requires a reset of the `Snapshots` and `Certificate Chain` (which will be bootstrapped with a `Genesis Certificate`) on the Aggregator

* We have paired on the last bug that creates flakiness in the CI in the `Bootstrap Certificate Chain w/ Genesis Certificate` [#364](https://github.com/input-output-hk/mithril/issues/364). It appears that a discrepancy occurs from time to time (~5%) on the computation of the `Next Aggregate Verification Key` between the Signers and the Aggregator. We are still investigating the issue and we should fix it shortly

* We have also paired on the issue `Implement Certification of the Mithril Verification Keys in Signer/Aggregator` [#455](https://github.com/input-output-hk/mithril/issues/455) in order to elaborate the best way to implement this feature. We have agreed on:
  * Implementing this feature in `mithril-common` in order to keep `mithril-core` chain agnostic
  * In order to guarantee that no Mithril node can interact with the core library without being authenticated (now and in the future):
    * The `mithril-core` library should be directly imported only by the `mithril-common` crate (we should probably enforce this rule in the CI)
    * A Cardano specific `ProtocolKeyRegistration` will be implemented as a wrapper around the `mithril_core::KeyReg` and added as a sub module of `crypto_helper` module
    * A Cardano specific `ProtocolInitializer` will be implemented as a wrapper around the `mithril_core::StmInitializer` and added as a sub module of `crypto_helper` module
    * We will extend the `entities::Signer` type so that it includes the Cardano specific material required for Signer certification (`Operational Certificate` of the SPO, `Signer Verification Key Signature` signed by the `KES Secret Key` of the SPO). This will allow the `Signer Verification Key Certifier` to certify that the Signer node is the genuine holder of a `poolId` on the Cardano network and of a `Mithril Signer Verification Key`
    * Another required information is the `KES Period` that can be retrieved from the `cardano-cli` and that will be retrieved through the current `Chain Observer` (using the field `qKesCurrentKesPeriod` of the command `cardano-cli query kes-period-info`)
    * We will add a new type dedicated to serialize/unserialize Cardano crypto material (that will also handle the `cborHex` conversion. This type will be able to parse a crypto file generated by the Cardano cli and convert it to `bytes`, and to export a `json` format with keys encrypted in `cborHex`. This type will be also used for the `Genesis Certificate Verification Key`.

## 2022-09-01

#### Mithril session

* We had discussions about the fixing of the flakiness of the CI that we are trying to fix in the `Bootstrap Certificate Chain w/ Genesis Certificate` [#364](https://github.com/input-output-hk/mithril/issues/364). We have paired and prepared some fixes in the `Implement Real Genesis Certificate` [#438](https://github.com/input-output-hk/mithril/pull/438). Also a fix on the `mithril-core` has been merged in order to `Avoid panics in 'StmInitializer'` [#472](https://github.com/input-output-hk/mithril/pull/472)

* We also had some talks about the migration of the Aggregator hosted on GCP to the `preview` network:
  * At first, we will decommission the `testnet` snapshotting
  * Then, it will be replaced by the `preview` network (target ETA is EOW)
  * In a second time, we will work on supporting multiple networks

* In order to work efficiently with SPOs, we will need to work with regular releases:
  * We intend to create new releases every 1/2 weeks
  * We will name our deployment environments the same way as the Cardano networks (`devnet`, `preview`, `preprod`, `mainnet`)
  * When a commit is pushed on a working branch, the `devnet` is launched in the `run-test-lab` job of the CI
  * When a commit is merged on the `main` branch, a terraform deployment will be triggered on the `preview` from the CI
  * When a `tag` is created (maybe following a specific format), a terraform deployment will be triggered on the `preprod` from the CI
  * The Signer, Client and Aggregator nodes will be released synchronously with the same tag version
  * We will probably implement a feature where if a Signer or a Client requests the Aggregator with a different version, a `400` bad request will be returned
  
* We also had discussions about the issue `Simplify the Multi Signer in Aggregator` [#398](https://github.com/input-output-hk/mithril/issues/398) and we have tried to elaborate a road map to implement it:
  * The strategy is to make the multi signer pure and let the state machine handle the state
  * We will define a clear interface for interacting with the state
  * In a second time, we will also try to enhance the state machine of the Aggregator, then of the Signer
  * We will use an event driven state machine that gets updated given a list of `(State, Event) -> ApplyTransition -> NewState` by depiling queued events. We still need to find a way to handle the synchronous responses of the http server routes

# August 2022

## 2022-08-31

#### Mithril session

* We have reviewed the new issues that have been created:
  * `permission denied issue in dev-net` [#459](https://github.com/input-output-hk/mithril/issues/459): we have hard times reproducing the issue. Therefore, we have asked the user to provide with more details about his setup. However, we have merged a PR that could fix the permission issue `Fix attempt 'Permission Denied' in devnet` [#467](https://github.com/input-output-hk/mithril/pull/467). We are waiting for a feedback of the user to see if this patch fixes the problem
  * `Provide machine-readable output for mithril-client` [#464](https://github.com/input-output-hk/mithril/issues/464): We will start working on it shortly
  
* We have received and reviewed a first PR from the community `DATA_STORE_DIRECTORY` [#465](https://github.com/input-output-hk/mithril/pull/465) that adds a missing configuration update on the Signer setup for a SPO

* We also had discussions about the PR in progress:
  * `Greg/444/sql store` [#460](https://github.com/input-output-hk/mithril/pull/460) has been merged as a first milestone of the PoC we are conductig on switching the stores to `SQLite` :muscle:. We will work on the enhancement of the iterator management (and avoid loading the full store in memory) and also on moving the actual stores in the Aggregator and Signer nodes in the nex future
  * `Implement Real Genesis Certificate` [#438](https://github.com/input-output-hk/mithril/pull/438): we need to fix the panic that occurs sometimes on the Signers and we should be able to merge the PR then. Once the PR is merged, we will be able to bootstrap a brand new `preprod` GCP Aggregator as in issue `Deploy mithril demo infra on 'preprod' network` [#457](https://github.com/input-output-hk/mithril/issues/457)

## 2022-08-30

#### Mithril session

* We have paired on the issue `Bootstrap Certificate Chain w/ Genesis Certificate` [#364](https://github.com/input-output-hk/mithril/issues/364). All the features have been implemented in the PR `Implement Real Genesis Certificate` [#438](https://github.com/input-output-hk/mithril/pull/438). However, we have some flakiness issues that we need to fix prior to merging (that must have been in the previous code and that create some `panics` in the Signer)

* We have reviewed and discussed about the PoC for implementing a `SQLite` store adapter. A first version is close to being ready with an iterator that loads all the records in memory. Once this version is stabilized, we will work on a optimizing the iterator

## 2022-08-29

#### Mithril session

* We have paired on the issue `Bootstrap Certificate Chain w/ Genesis Certificate` [#364](https://github.com/input-output-hk/mithril/issues/364). We are close to being ready to merge the PR `Implement Real Genesis Certificate` [#438](https://github.com/input-output-hk/mithril/pull/438)

* We also had discussions about:
  * Issue `use SQL store` [#444](https://github.com/input-output-hk/mithril/issues/444) for which the implementation of an iterator on top of `SQLite` is pretty complicated. We will try a simpler implementation of the iterator at first
  * Issue `Simplify the Multi Signer in Aggregator` [#398](https://github.com/input-output-hk/mithril/issues/398) for which we will dedicate a session this week

## 2022-08-26

#### Mithril session

* We have sliced and created the tickets for the new iteration

* We have cleaned up the stales branches of the repository

* We have merged the PR `Flaky tests` [#374](https://github.com/input-output-hk/mithril/pull/374) :partying_face: We now use `blst` as the crypto backend (with `portable` feature activated in the CI). We have also resetted the stores of the GCP Aggregator (as the previous keys were not compatible with `blst`)

* As we will start working on the Mithril Keys Certification we had some discussions about this feature (and about `cbor` encodings for the keys)

* Also, we have paired on the PR `Implement Real Genesis Certificate` [#438](https://github.com/input-output-hk/mithril/pull/438), that we will merge shortly

## 2022-08-25

#### Mithril session

* We have open sourced the repository!!! :tada: 

* We have reviewed the final version of the PR `Flaky tests` [#374](https://github.com/input-output-hk/mithril/pull/374) and we have paired on optimizing the `portable` feature implementation

* We also had discussions about the difficulty we face when trying to implement the `SQLite` store adapter. We will try a different approach by working the underlying crate used by the crate we are trying to implement

* We have prepared a path for the demo with the goal of `Open Sourcing` the GitHub repository :1st_place_medal::
  * Making the GitHub repository public in live :rocket:
  * Showcasing the final version of the documentation website (that we have already made public)
  * Showcasing the restoration of a `tesnet` `Cardano Node` from a `Mithril Snapshot` hosted on GCP (and also showcasing the `Mithril Explorer`)
```
# Mithril End ot End
# On devnet, with evolving undeterministic verification keys, with evolving stake distribution, with real Certificate chain (without genesis)

# Resources

## Github
google-chrome https://github.com/input-output-hk/mithril

## Website
google-chrome https://mithril.network/doc

## Explorer
google-chrome https://mithril.network/explorer/

---

# Setup demo

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
#or
git clone git@github.com:input-output-hk/mithril.git

## Checkout correct commit
cd mithril/
git checkout 2c286878d070b842cd40f63ae580456cc50c00f7
cd mithril-client && make build && cp mithril-client ../../ && cd ..
cd ..

---
# Demo: Restore a snapshot from testnet

## Prepare vars
NETWORK=testnet
AGGREGATOR_ENDPOINT=https://aggregator.api.mithril.network/aggregator
LATEST_DIGEST=$(curl -s ${AGGREGATOR_ENDPOINT}/snapshots | jq -r '.[0].digest') && echo $LATEST_DIGEST

## List snasphots
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client list

## Show snasphot details
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client show $LATEST_DIGEST

## Download snasphot
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client download $LATEST_DIGEST

## Restore snasphot
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client restore $LATEST_DIGEST
```

## 2022-08-24

#### Mithril session

* We have reviewed the PR `Flaky tests` [#374](https://github.com/input-output-hk/mithril/pull/374) that corrects the CI flakiness of `mithril-core` :partying_face: . There is still a question regarding the implementation of the `portable` feature of `blast` that we need to investigate as we are using the artifacts built by the CI to created Docker images (and in the future released binaries). Also when merging this PR we will have to reset/recreate the stores on the GCP Aggregator (as the keys currently generated with `zcash` are not compatible with the `blast`keys). We should merge at the end of the iteration. After some discussions, we have decided to use a feature `portable` in the `mithril-core` library and not to re-expose `mithril-core` from `mithril-common`. This feature will be used in the CI (tests and artifacts released) at first. We still need to understand what is different between portable and not portable `blast` (apparently related to IAS extensions that may causethe `SIGILL`) and also we will work on adapting the CI and artifacts (Docker, executable) production with the idea that we must test the artifacts that we release.

* We have reviewed the latest commits of the PR `Implement Real Genesis Certificate` [#438](https://github.com/input-output-hk/mithril/pull/438). We will continue to work on it and expect to merge it shortly

* Also, we have paired on the `use SQL store` [#444](https://github.com/input-output-hk/mithril/issues/444)

## 2022-08-23

#### Mithril session

* We have reviewed and merged the `Repository is missing a CONTRIBUTING document` [#446](https://github.com/input-output-hk/mithril/issues/446). We also had discussions about the final steps before open sourcing a branch protection rules before merging a PR ([see](https://github.com/input-output-hk/mithril/settings/branch_protection_rules/new))

* We have paired on:
  * The issue `use SQL store`[#444](https://github.com/input-output-hk/mithril/issues/444)
  * The issue `Bootstrap Certificate Chain w/ Genesis Certificate` [#364](https://github.com/input-output-hk/mithril/issues/364) that requires an update of the Aggregator runtime state machine
  * The issue `Less signatures when phi_f is increased` [#448](https://github.com/input-output-hk/mithril/issues/448) which was apparently due to the usage of a wrong value of the `Protocol Parameters`

* We have activated the `Require approvals` feature on the repository before merging new PRs (this will be needed when open sourcing the repository)

## 2022-08-22

#### Mithril session

* We have paired on numerous bug fixes and enhancements related to the flakiness of the CI:
  * `Remove quorum check in aggregator multi-signer` [#441](https://github.com/input-output-hk/mithril/pull/441)
  * `Make fake Beacon static` [#442](https://github.com/input-output-hk/mithril/pull/442)
  * `Ask for a Protocol parameters for test_setup::setup_signers` [#445](https://github.com/input-output-hk/mithril/pull/445)
  * `Fix Multi Signature Determinism` [#447](https://github.com/input-output-hk/mithril/pull/447)

* We have reviewed and merged:
  * The PR `Aggregator check existing certificate` [#435](https://github.com/input-output-hk/mithril/pull/435) which closes the issue `Aggregator is stuck in "Signing" state when epoch changes` [#431](https://github.com/input-output-hk/mithril/issues/431) :partying_face: 
  * The PR `Move Certificate Verifier to Common` [#436](https://github.com/input-output-hk/mithril/pull/436). It prepares the work to be done in the issue `Bootstrap Certificate Chain w/ Genesis Certificate` [#364](https://github.com/input-output-hk/mithril/issues/364) for which we have been talking about the steps that needs to be completed
  * The PR `add code doc & factor service initialization` [#440](https://github.com/input-output-hk/mithril/pull/440) that relates to issue `Prepare open-sourcing of repository` [#92](https://github.com/input-output-hk/mithril/issues/92)

* We had discussions about the need to handle data structure update and to have debug tools. A way to work on these two issues is to use [`SQLite`](https://www.sqlite.org/index.html) and implement a store adapter on top of it. We will run a small PoC on this implementation

## 2022-08-19

#### Mithril session

* We have merged the `Add signer integration test` [#430](https://github.com/input-output-hk/mithril/issues/430) :partying_face: 

* We have also reviewed the first PR of the issue `Aggregator is stuck in "Signing" state when epoch changes` [#431](https://github.com/input-output-hk/mithril/issues/431) that will be merged shortly. We will pair on the second part of the issue which requires some modifications of the Snapshots store

* We had also discussions about the `Mithril Keys Certification`:
  * We have reviewed the PR `New STM registration procedure` [#433](https://github.com/input-output-hk/mithril/pull/433)
  * We still need to find out how to retrieve all the information needed (`KES Key period` with Cardano Cli and `Cold Verification Key` maybe from the Core Cardano Node)
  * We were wondering if the `KES Keys` are renewed by overwriting the files. If this is he case, it means that we would need to reconfigure the Signer node after renewal of the keys
  * The Signer does 2 new things during key registration:
    * Sign the Mithril Verification Key with the `KES Secret Key` to produce a `KES Signature`
    * Send the `Operational Certificate`, the `Cold Verification Key`, the `KES Period` and the `KES Signature` to the Aggregator during the registration process
  * The Aggregator will verify the authenticity of the `Pool Id` and the associated `Mithril Verification Key` during the registration of the Signer. It will allow the Aggregator to match the `Pool Id` with the `Stake Share` retrieved from the Cardano Node. We still need to check if the `Operational Certificate`, the `Cold Verification Key`, the `KES Period` and the `KES Signature` need to be stored on the Aggregator
  * For now, the Core library will keep computing the Merkle trees the same way and use only the Stakes from the registered Signers (and not from the whole Cardano Network)
  * Before we merge this PR, we will need to have a running SPO node on GCP (that needs to be configured) so that we don't miss epochs in the Certificate Chain

* We had also talks about the `Genesis Keys`:
  * We will probably store the `Genesis Keys` with the same codec as the other keys used in Mithril (by using `serde` (de)serialization and `base64` encoding) in the first place
  * However, the `Genesis Keys` used by the Cardano Node seem to be using a `cbor` format. We will try to handle this encoding instead
  * Another question that was raised is where can we find the `mainnet` `Genesis Verification Key`?


## 2022-08-18

#### Mithril session

* We have reviewed and will merge shortly the latest modifications of the issue `Add signer integration test` [#430](https://github.com/input-output-hk/mithril/issues/430) 

* We have paired on understanding and fixing a bug on the Aggregator `Aggregator is stuck in "Signing" state when epoch changes` [#431](https://github.com/input-output-hk/mithril/issues/431). Some PRs that fix the problem are in progress and will be merged shortly

* Following the occurrence of this bug, we have thought that it would be a good idea to implement a `Max Error` feature for a runtime cycle: if the runtime is in error `M` times in a row for the same state, the Aggregator runtime would panic. This would also help us spot early problems in state transitions

* We had also discussions about the `Mithril Keys Certification`:
  * In order to verify the SPO that is running a Mithril Signer, we will sign the `Mithril Verification Key` with the `Cardano Hot Secret Key` aka `KES.skey` and we will verify it with the `Cardano Hot Verification Key` aka `KES.vkey` that is stored inside the `Operational Certificate` of the Cardano Node of the SPO
  * Every 6 epochs, the `KES Keys` are rotated and a new `Operational Certificate` will be issued. This means that we need to retrieve the current `Operational Certificate` at each epoch (before the Signer registers its keys with the Aggregator)
  * We will try to stay on the `Cardano Relay Node` and avoid if possible to work with the `Block Producing Node`. It means that the `PoolId` which is the hash of the `Cold Verification Key` should be declared by the SPO (and also verify that it matches with the one included in the `Operational Certificate`)
  * The `Mithril Verification Key Signature` must be verified on the Signer at startup and also on the Aggregator during registration
  * We will include the `KES.skey` siging of the `Operational Certificate` in the core library
  * We will maybe use the `Cardano Cli` to verify the signatures as it will require less work at first. This code should be incorporated into the core library when we go to mainnet
  * We also need to find a way to retrieve the `Operational Certificate` from the `Cardano Cli`

## 2022-08-17

#### Mithril session

* We have reviewed and merged the PR `Certificate chain integration test for Aggregator` [#424](https://github.com/input-output-hk/mithril/pull/424).It should fix some bugs related to issue `Produce valid certificate chain for several epochs on Devnet` [#396](https://github.com/input-output-hk/mithril/issues/396)

* We have also reviewed and paired on the `Greg/317/signer integration test` [#426](https://github.com/input-output-hk/mithril/pull/426). It should be merged shortly

* We have also discussed about the `Certificate Chain`:
  * `Epoch Gap`: We will work in the first place on handling the Epoch Gap with using the latest "certified" stake distribution to sign the current epoch as defined in the previous Research/Engineering session. This will be done when the `devnet` is working smoothly. The mechanism needs to:
    * Detect a gap in the `Certificate Chain` in the Aggregator
    * Modify the `Beacon` of the `Pending Certificate` to use the previous `Epoch` in the Aggregator
    * Make the Signers use the `Epoch` from the `Beacon` of the `Pending Certificate` in order to select the `Protocol Initializer` and `Stake Distribution` to use to produce `Single Signatures`
  * `Multiple Protocol Parameters`: the Aggregator can try multiple sets of parameters (with equivalent security level) on the gathered `Single Signatures` in order to produce the most efficient `Multi Signature`. It will try the harder to reach parameters first. The only constraints on the parameters are:
    * They must share the same parameter `phi_f` value that is used to create `Protocol Initializer`
    * The Signers must use the worst case parameters (the one with the highest number of lottery attempts `m`)
  * `Genesis Certificate`: We will try to put in place a process in the `testnet` that is as close as possible as what we will deploy on the `mainnet`. The genesis mechanism would the as follows:
    * The Aggregator must wait until a `Genesis Certificate` is available before appending any Certificate to the chain
    * In the mean time, the Signers will be able to proceed to the key registration
    * At a manually selected epoch (preferably at the beginning of the epoch), the `Genesis Certificate Bootstrap` will happen
    * Once the `Genesis Certificate` is saved in the Aggregator store, it will be able to produce valid `Certificates` and to append them to the chain. This should start occurring at the next epoch.
    * The `Genesis Certificate Bootstrap` will be done as follows:
      * Export the `payload/message` to be signed in the `Genesis Certificate` from the Aggregator (via cli) and store a `Proto Genesis Certificate` (unsigned)
      * Use the `Genesis Private Key` to sign this `message` and create a `Genesis Signature` (cold process, done out of Mithril Network on the `mainnet`, can be done via Mithril cli on the `testnet` and `devnet`)
      * Import the `Genesis Signature` back in the Aggregator and update the `Proto Genesis Certificate` and convert it to a definitive `Genesis Certificate` (metadata will be updated and hash needs to be recomputed, done via cli)
  * `Mithril Keys Certification`: This subject is still under definition, but some issue arose about:
    * Do we need to run a Mitril Signer on the `Block Producing Node` just for this certification (the one that holds the cold keys required to sign and that is closed to the outside)? Or is this operation done by the Cardano Node itself?
    * The Mithril Signer will be running on the `Relay Node`, the one that is opened to the outside world (and does not have access to the hot keys)

#### Daedalus/Lace Session

* This was the first meeting with the `Daedalus/Lace` team. The goal was to understand each other needs and to setup short term goals and working environment

* `Daedalus` end of life will happen soon and `Lace` will replace it (with an Open Source approach). `Lace` will also handle a light client wallet

* We showcased the restoration of a `Cardano Node` on the `testnet` thanks to a `Mithril Snapshot` 

* Questions discussed:
  * Is it possible to restore not the full immutable database, but instead work with the range of missing files? (Answer is yes, but not on the first version as the feature is not implemented yet)
  * How secured is Mithril and the downloaded snapshot? (Answer is fully secured by design, %age of SPOs participating, and protocol parameters selection)
  * Who pays for the bandwidth? (Answer is IOG for the Aggregator that it currently hosts, and each Aggregator provider when multiple are available. Also we have plans for using peer to peer networks for hosting the archives)
  * What about Utxo set? (Answer is not implemented yet, but will allow Mithril to handle light wallets)
  * What about the new `testnet`? (Answer is we need to work in that issue, but the new testnet is not stable enough at the moment)
  * Do the Mithril client binaries exist for Linux, macOS and Windows? (Answer is not yet but easy to do, will be part of the work)
  * How to communicate with a Mithril Client? (Answer is stdout or text file in a first version, then IPC later. It will provide a percentage of completion and error/log messages. Will work the same whether running on Daedalus or Lace)
  * How to integrate Mithril snapshot restoration in the wallet? (Answer is by being a part of the `Cardano Launcher` module of the wallet. Once the archive is extracted, Mithril is not used/needed anymore)

* Next steps for the PoC:
  * Setup another meeting to create technical tasks in Jira/Github Projects with engineers
  * Create a dedicated private Slack channel with members from the 2 teams

## 2022-08-11

#### Mithril session

* We have reviewed the PRs about:
  * Integration tests on the Signer (incoming)
  * `Add Store Protocol Parameters in Aggregator` [#385](https://github.com/input-output-hk/mithril/issues/385) that is ready to be merged

* All our efforts have paid off and we now have the GCP Aggregator working smoothly, see issue  `Produce valid certificate chain for several epochs on Testnet`[#397](https://github.com/input-output-hk/mithril/issues/397). However, we will monitor it closely to be sure that there are no other snapshot producing blockers

* Also we have noticed that the refresh rate of the runtime interval of the Mithril nodes (especially the Aggregator) seem to have a high impact on flakiness of the CI/devnet. We are still activaly investigating this issue `Produce valid certificate chain for several epochs on Devnet`[#396](https://github.com/input-output-hk/mithril/issues/396), however the flakiness is now considerably mitigated

* We have also prepared the demo path:
```
# Mithril Certificate Chain
# On devnet, with evolving undeterministic verification keys, with evolving stake distribution

# Resources

## Github
google-chrome https://github.com/input-output-hk/mithril

## Architecture
google-chrome https://mithril.network/doc/mithril/mithril-network/architecture

## Certificate Chain
google-chrome https://mithril.network/doc/mithril/mithril-protocol/certificates

## Explorer
google-chrome https://mithril.network/showcase/

---

# Setup demo

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
#or
git clone git@github.com:input-output-hk/mithril.git

## Checkout correct commit
cd mithril/
git checkout 4325260ec657b4cde0d4be5c6ff2a23241f2d886
cd mithril-client && make build && cp mithril-client ../../ && cd ..

---
# Demo: Download & Restore Latest Snapshot All In One (~20 min)
NETWORK=testnet && AGGREGATOR_ENDPOINT=https://aggregator.api.mithril.network/aggregator && LATEST_DIGEST=$(curl -s ${AGGREGATOR_ENDPOINT}/snapshots | jq -r '.[0].digest') && echo $LATEST_DIGEST && NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client list -vvv && NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client show $LATEST_DIGEST -vvv && NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client download $LATEST_DIGEST -vvv && NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client restore $LATEST_DIGEST -vvv

NETWORK=testnet && AGGREGATOR_ENDPOINT=https://aggregator.api.mithril.network/aggregator && LATEST_DIGEST=$(curl -s ${AGGREGATOR_ENDPOINT}/snapshots | jq -r '.[0].digest') && echo $LATEST_DIGEST && NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client list && NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client show $LATEST_DIGEST && NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client download $LATEST_DIGEST && NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client restore $LATEST_DIGEST

--- 
# Demo: Launch a Mithril Network explorer

## Change directory
cd mithril-showcase

## Build website
make dev

## Open explorer
google-chrome http://localhost:3000/showcase

--- 
# Demo: Bootstrap and start a Mithril/Cardano devnet

## Change directory
cd mithril-test-lab/mithril-devnet

## Run devnet with 1 BTF and 2 SPO Cardano nodes
MITHRIL_IMAGE_ID=main-4325260 NUM_BFT_NODES=1 NUM_POOL_NODES=2 EPOCH_LENGTH=45 SLOT_LENGTH=1.0 DELEGATE_PERIOD=90 ./devnet-run.sh

## Watch devnet logs
watch -n 1 LINES=5 ./devnet-log.sh

## Watch devnet queries
watch -n 1 NODES=cardano ./devnet-query.sh

## Visualize devnet topology
./devnet-visualize.sh

## Stop devnet
./devnet-stop.sh

# Client
## Get Latest Snapshot Digest
NETWORK=devnet
AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator
LATEST_DIGEST=$(curl -s ${AGGREGATOR_ENDPOINT}/snapshots | jq -r '.[0].digest')
echo $LATEST_DIGEST

## List Snapshots
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client list

## Show Latest Snapshot
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client show $LATEST_DIGEST

## Download Latest Snapshot (Optional)
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client download $LATEST_DIGEST

## Restore Latest Snapshot
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client restore $LATEST_DIGEST

## All at once
NETWORK=devnet && AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator && LATEST_DIGEST=$(curl -s ${AGGREGATOR_ENDPOINT}/snapshots | jq -r '.[0].digest') && echo $LATEST_DIGEST && NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client list && NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client show $LATEST_DIGEST && NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client download $LATEST_DIGEST && NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT ./mithril-client restore $LATEST_DIGEST
```

## 2022-08-10

#### Mithril session

* We have reviewed and merged the issue `Add state machine runtime Signer` [#317](https://github.com/input-output-hk/mithril/issues/317) :partying_face: it apparently solves the problem that prevented the creation of certificates because signer registration was not done properly at each epoch

* We have also reviewed and merged the issue `Add/Use Protocol Initializer Store in Signer` [#362](https://github.com/input-output-hk/mithril/issues/362). The non deterministic verification keys have been rolled back and a bug has been fixed in the `Clerk` computation . With invariant `Stake Distribution`, the network is able to generate a valid `Certificate Chain` :muscle: 

* We still have some flakiness occurring when the stake distribution changes and we are actively investigating them

#### Mithril Research/Engineering sync

* This was the first official meeting to synchronize Research and Engineering teams. This meeting will take place every 2 weeks

* We have mainly discussed about how to handle an `Epoch gap in the Certificate Chain` (see `Mithril Client fail to validate certificate chain if the previous certificate is more than one epoch older` [#377](https://github.com/input-output-hk/mithril/issues/377):
  * Having no epoch gap in the Certificate Chain is mandatory to guarantee the security of the protocol an avoid "long range" attacks
  * `Re-genesis` the Certificate Chain is always possible and "nuclear" option used if nothing else works
  * In case of multiple Aggregators, downloading a valid chain from another Aggregator is possible
  * Also an Aggregator should be able to try different protocol parameters in order to produce the multi signature:
    * They would provide the same security level
    * But the first tried would produce lighter signatures (whereas the quorum would be harder to be reached)
    * If a multi signature is produced, no other tries
    * If not, a different set of parameters is tried
  * If an Aggregator is not able to produce a valid certificate at epoch `n`, and is now at epoch `n+1`:
    * It should use the previously valid stake distribution (`next AVK`) in certificate at epoch `n-1`
    * Instead of the stake distribution at epoch `n` which is not validated
    * And produce a certificate for epoch `n+1`

## 2022-08-09

#### Mithril session

* We have paired on the `Add state machine runtime Signer` [#317](https://github.com/input-output-hk/mithril/issues/317) and `Add/Use Protocol Initializer Store in Signer` [#362](https://github.com/input-output-hk/mithril/issues/362) issues all day long. We hope to merge very shortly :muscle: 

* We have also had discussions on the `Add Store Protocol Parameters in Aggregator` [#385](https://github.com/input-output-hk/mithril/issues/385): this implies that the `Next Protocol Parameters` are broadcasted in the `Pending Certificate` of the Aggregator

## 2022-08-08

#### Mithril session

* We have reviewed and merged all the PRs that relate to issue `Configure SSL certificate for Mithril Aggregator GCP` [#324](https://github.com/input-output-hk/mithril/issues/324). The showcase is now working correctly on the production documentation website and it will be activated in the navbar shortly :partying_face: 

* We have reviewed and paired on the issue `Add state machine runtime Signer` [#317](https://github.com/input-output-hk/mithril/issues/317) that is a blocker for 3 other issues so that we can complete it asap and not jeopardize the demo of the iteration. There is still much work to do and some questions are still open (in particular regarding the epoch that should be used: from the Cardano node or the Pending Cetificate). This is our main focus for the following days

## 2022-08-05

#### Mithril session

* We have reviewed some work that has been done yesterday on the `Add state machine runtime Signer` [#317](https://github.com/input-output-hk/mithril/issues/317)

* We have also created new issues (wth high priority) related to fixes/optimizations that need to be implemented to:
  * `Produce valid certificate chain for several epochs on Testnet` [#397](https://github.com/input-output-hk/mithril/issues/397)
  * `Produce valid certificate chain for several epochs on Devnet` [#396](https://github.com/input-output-hk/mithril/issues/396)

* Following our conversations from the previous days, we created an issue `Simplify the Multi Signer in Aggregator` [#398](https://github.com/input-output-hk/mithril/issues/398) that will conduct a study on what is the best strategy to enhance the Multi Signer

## 2022-08-04

#### Mithril session

* We had discussions about how we can handle missing certificates for some epochs in the `Certificate Chain`. The problem is tricky and could be solved by:
  * Using a higher epoch offset and embedding in the signed message multiple `Next AVKs`. This could work, but would be cumbersome (as the Signers would have to wait more epochs before being able to sign)
  * Use the Aggregator beacon to handle certificate creation for an epoch at a later epoch when network is back up. This means that the Aggregator is in charge of broadcasting the epoch to be used by the Signers to individually sign. This solution is likely to be the  most simple to deploy, but it might not cover all of the cases that would be responsible for an epoch drop in the chain (for example if the Signers were not able to gather previous Stake Distribution on their end)
  * In a multiple Aggregator network, if an Aggregator misses an epoch (due to networking or operations trouble), it should be able to recover the chain by retrieving from any other up to date aggregator)
  * A last option to cover such an epoch drop would be to re genesis the chain (will always work, but hard to operate)

* We have also talked about the `Multi Signer` of the Aggregator and the issue `Reunite Beacon Store/Provider Aggregator` [#363](https://github.com/input-output-hk/mithril/issues/363). We have decided to replace the `Beacon Store` dependency with a `Beacon` that is fed by the runtime. Also, we have agreed that this module could be simplified and we will work on that step by step. Maybe we can split the module in sub modules and we should wait for the Certificate Chain to be fully functional before making to impacting modifications. In the mean time, we agreed on pairing whenever breaking modifications are applied we should be doing them in pair

* We have paired intensively on the issue `Add state machine runtime Signer` [#317](https://github.com/input-output-hk/mithril/issues/317)

* A last point we have discussed is that we should define a dedicated type for handling serialized keys from the Core library

## 2022-08-03

#### Mithril session

* We have reviewed and merged a PR `Improve aggregator dependencies management` [#382](https://github.com/input-output-hk/mithril/pull/382) regarding some optimization on the dependency management in the Aggregator

* We have discussed about the issue `Add state machine runtime Signer` [#317](https://github.com/input-output-hk/mithril/issues/317) and we have stated that:
  * We will use the `Beacon Provider` from the Aggregator in the Signer, which implies that the module will be moved to the `mithril-common` folder
  * The `Immutable Digester` will be fed with a `Beacon` at which it will compute the digest
  * The Signer will not rely any more on the `Beacon` retrieved from the `Pending Certificate` of the Aggregator
  * We will also paired on this issue after these adjustments have been done

## 2022-08-02

#### Mithril session

* We have reviewed the PRs that have been done last week and took some time to talk about the epoch offset used to implement the Certificate Chain

* We have discussed about several topics:
  * The flakiness of the CI that was partially fixed, but sometimes another error occurs which is apparently related to a gap in the certificate chain (one epoch is not signed). We will investigate that issue and also work on the possibility of verifying AVK signed certificates up to `N` previous epochs to avoid breaking the chain (currently `N` is 1, it could be a parameter of the Client). Also the code to verify a certificate could maybe be optimized for clarity (too many intricate `match`)
  * Implementing a `Service Builder`in the Aggregator to simplify usage of dependencies
  * Removing the `Beacon Store` (see issue `Reunite Beacon Store/Provider Aggregator`[#363](https://github.com/input-output-hk/mithril/issues/363)) and using only the `Beacon Provider` instead. This also means that we need to create a store for the `States` of the state machine of the Aggregator. This will allow the Aggregator to restart gracefully (and not sign the same `Immutable File Number` multiple times)
  * Improving the source of the `Immutable File Number` that should be only the responsibility of the `Chain Observer` and use this source to feed to the `Immutable Digester` (who should only be responsible for computation of the digest)
  * Also, the computation of the digest takes too long. An optimization would be to cache the digest of each immutable files and compute the digest as a root of a Merkle tree for example. This would require to compute almost only the hash of the latest `Immutable File Number` and would drastically reduce the time and CPU resources needed for computation
  * We could simplify state stores parameters by using only one `Store Directory` and use it as a prefix for all the stores data path. This would greatly reduce the complexity of the setup of the nodes and would avoid impacting other resources each time a new to store is added (GCP, test lab, ...)
  * Also in order to simplify querying and debugging of the stores we could:
    * Implement a `SQLite` adapter
    * Provide specific tools for retrieving/gathering the data from the stores
* We also agreed that some efforts are still needed to stabilize the system so that 
  * Snapshots and certificates are producing consistently (there are many hiccups on GCP)
  * The Signer seems to be mainly responsible for this and the ongoing re factorization and improvements in progress should allow it shortly 

# July 2022

## 2022-07-22

#### Mithril session

* We have reviewed the latest developments for the issue `Implement certificate chain Aggregator/Signer/Client` [#316](https://github.com/input-output-hk/mithril/issues/316). The PR has been merged :partying_face: 

* The PR `Set indices to be represented as vectors instead of unique` [#351](https://github.com/input-output-hk/mithril/pull/351) has been merged and thus closes the issue `Optimize single signature in Mithril Aggregator/Signer/Core` [#296](https://github.com/input-output-hk/mithril/issues/296) :tada: 

* We have reviewed and talked about the issue `Add integration tests in Mithril Aggregator` [#284](https://github.com/input-output-hk/mithril/issues/284) which should be ready to be merged shortly

* We have also reviewed the developments in progress of the website `Showcase` section of issue `Showcase snapshots/certificate pending on doc website` [#315](https://github.com/input-output-hk/mithril/issues/315). The first results look very good and we are keen on seeing it live on the website! As there is not always a `Pending Certificate` available, we were asking ourselves if maybe we could add a `/beacon` route on the Aggregator API that would display the current `Beacon` :thinking: 

## 2022-07-21

#### Mithril session

* We have reviewed the showcase interface in its first version `Showcase snapshots/certificate pending on doc website` [#315](https://github.com/input-output-hk/mithril/issues/315).It is working and displays the first information retrieved from the Aggregator. Some more work needs to be done in order to complete the issue

* We have reviewed and talked about the `Implement certificate chain Aggregator/Signer/Client` [#316](https://github.com/input-output-hk/mithril/issues/316): there seem to be a problem with the stake distribution update that prevents the Aggregator to produce multi signatures. Some investigation are in progress. If the fix is not obvious, a feature flag will be activated to allow the merging of the PR

* We have discussed and contributed to the issue `Optimize single signature in Mithril Aggregator/Signer/Core` [#296](https://github.com/input-output-hk/mithril/issues/296), specifically about the dedupliction of the won lottery indices. The PR should be merged shortly

## 2022-07-20

#### Mithril session

* We have reviewed and paired on the `Add integration tests in Mithril Aggregator` [#284](https://github.com/input-output-hk/mithril/issues/284). It is still under progress for the implementation of the _Happy Path_, but will be ready to merge shortly

* We have reviewed the `Implement certificate chain Aggregator/Signer/Client` [#316](https://github.com/input-output-hk/mithril/issues/316). Some enhancements will be done in the `End to End Tests Runner` and the PR should be merged shortly.

* We have discussed about the short term fix for the issue `Signer can not sign after restart (UnregisteredVerificationKey)` [#361](https://github.com/input-output-hk/mithril/issues/361). We agreed to switch temporarily to a deterministic `Verification Key` generator. The fix has been merged and works as expected on GCP :partying_face: The long term fix will be implemeted in `Add/Use Protocol Initializer Store in Signer` [#362](https://github.com/input-output-hk/mithril/issues/362)

* We also had discussions about the `Showcase snapshots/certificate pending on doc website` [#315](https://github.com/input-output-hk/mithril/issues/315) issue and listed some nice to have features:
  * Use for the demo with the `devnet` in local website
  * Have a refresh every `30s` on the first page
  * Implement responsive design pages

## 2022-07-19

#### Mithril session

* The tickets of the current iteration have been sliced and created in the board

* We have reviewed and paired on the issue `Add integration tests in Mithril Aggregator` [#284](https://github.com/input-output-hk/mithril/issues/284). The `AggregatorConfig` struct was wrongly holding a reference to the `DependencyManager` which was preventing from using the full features of the `DumbImmutableFileObserver` (that will power the newly added tests).

* We have also talked about how the `Showcase` section of the documentation website and the type of information that would be displayed. A first version could showcase:
  * The `Pending Certificate` if it exists, and the list of the latest `Snapshots` on a first page
  * The `Snapshots` provides a link to the associated `Certificate` details on a new page
  * The `Certificate` provides a link to the `Previous Certificate` in the chain if it exists

## 2022-07-18

#### Mithril session

* We have made a review of the PRs that have been merged during the previous iterations and of the **technical debt** that we have accumulated so far. We have decided to take some time to lower this debt during the current iteration

* Here is a list of the issues that have been listed as such:
  * Add and use a `Verification Key Store` in the Signer
  * The previous issue should fix a bug that makes the Signer to not recognize its `Verification Key` in the `Signers` list retrieved from the `Pending Certificate` (and trigger a `UnregisteredVerificationKey` error) after a restart (due to the randomness of the `Verification Keys`)
  * Reunite the `BeaconStore` and the `BeaconProvider` in the Aggregator (we need to check if we want to remove completely the `BeaconStore`)
  * The previous issue should fix a bug that makes the Aggregator create a new `Pending Certificate` for a `Beacon` that already has a `Certificate`
  * A bug that makes the Aggregator disk saturate (because the temp snapshot archive file is not deleted after upload)

## 2022-07-13

#### Mithril session

* We have reviewed the PR `Add certificate chain Aggregator/Signer/Client` [#355](https://github.com/input-output-hk/mithril/pull/355/files) in relation with `Implement certificate chain Aggregator/Signer/Client` [#316](https://github.com/input-output-hk/mithril/issues/316) and discussed about some small adjustments that will be done shortly

* We have also reviewed and merged the `Enhance documentation website` [#356](https://github.com/input-output-hk/mithril/pull/356) with:
  * The enhanced `Glossary` section of the website
  * The enhanced `Mithril Certificate Chain in depth` page


## 2022-07-12

#### Mithril session

* We have paired on the bug of the issue `Fix test lab CI flakiness` [#352](https://github.com/input-output-hk/mithril/issues/352):
  * A fix to the single signer of the Mithril Signer was applied (concerning the late instantiation of the protocol initializer) 
  * We fine tuned the runtime intervals of the Signer and Aggregator nodes (which were running with the same cadence and thus was a source of flakiness)
  * We made some tests with `2` signers and an epoch offset of `-1` and the execution time of the test lab is still very good (~2m 30s)
  * We will merge with `2` signers and an epoch offset of `0` at first (as there are still some unexplained delays in signer registration with a non `0` epoch offset)
  * We have also identified an optimization when producing the CI run attempts artifacts (to separate them clearly). It will be included in this PR

* We also discussed about the ongoing issues:
  * `Optimize single signature in Mithril Aggregator/Signer/Core` [#296](https://github.com/input-output-hk/mithril/issues/296) 
  * `Implement certificate chain Aggregator/Signer/Client` [#316](https://github.com/input-output-hk/mithril/issues/316)

* We have paired on the issue `Optimize single signature in Mithril Aggregator/Signer/Core` [#296](https://github.com/input-output-hk/mithril/issues/296), on the PR `Set indices to be represented as vectors instead of unique` [#351](https://github.com/input-output-hk/mithril/pull/351) in order to find the best way to deduplicate indices of the single signatures before generating a multi signature. We will continue pairing on this tomorrow.

## 2022-07-11

#### Mithril session

* We have talked about solving the flakiness of the test lab in the CI. The solution is under development and the new version of the end to end test runner along with the activation of the epoch offset should work. At the same time, the parameters of the `devnet` are fine tuned in order to keep the fast test execution time. A PR `Lessen test lab flakyness` [#350](https://github.com/input-output-hk/mithril/pull/350) has been pushed and will be merged shortly

* The website documentation enhancements has been reviewed in the PR `Enhance documentation website` [#349](https://github.com/input-output-hk/mithril/pull/349). It will be merged shortly and will deploy the following changes:
  * Enhanced `Getting Started` pages
  * Enhanced `Developer Docs > Mithril Network` pages
  * Reorganized `About Mithril` section with clear `Mithril Protocol` and `Mithril Network` menus

## 2022-07-08

#### Mithril session

* We have reviewed the work in progress regarding the integration tests of the Aggregator runtime of this issue `Add integration tests in Mithril Aggregator` [#284](https://github.com/input-output-hk/mithril/issues/284). We had discussions about the purpose of the tests and decided to use the runtime tests as unit tests and work on a happy path scenario with the full node for the integration test.

* We have reviewed the issue `Cannot sync a cardano-node using latest snapshot on GCP` [#344](https://github.com/input-output-hk/mithril/issues/344). After investigations, it appears that the issue is linked to the `1.35.0` version of the Cardano node and is fixed in the `1.35.1`

* We also had discussions about the use of `nigthly`/`pre-release`/`release` tags (and packages & environments). We will start with the `nightly` one

* Also, the CI is very flaky at this time (mainly because the test lab is failing due to using the same epoch for registration and signing). We have decided to activate an epoch offset of `-1` and to work on fine tuning the `devnet` to accelerate the production of immutable files and epochs. This should fix the problem and should be available shortly.

## 2022-07-07

#### Mithril session

* We have reviewed and closed the `Enhance runtime state machine Aggregator` [#323](https://github.com/input-output-hk/mithril/issues/323) issue which will prevent the Aggregator to update the stake distribution too often

* We have also merged some bug fixes and enhancements:
  * `fix a bug in Beacon PartialOrd` [#330](https://github.com/input-output-hk/mithril/pull/330)
  * `Add 'latest' tag to Docker images` [#334](https://github.com/input-output-hk/mithril/pull/334)
  * `Update 'cardano-cli' to version 1.35.0 on GCP` [#335](https://github.com/input-output-hk/mithril/pull/335)
  * `Clean 'CertificatePending' entity` [#331](https://github.com/input-output-hk/mithril/pull/331)
  * `Enhance documentation website` [#332](https://github.com/input-output-hk/mithril/pull/332)

* We have paired on the `Optimize single signature in Mithril Aggregator/Signer/Core` [#296](https://github.com/input-output-hk/mithril/issues/296) that should be merged shortly

## 2022-07-06

#### Mithril session

* We have paired on getting the project one step further toward open sourcing:
  * Creating a service account so that we are autonomous in managing the cloud operations (Aggregator hosting and Terraform on the CI)
  * Activating the `Discussions` feature on the repository
  * Finding how to correctly handling the `latest` tagging of Docker images (such as what has been done on [`hydra`](https://github.com/input-output-hk/hydra-poc/blob/master/.github/workflows/docker.yaml))
  * Finding a way to add an automatically renewing SSL certificate to the Aggregator API (with `Let's encrypt`)
  * Reviewing the new documentation tutorial pages (that need a second pair of eyes and beta testers to verify that they are functional and easy to use) 

* We had discussions about:
  * **Upgradable protocol parameters**: the Aggregator will keep on broadcasting the `Protocol Parameters` used for the current epoch and they will be stored y the Signers (along with the `Verification Keys` for easy retrieval and usage)
  * **Epoch offsetting strategy**: the `-1` and `-2` that are used to work with the `Stake Distribution` and the `Verification Keys` are well defined constants that will probably never change (as they provide sufficient security). It is therefore better to use them as _hard-coded_ constants that will be provided at compilation time for the Signer and the Aggregator, than as an information provided at runtime by the Aggregator
  * **Certificate Chain Verification Requirements**: The `multi signatures` embedded in the `Certificates` must be verifiable even though the cryptographic library has evolved along the way
    * The message signed needs to be switched to a `map` format where we are free to add new entries without breaking the chain validation (today only with a `immutable_digest` entry and later with other such as `utxo_set` for example)
    * We could maintain a set of `verifier` functions in the core library for each earlier version (could be cumbersome)
    * We could add a `verifier` function compiled in `WASM` that is stored in the certificate
    * We could add a `format migration` feature to the certificate chain
    * We could add `milestone genesis certificates` that would provide a complimentary signature to certificates (produced with the `genesis keys` in the certificate) from time to time (e.g. every `N` epochs or as soon as a break in backward compatibility is introduced in the code)
    * We could also implement such a mechanism automatically by using the Cardano chain (but that would involve posting a transaction on it)
  * **Releases packaging**: In order to facilitate the distribution of the nodes (particularly to the SPO) and to have a broad adoption of the protocol, we will need to work on deploying packages for each release (`.deb`, `.rpm`, ...) with the CI

## 2022-07-05

#### Mithril session

* We have reviewed and merged the following PRs:
    * `User Manual & Getting Started documentation` [#321](https://github.com/input-output-hk/mithril/pull/321)
    * `Enhance Signer re-registration` [#322](https://github.com/input-output-hk/mithril/pull/322)

* We have paired on updating the state machine of the Aggregator runtime so that it computes the stake distribution only once for an epoch:

![Mithril](https://user-images.githubusercontent.com/5566665/177405789-18ce60d2-3b88-4578-a368-004d282e2bc6.jpg)

* We have also paired on creating the state machine of the Signer runtime:

![Mithril2](https://user-images.githubusercontent.com/5566665/177406172-8feccb1c-ef22-488f-a37b-b6281358cf74.jpg)

* During this pairing session we had many discussions about:
  * The usefulness of the `Beacon` used in the certificate pending 
  * The fore coming work that will be done regarding the `Certificate Chain` implementation
  * And some long term implications of the multiple Aggregators running and what it means on how we compute the multi signatures

## 2022-07-04


#### Mithril session

* The tickets of the current iteration have been sliced and created in the board

* We have reviewed and merged the PR `Improve UI/UX documentation website` [#309](https://github.com/input-output-hk/mithril/pull/309). The UI/UX review comments have been taken into account in their vast majority. The website content is under redaction and this work will continue during the iteration

* We had a session related to the `Certificate Chain` which goal was to:
  * Specify which information to embed in the `Genesis Certificate`
  * Specify which information to embed in the other certificates of the chain
  * Define how to link the certificates to each others
  * Define how to verify a certificate
  * Some questions remain such as:
    * Is the Mithril `Epoch 0` an empty epoch (which means no other certificate than the Genesis one will be produced)?
    * What is the exhaustive list of information that we need to embed in the `Medata(p,n)` group? (Among `Certificate Version`, `Protocol Parameters`, `Dates`, `Signers List` which included their single signature in the multi signature)
  * Here is a diagram that summarizes the structure of the chain: (see on [`miro`](https://miro.com/app/board/o9J_lKq5Szc=/?moveToWidget=3458764528672303874&cot=14))

[![Mithril](https://user-images.githubusercontent.com/5566665/177158950-c49cb394-932c-4e6f-9c80-17c77569e916.jpg)](https://user-images.githubusercontent.com/5566665/177158950-c49cb394-932c-4e6f-9c80-17c77569e916.jpg)

* We have paired and merged the last step of retrieving the real Stake Distribution from the Cardano node `Use SD from cardano-cli in Aggregator/Signer` [#314](https://github.com/input-output-hk/mithril/issues/314) :partying_face: 

# June 2022

## 2022-06-30

#### Mithril session

* We have reviewed and merged one of the latest stage of the GCP Aggregator stabilization for this issue `Stabilize GCP Aggregator` [#273](https://github.com/input-output-hk/mithril/issues/273)

* We have paired on the `Retrieve SD from cardano-cli in Aggregator/Signer` [#275](https://github.com/input-output-hk/mithril/issues/275) issue and we have merged the real `epoch` retrieval from the Cardano node. There is still a problem with the Docker images that crash because of a version issue of `glibc` (version `2.29` is expected but not available on the `debian:buster-slim` image used). We will fix the problem by using a different base image for the Docker files.

* Also we have paired on preparing the demo path:
  * Road map to Open Sourcing
  * Workshop summary presentation (see [`miro board`](https://miro.com/app/board/o9J_lKq5Szc=/?moveToWidget=3458764528543356358&cot=14))
  * End to end demo on `devnet` with `real` Epoch Retrieval from `Cardano` node:
```
# Setup demo

## Checkout correct commit
cd mithril/
cd mithril-client && make build && cp mithril-client ../../ && cd ..
rm -rf mithril

--- 
# Demo: Bootstrap and start a Mithril/Cardano devnet

## Change directory
cd mithril-test-lab/mithril-devnet

## Run devnet with 1 BTF and 2 SPO Cardano nodes
NUM_BFT_NODES=1 NUM_POOL_NODES=2 ./devnet-run.sh

## Watch devnet logs
watch -n 1 LINES=5 ./devnet-log.sh

## Watch devnet queries
watch -n 1 ./devnet-query.sh

## Visualize devnet topology
./devnet-visualize.sh

## Stop devnet
./devnet-stop.sh

# Client
## Get Latest Snapshot Digest
LATEST_DIGEST=$(curl -s http://localhost:8080/aggregator/snapshots | jq -r '.[0].digest')
echo $LATEST_DIGEST

## List Snapshots
NETWORK=devnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-client list -vvv

## Show Latest Snapshot
NETWORK=devnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-client show $LATEST_DIGEST -vvv

## Download Latest Snapshot (Optional)
NETWORK=devnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-client download $LATEST_DIGEST -vvv

## Restore Latest Snapshot
NETWORK=devnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-client restore $LATEST_DIGEST -vvv
```

## 2022-06-29

#### Mithril session

* We have re synchronized ourselves in order to progressively roll out the new features related to retrieving the real epoch and stake distribution from the Cardano node:
  * **First: real epoch**
    * Wiring the new chain observer to the Aggregator and the Signer (only for the epoch retrieval code)
    * Merging the new test lab that works directly with the devnet
    * Fixing the rights issues between Cardano and Mithril nodes on GCP
  * **Second: real stake distribution**
    * Activating the real stake distribution retrieval in the chain observer
    * Activating of the `PoolId` handling in the evnet and the test lab
    * Update the configuration of the Mithril nodes on GCP

* We have also talked about the enhancements to be done on the documentation website as described in `improve UI/UX of documentation site` [#245](https://github.com/input-output-hk/mithril/issues/245). These will be done shortly. We also discussed about including `live` information gathered from the Aggregator

## 2022-06-24

#### Mithril session

* We have reviewed and merged the issue `Add Single Signatures store to aggregator` [#282](https://github.com/input-output-hk/mithril/issues/282). It has raised some questions regarding some optimizations in the single signature registration process. We have opened a new issue to follow their implementation: `Optimize single signature in Mithril Aggregator/Signer` [#296](https://github.com/input-output-hk/mithril/issues/296)

* We have talked about PRs related to the switch of the `epoch`retrieval from the Cardano node:
  * `Devnet retrieves 'PoolId' artifacts from Cardano node` [#292](https://github.com/input-output-hk/mithril/pull/292)
  * `Greg/250/chain observer` [#294](https://github.com/input-output-hk/mithril/pull/294)
  * A new PR is in progress for updating the Docker images so that they embed the `cardano-cli`
  * A new PR is in progress for wiring the `cardano_cli_observer` in the aggregator and the signer instead of the `fake_observer`
  * The merge of these PR will unlock the creation of the snapshots on GCP that is currently blocked

* We also had talks about the finalization of the end to end test runner working on top of the devnet. We will merge shortly

## 2022-06-23

#### Mithril session

* We have reviewed and paired on the almost finished work on the `Use the devnet in rust e2e tests` [#274](https://github.com/input-output-hk/mithril/issues/274):
  * The end to end test runner is now able to interact with the devnet
  * It raised some issues with single signature registrations that take too long and make the tests fail with more than 1 pool node on the Cardano network. Some optimizations are being done in the issue `Add Single Signatures store to aggregator` [#282](https://github.com/input-output-hk/mithril/issues/282)
  * This should drastically reduce the average time to run the tests on the CI (from 9 minutes to less that 3 minutes) :partying_face: 

* We have noticed some issues with the configuration cascade that is not working properly because of the default values of `clap` that always override any value passed with environment vars. We will need to work specifically on this problem shortly. 

* In the mean time, some optimizations have been done in the PR `Enhance runtime configuration of Mithril Aggregator` [#291](https://github.com/input-output-hk/mithril/pull/291) that has been merged in order to `Stabilize GCP aggregator` [#273](https://github.com/input-output-hk/mithril/issues/273). There are still issues related to epoch transitions (fake at the moment) that are occuring too often and that trigger unwanted transitions in the runtime of the Aggregator. We will add a quickfix on this in order to resume the snapshots production on GCP and at the same time we are implementing the real epoch retrieval from the `cardano-cli` (see `Retrieve SD from cardano-cli in Aggregator/Signer` [#275](https://github.com/input-output-hk/mithril/issues/275))

* We have also planned our developments for the switch to the real stake distribution of the Cardano network in `Retrieve SD from cardano-cli in Aggregator/Signer` [#275](https://github.com/input-output-hk/mithril/issues/275):
  * We will deploy in two phases:
    1. Use real `epoch` but fake `stake distribution`
    2. Use real `epoch` and real `stake distribution`
  * A difficulty is to used dynamic `PoolId` from Cardano network as `party_id` in the Mithril network. This implies some modifications on the Docker images production (so that they embed a `cardano-cli` binary), the end to end test runner, as well as the devnet

## 2022-06-22

#### Mithril session

* The incoming PR related to the stake distribution interface have been reviewed:
  * `Add chain observer interface` [#281](https://github.com/input-output-hk/mithril/pull/281) (and merged)
  * `Greg/250/chain observer` [#286](https://github.com/input-output-hk/mithril/pull/286) (and merged)
  * `Use offsetted epochs in Mithril Aggregator/Signer` [#287](https://github.com/input-output-hk/mithril/pull/287) (ready but not merged yet)

* We had discussions about:
  * The second step of the end to end tests runner which should use the new devnet in order to launch Cardano nodes (related to `Use the devnet in rust e2e tests` [#274](https://github.com/input-output-hk/mithril/issues/274)). We must take great care to the execution time of the tests as they are ran in the CI. This will imply fine tuning of the devnet Cardano nodes (epoch length for example)
  * The need to implement and use the `cardano-cli` in the Mithril nodes (related to `Retrieve SD from cardano-cli in Aggregator/Signer` [#275](https://github.com/input-output-hk/mithril/issues/275)). We will pair on this tomorrow
  * The need to clearly define scenarios to implement in the integration tests vs those run on the end to end tests (related to `Add integration tests in Mithril Aggregator` [#284](https://github.com/input-output-hk/mithril/issues/284))
  * The evolution that we should do on the Aggregator runtime in order to better manage the `epoch` transition vs the `immutable file number` transition in the `beacon`
  * The runtime of the Signer that should be implemented with a state machine (as done in the Aggregator)

## 2022-06-21

#### Mithril session

* We have reviewed the incoming issues and their respective PRs:
  * `Provide interface for retrieving SD from external source in Aggregator/Signer` [#250](https://github.com/input-output-hk/mithril/issues/250): should be merged shortly
  * `Retrieve SD from cardano-cli in Aggregator/Signer` [#275](https://github.com/input-output-hk/mithril/issues/275): the parsing of the datas from the stake distribution is almost done, and the cal to the `cardano-cli` is in progress
  * `Stabilize GCP aggregator` [#273](https://github.com/input-output-hk/mithril/issues/273): the developments are in progress
  * `Use the devnet in rust e2e tests` [#274](https://github.com/input-output-hk/mithril/issues/274): 
    * The first PR has been merged: `Add devnet choose nodes to start` [#278](https://github.com/input-output-hk/mithril/pull/278)
    * The adaptation of the end to end test runner is in progress
  * `Remove Mithril error codes in aggregator` [#283](https://github.com/input-output-hk/mithril/issues/283) has been merged :partying_face: 
  * `Handle the poolId along with party_id in Core/Aggregator/Signer`: [#276](https://github.com/input-output-hk/mithril/issues/276): work is blocked by [#250](https://github.com/input-output-hk/mithril/issues/250) and will resume once it is merged

## 2022-06-20

#### Mithril session

* We had talks about the GCP aggregator stabilization [#273](https://github.com/input-output-hk/mithril/issues/273). Among issues, there seems to be some trouble with user rights on the file system. We will investigate them shortly. We now have multiple snapshots that are properly produced at each new beacon and that can be restored with the Mithril Client. We will continue focusing on this issue in the next few days. Also, we need to determine what is the target topology of the Cardano nodes we want to run on that environment (SPO or not).

* We have reviewed the draft `Add chain observer interface` PR [#281](https://github.com/input-output-hk/mithril/pull/281) that will be completed shortly. We have also talked about the first implementation of this interface using the Cardano cli related to `Retrieve SD from cardano-cli in Aggregator/Signer`[#275](https://github.com/input-output-hk/mithril/issues/275). This will require some modifications of the Mithril nodes (Docker development containers, CI generated docker) and it will also some adaptation work on the end to end test runner and on the devnet.

* A few tickets have been added to the board:
  * `Add Single Signatures store to aggregator` [#282](https://github.com/input-output-hk/mithril/issues/282)
  * `Remove Mithril error codes in aggregator` [#283](https://github.com/input-output-hk/mithril/issues/283)

* We have talked about the need for integration tests, particularly to increase test coverage of the Aggregator runtime (which is very well unit tested and correctly end to end tested). We will start to work on that point shortly.

#### Technical discussions Mithril/Light Wallets

* We had a meeting with the Light Wallets team in order to start understanding:
  * How we can use the Mithril protocol for light wallets
  * What technical difficulties we might encounter

* We could use Mithril on two sides:
  * On the backend side by enabling fast bootstrapping of full nodes used by light wallets (aligned with the current use case we are working on)
  * On the frontend side, which could be a very interesting use case:
    * Provide a SPV mechanism for light wallets (as described in this [documentation](https://mithril.network/doc/core-concepts/spv/) from Mithril website)
    * It may be possible to use Mithril certificates and embed more information about the Cardano chain than what we currently do such as Utxo set (which should be possible with the current Mithril network architecture). A light wallet would be able to certify the chain (including stake distribution) up to the previous epoch by following the Mithril certificate chain. From this point, as stake distribution is fixed up to the next epoch, a 'classical' SPV mechanism a la Bitcoin could be possible. However this assumption should be validated at first
    * Maybe we could run a full node on the client side?

* A light wallet would need to run the `mithril-core` library to verify the multi signatures:
  * An iOS or Android app, that would use it as a static library
  * A browser plugin, that would also embed it as a static library
  * A browser web page, with WASM compiled from Rust (however, we don't know at this stage if it will be complicated due to the underlying cryptographic backend)
  * In any case, there should a single library (audited and trusted) on top of which to build applications

* We will carry on investigating on these use cases with regular meetings and workshops

## 2022-06-17

#### Mithril session

* We have prepared the tickets for the next iteration

* We have also discussed about the best way to handle the `Handle the poolId along with party_id in Core/Aggregator/Signer` issue [#276](https://github.com/input-output-hk/mithril/issues/276). Here is the strategy we agreed on:
  * Remove the `party_id` in `mithril-core` interface (and recompute it inside the lib with custom sort based on stake and verification_key)
  * Switch the `party_id(u64)` with `pool_id(string)` in `mithril-aggregator`
  * Switch the `party_id(u64)` with `pool_id(string)` in `mithril-signer`

## 2022-06-16

#### Mithril session

* We have paired on fixing the last issues with `Implement state machine runtime in Mithril Aggregator` [#221](https://github.com/input-output-hk/mithril/issues/221). The `runtime state machine` PR [#261](https://github.com/input-output-hk/mithril/pull/261) has been merged :partying_face: 

* We have also prepared the demo path for this iteration:
1.  Mithril Multi Signatures End To End: On new devnet with Real Evolving Snapshots / new Aggregator runtime state machine

```
# Setup demo

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
#or
git clone git@github.com:input-output-hk/mithril.git

## Checkout correct commit
cd mithril/
git checkout 5fef1c7427cc7f11fad0e9fcc7f550e259768185

--- 
# Demo: Bootstrap and start a Mithril/Cardano devnet

## Change directory
cd mithril-test-lab/mithril-devnet

## Run devnet with 1 BTF and 2 SPO Cardano nodes
MITHRIL_IMAGE_ID=main-f9a51d8 NUM_BFT_NODES=1 NUM_POOL_NODES=2 ./devnet-run.sh

## Watch devnet logs
watch -n 1 LINES=5 ./devnet-log.sh

## Watch devnet queries
watch -n 1 ./devnet-query.sh

## Visualize devnet topology
./devnet-visualize.sh

## Stop devnet
./devnet-stop.sh
```

2.  Mithril Test Lab: Rust End to end tests

```
# Setup demo

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
#or
git clone git@github.com:input-output-hk/mithril.git

## Make build (if needed)
mkdir bin
cd mithril/
git checkout 5fef1c7427cc7f11fad0e9fcc7f550e259768185
cargo build --release
cp target/release/mithril-{aggregator,client,signer,end-to-end} ../bin/
#cp target/release/mithril-{aggregator,client,signer,end-to-end} ~/.cabal/bin
cd ..
rm -rf mithril

--- 
# Demo: Bootstrap a Cardano node from a testnet Mithril snapshot

# Launch test end to end (error timeout)
./bin/mithril-end-to-end --db-directory ./db.timeout/ --bin-directory ./bin

# Launch test end to end (success)
./bin/mithril-end-to-end --db-directory ./db/ --bin-directory ./bin

```

3.  Mithril Restore from GCP: On testnet snapshots (if it works :crossed_fingers:)

```
# Setup demo

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
#or
git clone git@github.com:input-output-hk/mithril.git

## Make build (if needed)
cd mithril/
git checkout 5fef1c7427cc7f11fad0e9fcc7f550e259768185
cd mithril-client && make build && cp mithril-client ../../ && cd ..
cd ..
rm -rf mithril

--- 
s
# Demo: Bootstrap a Cardano node from a testnet Mithril snapshot

# Aggregator
## GCP logs
ssh curry@aggregator.api.mithril.network -- docker-compose logs -f mithril-aggregator

## Show pending certificate
watch -n 1 "curl -s -X 'GET' 'http://aggregator.api.mithril.network/aggregator/certificate-pending' -H 'accept: application/json' | jq ."

## Show snapshots
watch -n 1 "curl -s -X 'GET' 'http://aggregator.api.mithril.network/aggregator/snapshots' -H 'accept: application/json' | jq ."

# Client
## Get Latest Snapshot Digest
LATEST_DIGEST=$(curl -s http://aggregator.api.mithril.network/aggregator/snapshots | jq -r '.[0].digest')
echo $LATEST_DIGEST

## List Snapshots
NETWORK=testnet AGGREGATOR_ENDPOINT=http://aggregator.api.mithril.network/aggregator ./mithril-client list -vvv

## Show Latest Snapshot
NETWORK=testnet AGGREGATOR_ENDPOINT=http://aggregator.api.mithril.network/aggregator ./mithril-client show $LATEST_DIGEST -vvv

## Download Latest Snapshot (Optional)
NETWORK=testnet AGGREGATOR_ENDPOINT=http://aggregator.api.mithril.network/aggregator ./mithril-client download $LATEST_DIGEST -vvv

## Restore Latest Snapshot
NETWORK=testnet AGGREGATOR_ENDPOINT=http://aggregator.api.mithril.network ./mithril-client restore $LATEST_DIGEST -vvv

## Launch a Cardano Node
docker run -v cardano-node-ipc:/ipc -v cardano-node-data:/data --mount type=bind,source="$(pwd)/data/testnet/$LATEST_DIGEST/db",target=/data/db/ -e NETWORK=testnet inputoutput/cardano-node
```

## 2022-06-15

#### Mithril session

* We have reviewed and merged the following PR:
  * `Rust test lab` [#260](https://github.com/input-output-hk/mithril/pull/260)
  * `Mithril/Cardano devnet with SPO nodes` [#262](https://github.com/input-output-hk/mithril/pull/262)
  * `Use stake store in Mithril Signer` [#263](https://github.com/input-output-hk/mithril/pull/263)

* We have talked about the demo path for this iteration

* We have paired on the `Mithril Aggregator runtime state machine` [#221](https://github.com/input-output-hk/mithril/issues/221):
  * Implementation of the `/certificate-pending` route with the certificate pending store
  * End to end tests to make sure that the new runtime is working properly
  * We have noticed a bug with `digest` encoding in the certificate that will be solved in the PR
  * We will merge it shortly :muscle: 

## 2022-06-14

#### Mithril session

* We have reviewed the `Implement state machine runtime in Mithril Aggregator` issue [#221](https://github.com/input-output-hk/mithril/issues/221). The issue is almost completed and should be merged shortly :smile: 

* We have also reviewed and paired on the `Deploy test network w/ nodes in SPO mode` issue [#249](https://github.com/input-output-hk/mithril/issues/249). It is still impossible to launch a working Cardano private devnet in Docker Compose :thinking: Although we fixed networking issues that triggered warnings regarding the IP Subscriptions, we still receive `TraceNoLedgerView` errors and we can see that the nodes don't produce any blocks. We will carry on investigating this issue. However, the devnet behaves properly when launched with the shell

* Finally, we have reviewed and paired on the `Migrate test-lab to Rust` issue [#248](https://github.com/input-output-hk/mithril/issues/248). We will merge the code shortly :rocket:. Once this issue and the previous one are done, we will followup with uncommission the "legacy" version of the end to end test and we will also work on improving the coverage of the tests

## 2022-06-13

#### Mithril session

* The bug `Fix digester hash is not deterministic` [#241](https://github.com/input-output-hk/mithril/issues/241) has been closed: the bug does not reproduce anymore on GCP :partying_face: 

* We have reviewed and merged the PRs related to issue `Use "local" SD in Mithril Aggregator` [#252](https://github.com/input-output-hk/mithril/issues/252):
  * `Use stake store in Mithril Aggregator multi signer` [#257](https://github.com/input-output-hk/mithril/pull/257)
  * `Remove stakes in Mithril Aggregator pending certificate` [#258](https://github.com/input-output-hk/mithril/pull/258)

* We have also reviewed the PR (in progress) related to issue `Implement state machine runtime in Mithril Aggregator` [#221](https://github.com/input-output-hk/mithril/issues/221)

* Also we have talked and reviewed works on the rewritten end to end test:
  * `Migrate test-lab to Rust` issue [#248](https://github.com/input-output-hk/mithril/issues/248)
    * Handling of return code in `mithril-client`
    * Macro implementation for retries/delays
  * `Deploy test network w/ nodes in SPO mode` issue [#249](https://github.com/input-output-hk/mithril/issues/249)
    * The devnet is now working with SPO nodes
    * The code is being cleaned-up 
    * There are still issues with running Cardano nodes when launched with Docker Compose

## 2022-06-10

#### Mithril session

* We have reviewed the following PRs:
  * Setup Devnet with nodes in SPO mode launched with Docker, related to issue [#249](https://github.com/input-output-hk/mithril/issues/249). There are still some instablity on the nodes and investigations are in progress to solve the issue
  * Rust adaptation of the end to end test of the issue [#248](https://github.com/input-output-hk/mithril/issues/248)
  * Implementation of the aggregator state machine runtime related to [#221](https://github.com/input-output-hk/mithril/issues/221)

## 2022-06-09

#### Mithril session

* The `Flaky Tests CI` bug [#207](https://github.com/input-output-hk/mithril/issues/207) has been apparently fixed by switching the crypto backend of the `mithril-core` library to the one used by `zcash` :partying_face:. There is a configuration available to switch back to `blst`. In the mean time a bug has been created on the repository of the `blst` backend.

* We have reviewed the development (in progress) of the Devnet with nodes in SPO mode launched with Docker, that is related to issue [#249](https://github.com/input-output-hk/mithril/issues/249)

* We have reviewed the Rust adaptation of the end to end test of the issue [#248](https://github.com/input-output-hk/mithril/issues/248)

* We have also reviewed the implementation of the aggregator state machine runtime linked to [#221](https://github.com/input-output-hk/mithril/issues/221). We have done some pairing on this issue in order to refine the state machine transitions

## 2022-06-07

#### Mithril session

* The PR `Use verification key/beacon stores in Mithril Aggregator multi signer` [#247](https://github.com/input-output-hk/mithril/pull/247) has been reviewed and merged

* We have prepared the tickets for the sprint

* We have talked about the `Flaky Tests CI` issue [#207](https://github.com/input-output-hk/mithril/issues/207) and tried to find ways to fix it ([`cargo-valgrind`](https://crates.io/crates/cargo-valgrind), [`signal_hook`](https://crates.io/crates/signal-hook), using other backend crypto libraries using the same curve). Some tests are in progress :crossed_fingers: 

* We have paired on the Mithril Aggregator runtime state machine (linked with `Use store for Pending Certificates` [#221](https://github.com/input-output-hk/mithril/issues/221))

* We have also talked about the end to end tests migration to Rust and we have stated that:
  * The first development will be iso with the current version in Haskell (checking that the current scenario is working: `snapshots/certificates are produced by querying the aggregator REST API`)
  * It will be integrated as a new dependency in the Cargo Workspace of the repository (and will not embed any other dependency from it)
  * It should be easy to add new scenario in it when required
  * It will bootstrap itself from a previously created snapshot (if possible, should require keeping previous state in a new run)

## 2022-06-03

#### Mithril session

* We have concentrated our efforts on pairing to fix the bug [#244](https://github.com/input-output-hk/mithril/issues/244) that froze the API service of the Mithril Aggregator during the snapshot digest computation and the snapshot archive creation. The problem has been fixed in the PR [#246](https://github.com/input-output-hk/mithril/pull/246) and is deployed on the GCP environment :partying_face: 

* We also discussed about how to implement the end to end test in Rust

## 2022-06-02

#### Mithril session

* We have discussed about the `Flaky Tests CI` issue [#207](https://github.com/input-output-hk/mithril/issues/207) and the tests that we have been running yesterday. Here are our findings:
  * We have not succeeded in outputting a stack trace: we are completely blind and have no clue of what causes the crash
  * The issue has started at job run [#801](https://github.com/input-output-hk/mithril/actions/runs/2305776653) just after the release of the new `blst` crypto backend
  * We have tried to reproduce the flaky behavior before this release by relaunching multiple times the job run [#766](https://github.com/input-output-hk/mithril/actions/runs/2282875205) but it never failed
  * The `SIGILL` error is happening multiple times in the same job run with the same test executable as in [#1022](https://github.com/input-output-hk/mithril/runs/6692823130?check_suite_focus=true)
  * We have downloaded the test binary file computed as an artifact by the CI in [#1024](https://github.com/input-output-hk/mithril/actions/runs/2422800787):
    * It causes the `SIGILL` in the CI
    * It does not cause the `SIGILL` on 2 computers out of the CI
  * It appears that the problem could be located between:
    * The machine allocated by Github actions that is not consistent
    * The `blst` backend or its `unsafe` implementation in `mithril-core`

* We have prepared the demo path that will showcase a full end to end snapshot creation/certification/verification/restoration:
```
# Mithril Multi Signatures End To End
# With Real Snapshot

# Resources

## Github
google-chrome https://github.com/input-output-hk/mithril

## Architecture
google-chrome mithril-mvp-architecture.jpg

## Interact with the aggregator through the OpenAPI UI
google-chrome  http://mithril.network/openapi-ui/

---

# Setup demo

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
#or
git clone git@github.com:input-output-hk/mithril.git

## Make build (if needed)
cd mithril/
git checkout 4f387911f7747b810758b3a4783134856307c13a
make build
cp ./target/release/{mithril-aggregator,mithril-client,mithril-signer} ../
cd ..
rm -rf mithril/

---
# Demo Step 1: Create a real certificate/multisignature from a real snapshot

## Prepare store
rm -rf ./stores

## Launch Aggregator
NETWORK=testnet SNAPSHOT_STORE_TYPE=local SNAPSHOT_UPLOADER_TYPE=local PENDING_CERTIFICATE_STORE_DIRECTORY=./stores/aggregator/pending-cert_db CERTIFICATE_STORE_DIRECTORY=./stores/aggregator/cert_db URL_SNAPSHOT_MANIFEST= ./mithril-aggregator -vvvv --db-directory=./db --runtime-interval=30

## Launch Signer #0
PARTY_ID=0 RUN_INTERVAL=30000 NETWORK=testnet DB_DIRECTORY=./db AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-signer -vvvv

## Launch Signer #1
PARTY_ID=1 RUN_INTERVAL=30000 NETWORK=testnet DB_DIRECTORY=./db AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-signer -vvvv

## Display pending certificate
curl -s "http://localhost:8080/aggregator/certificate-pending" | jq .

---

# Demo Step 2: Restore a real snapshot with a real certificate/multisignature validation

## Get Latest Snapshot Digest
LATEST_DIGEST=$(curl -s http://localhost:8080/aggregator/snapshots | jq -r '.[0].digest')
echo $LATEST_DIGEST

## List Snapshots
NETWORK=testnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-client list -vvv

## Show Latest Snapshot
NETWORK=testnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-client show $LATEST_DIGEST -vvv

## Download Latest Snapshot (Optional)
NETWORK=testnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-client download $LATEST_DIGEST -vvv

## Restore Latest Snapshot
NETWORK=testnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-client restore $LATEST_DIGEST -vvv

## Launch a Cardano Node
docker run -v cardano-node-ipc:/ipc -v cardano-node-data:/data --mount type=bind,source="$(pwd)/data/testnet/$LATEST_DIGEST/db",target=/data/db/ -e NETWORK=testnet inputoutput/cardano-node

```

## 2022-06-01

#### Mithril session

* We have reviewed and closed multiple PRs:
  * `Aggregator uses a Certificate Store` PR [#227](https://github.com/input-output-hk/mithril/pull/227) that closes the issue [#179](https://github.com/input-output-hk/mithril/issues/179)
  * `Fix: URL for snapshot location is wrong` PR [#224](https://github.com/input-output-hk/mithril/pull/224) for bug [#223](https://github.com/input-output-hk/mithril/issue/223)
  * `Make ImmutableFile public` PR [#228](https://github.com/input-output-hk/mithril/pull/228)
  * `Enhanced configs for GCP deployments` PR [#234](https://github.com/input-output-hk/mithril/pull/234)

* We have opened a complimentary issue to the bug [#223](https://github.com/input-output-hk/mithril/issue/223) in order to handle `Resolvable snapshots url in Mithril Aggregator` [#232](https://github.com/input-output-hk/mithril/issues/232)

* We have discussed about the `Flaky Tests CI` issue [#207](https://github.com/input-output-hk/mithril/issues/207) in order to find ways to understand and solve the issue :thinking: 

* Also we have paired on the creation of a `Verification Store` that will help implement smoothly the runtime of the aggregator. A PR should be created shortly for the issue `Use verification key store` [#233](https://github.com/input-output-hk/mithril/issue/233)

# May 2022

## 2022-05-31

#### Mithril session

* We have talked about the bug [#223](https://github.com/input-output-hk/mithril/issues/223) and we have reviewed the proposed solution

* We have paired on the state machine specification of the aggregator runtime and we have produced the following diagram that summarize the way it works:
![Mithril](https://user-images.githubusercontent.com/5566665/171212444-feff7b6e-8a0f-4ee5-83f6-ac31458a003e.jpg)

* We have reviewed and merged the PR [#219](https://github.com/input-output-hk/mithril/pull/219) related to signing real snapshot digest in the client

* We have also reviewd the PR [#227](https://github.com/input-output-hk/mithril/pull/227) that closes the work on creating/using real certificates in the aggregator and the client. We have paired on fixing the end to end test that was not working anymore due to the underlying changes. This PR will be merged shortly.

## 2022-05-30

#### Mithril session

* We have talked about the fix on the CI warnings [#213](https://github.com/input-output-hk/mithril/pull/213):
  * One fix is temporary (with an associated [TODO](https://github.com/input-output-hk/mithril/blob/3537077fb9cb07ff6e5d87272a56b6f7abf6e491/mithril-aggregator/src/runtime.rs#L75) in the code)
  * The long term fix is to create a config for the `AggregatorRuntime` that implements the `From` trait with the general `Config` struct of the node

* The aggregator runtime needs more tests than what is available currently. After the current work on the data stores is merged into it, we will start working on its integration tests :muscle:

* We talked about the cryptographic library recent updates:
  * Everything works fine with the latest merged implementation so far
  * An update has been added regarding the `serde` configuration for the `Aggregate Verification Keys`
  * We agreed that the panics should be replaced by errors for better error handling
  * Some investigations will be lead regarding the flaky tests [#207](https://github.com/input-output-hk/mithril/issues/207), specifically in the `unsafe` parts of the code to check if they are responsible for this behavior

* We have also paired on implementing a more testable version of the snapshot digester:
  * Use of `mockall` in a common library and using it only as `dev-dependency`
  * The PR [#218](https://github.com/input-output-hk/mithril/pull/218) has been merged
  * This new version is currently implemented in PR [#214](https://github.com/input-output-hk/mithril/pull/214) that will be merged once it is done
  * It is also used in the issue [#178](https://github.com/input-output-hk/mithril/issues/178) that is under development

* The data stores PR [#211](https://github.com/input-output-hk/mithril/pull/211) has been merged :partying_face: We have also paired on implementing a declination store for the Certificate Store [#222](https://github.com/input-output-hk/mithril/pull/222) that will be merged shortly

* Now that the data stores are available, we will pair on using them:
  * In the runtime
  * In the http handlers
  * In the multi signer

## 2022-05-25

#### Mithril session

* We have reviewed and merged the `Cargo Workspace` PR [#210](https://github.com/input-output-hk/mithril/pull/210) :partying_face: 

* We have reviewed the latest version of the `Real Certificate Production in Mithril Aggregator` PR [#209](https://github.com/input-output-hk/mithril/pull/209):
  * It has been merged
  * A more robust hash computation is done in a new PR [#212](https://github.com/input-output-hk/mithril/pull/212)

* We have also reviewed the `add generic adapters` PR [#211](https://github.com/input-output-hk/mithril/pull/211) that is being finalized and will be merged shortly. Once it is merged, we will pair on the wiring implementation of the stores in the aggregator

## 2022-05-24

#### Mithril session

* We have reviewed the PR [#209](https://github.com/input-output-hk/mithril/pull/209) that takes care of the Real Certificate Production in the Mithril Aggregator. We have paired on implementing the [`fixed`](https://crates.io/crates/fixed) crate in order to handle the `Hash` and `PartialEq` traits implementation for the `ProtocolParameters` struct

* We have also reviewed the PR [#211](https://github.com/input-output-hk/mithril/pull/211) in relation with the data stores implementation in the store

* These two PRs will be merged shortly, and then the stores will be wired in the Aggregator `Runtime` and `MultiSigner`

* We have also discussed in details about the implementation of the data stores and the link between the `Beacons` and the `CertificatePendings` (with some [Miro charts](https://miro.com/app/board/o9J_lKq5Szc=/?moveToWidget=3458764526060616755&cot=14))

* Also, we have reviewed the PR [#210](https://github.com/input-output-hk/mithril/pull/210) that enables a `Cargo Workspace` along with an enhanced CI workflow

## 2022-05-23

#### Mithril session

* We have reviewed the PR [#203](https://github.com/input-output-hk/mithril/pull/203) related to the Local Snapshot Store in the Mithril aggregator and we have merged it :partying_face: 

* A difficulty that was met during this PR is to define which parameters should be used in the `clap` `Args` struct and those in the `Config` struct. It appears that we should:
  * Use the `Args` for setting the `run mode` and the `verbosity level`
  * Use the following order when setting a parameter in the config:
    1. Value in config file first
    2. Then in env var if exists
    3. Then in cli args
  * An ADR will be written describing this rule

* We have paired on improving the end to end test so that it waits for the aggregator to be up and ready before running the tests on this PR [#208](https://github.com/input-output-hk/mithril/pull/208) which has also been merged

* We have discussed about the data stores of the aggregator and we have decided to use a simple approach. We will save the different certificate pending versions and embed directly the verification keys in them. A PR is in progress that will follow this approach

* Also we have talked about a possible headless design in which the aggregator would be only responsible to produce static files (snapshot list, snapshot details, certificate details that would be the only information needed to restore a snapshot ; without any direct access to the aggregator). This would allow to use these materials to self-bootstrap a end to end test.

## 2022-05-20

#### Technical Retrospective

* We have done our first technical retrospective and have decided the following actions:
  * **Action 1**: Reschedule the Mithril Sessions in the morning and focus them on pairing
  * **Action 2**: Start working on the Rust version of the Test Lab
  * **Action 3**: Fix flaky tests in CI [#207](https://github.com/input-output-hk/mithril/issues/207)

#### Mithril session

* We have reviewed the doc optimization PR [#205](https://github.com/input-output-hk/mithril/pull/205). Minor modifications will be made before merging it. We will work on it in an iterative manner until we have a satisfactory result.

* We have paired on the Aggregator local snapshot [#206](https://github.com/input-output-hk/mithril/pull/206) and fixed some issues regarding the serving of static files with `warp`.

* We have prepared the next iteration with goal: `Produce/verify multi-signature & certificates for evolving snapshot` (with fake stake distribution)

* An important point that we discussed is related to the data storage of the aggregator node:
  * The data stores can be described as `beaconized key value` stores
  * They must provide access to data depending on a `beacon`, as the `value` associated to a `key` may evolve from one beacon to another (e.g. the signer verification key of a party that is registered during an epoch and available to use in the next one)
  * They must expose a function to list `all values` for one `beacon`
  * They must expose a function to list the `n latest values inserted` for one beacon
  * They must handle pruning of the data with a retention parameter on the `beacon`
![Mithril](https://user-images.githubusercontent.com/5566665/169508355-bcd34007-d746-4268-8412-ae3e42896464.jpg)

## 2022-05-19

#### Mithril session

* We have merged the following PRs:
  * Create multi signature in Mithril Aggregator runtime [#204](https://github.com/input-output-hk/mithril/pull/204)
  * Pass on stm module [#199](https://github.com/input-output-hk/mithril/pull/199)

* We have talked about some difficulties due to the fact that we are moving from `fake` to `real` data. We will add corresponding tasks to the next iteration in order to be able to produce/verify real certificates from real Cardano node data

* We have taken some time to review the documentation PR [#205](https://github.com/input-output-hk/mithril/pull/205) and to make some modifications. It will shortly be ready for merging.

* We have prepared the demo path for this iteration:
  * Showcase of:
    * The Mithril Aggregator node producing an evolving beacon following the database of the Cardano node
    * The Mithril Signers proceeding to their registration with the Mithril Aggregator
    * The production of the associated  multi signatures by the nodes accordingly to the pending certificate broadcast
  * Presentation of the updated doc related to the open sourcing of the repository

```
# Mithril Multi Signatures End To End
# With Real Beacon / Real Signer Registration

# Resources

## Github
google-chrome https://github.com/input-output-hk/mithril

## Architecture
google-chrome mithril-mvp-architecture.jpg

## Interact with the aggregator through the OpenAPI UI
google-chrome  http://mithril.network/openapi-ui/

---

# Setup demo

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
#or
git clone git@github.com:input-output-hk/mithril.git

## Make build (if needed)
cd mithril/
git checkout d896b557b69b3db120dcbece784611671141a635
cd mithril-aggregator && make build && cp target/release/mithril-aggregator ../../mithril-aggregator && cd .. 
cd mithril-signer && make build && cp target/release/mithril-signer ../../mithril-signer && cd .. 
cd mithril-client && make build && cp target/release/mithril-client ../../mithril-client && cd .. 
cd ..
rm -rf mithril/

---

# Demo Step 1: Display real beacon

## Prepare immutables
rm -f ./db/immutable/{00011,00012}.{chunk,primary,secondary} && tree -h ./db

## Launch Aggregator
NETWORK=testnet URL_SNAPSHOT_MANIFEST=https://storage.googleapis.com/cardano-testnet/snapshots.json ./mithril-aggregator -vvvv --db-directory=./db --snapshot-interval=30

## Display pending certificate
curl -s "http://localhost:8080/aggregator/certificate-pending" | jq .

---

# Demo Step 2: Display real beacon with new `immutable_file_number`

## Copy next immutables
cp -f ./db/immutable.next/00011.{chunk,primary,secondary} ./db/immutable/ && tree -h ./db

## Display pending certificate
curl -s "http://localhost:8080/aggregator/certificate-pending" | jq .

---

# Demo Step 3: Register signers and show signers field updated in aggregator pending certificate route
# Then signers sends single signatures that are aggregated in a multi signature by the aggregator
# At this point, there is no more pending certificate

## Launch Signer #0
PARTY_ID=0 RUN_INTERVAL=30000 NETWORK=testnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-signer -vvvv

## Launch Signer #1
PARTY_ID=1 RUN_INTERVAL=30000 NETWORK=testnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-signer -vvvv

## Display pending certificate
curl -s "http://localhost:8080/aggregator/certificate-pending" | jq .

## Display pending certificate (204)
curl -v -s "http://localhost:8080/aggregator/certificate-pending" | jq .

---

# Demo Step 4: Display real beacon with another `immutable_file_number`
# Then signers run another round of signatures for the pending certificate

## Copy next immutables
cp -f ./db/immutable.next/00012.{chunk,primary,secondary} ./db/immutable/ && tree -h ./db

## Display pending certificate
curl -s "http://localhost:8080/aggregator/certificate-pending" | jq .
```

## 2022-05-18

#### Mithril session

* We have fixed the very long test end to end execution time which is now back to nominal work :rocket: 

* We have reviewed the following PRs, that will be merged shortly:
  * Local snapshot store of the aggregator [#203](https://github.com/input-output-hk/mithril/pull/203)
  * Create multi signature in Mithril Aggregator runtime [#204](https://github.com/input-output-hk/mithril/pull/204)

## 2022-05-17

#### Mithril session

* We have decided to gather in a `Technical Retrospective` every Friday at the end of the sprint:
  * Manage the technical debt and code quality (Review of `TODOs`)
  * Talk/Redact ADRs with at least:
    * Expose internal libs
    * Errors handling and propagating
    * Containerization and CI integration
    * Configuration with env vars

* We have continued pairing on fixing the end to end test lab for the Realish Beacon issuance [PR](https://github.com/input-output-hk/mithril/pull/194):
  * The issue is more difficult to fix than expected
  * In order to move forward, we have temporarily removed the multi signature in the Mithril Client (and accordingly commented the code)
  * We will put it back, when the digest/certificate hash computation is final
  * The end to end test is very long to run in the CI. This issue will be fixed shortly: Cardano node db files will be embedded as artifacts 
  * The PR has been merged :partying_face: 

* We have also reviewed the Real Signers registration [PR](https://github.com/input-output-hk/mithril/pull/198):
  * We have dealt with the numerous conflicts created after merging the Realish Beacon issuance [PR](https://github.com/input-output-hk/mithril/pull/194)
  * Some optimizations have been proposed in this [PR](https://github.com/input-output-hk/mithril/pull/200). We will review it and merge it shortly
  * The PR has been merged :partying_face:

## 2022-05-16

#### Mithril session

* We have tried to test the struct mocking with the `mockall` crate, but we didn't achieved a good result. We will try again during another session

* We have reviewed the Real Beacon Producer [PR](https://github.com/input-output-hk/mithril/pull/194):
  * The code is ok and is ready to be merged
  * This PR will be merged first as the digest computation is needed for remaining tickets of the iteration
  * The end to end tests is red in the CI

* We have paired on fixing the end to end test lab that is red, but we have not found a solution yet. We suspect a de synchronization of the digests between the nodes. We will carry on our investigation tomorrow in order to fix the test and proceed to the merge.

## 2022-05-12

#### Mithril session

* We talked about the penultimate `immutable number` and its consequences regarding security. Apparently, the ledger state is computed with the latest immutable. We will continue our work by using a digest computed from the penultimate `immutable number` and include in the snapshot the latest `immutable number` associated files, as well as the ledger state. In parallel, we will investigate this issue and assess the security risks

* We still have some troubles with the CI that is very flaky from time to time. As there is no clear patter, we will carry on our investigation and re-trigger the failed jobs manually in the mean time

* Adding a cargo workspace looks like a good idea, but will require to modify the CI pipeline. As it is not a priority, we will work on it later

* We have reviewed the matrix build [PR](https://github.com/input-output-hk/mithril/pull/196) of the CI and it will be merged shortly, after some minor fixes. It looks very good :+1: 

* We have also reviewed the PRs in progress:
  * [Aggregator Real Beacon](https://github.com/input-output-hk/mithril/pull/194)
  * [Verification Key store](https://github.com/input-output-hk/mithril/pull/197)
  * [Real Key Registration](https://github.com/input-output-hk/mithril/pull/198)

* During these reviews, we have talked about some difficulties on how to better synchronize our developments and avoid going in different directions. One of the issues was to better understand/define the role of the stores in the current implementation of the nodes. We have stated that the business components (`Snaphotter`, `MultiSigner`, ... ):
  * should embed the stores in their local implementations and determine where and how to use them
  * the store should be injected at startup time in the `main.rs` dependencies init sequence

* An idea would be to implement alphabetical order of the dependencies in the `Cargo.toml` files for better readability. The [`cargo-sort`](https://lib.rs/crates/cargo-sort) tool does this and we could implement it the `make check` calls and as a new step in the CI build jobs

## 2022-05-11

#### Mithril session

* We have reviewed and talked about the implementation of the upcoming `VerificationKeyStore` 

* We have also reviewed the in progress work on the `Snapshotter` and its `digest/fingerprint` computation feature

* :warning:  Question: What data do we need to certify and to embed in the snapshot ?
  * If we work with an `immutable number` that is the penultimate, it means that we can't certify the latest `immutable number`associated files
  * But maybe these files are used by the Cardano node to compute the ledger states
  * Is it a security hole to embed the latest `immutable number` files even if they are not certified?
  * If we can't embed them, can we still use the latest ledger state (which could considered as tampered by the Cardano node and/or could be a security hole if tampered and used jointly with tampered latest `immutable number` files)?

* We have noticed that some tests are flaky and fail from time to time. For example this [one](https://github.com/input-output-hk/mithril/runs/6367026653?check_suite_focus=true#step:8:10). We need to investigate further to understand if it is due to the recent changes of the CI made to analyze the Rust test results or if this is linked to the modifications done in the `mithril-core` library.

## 2022-05-10

#### Mithril session

* We have reviewed and merged the `crypto_helper` module in `mithril-common` and talked about issues when importing `#[cfg(test)]` modules from the common library (and how to bypass them)

* Some modifications on the `mithril-core` library are in progress and will need to be adapted in the `crypto_helper` (mainly types renaming at this time)

* We have paired on the computation of the real beacon based on the immutable files of the Cardano node: 
  * We have noticed that the latest immutable number associated files are updated until the following immutable number files are created 
  * Thus we have decided to rely on the penultimate immutable number to compute the beacon
  * The Open API specifications and corresponding `entities` type will be modified accordingly by removing the now deprecated `block` field and replacing it by an `immutable_number` field

## 2022-05-09

#### Mithril session

* We have created the tickets for the next sprint on the Kanban board and we have talked about what tasks they require

* Apart from these tickets, we have included some optimization/cleanup tasks that we will work on during the sprint in order to lower the technical debt

* We have talked about the freshly redesigned `mithril-core` library and the remaining questions/issues:
  * `StmSig` and `StmMultiSig` are not yet serde compliant because of the hash `blake2`. A solution is under progress
  * We will rely on the `StmInitializer` serialization instead of the signer secret key (and thus the `secret_key` accessor will be removed in the core library)
  * Two tests from the protocol demonstrator tool are not working anymore as is (a protocol parameters modification was necessary, by changing the [`phi_f`](https://github.com/input-output-hk/mithril/blob/79f0c5f48d7f30ef1821782a8777c9302ab7a612/demo/protocol-demo/src/demonstrator.rs#L551) from `0.50` to `0.65`). An investigation is under progress in order to understand what happened (https://github.com/input-output-hk/mithril/blob/79f0c5f48d7f30ef1821782a8777c9302ab7a612/demo/protocol-demo/src/demonstrator.rs#L604 and https://github.com/input-output-hk/mithril/blob/79f0c5f48d7f30ef1821782a8777c9302ab7a612/demo/protocol-demo/src/demonstrator.rs#L634)

* We have made some pairing in order to include an internal lib with a `lib.rs` that exposes (and re-exposes) the internal modules. A PR and an ADR are in progress.

* We have also reviewed and merged the PR of the new `mithril-common` library that will be used to implement shared features among the nodes. In order to simplify the CI, it may be a good idea to implement matrix builds with parameters inside the jobs definition, instead of simply duplicating the code.

## 2022-05-05

#### Mithril session

* We talked about the `mithril-core` library:
  * How to replace `ark_ff` `FromBytes` and `ToBytes` traits implementation. The preferred option is to use `serde` as a backbone for these tasks as it is very convenient to use and will offer possibility to import/export from different formats (json, yaml, ...)
  * Next step to handle the backend update to `blst`: once all the work has been done on the core library, we will rebase the `main` branch on it and fix the code that uses it
  * We should use these RNG out of the tests (that can still use a seeded one): `OsRng` or `ThreadRng`
  * We should not need to use re exported modules from the core lib as it should fully wrap what's under the hood. If this needs arise, maybe we will have to modify the core library accordingly.

* In order to facilitate E2E tests, we shoud implement a _verify only_ or _dry run_ mode in the Mithril Client

* An idea would be to add a UI to the client by adding a http server attached to it

* The newly bootstrapped Mithril Signer node should be included in the `Terraform` deployment of the CI: this will allow to produce `live` multi signatures certificates. We will do it during the next iteration.

* There is a question about how to enforce that values passed to the aggregator are correctly formatted (e.g. base64 certificate hashes):
  * Add explicit `400` http errors in OpenAPI specification and in the http handlers implementation
  * Investigate further on how this issue has been elegantly addressed by the Hydra team

* The security alerts thrown by `dependabot` have been screened:
  * We will run a `cargo update` command at the end of every sprint in to use latest versions of the crates
  * We could take advantage of the `[cargo-audit]`(https://lib.rs/crates/cargo-audit) tool that is also available as a GitHub action
  * Maybe the CI could turn red when a Critical level vulnerability is found? We need to see if it is a good option.

* We have made a test showcase of the sprint demo path and everything worked as expected :sweat_smile: 

#### Sprint Demo

* We have created the following demo path for the sprint demo:
```
# Mithril Multi Signatures End To End

## Github
google-chrome https://github.com/input-output-hk/mithril

## Architecture
google-chrome mithril-mvp-architecture.jpg

## Interact with the aggregator through the OpenAPI UI
google-chrome  http://mithril.network/openapi-ui/

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
# or
git clone git@github.com:input-output-hk/mithril.git
# optional
git switch ensemble/fix-client-certificate-hash-encoding

## Make build (if needed)
cd mithril/
cd mithril-aggregator && cargo build && cp target/debug/mithril-aggregator ../../mithril-aggregator && cd .. 
cd mithril-client && cargo build && cp target/debug/mithril-client ../../mithril-client && cd .. 
cd mithril-signer && cargo build && cp target/debug/mithril-signer ../../mithril-signer && cd .. 
cd ..

# Signer #0
PARTY_ID=0 RUN_INTERVAL=120000 NETWORK=testnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-signer -vvvv

# Signer #1
PARTY_ID=1 RUN_INTERVAL=120000 NETWORK=testnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-signer -vvvv

# Aggregator
NETWORK=testnet URL_SNAPSHOT_MANIFEST=https://storage.googleapis.com/cardano-testnet/snapshots.json ./mithril-aggregator -vvv

# Client
## Get Latest Snapshot Digest
LATEST_DIGEST=$(curl -s http://aggregator.api.mithril.network/aggregator/snapshots | jq -r '.[0].digest')
echo $LATEST_DIGEST

## List Snapshots
NETWORK=testnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-client list -vvv

## Show Latest Snapshot
NETWORK=testnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-client show $LATEST_DIGEST -vvv

## Download Latest Snapshot (Optional)
NETWORK=testnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-client download $LATEST_DIGEST -vvv

## Restore Latest Snapshot
NETWORK=testnet AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator ./mithril-client restore $LATEST_DIGEST -vvv

## Launch a Cardano Node
docker run -v cardano-node-ipc:/ipc -v cardano-node-data:/data --mount type=bind,source="$(pwd)/data/testnet/$LATEST_DIGEST/db",target=/data/db/ -e NETWORK=testnet inputoutput/cardano-node

```

## 2022-05-04

#### Mithril session

* We have paired on the Mithril Signer single signatures and finished the work; the PR should be merged shortly [#167](https://github.com/input-output-hk/mithril/pull/167)

* We have also reviewed the Mithril Client multi signature verification in the PR [#166](https://github.com/input-output-hk/mithril/pull/166). Some minor fixes are in progress before merging.

* We will have to prepare a demo path tomorrow morning for tomorrow afternoon sprint demo (once all PRs are merged)

* The `mithril-network` folder has been merged into the root of the repository :partying_face: 

* Here are some points that we should address shortly:
  * Implement typed error with `thiserror` crate in all nodes where it is not done yet, and redact an ADR for error handlig
  * Implement a common library in a `mithril-common` folder
  * Use the new version of the `mithril-core` library and handle the breaking changes
  * Move the deterministic RNGs used in the code and use non deterministic ones
  * Reexport libraries from the `mithril-core` library in order to simplify the dependencies in the `Cargo.toml` files

## 2022-05-03

#### Mithril session

* We have paired on the Mithril Signer and followed up the work started yesterday

* We have talked about the simplification of the Mithril Verifier without using a `Clerk`. It could work if we embed these information in the `Stake Distribution` certificate as the Merkle Tree root of the stake distribution (`party_id`, `stake`, `verification_key`). There are still many open questions.

* We should open source the repository in mid June in order to be ready for the Cardano Summit

## 2022-05-02

#### On-boarding Grégoire on Mithril:
* Intros
* Explanation of Mithril
* Explanation of the POC and MVP architecture and scope
* Discovery of the Github repository
* Demonstration of the first version of the Mithril Network that has been showcased last sprint
* Q&A session
* Plan next days/weeks

#### Mithril session

##### Rust Workspace setup

* We will setup a Rust workspace for `mithril-core` and all the `mithril-network` nodes as a first step

* We will also move the folders from `mithril-network` to the root of the repository

##### Review Multi Signer Aggregator

* We have reviewed and merged the PR [#163](https://github.com/input-output-hk/mithril/pull/163)

* Some issues with dependencies appeared with incompatible versions between the core library and the aggregator. To fix the issue, the `jsonschema` was roll-backed to an earlier compatible version. We think it is a good idea to import the core library as a crate instead of a path, but this will be possible only once the repository is open sourced.
  * It's possible to have a file-based registry to/from which crates can be retrieved but this seems not worth the hassle. It's unfortunate GitHub does not support Cargo registry out of the box

* The code should make a better use of errors and avoid the use of `unwrap`. There is an ADR in progress regarding a standardization of the error handling and propagation that will help achieve this target.
  * Need to properly type all errors, instead of using `String`
  * Use `foo?` construct to automatically propagate and wrap errors to pass to caller
  * Rest layer = Imperative shell where errors are catched and formatted for consumption by client
  * Business layer = "functional" core where errors are part of return type, either using `Result` or dome more specific type

* The `certificate_certificate_hash` handler should make a call on a `CertificateStorer` in order to not need to modify the handler code when updating its implementation.

* The `create_multi_signature` function should be called on the fly when a certificate is requested instead of each time a single signature is registered. This function should return an enum type  (for clarity instead of a `Result<Option>>`). Also the function should be pure.
  * Example of specific return type incorporating error: `create_multi_signatures` should return
    ```
    enum MultiSig {
      QuorumNotReached,
      MultiSig(Multisignature),
      MultiSigError(..)
    }
    ```

##### Pairing on Mithril Signer

* We paired on implementing the _retrieve pending certificate_ and _register signatures_ features and started to write tests. We will continue the pairing during tomorrow session.

# April 2022

## 2022-04-29

#### Mithril session

* We have paired on the structured logs and found a way to filter the log level with a cli argument. We also investigated further multiple drains implementation

* We noticed a bug on the CI that showed green status when a Rust test failed. The bug has been fixed and deployed to the main branch

* We have investigated the security alerts that show up in the repository and we will talk about how to fix/ignore them in a next Mithril Session. As the security fix are generally delivered in more recent versions of the libraries, we think that we should run dependency updates regularly with `cargo update` (once a sprint/month)

* We noticed a flaky test in the Mithril Client and a fix is in progress

## 2022-04-28

#### Mithril session

##### Structured Logs ADR

* We have paired on implementing the [`slog`](https://crates.io/crates/slog) in the Mithril Signer

* We implemented a _drain_ that will asynchronously (with ([`slog-async`](https://crates.io/crates/slog-async))) produce structured json logs (with [`slog-bunyan`](https://crates.io/crates/slog-bunyan)) and implemented custom vars inside them

* We found a way to use a global logger (which would not require referencing a `log` object everywhere in the code). However, this approach is not recommended in case of a library. This means that we should shortly create a `mithril-network/mithril-common` library that would be used by the nodes instead of using the aggregator both as a binary and a lib

* We still need to find a way to use the `VerbosityLevel` cli flag to be able to control the log level that is displayed

* Question: Do we need to add a terminal specific drain? In that case, do we need to log jsons to a different place that `stdout`?

##### Mithril Core

* We have reviewed the PR in progress for creating multi-signatures in the aggregator [#163](https://github.com/input-output-hk/mithril/pull/163)

* A first live demonstration of the REST API of the aggregator `MultiSigner` in local environment was done:
  * create a multi-signature from two single signatures
  * retrieving it and its certificate

* We noticed that there is no `Verifier` entity available in the cryptographic library: it needs to use a `Clerk` to verify signatures and thus uses the full stake distribution, whereas a verifier would only need the root of the associated Merkle tree. An issue has been created for this: [#162](https://github.com/input-output-hk/mithril/issues/162). This will have consequences on the structure of the certificate that we will need to address.

* The current PR [#155](https://github.com/input-output-hk/mithril/issues/155) that implements a production ready backend library will not be merged during this sprint in order to avoid conflicts with the current developments.

* This PR will be completed with some optimizations in the mean time:
  * Make the implementation thread-safe
  * Add native import/export functions for keys and signatures

* When the cryptographic code is done, we will have to make some adaptations to the code of the Mithril Network nodes that use it before merging.

* We have also talked about separating the Mithril Core library from the Mithril Network (by using a versioned crate of the core library). This will be possible as soon as the repository is open sourced.


## 2022-04-27

#### Mithril session

* We have reviewed the PR that updated the CI workflows in order to retrieve save/compile the Rust test results. The PR has been merged [#142](https://github.com/input-output-hk/mithril/issues/142)

* We have also paired on bootstrapping the Mithril Signer node [#143](https://github.com/input-output-hk/mithril/issues/143)

## 2022-04-26

#### Mithril session

##### Mithril core

* Some dependencies conflicts occurred while importing the core library in the aggregator code base:
  * We will update the dependencies of the core library and make sure they don't introduce any regression
  * It could be a good idea to use a Rust Workspace to handle the dependencies smoothly. We'll investigate that option shortly

* Some crates used in the core library are not production ready and need to be replaced:
  * `arf_ff` should be replaced by [`blst`](https://github.com/supranational/blst) that has been audited and formally verified
  * This will have some impact on the current code that uses the core library
  * An issue has been created for that matter [#155](https://github.com/input-output-hk/mithril/issues/155)

* Nice features to have in the core library are:
  * type aliasing for readability and ease of use
  * import/export of hex values of verification keys, single and multi signatures

##### ADRs

* We have reviewed an implementation attempt of [`anyhow`](https://crates.io/crates/anyhow) in the `SnapshotStore` of the aggregator for clean error propagation (see [#152](https://github.com/input-output-hk/mithril/pull/152))

* We decided to use [`thiserror`](https://crates.io/crates/thiserror) instead as it is better to get typed error. `Anyhow` could be used to take advantage of its `Context` feature that helps tracking the context in which the error occurred

* The structured logging ADR has been adopted unanimously and we will implement it during the Mithril Signer Node bootstraping [#143](https://github.com/input-output-hk/mithril/issues/143)

* A `mithril-common` library will be created in the `mithril-network` folder in order to provide a shared source for components that are needed in multiple nodes (such as `Snapshotter`)

##### End to end tests

* The end to end tests that are currently coded in Haskell could be migrated to Rust for easier maintenance. We need to find a way to bootstrap the cryptographic materials needed by the local cardano nodes used during the test.

* The current tests relies on external data hosted on Google Cloud. In order to get clean tests, we will need to decouple the snapshotter:
  * separate the `SnapshotProducer` (produces the snapshot archive, computes the digest)
  * from one/multiples `SnapshotReplicator` (replicates the archive file to CDN, IPFS and/or BitTorrent)
  * implement a configurable version of the aggregator that would init specific dependencies for these e2e tests

##### Minimal snapshot digest source

* Some tests have been conducted in order to get a first verification that the Cardano node only needs valid `immutables` to bootstrap a node [#137](https://github.com/input-output-hk/mithril/issues/137)

* This will allow us to create snapshot from unmodified Cardano node and providing the fastest bootstrap at the same time

* Further investigations need to be done with the Consensus team to get a final validation (scheduled for next sprint)

## 2022-04-25

#### Design session

We had a thorough discussion about what the REST API should look like as the current resources and verbs are not very consistent, and not very RESTish. The discussion devolves into investigating what the structure of certificates would look like and how chaining worked.

Stakes:

* `GET /stakes/0`
  -> signed by genesis key

* `GET /stakes/{epoch number}?limit=&from=&to`
  -> Retrieve the (signed) stake distribution for some epoch
  -> link to previous epoch's stakes distribution

Snapshots:

* `GET /snapshots?limit=1&from=123&to=345`
  -> retrieve a list of snapshots, latest first?

* `GET /snapshots/{mithril round}`
  -> return snapshots for given round
  -> contains:
     * beacon information (what are we signing, at what epoch/block/slot)
     * pparams
     * list of signers -> with a link
     * digest of message for some beacon (mithril round)
     * multisignature -> link to signatures?
     * stake distribution hash + link to /stakes/{epoch number}

Signers:

* `PUT /signers/{mithril round}/{party id}`
  = register some signer's key for next "round"
  -> needs to be signed! by the skey associated with this party's identification vkey
  -> body: verification key (mithril specific key) + signature

Signatures:

* (later) `GET /signatures/{mithril round}`
  * 200: list signatures for given round

* `POST /signatures/{mithril round}`
  * contain signature(message digest || stake distribution hash)
  * 400 -> hash exists but you're not allowed to sign now
  * 404 -> no message with that hash to sign

scenario from signer perspective:

Assumption: We have already registrered for signing epoch 40000

* `PUT /signers/40000/123456789` -> register signer 123456789 to sign certificate at round 40001
* `GET /snapshots/40000` -> 404 while epoch has not changed
* threshold => mithril round changes, list of signers is closed
* `GET /certificates/40000` -> gives me parameters for signing the certificate
* `POST /signatures/40000`
* epoch change -> sign new stake distribution
* `GET /stakes/{epoch}` -> gives me parameters for signing the stake dsitribution
* `POST /stakes/40000`


scenario from client perspective:

* `GET /snapshots`
* `GET /snapshots/40000`
  -> verify multisignature

Question:
* What if signature fails? Esp. problematic for signing the stake distribution
* Previous model was assuming we would sign a certificate at epoch n + 2, using stake at epoch n, and containing stake at epoch n + 1

## 2022-04-22

* We have created the tickets for the next sprint on the Kanban board and we have sliced them into multiple tasks

* On top of the new increment tickets, we have included some optimization/cleanup tasks that we will work on today

## 2022-04-21

#### Mithril session

* We have paired on improving the dependency manager in the aggregator [#131](https://github.com/input-output-hk/mithril/pull/131):
  * We added a `SnapshotStoreHTTPClient` (an implementation of a `SnapshotStorer`) as a new dependency
  * We improved the API Spec in order to better handle `default` status code
  * We have implemented a `with_snapshot_storer` used by the handlers of the http server
  * The configuration implemented relies only on a config file, which is a problem with the test lab for example
  * In order to fix this issue, we will implement the [config crate](https://crates.io/crates/config) so that we can easily substitute file configuration with env var configuration

* The legacy POC Node has been removed from the CI (the associated Docker registry should be erased)

* The aggregator snapshotter has been slightly modified in order to produce snapshots at startup (so that CD redeployment does not cancel  them)

* A test will be conducted during next sprint in order to understand if the digest could be computed only from the immutables:
  * What happens if the ledger state distributed with the snapshot is tampered (but the immutables are genuine)?
  * Try to restore a Cardano node with a _past_ or _future_ ledger state
  * Issue created to for this test [#137](https://github.com/input-output-hk/mithril/issues/137)

* Next week Mithril sessions will be used to talk about:
  * Optimization of the aggregator REST API
  * ADRs definition [#128](https://github.com/input-output-hk/mithril/issues/128)
  * Error typology to put in place (codes, meaning, ...)

## 2022-04-20

#### Mithril session

* All the PRs have been merged and we are now able to make a full end to end demo from snapshot creation to restoration of a Cardano Node with a cloud hosted aggregator :nerd_face:

* Here is the path for the sprint demo:
```
## Download source
git clone https://github.com/input-output-hk/mithril.git

## Go to Mithril Client directory
cd mithril/mithril-network/mithril-client

## Build Mithril Client
make build

## Get Latest Snapshot Digest
LATEST_DIGEST=$(curl -s http://aggregator.api.mithril.network/aggregator/snapshots | jq -r '.[0].digest')

## List Snapshots
./mithril-client -c ./config/testnet.json list

## Show Latest Snapshot
./mithril-client -c ./config/testnet.json show $LATEST_DIGEST

## Download Latest Snapshot
./mithril-client -c ./config/testnet.json download $LATEST_DIGEST

## Explore Data Folder
tree -h ./data

## Restore Latest Snapshot
./mithril-client -c ./config/testnet.json restore $LATEST_DIGEST

## Explore Data Folder
tree -h ./data

## Launch a Cardano Node
docker run -v cardano-node-ipc:/ipc -v cardano-node-data:/data --mount type=bind,source="$(pwd)/data/testnet/$LATEST_DIGEST/db",target=/data/db/ -e NETWORK=testnet inputoutput/cardano-node
```

* We have a few _cache_ issues with the snapshot manifest file that is stored on Google Cloud which we will try to fix asap

* We have talked about the aggregator REST API optimizations that we could do with a more _resources_ oriented interface

* We have paired on implementing a dependency manager in the aggregator [#131](https://github.com/input-output-hk/mithril/pull/131)

#### Speed-up CI

* CI takes way too much time, eg. > 20 minutes
* Reduced full execution time to 10-12 minutes by:
  * Moving mithril-core test execution to a different job so that `docker-mithril-aggregator` and `docker-mithril-client` do not depend on it
  * Reuse executables produced by `build-mithril-aggregator` and `-client` jobs in the `docker-xxx` steps as they are binary compatible and it's pointless to do a rebuild that takes several minutes
* Initially made `terraform` step only depend on `docker-xx` jobs but then added a dependency on tests, which might or might not be a good idea

## 2022-04-19

#### Mithril session

* We have paired on many PRs in order to be ready for a end to end demo at the end of the sprint:
  * Reviewing/finalizing the `SnapshotStorer` implementation of the aggregator
  * Reviewing the `Snapshotter` implementation of the aggregator and the Terraform deployment to Google Cloud
  * Reviewing/finalizing the `Unpack` snapshot archive implementation of the client

* We have also talked about how to showcase the e2e demo (given the delays needed to download & restore for the `testnet`)

* During the reviews we talked about architectural question that arose during the latest developments:
  * Which pattern(s) to adopt to handle best errors?
  * Which implementation(s) to use for a clean architecture?
  * How to keep code readable, concise and not too complex?

* In order to keep track of these decisions, we will add an ADR topic to the documentation website that will help us keep track of them [#128](https://github.com/input-output-hk/mithril/issues/128)

* As it is not necessary at the moment, and as it adds complexity in the CI pipelines, we will remove the triggering of the CI for PRs [#121](https://github.com/input-output-hk/mithril/issues/121)

* We have also talked about separating the `Aggregator` component from the `Snapshotter` component, which would be only responsible of creating the archive of the snapshot and serving/uploading it

#### Aggregator service

* Provide a Cloud DNS configuration for aggregator service. It can now be accessed at http://aggregator.api.mithril.network/
* This required setting up a zone managed by cloud DNS and update the NS entries in the `mithril.network` DNS zone definition
* Had a look at configuring a HTTPS load balancer to "guard" access to the mithril aggregator service

## 2022-04-18

#### Run snapshotter w/in aggregator service

Goal is to automate the snapshotting process, emulating what the aggregator should be doing when it receives enough aggregated signatures, and upload the corresponding archives to a publicly available Gcloud storage bucket that will allow mithril-client to retrieve, verify and use them to bootstrap a cardano-node.

* Initially thought I would use a simple `cron`-based process running the `mithril-snapshotter-poc` scripts. Trying to write some simple code in the `aggregator` that invokes `mithril-snapshot.sh` script to build an archive and then uploads the archive to gcloud storage. This won't work though as the container running the `mithril-aggregator` does not have much installed and thus cannot simply run the script. The simplest solution right now seems to rely on an external (cron driven) script that will do the necessary magic, perhaps based on some magic file that when present triggers the snapshot build and upload?
* Then decided to rewrite the scripts in Rust and run a dedicated thread alongside the `mithril-aggregator` server
  * We will need to be able to do it anyway, both for signing and aggregating, so better learn early how this works in Rust
* `snapshotter.rs` runs in a separate thread alongside the main server, needed to create a `Stopper` structure that can be used to stop the thread passing it a poison pill. Assembling the various pieces in Rust:
  * There is a crate for interacting with gcloud storage: https://docs.rs/cloud-storage/latest/cloud_storage/. There's a way to stream the file content: https://docs.rs/cloud-storage/latest/cloud_storage/client/struct.ObjectClient.html#method.create_streamed
  * Rust for compressing a directory to an archive: https://rust-lang-nursery.github.io/rust-cookbook/compression/tar.html#compress-a-directory-into-tarball
  * This SO answer explains how to compute sha256 of a file in rust: https://stackoverflow.com/a/69790544/137871
  * Then listing all files in a direcotry: https://natclark.com/tutorials/rust-list-all-files/#listing-files-but-not-folders
* Archive generation is somewhat tricky, the example above does not highlight the fact one needs to call `finish()` or `into_inner()` on the archive to ensure everything's flushed, which took me quite a while to get right. Also took me a while to compute correctly the size of the file...
* Uploading the file to gcloud storage was also somewhat involved:
  * Need to pass an environment variable contianing the credentials correctly formatted
  * Then struggled to find how to stream a file so that we don't load the full 10+ GB of the archive into RAM before sending it to storage, turns out it relies `tokio::fs` module and `tokio-utils` crate but it's only two lines
* the whole upload process is fully `async` based but the toplevel thread isn't: I had to pass down a `tokio::Runtime` to be able to `block_on` the result of the async tasks, which does not seem quite right
Should probably use tokio spawn to fork the snapshotter thread instead of fiddling with Runtime::new and the likeâ€¦
* Struggling to get snapshotter to work w/in docker, turnaround time is a PITA to work with as every docker build takes ages. Found [this trick](https://blog.mgattozzi.dev/caching-rust-docker-builds/) to speed things up by caching dependencies.
* The snapshotter works within the container but fails to write the archive because access is denied. The problem is that the executable runs with a local user appuser which does not have rights to write to its current directory /app. Changing the directory's ownership within the build should be fine though:
  ```
  WORKDIR /app/
  RUN chown -R appuser /app/
  ```

  Tried to use volumes but it did not work either as volumes are created as the user running the docker container which by default is root
* Archive creation is now working in the container but it seems the container crashes when it tries to upload the file. Some testing inside the container shows that the executable segfaults when it tries to connect to gcloud which points at issues with system-level dependencies, eg. crypto or tls libraries in alpine.
* Replaced the based docker images to be `debian:buster-slim`, and same for builder image (`rust:1.60` which is debian-based)


## 2022-04-16

#### Deploy mithril aggregator service

* Create `mithril-network/mithril-infra` [terraform](https://terraform.io) project to host configuration of mithril aggregator stack
  * A virtual machine with a static address
  * Running a docker-compose stack with a cardano-node (testnet) and a mithril-aggregator process
* Added `terraform` step in CI to automate deployment: `terraform apply` is run when pushing to `main` branch
* Configure secrets in github for `GOOGLE_APPLICATION_CREDENTIALS_JSON` containing service account's key that will be passed to the mithril-aggregator for uploading snapshots, and `GCLOUD_SECRET_KEY` to be used by the GitHub action running terraform
  * Struggled to get escaping right both when passing the arguments to the github action's steps and to the terraform process
  * In github Yaml, enclose the reference to the variable's content in _single quotes_: the variables are interpolated before being passed to the shell and their content is thus not interpreted
    ```
    terraform apply -auto-approve  -var "image_id=${{ env.BRANCH_NAME }}-${{ steps.slug.outputs.sha8 }}" \
       -var 'private_key=${{ env.GCLOUD_PRIVATE_KEY }}' \
       -var 'google_application_credentials_json=${{ env.GOOGLE_CREDENTIALS }}'
    ```
  * Same goes for the terraform configuration file:
    ```
    provisioner "remote-exec" {
      inline = [
        "IMAGE_ID=${var.image_id} GOOGLE_APPLICATION_CREDENTIALS_JSON='${var.google_application_credentials_json}' docker-compose -f /home/curry/docker-compose.yaml up -d"
      ]
    }
    ```
  * The `GCLOUD_SECRET_KEY` contains the secret key associated with a public key stored in `ssh_keys` file that can be used by the terraform process to ssh into the VM, it's a RSA private in ascii armor format, _including_ the newlines. I tried to remove or replace the newlines and it did not work, it seems the single quote escaping is just fine with newlines
  * The `GOOGLE_APPLICATION_CREDENTIALS_JSON` contains JSON key for service account, with newlines _removed_

## 2022-04-15

#### Mithril session

* There is an issue with the Docker images build pipelines that are not very reliable. After investigation, it appears that they should be fixed/enhanced. We have created an issue for this [#121](https://github.com/input-output-hk/mithril/issues/121). The problem was apparently due to not using the latest version of the github actions: we have released a fix and monitor to see if this happens again

* As the snapshot creation and storage on Google Cloud is now alive, we have created a task to implement a `SnapshotStore` in the Mithril Aggregator [#120](https://github.com/input-output-hk/mithril/issues/121)

* A pairing session was done to work on this task and we achieved to retrieve the list of remote snapshots from the aggregator :tada:. The corresponding PR is [#123](https://github.com/input-output-hk/mithril/pull/123)

## 2022-04-14

#### Mithril session

* We have paired in order to fix multiple issues:
  * The branch of the _Init Mithril Client_ was corrupted after a conflict resolution [#110](https://github.com/input-output-hk/mithril/pull/110)
  * After merging the PR, we found out that the documentation workflow of the CI did not work. It was due to publishing build artifacts from the `cargo doc` processes to the `gh-pages` branch which reached its limit of 50MB. The fix was published in [#118](https://github.com/input-output-hk/mithril/pull/118)

* We had talks about what is the best way to deploy the Mithril Aggregator server to public cloud:
  * Several solutions were investigated (Kubernetes, Custom deployment Terraform, Google Cloud Run, ...)
  * As we need to embed a Cardano Node with the Aggregator that has access to its local storage, we decided to start with a Terraform deployment of a Docker Compose setup
  * This hosting setup will also allow us to produce easily and regularly snapshot archives (scheduled by a cron)
  * At each merge of the `main` branch a workflow will trigger a deployment of the latest Docker image to the cloud

## 2022-04-13

#### Mithril session

* We talked about the questions raised by Inigo about yesterday's meeting with Galois. A Q&A meeting session will be organized in that matter

* The documentation job needs to be changed. This will be done in [#104](https://github.com/input-output-hk/mithril/issues/114)
  * The documentation should be produced in the builds jobs (for more efficiency)
  * Artifacts (such as compressed archive of the generated files) should be uploaded as artifacts
  * The documentation job should use the previously produced artifacts to prepare the new release of the documentation website

* We decided not to use jobs templates for now in the CI jobs definition

* We worked on a Feature Map for the increments of the components of the Mithril network

* We have reviewed the graceful shutdown fix for the Mithril Aggregator [#116](https://github.com/input-output-hk/mithril/pull/116)

* We have also reviewed the code of the Mithril Client [#110](https://github.com/input-output-hk/mithril/pull/110)

* We had some thoughts on how to produce snapshots and use the remote storage as a database at first and have the Mithril Aggregator make this information available through its API

## 2022-04-12

#### Mithril session

* The aggregator has a few issues and fixes/optimizations that will be done in [#109](https://github.com/input-output-hk/mithril/issues/109)

* We have worked on the CI pipeline architecture in order to get a clear view of it


* We should publish the executable files and make them available on Github (Linux only, except for the Mithril Client that needs to be on macOS, Linux and Windows)

* Question: Do we need to do the end to end testing on the executable files or the Docker images?

* We have decided to work with the executable files at first, and then with Docker. We may need to change the way the Docker images are built and embed the previously built executable file.

* We have successfully created a first ETE test scenario where we check that a freshly started aggregator effectively produces a snapshot and makes it available at its `/snapshots` route in `assertClientCanVerifySnapshot`. It will not work with the current aggregator implementation until the number of fake snasphots displayed is reduced to **1**


#### Galois meeting

* We had a fruitful discussion detailing the state machine view of the signer's _registration_ process that will be formalised in the monitor framework.
* The signer should be essentially stateless regarding the certificates, and retrieve all data from the aggregator, eg. pending certificate and certificates chain. If there are multiple aggregators it becomes possible to have multiple chains, which is probably not a big deal but could become quite messy
* Aggregators are essentially infrastructure provider: They setup some infrastructure to efficiently distribute snapshots and they have an incentive to provide as up-to-date as possible snapshots to their "Customers"
* In the long run, both signers and aggregators could use the blockchain itself as a communication medium in order to synchronise and ensure consensus over the certificates chain: The tip of the certificate could be part of a UTxO locked by a script enforcing single chain production, possibly with time bounds in order to prevent arbitrary locking of the certificate chain and thus DoS?
  * The amount of transactions involved is not huge: 1000-2000 signatures + 1 aggregation per epoch (5 days) would be enough but this implies signers and aggregators spend money for posting the txs
  * The problem of rewarding mithril network is still open
* The previous certificate hash is missing from the `/certificate-pending` route. An issue has been created for this task: [#112](https://github.com/input-output-hk/mithril/issues/112)


## 2022-04-11

#### Mithril session

##### Pairing

* We have setup _Live Sharing_ on VS Code for pairing sessions (using [Live Share extension](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare))

##### Documentation

* We have worked on some refinements of the `openapi.yaml` file so that the documentation generated by Docusaurus does not truncate the description sentences

* In order to keep the generation process not too cumbersome, we have decided to keep the source `.md` files in the `docs/root` folder, mixed with the website files. When we need to refer to an _external_ `README.md` file (for example `mithril-network/mithril-aggregator/REAME.md`) the easiest way to do it is to provide a direct **Github** link such as (https://github.com/input-output-hk/mithril/blob/main/mithril-network/mithril-aggregator/README.md)

* The documentation is now live and accessible at (https://mithril.network/) and the CI updates it along the way

* As releasing **production** Github actions can be tricky (especially when specific operations are launched only on the **main* branch), it looks like a good idea to do it in pairing

##### Mithril Client

* We have reviewed the first code base of the Mithril Client available at [jpraynaud/mithril-client](https://github.com/input-output-hk/mithril/tree/jpraynaud/mithril-client)

## 2022-04-07

#### Mithril session

* We have created the tickets/tasks on the project Kanban board following the sprint planning that took place yesterday

* In order to facilitate the pairing sessions, we will setup _Live Sharing_ on VS Code next week

* Question: Do we move the `openapi.yaml` file from the root to the `mithril-network/mithril-aggregator` folder?

* Question: In order to have as fast as possible CI workflows completion, what are the best parallelization/caching strategies of the jobs?


## 2022-04-06

#### Mithril session

##### Demo

* We have talked about the sprint demo and reviewed the demo path

* Questions asked during the demo:
  * Can we cache the digest computation on the signer side? (Yes, good idea. It will lower the load on the signer side)
  * Can we pipeline the download and the decompression of the snapshot? (Yes, good idea. We can do that as an optimization later)
  * What happens with the Genesis certificate when the Genesis keys of the node are updated? (We need to investigate this)
  * How long does it take to verify the certificate chain? (This could be done in parallel of the snapshot download/uncompress to avoid further delays)
  * How do we handle the discovery of the aggregators? (This could be done on-chain. We will need to investigate this later)

##### How to produce deterministic ledger state

* It appears that the tool [**db-analyser**](https://github.com/input-output-hk/ouroboros-network/tree/master/ouroboros-consensus-cardano/tools/db-analyser) provides a good way to create deterministic snapshots of the ledger state:
  * It will be much easier to use than modifying the Cardano Node snapshot policy
  * We will investigate further in that direction
  * We need to check if we can rely on the slot number or the block number to produce consistent snapshots

##### Documentation / Open sourcing

* We have worked on the documentation and reviewed the first version of the docusaurus website

* We still need to define precisely the final documentation structure

* A session with the communication department will be setup to review the documentation and prepare open sourcing

##### CI / Docker registry

* A new CI workflow has been released that better separates the steps of the process

* We still struggle to get access to the Docker registry. IT department is working on it

* Question: How can we get delete previously created packages? (`mithril` package now and `mithril-node-poc` later)


## 2022-04-06

#### Mithril session

##### Mithril Aggregator

* The OpenAPI specification validation unit tests in Rust are almost done

* They allow to validate that the request and the response sent to the aggregator server are compliant with the specification (for the routes we decide to test)

* There are a few modifications/upgrade under development that should be finalized shortly:
  * Create a separate module for the `APISpec`
  * Create a Docker image of the aggregator
  * Create a workflow for the aggregator server in the CI
  * Make some refinements on the specification (include `400` errors for `POST` method, and handle more precisely the size of the string params)

* Next steps are:
    * create an integration test for the server
    * implement the server in the ETE test lab
    * optimize the tests code if necessary

* Question: do we need to move the `openapi.yaml` file to the `mithril-network/mithril-aggregator` folder?

##### Documentation

* We have now a better understanding of how **Docusaurus** works

* As a start, we will try to reproduce the [Hydra](https://hydra.family/) documentation website (when it applies)

* We will update the docs directory structure and create _Under construction_ pages where it makes sense

#### How to produce snapshots

* Here is a new breakdown of the timings to produce/certify/restore snapshots on the mainnet:

![Mithril](https://user-images.githubusercontent.com/5566665/162155916-cd14d764-5005-4fc1-9e50-21c79b3f1dc5.jpg)


## 2022-04-05

#### Mithril session

##### Mithril Aggregator

* We have finally found a way to test that the actual implementation of the Mithril Aggregator is conform to the OpenAPI specification

* We have worked in order to make the testing work for a `response` object and with explicit error messages when tests fail in rust tests

* We are currently trying to implement the validation of the `requestBody` according to the specification

* We have also discussed about the several layers of test and how to implement them:
  * At a upper level, we'd like to have an integration (or several) that would:
    * test the global conformity of the aggregator server implementation to the specification
    * use the specification as the source to generate tests: fuzzy tests and/or stress tests
    * we still need to investigate and find the best tooling for this and work on a CI implementation
  * At a lower level, in the Rust server, we will need to test that each route is correctly implemented in unit tests:
    * use the actual implementation and test it to validate that it matches the specification
    * each route should be tested for every possible response status code (this will be easier when mocks will be implemented)
    * each of these tests must also validate the conformity of the request/response to the OpenAPI specification
    * an other unit test should also check that all the routes implemented in the server match exactly all the routes defined in the specification (we still need to find a way to list all these routes on the server - we will investigate further [**warp**](https://docs.rs/warp/latest/warp/index.html) documentation)

Some more tools that could be useful for testing/checking REST APIs:
* https://github.com/s-panferov/valico
* There's a Rust implementation of Pact CDCT tool: https://github.com/pact-foundation/pact-reference/tree/master/rust
* https://github.com/apiaryio/dredd/ also provides a mechanism for "hooks" implemented in Rust
* [Pact](https://docs.pact.io/) general approach seems to make sense in the long run but might be cumbersome to setup

##### Documentation

* We have started to review the way the documentation is implemented on Hydra and the integration that is made with **Docusaurus** and the CI worklows

* We will continue this investigation tomorrow

* We will design a tree structure for the website that will be hosted on (https://mithril.network) and work on restructuring the `docs` folder of the repository

#### Snapshot Generation

Working on snapshot generation in the cardano-node, adding parameter to be able to generate snapshot every X blocks. Not sure how to test this though, as the test infrastructure of consensus is quite hard to grok

I was unable to build cardano-node using `nix-shell -A dev` nor `nix develop` as instructed in build instructions, but managed to build it installing the needed OS dependencies (forked libsodium and libsecp256k essentially). Adding the ouroboros-network packages as local packages in cardano-node's `cabal.project` enables incremental build whereby changes to the former entail rebuild of the later.

## 2022-04-04

#### On-boarding Denis on Mithril

* Intros
* Explanation of Mithril
* Explanation of the POC and MVP architecture and scope
* Demonstration of the cryptographic library
* Plan next days/weeks
  * Dig into repository codebase and documentation
  * Development environment setup
  * Setup of daily stand-up and added Denis to other meetings

#### Mithril Aggregator

* First version of the server is pending review (in its fake version)
* We need to enhance the tests and make sure the server implements correctly the OpenAPI specification
* For these tests we are scouting some libraries and utilies: [OpenAPI Fuzzer crate](https://github.com/matusf/openapi-fuzzer) and/or [OpenAPI crate](https://github.com/softprops/openapi)
* We cannot use `openapi-fuzzer` as a lib so we try to get inspiration from it instead. Package [openapiv3](https://crates.io/crates/openapiv3) seems mature enough to be used to read the specification and use that to write simple tests to check output of various routes, and we can later generate arbitrary data to input.

Created an `APISpec` structure that will help us define what we test and what to expect
* We are trying to use [jsonschema](https://crates.io/crates/jsonschema) to check conformance of document against schema
* https://tarquin-the-brave.github.io/blog/posts/rust-serde/ fiddling with serde between Yaml and Json as our spec is written in Yaml but `JSONSchema` requires a JSON `Value`

Struggling with validating our dummy aggregator server against OpenApi specification using rust tooling, seems like jsonschema-rs does not work as easily as expected. Turns out things are more complicated than we would want: The OpenAPI specification is not really a proper JSONSchema, only some fragments of it are (eg. types in requests/responses) so we would need to find the correct part of the schema to check our code against.

Possible options from there:
* Stick to use openapi-fuzzer as an external binary, running basic integration tests against a running server. Should be fine at first but will quickly break as we flesh out the internals of the server and need to tighten what's valid input
* Understand how jsonschema-rs library works and make sure we check requests against it
* Use another tool like https://github.com/Rhosys/openapi-data-validator.js/blob/main/README.md. This one is in node so this would require us to run it as an integration test. Hydra uses a similar approach based on anothoer `jsonschema` executable in node.

#### Test Lab

* Question: Should we develop the ETE tester of the test lab in Rust instead of Haskell (for simplicity and maintainability)?

#### How to produce snapshots

* New tests have been run and it outcomes that they are ~2x faster than the previous ones:

**Mainnet**
| Data         | Node     | Full | Archive | Snapshot | Upload | Download | Restore | Startup
|--------------|-----------|------------|------------|------------|------------|------------|------------|------------|
| Immutable Only | standard      | **43GB**        |  **24GB**  | ~28m |  ~45m  | ~25m |  ~12m |  ~420m
| With Ledger State     | modified  | **45GB**        |  **25GB**  | ~28m |  ~45m  | ~25m |  ~12m |  ~65m

**Testnet**
| Data         | Node     | Full | Archive | Snapshot | Upload | Download | Restore | Startup
|--------------|-----------|------------|------------|------------|------------|------------|------------|------------|
| Immutable Only | standard      | **9.5 GB**        |  **3.5 GB**  | ~7m |  ~5m  | ~3m |  ~2m |  ~130m
| With Ledger State     | modified  | **10 GB**        |  **3.5 GB**   | ~7m |  ~5m  | ~3m |  ~2m |  ~6m

> **Host**: x86 / +2 cores / +8GB RAM / +100GB HDD **Network**: Download 150Mbps / Upload 75Mbps **Compression**: gzip

## 2022-04-01

#### Mithril's fool day 😆

* The network is now live on the mainnet 🚀

#### Wiki

* The Project Charter page is now available [here](https://github.com/input-output-hk/mithril/wiki/Project-Charter) and open to comments

#### AB on ETE Tests

Added basic ETE test to spin up a cardano-node cluster of 3 nodes, now adding the test to CI probably in another parallel job as it will take a while to build...

Having trouble building on CI
```
trace: WARNING: No sha256 found for source-repository-package https://github.com/input-output-hk/hydra-poc 60d1e3217a9f2ae557c5abf7c8c3c2001f7c2887 download may fail in restricted mode (hydra)
fatal: couldn't find remote ref refs/heads/60d1e3217a9f2ae557c5abf7c8c3c2001f7c2887
```
Probably should try adding the `sha256` field:
* the nar executable in https://github.com/input-output-hk/nix-archive/ will do it
  ```
  nar  git-nar-sha --git-dir ../whatever --hash XXXXXX
  ```
* Alternative command to compute sha256 for nix:
  ```
  nix-prefetch-git <repo> <git-hash>
  ```
* When ran nix just tells you the missing sha256's value :facepalm:

Got a weird error when building: Cabal cannot find commit 60d1e3217a9f2ae557c5abf7c8c3c2001f7c2887 for hydra-poc which is weird as it's definitely available on github. Removing dependency and rerunning cabal again works :thinking:  :shrug:

Created an archive for testnet and uploaded it to google storage bucket
* Not sure how to handle authentication properly, I had to upload a service account key file to impersonate the hydra-poc-builder service account, I should have been able to do it using the credentials/auths attached to the VM which is a resource

# March 2022

## 2022-03-31

#### OpenAPI specification

* A first version of the [OpenAPI specification](https://github.com/input-output-hk/mithril/blob/main/openapi.yaml) has been created
* An [OpenAPI UI](https://input-output-hk.github.io/mithril/openapi-ui/) allowing us to interact with the routes is accessible and updated by the CI
* We will work on a basic REST server in Rust that implements this specification

#### Repository reorganization

* The `rust` folder containing the cryptographic library has been moved to `mithril-core`

#### Mithril session

##### How to produce snapshots

* We don't need to copy the files somewhere when we create a snapshot (or when a signer needs to compute the digest of the snapshot)
* We will make some tests with an uncompressed archive (and/or slice the archive in smaller chunks) in order to see if this can make the restoration faster
* We will make a test to see what's happening when we restore a snapshot with only ledger state (last time it worked 1 out of 2 times)
* The following diagram shows a breakdown of the timing for the snapshots creation/restoration on the mainnet:

![Mithril Snapshot timings](./mithril-snapshot-timings.jpg)

##### Cryptography

* We need to conduct an external audit of the crypto library (it should take ~3 months)
* The library will be published on [crates.io](https://crates.io) once it is open sourced
* How to sign genesis Mithril certificate:
  * we will use Cardano genesis private key to sign it for the mainnet (manually)
  * we will use test genesis keys published on the repository for the testnet

#### Next steps

* The repository is now getting ready to being open sourced. Few verifications/update must be completed before going public [#92](https://github.com/input-output-hk/mithril/issues/92)
* We can start working on a fake aggregator server that follows the OpenAPI specification
* We have talked about the Project Charter page content (that will be completed soon)
* The CI should be optimized/reorganized in order to better reflect the new structure of the repository and maybe operate faster

#### End-to-End Test

Starting to build an ETE test infrastructure based on the work we did for Hydra project
* Moving `mithril-test-lab` to `mithril-monitor` package and adding a new `mithril-end-to-end` package to host the needed code for managing ETE test infra. Compilation of `zlib` dependency is failing due to missing `zlib-dev` deps -> adding it to `shell.nix`
* Toplevel `mithril-test-lab` is now a `cabal.project` containing 2 packages: One for the monitor and one for the end-to-end test that will depend on cardano nodes et al.
* Trying to get the dependencies right reusing Hydra's nix files so that we can benefit from iohk's nix caching too, which implies using `haskell.nix` :shrug:
* Tried to remove use of hydra-cardano-api but getting the types right now becomes way too complicated, so I just added hydra-poc as a dependency for the moment

## 2022-03-30

#### How to produce snapshots

* Finished tests to create a snapshot from **mainnet** Cardano Node and restoring the snapshot. Currently running same tests on **testnet**:

**Mainnet**
| Data         | Node     | Full | Archive | Snapshot | Upload | Download | Restore | Startup
|--------------|-----------|------------|------------|------------|------------|------------|------------|------------|
| Immutable Only | standard      | **41GB**        |  **25GB**  | ~47m |  ~45m  | ~25m |  ~18m |  ~420m
| With Ledger State     | modified  | **43GB**        |  **26GB**  | ~47m |  ~45m  | ~25m |  ~18m |  ~65m

> **Host**: x86 / +2 cores / +8GB RAM / +100GB HD
> **Network**: Download 150Mbps / Upload 75Mbps
> **Compression**: gzip

* A [simple cli](https://github.com/input-output-hk/mithril/tree/main/mithril-proto/mithril-snapshotter-poc) has been developped in order to conduct the tests

* Here are the informations needed to create a working snapshot:
  * the whole `immutable` folder of the database (required)
  * the `protocolMagicId` file (required)
  * the latest ledger state snapshot file in the `ledger` folder (optional)

* Question: Do we need to stop the node when the snapshot is done? (the test cli currently makes a copy of the files to snapshot in a separate folder)

* In order to create a deterministic digest, it appears that we will need to rely on the binary content of the snapshotted files (digest calculation from snapshot archive file is not enough)

#### Repository reorganization

* The `rust-node` folder has been moved to `mithril-prototype/test-node`
* The `monitor` folder has been renamed `mithril-test-lab`

## 2022-03-29

Worked on CEO update presentation: https://drive.google.com/file/d/19_Lrr5sYAhVatxdiMws6OGwvsVRn8p0Q/view?usp=sharing

Mainnet machine is still synchronizing the network, currently at slot 53M while tip's slot is 57M, hopefully should be done by noon.
* Mainnet node crashed when it ran out of disk space...
  Current disk space usage:
  ```
  3.2M    cardano-configurations
  4.0K    configure-mainnet.sh
  4.0K    docker-compose-mainnet.yaml
  4.0K    install-nix-2.3.10
  4.0K    install-nix-2.3.10.asc
  4.0K    ipc
  4.0K    ledger.gpg
  30G     mainnet
  8.4G    mainnet.bak
  4.8G    mainnet.tar.bz2
  ```
* Compression is about 60% with bzip2 which is onpar with pkzip, and mainnet directory is now at 30G with nearly completed sync up.
  Going to remove the backup to regain some space

```
cardano-node_1  | [d77879a4:cardano.node.ChainDB:Error:5] [2022-03-29 08:21:59.82 UTC] Invalid snapshot DiskSnapshot {dsNumber = 54107040, dsSuffix = Nothing}InitFailureRead (ReadFailed (DeserialiseFailure 400482271 "end of input"))
```
This error is annoying: This means the snapshot needs to be reconstructed :(
The error does not say which file failed to be deserialised though

It's reconstructing the ledger but from the latest snapshot file:
```
cardano-node_1  | [d77879a4:cardano.node.ChainDB:Info:5] [2022-03-29 08:25:44.52 UTC] Replaying ledger from snapshot at 2e90104a43cd8ecfbd8d16f03ce17ac3e46ffdff0546f93079e4b3a9e298f8ed at slot 53558101
cardano-node_1  | [d77879a4:cardano.node.ChainDB:Info:5] [2022-03-29 08:25:44.72 UTC] Replayed block: slot 53558151 out of 54107040. Progress: 0.01%
cardano-node_1  | [d77879a4:cardano.node.ChainDB:Info:5] [2022-03-29 08:26:15.85 UTC] Replayed block: slot 53567929 out of 54107040. Progress: 1.79%
cardano-node_1  | [d77879a4:cardano.node.ChainDB:Info:5] [2022-03-29 08:27:27.14 UTC] Replayed block: slot 53589561 out of 54107040. Progress: 5.73%
```
Seems like this should happen relatively fast as the gap is not huge?

Interestingly there's no concurrency in the ledger replay logic: Everything happens sequentially hence CPU is at 100%, eg. 1 core is occupied

So node starts up by:
* checking immutable DB and extracting the last known blocks from there
* opening volatile DB at the point where immutable DB is
* opening ledger DB and restoring it from snapshot
  * in case there's a Δ between the ledger state and the immutable DB, replay the blocks to udpate ledger's state -> That's the part that takes a while (about 29 minutes for 548889 slots)
* updating ledger DB with "new" blocks
  * when node crashed it was at slot 54162434, so ledger is also updated from volatile DB's stuff passed the immutable one
* then it connects to relays and start pulling new blocks and extend its state

current rate of slot validations is 95 slots/second, would be interesting to provide that information in the logs? => That could be extracted from parsing the logs obviously, or as a dashboard
* Seems I will still need about 7 hours to catch up with tip, which is not exactly true because tip keeps growing :grimacing:

Closer to the tip here are the current disk size:
```
~$ du -sh mainnet/node.db/*
33G     mainnet/node.db/immutable
2.8G    mainnet/node.db/ledger
0       mainnet/node.db/lock
4.0K    mainnet/node.db/protocolMagicId
175M    mainnet/node.db/volatile
```
#### Mithril session

Options:
* Work on the "restore" side using testnet archive
* Work on the consensus code to be able to generate snapshot reliably at some block X
* how about epoch boundaries? Can we know when change epoch in the consensus DB?

* modify cardano-node to emit snapshot at fixed intervals
* run cardano-node on a private testnet

**Acceptance test**:
* run a cardano-node on a private testnet or a cluster of cardano-nodes using `withCardanoCluster` from Hydra
  * the cardano-node is forked and depends on a forked ouroboros-consensus containing snapshot policy
  * we need  to add some CLI arguments there: https://github.com/input-output-hk/cardano-node/blob/master/cardano-node/src/Cardano/Node/Parsers.hs#L300
* we feed the private testnet a bunch of transactions
  * generate n arbitrary transactions in a sequence, possibly not depending on each other
* we should end up with identical snapshots on every node of the cluster

##### Discussion w/ Galois

* What properties can we express and test?
* We could start w/ high-level property stating that:

  > given signatures of a snapshot then aggregation produces a valid certificate of the expected snapshot

  > Once an aggregator receives valid signatures, it should produce valid certificate ultimately

Decentralised vision:
* several aggregators
* signers produce signatures in a decentralised manner

## 2022-03-28

#### Mithril Sessions

Morning session:

* We updated the Story Mapping (added details for 1st, 2nd and 6th increments)
* First investigation on the Cardano node database snapshots structure: Snapshots are located at `mainnet/node.db/ledger/{block_no}`. Need to review code to be able to produce snapshots at epoch boundary or at regular block number (this afternoon)
* We need to get access to a project on a public cloud (GCP preferred or AWS). Arnaud asks Charles for credentials
* We need 2 separate credentials on the public repository: Read/Write for producing snapshots and Read for restoring them
* Later, we will also host a Mithril Aggregator on the project (Compute resources will be needed). Containers could be orchestrated by Nomad/Hashicorp (preferred) or Kubernetes. We will also need Devops resources at this time
* In order to get a clear project organization, a specific "Project Charter" page will be created on the Wiki. It will list all the resources (rituals, links, ...)
* In order to get the genesis state verification (first certificate in the Mithril chain), we will need to get it signed by someone who has access to the private key (the public key is packaged with the Cardano Node)
* First step in repository reorganization has been completed: the `go-node` has been moved to `mithril-proto/mithril-node-poc`
* Target repository structure is :
  * .github
  * demo
  * - protocol-demo
  * mithril-core < rust (TBD by JP)
  * mithril-network (TB Created during MVP)
  * - mithril-aggregator
  * - mithril-client
  * - mithril-signer
  * mithril-proto
  * - mithril-poc-node
  * - test-node < rust-node (TBD by James)
  * mithril-test-lab < monitor (TBD by James)

Afternoon pairing session, dedicated at investigating the production of Mithril compatible snapshots from a modified Cardano Node:

* [LedgerDB Disk Policy](https://github.com/input-output-hk/ouroboros-network/blob/master/ouroboros-consensus-test/test-storage/Test/Ouroboros/Storage/LedgerDB/DiskPolicy.hs#L6)
* [Committed Code: Start hacking on disk snapshot](https://github.com/abailly-iohk/ouroboros-network/commit/ae552ccfc18445e6791bed70a58031c51cd41296)
* When we will produce the digest of the snapshot, we need to make sure that the file will have deterministic names or rely on the binary content
* The minimum information required to bootstrap a Cardano Node is the `immutable` folder
  * We have tried to bootstrap with the ledger snapshot only (no immutable data) and it did not work. The node started from the first block
  * A faster bootstrap is possible with the ledger snapshot in the `ledger` folder. (If not, the node needs to recompute the ledger state first)
  * A rapid test showed that it took ~20 minutes to recompute ~12,000,000 slots
  * The blocks in the `volatile` folder are uncommitted to the immutable state (commit will occur after 2,160 blocks, the **security parameter**)
* Currently, the snapshot policy of the node is to take snapshots at regular time intervals (take `block_number < chain_tip - security_parameter`)
* New snapshot policy selected is to take snapshot at regular block intervals (e.g. every 10,000 blocks): `(tip - security_parameter) % block_interval == 0`
* We will need some support from the consensus team to validate the new snapshot policy

[In-memory LedgerDB](https://github.com/input-output-hk/ouroboros-network/blob/master/ouroboros-consensus/src/Ouroboros/Consensus/Storage/LedgerDB/InMemory.hs#L91) works like a sliding window of k ledger states so that it can be rolled-back at most k blocks in the past.
* Snapshots written is the _oldest_ (aka. _anchor_) state of a given in-mem ledger state
* Snapshotting on epoch boundary might prove difficult because it's not an easy information to compute in the snapshot policy
* We might want to produce snapshots at some fixed block number

#### Mithril Galois discussion

* Talked about new API for monitors which allow to express properties in a more succinct and legible way
* `everywhere` combinator is reminiscnet of [cooked-validators](https://www.tweag.io/blog/2022-01-26-property-based-testing-of-monadic-code/) approach, but that's perhaps only by analogy?
* All in all, everything that improves the expressiveness of properties goes in the right direction

##### what's next

* We want to define a first or a handful of interesting properties and test them
* We need to make sure the formalism makes sense even in the context of drastically simplified network layer whereby mithril signers would communicate with a single "certifier" or through on-chain transactions posting
* at an abstract level, the information a node sends and receives from the certifier or the chain could be modelled as _broadcast_ channel because we expect all nodes to see the same information. Then we can model and test interesting behaviour where signers have different world views

## 2022-03-24

#### Mithril Session

Discussions/thoughts about MVP and +:

* In order to simplify the registration process, each signer must (re)register its keys at epoch n-1 in order to be able to sign at epoch n
* The aggregator server could later keep track of the operations taking place and thus be able to produce reports & statistics
* How can we verify the genesis state? The genesis state (first certificate in chain) must be signed by a genesis key. It will be verified by the associated public key delivered on the Cardano node (TBV)
* Signers could store their single signatures on-chain
* Aggregator could store the protocol parameters on-chain
* Certificates (or hash of them) could be stored on-chain
* Verification could use the on-chain storage (after restoring it on a node) to proceed to full verification (all the previous certificates chain)
* The drawback of using on-chain transactions, is that it has a cost. We could maybe think of a "cashback" mechanism where the aggregator could refund (+reward) these transactions later by using the treasury
* Question: should we hard code the protocol parameters or allow them to be modified, and thus include them into the certificate?
* Question: do we need to prepare different snapshots for each targeted OS ?

## 2022-03-22

#### Mithril Session

We talked about the project organization with Roy:

* We need to work on an estimated roadmap for the Mithril project:
  * This will help check if we are on track with the goals
  * For now let's focus on the MVP, from the end goal: **allow people who use Cardano to bootstrap a node fast and securely**
  * The MVP is expected at +6 months on the real testnet (+3 months on the development testnet)
  * Let's focus on priorities instead of deadlines
  * We can work as for Hydra with a matrix of Features vs Priorities (must have, should have, could have, nice to have)
  * Short term goal: have something working for people to start using (even though it is not full features yet)
  * We will focus on the layout of the plan during the next session on Thursday

* Agile organization:
  * Let's work with agile sprints and ceremonies (duration 2 weeks)
  * Ceremonies: 30 min for the demo (together with Galois for the Test Lab), 1h for the backlog grooming and sprint planning (on Thursday)
  * First sprint would start on Thursday, March 24
  * First demo would be on Thursday, April 07

* Target features for the MVP would be:
  * Create a snapshot from the Cardano node
  * Create a certificate for a snapshot
  * Store a certificate and a snapshot (centralized on a server)
  * Verify a certificate and download a snapshot
  * Bootstrap a Cardano node from a downloaded & verified snapshot

#### Mithril architecture meeting

Questions:
1. what is the thing we want to certify? => that's the thing a node would need to bootstrap
   * point on the chain + corresponding ledger state at some epoch boundary
   * node.db does contain stuff we don't need -> volatile db
   * it contains the blocks up to some point + ledger state

Right now node assumes it has all blocks => can't run without previous blocks
* In principle, it could "forget" past of the chain

Need to select parts of the node.db:
* Node can already take a snapshot whenever we like -> current policy is snapshot 10K blocks, could be adapted
  Takes in memory state in a non-blocking way and serialises it to disk: contains only the ledger state
  `ledger-state` directory in the node.db
* ledger state is internal format but _block format_ is not
  block format is guaranteed to be portable

SPOs could post their signatures on the chain -> follow the chain to produce the

TODO:
* look at consensus code (LedgerDB) for the snapshot policy, need to understand what are the data structures stored on need
* details on how to make sure what does the node need to set up faster
* use Mithril certificate to sign just segment from the previous certificate -> could download/verify segments in parallel

* Sign point = (slot nr, hash)  -> enough to ensure we have the valid chain
* include list of hashes for all epoch files?

* Index files can be reconstructed from the epoch files -> needed for fast bootstrap
* tradeoff between speed and robustness
* sign db immutable files independently from the ledger state

Q: epoch files?
* Praos => large chunks (X nr of slots) per file
* Need to check alignment on the epoch boundary -> https://hydra.iohk.io/build/13272534/download/1/report.pdf
  We could use a 10K or whatever limit as long as it includes the epoch boundary -> it's ok to have more blocks
  worst case = epoch boundary + 10k ?

## 2022-03-21

First Session with JP, some Q&A:
* What's the role of the TestLab?
* What about the repository's  organisation? It feels a bit messy right now, with lot of inconsistencies here andther
  * JP should feel free to reorganise the code to be cleaner

Work from past week:
* Understanding how it works by Looking at the go node, it's interesting to see a first stab at the node, even though it's definitely not suited for production and there are quite a few problems
* Developed a simple CLI utility in [rust-demo](https://iohk.github.com/input-output-hk/mithril/blob/main/rust-demo/README.md#L1) to be an easy to use executable for _mithril primitives_
  * currently, it can "run" mithril protocol with several parties, replicating what's done in the integration tests but more configurable
  * Could be the basis for a more elaborate tool to be used by SPOs without needing a full blown network

Big question: What's a "signable state" from a cardano-node?
* The node's DB might not be identical between nodes even at the same block no.
* How do we ensure all potential signers sign the same "thing"?
* We need to add stake distribution to the signed  "thing" as this is part of the validity of the certificate?

How does bootstrapping would work:
* Sign certificate with genesis keys at epoch `X` => Then parties can produce signature and certificates starting from epoch `X + 1`
* Issuing a new genesis certificate could be a "version boundary". A new genesis certificate is issued with metadata for versions, that makes it clearer when protocol changes, nodes get upgraded...

What if nodes come and go?
* Mithril nodes need Stake + Keys to produce signatures => Nodes that come within an epoch boundary need to wait next epoch
* Each epoch boundary the parameters are recomputed and redistributed to all participants

## 2022-03-18

#### TestLab Demo

* Had a first demo integrating the [monitor](https://iohk.github.com/input-output-hk/mithril/blob/main/monitor/src/Mithril/Monitor.hs) framework with a primitive [rust-node](https://iohk.github.com/input-output-hk/mithril/blob/main/rust-node/README.md): The _test lab_ spins up a number of nodes (actual processes), connects them and intercepts all messages between them, and checks basic properties.
  * Tried verifying a simple fault injection during registration process
  * We noted it's perfectly fine to "extend" the node's API in order to make testing easier, esp. as there aren't any node right now, as long as we take care of not breaking the "black box" abstraction: The test lab should talk to the node through an API that regular clients could make sense of
* We decided to postpone next meeting till 2022-03-28 in order for everyone to have time to regroup, and think about what the next steps would look like

## 2022-03-10

#### On-boarding JP on Mithril

* Intros
* Explanation of Mithril
  * details about the certificate validation -> chain de validation
  * We should be able to run some program representing the protocol working -> Rust CLI program?
  * local registration -> register all stake owners, all possible lottery winners
  * signatures need to be broadcast or sent to aggregator -> could be anyone
  * Q.: Certificates can be different?
  * Test Lab
* Q&A
  * Incentives? paying for snapshot is valid only for large amount of sync
* Plan next days/weeks
  * Codebase
  * Goal: Opensource repo end of march
  * Goal: Write CLI simulating Mithril
  * Have a recurring meeting -> 2hours block 3 times a day
  * have an @iohk.io address -> Roy Nakakawa

#### Mithril Product Catch-up

* Talking to Exchanges about Mithril
  * Vitor talking to them abouyt Scientia
  * Discussing problems about node bootstrap (run db-sync, lot of issues), exploring solutions
  * Hard to find "friendly" exchanges
* How about wallet providers?
* Trying to talk to ops to be able to deploy a Mithril node on testnet/mainnet?
* DApp developers could make use of a snapshot-enabled wallet

* We could have a progressive strategy to increase %age of trust
  * Maybe be cautious for mainnet?
* _Start product development from the consumption side_: How would people use the snapshots/certificates, generate the certiciates "manually"
  * We don't need a full fledged mithril node and network to be able to produce signatures and certificates

* Certificates are signed using specific keys
* We need to link the stake keys with the mithril keys
* Cold keys -> sign -> KES keys
  * Cold keys validates new KES every 2^6 epochs
  * KES blocks are put on-chain

Should not be too hard to certify Mithril signing keys https://docs.cardano.org/core-concepts/cardano-keys

# 2021

## 2021-12-01 - Weekly

> Hello,
> Here comes agenda for today meeting:
> 1. Mithril node status discussion:
>     - Private network setup (WIP).
>     - Resolve comments on github PR's (WIP).
>     - Docker composer for Mithril node
>     - Switch to GraphQL
>     - Working on the Mithril client
>     - Start performance tests
>     - Implement github autotests
> 2. Additional part-time engineer for the project to help Sasha with the project backlog.
> 3. Misc

PR's comments:
- `ulonglong` issue: Seems like it's a Linux specific problem? Replacing with `ulong` does not work on Mac OS
  => file an issue
- DevOps engineer looking at Docker -> perhaps Monday?
- launching a testnet -> https://github.com/input-output-hk/cardano-node/tree/master/cardano-testnet
- launching network + docker-compose => next week
- Help on spinning up a devnet network => write a script to do that and maybe inject transactions

TODOs:
- (AB): Look at integer sizes discrepancies: https://github.com/input-output-hk/mithril/issues/64
- (AB, optional): Provide script/code to spin up easily a devnet/testnet: https://github.com/input-output-hk/mithril/issues/65
- (IV): End-to-end scenario with mithril client validating certificate(s)
- (IV): dockerizing node

## 2021-11-17 - Demo

- 3 nodes for the demo, connect to each other directly using [libp2p](https://libp2p.io/) for connecting the nodes
- DB stores the certificates -> can retrieve certificates from API with block number + MT root for UTXO + multisig
- multisign = base64 of binary code from library, how about what happens in client?
  - provide a better representation for aggregate?
  - mithril has multisig + STMs -> the one that rely on the MT, contains the paths of the MT
  - we want to define the serialisation format but not structure it when we send it
- not clear how the library works?
  - define criteria defining when the test should pass
  - explanation: signers will play a lottery, parameter defining how many signatures are required => there might be some messages where the parties don't win enough lottery
    - more parties with all parameters being equal => more succesful signatures
    - inigo working on benchmarks varying the parameters
- next steps:
  - fix bugs -> file issues
  - what kind of benchmarks we need -> brainstorm
  - finish the API
  - node live check
  - aggregate process
  - write documentation
  - build instructions + CI
  - end-to-end test

- actions:
  - (IV) file bugs
  - (IOG) Fix bugs
  - (IV) provide a PR with go code and build/run instructions
  - (IV) internal brainstorm on benchmarks
  - (both) reconvene on Mon/Tue to plan next sprint


## 2021-11-16 - Mithril Dev Q&A

- deployment strategy? CI mandatory
  example testnet: https://github.com/input-output-hk/cardano-node/tree/master/scripts/byron-to-alonzo
  even better packaged: https://github.com/woofpool/cardano-private-testnet-setup
  => why I said we need to interact more...!
- security? =>
- sizing? => amount of Utxo
- persisting keys? => Mithril keys for multisig
  keys can be serialised and exported but cannot be passed
  initialiser can be serialised with the initial keys
  provide an API to be able to update the keys? -> better to update the stake
- process: load the initialiser if it exists, else generate new one
- leave stake cahnge aside for the moment
- getting errors from "not enough indices"
  phi_f = 1 => all indices are valid
  not enough indices is fine, we can tweak phi_f to reduce it
- don't need to keep the individual signatures of each node around -> aggregated by the aggregator
- how does the mithril client verifies a certificate?
  Clerk initialises all parameters
  verifier of aggregate verifies signatures wrt to Clerk
- hardcoded elements?
  leadership? -> height of nodes? => we don't need a leader to start the signing the process
  the entity generating the certificate is not trusted => use
- implementing MT => 1M Utxo = 1GB
- now understanding the library and can start asking questions!

## 2021-11-10 - Parallel Epoch Validation

Parallel Epoch Validation: something Mithril does well without any engineering

* we are verifying message according to some state => verifying several messages against several states
* each message includes the next state
  state is very small : H(MT) + some parameters that don't change often
* things are hard if we have a large state -> implies we need to attach large (n,n+1) state in each verification
* parallelism should be in the node -> state used for verification is very small
* useful for catching up with a chain of certificates -> we can download a whole bunch of certificates w/ proofs and verify all of them in parallel
* we need to measure concretely!!

* do we need the crypto library for verification?
  => probably yes
* we could skip some part of the logic -> use wasm to ship it to light client
* separate library in 2 parts, signer + verifier and only ship the verifier for light clients

## 2021-10-27 - Discussion w/ Cardano node

2 problems:
- end-users have a hard time folllowing the chain
- enterprise users need to resync db-sync every so often which requires hours/days
  - additional ops requirements
  - majority of people running db-sync don't care about history of chain -> make a transaction, get some level of certainty it got "validated"
  - "eventual history" is good enough
  - low-hanging fruit, 1st increment?
- diff. between mithril node/client
  - mithril takes whole Utxo set -> do not solve hardware solutions for "light" clients?
- Q. how long is too long?
  - days... => might be enough to sync up faster with db-sync
  - start w/ current Utxo snapshot then continue from some point (checkpointing)
  - bootstrap the node itself is hard
  - < 6 hours
- real questoin: how fast can I get node and db-sync up and running to be able to make requests on them?
- given an up-to-date node -> have a db-sync w/o history but w/ Utxo set
  - don't need to replay the full history to populate db-sync
  - requires change to db schema -> it does not store Utxo, only a way to replay them (history)
  - requires analysis about queries
- what people want is _mithril_ !
- db-sync is just slow right now, not doing any validation, only populating data
- could use mithril to get some state
- majority of clients use combination of node + db-sync + graphql api
- 2 modes of mithril:
  - get me a validated point -> I want to spend some point
  - get me a validated point + sync the chain in the background (takes hours to download history, particluar choice of DB, lookups instead of writes...)
- mithril in and of itself is not very useful in the enterprise setting -> need more work to do to use the blessed Utxo state
- one use-case: Exchange that use WBE could benefit directly from this -> put the Utxo
- requirements on trust?
  - provide "blessed" checkpoints to exchanges as long as it's quick? -> don't know
- why is it too long?
  - every offline day -> 50M loss for an exchange!
  - every upgrade -> resyncing the whole state
  - more a DevOps best practice problem -> we could provide solutions/advices on how to operate stuff
- let's the PoC/demonstrator live its life until December
  - continue work on the Product side -> have high-level requirements/architecture by EOY and then do proper product design
- why l2 solution wont' work
  - checkpoint approach is cool, great feature to add
  - difficulty : _what_ do you sign? Need a ledger state that's useful -> hash(MT(Utxo))
  - every node has to maintain exact same representation -> not an impl detail anymore, part of the on-chain format -> standardize the format of the state
  - specification ---> implementation dependency
  - have to be part of the ledger's rules, enforced
  - is it so much work to do it on L1?

## 2021-10-05 - Mithril Product Q&A

Separate proof production, Mithril signatures of the state from the actual storage and delivery of UTXO
Mithril lightwallet should be able to connect to any (trusted?) node
* need not keep all the certificates -> only need to keep it to some depth

how about verifying proof on a mobile phone?
* This is doable, a cert is about 1-200KB

we need initial trusted point / result of previous certificate

How to boostrap a node with mithril?
* should we be signing past data depending on the stake of the past? But what about keys
* key evolving signature -> key rotation over time => avoid an adversary tracking nodes and resigning past data
* we need to be starting from some definite point in time (Eg. mithril hard-fork?)
* there's some misconceptions floating around that mithril certificate should start at genesis, eg. retrofitting "block headers" in the past
  but it does not seem possible to sign past blocks using past stakes and signatures

## 2021-09-07 - Roman/Dmytrov

Introductions:
* Arnaud is tech architect for Hydra
* Roman worked for IOG for years, reasearch on consensus/ouroboros, work on midnight
* Dmytro involved in the stablecoin project

Current situation:
* Charles asked RO to find a team in Ukraine to implement Mithril node -> IdyllicVision, used to work w/ several types of ledger
* Idyllic vision will implement network/storage, waiting for SoW
* NDA is signed
* AB produced some docs from the paper and discussions

Information needed:
* API to get access to cardano ledger, to get the full chain, interface to cryptographic functions
* Scorex and Mantis frameworks in Scala
* Links to Haskell libraries, entrypoint to read the blockchain?
* Impossible to build the UTXO Set outside of Haskell => need DB Sync to read the UTXO set from PG
* Initially, Mithril node does not need to post TXs to the Cardano node => just read only access so no need to have an API to post txs

## 2021-09-07 - Mithril Protocol Details

### Setup

* group, signature scheme => can be fixed/static for each instance of the protocol
* bulletproof -> requires reference string, something sufficiently random -> hash that

* catalyst => uses hash of header block
* If I select a weird seed string, people would be suspicious -> need to be impredictable

2 different proof systems:
* concatenation
* bulletproof : size much better, 5KB/epoch rather than 200KB, verification non trivial

### Key registration

* overlap with staking, could happen on-chain
  * initially there were thoughts of having mithril signatures be something slot leader does in slot generation

### Operations

* msg = hash of UtxO + hash of stake distribution for next round
* index: k is threshold value, m is maximum index
  * m lotteries, need to "win" k out of m lotteries  to produce a valid multisignature
  * example m = 2500, k = 300
    * every user genertaes a signature
    * does 300 trials, 1 .. 300 -> get `ev` (eligibility evaluation) for each index
=> you broadcast the signature(s) at the index for which ev < threshold
* But we need k signatures to produce a certificate

### Use case

* new client shows up, mithrhil will help them get a new UTxO state
  * Client needs to verify all certificates up to some point
* mithril is not useful for the producers except to agree on the next epoch's distribution

### Details

frequency of signatures: one per epoch, more frequently might be more expensive

how to bootstrap? => does not make sense to retrofit, start from some point in time, some epoch

what's next:
* submission to [PKC](https://pkc.iacr.org/2021/) in 10 days,
* alternative proof system named Halo => might be relevant for mithril
* group setting? signature scheme requires a pairing, proof system requies embedded curve => costly requirements => dense mapping for bulletproof quite unwieldy
* find a smarter mapping

size of 1 signature: 1 group element, but we need the MT to verify the stake distribution => signer needs to provide the path in the MT alongside the signature
* Bulletproof: use poseidon that behaves better with MT, MT are popular with ZK proofs researchers and users
* Could optimise the size of proofs in concatenation scheme

musig is simpler: set of pubkeys is known
* mithril adss the complication of verifying the stake which adds much more information to verify[<0;125;28M[<0;125;28m

## 2021-09-03 - Mithril Product Meeting

Agenda:
* What can we do with Mithril?
* Something has been moved forward with Galois
* Coherent product scope and desired outcome

Discussion revolves mostly about https://input-output.atlassian.net/wiki/spaces/SPS/pages/3057713293/Technical+Architecture, with AB presenting the thing and people reacting/asking questions.
* What about whales running node? => lower threshold
* Rewriting to put it in the node => monetary incentive, better from an engineering and product perspective
  * We don't have the resources right now, esp. as lead architect for node is leaving
  * Be clear about what we expect and define a proper business case
* We don't have a running distribution of the stakes -> issue a snapshot
* Clients (and Mithril signers) wille need the UTxO set
* Can I run this in a browser or a mobile, e.g for a light wallet?
  * What people need is a snapshot at some point in time, not live data
  * A node could provide a subset of UTxOs by signing the hash of those as part of a MerkleTree of known hashes
