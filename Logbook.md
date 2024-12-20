This page records a log of the team’s work, thinking, discussions, pains, joys, events, and experiences that happen on a daily basis. It’s supposed to be a kind of [Stream of consciousness](https://en.wikipedia.org/wiki/Stream_of_consciousness) that can later be searched, analyzed, reviewed in more formal retrospectives.

Rules:

* Log days in reverse chronological order, recent first

* When the stream is getting too big, such that github refuses to render do the following:

  * extract biggest logical section (half-year or quarter) out of this into a correspondingly named `Logbook-Year-Hn.md` or `Logbook-Year-Qn.md` page
  * update links on top of this page to make it easier to navigate
try to fix all links in the wiki at least
  * notify the team

* Move (and link) recurring sections to relevant dedicated pages.

## History

* [December 24](#december-2024)
* [November 24](#november-2024)
* [October 24](#october-2024)
* [September 24](#september-2024)
* [August 24](#august-2024)
* [July 24](#july-2024)

### [2024-H1](https://github.com/input-output-hk/mithril/wiki/Logbook-2024-H1)

* [June 24](https://github.com/input-output-hk/mithril/wiki/Logbook-2024-H1#june-2024)
* [May 2024](https://github.com/input-output-hk/mithril/wiki/Logbook-2024-H1#may-2024)
* [April 2024](https://github.com/input-output-hk/mithril/wiki/Logbook-2024-H1#april-2024)
* [March 2024](https://github.com/input-output-hk/mithril/wiki/Logbook-2024-H1#march-2024)
* [February 2024](https://github.com/input-output-hk/mithril/wiki/Logbook-2024-H1#february-2024)
* [January 2024](https://github.com/input-output-hk/mithril/wiki/Logbook-2024-H1#january-2024)

### [2023-H2](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H2)

* [December 2023](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H2#december-2023)
* [November 2023](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H2#november-2023)
* [October 2023](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H2#october-2023)
* [September 2023](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H2#september-2023)
* [August 2023](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H2#august-2023)
* [July 2023](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H2#july-2023)

### [2023-H1](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H1)

* [June 2023](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H1#june-2023)
* [May 2023](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H1#may-2023)
* [April 2023](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H1#april-2023)
* [March 2023](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H1#march-2023)
* [February 2023](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H1#february-2023)
* [January 2023](https://github.com/input-output-hk/mithril/wiki/Logbook-2023-H1#january-2023)

### [2022-H2](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H2)

* [December 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H2#december-2022)
* [November 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H2#november-2022)
* [October 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H2#october-2022)
* [September 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H2#september-2022)
* [August 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H2#august-2022)
* [July 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H2#july-2022)

### [2022-H1](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H1)

* [June 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H1#june-2022)
* [May 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H1#may-2022)
* [April 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H1#april-2022)
* [March 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H1#march-2022)

### 2021
* [2021](https://github.com/input-output-hk/mithril/wiki/Logbook-2021#2021)

## 
# December 2024

## 2024-12-20

* Today, we have worked on these issues:
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): the PR [feat: extend Snapshotter to archive only specific files and directories #2189](https://github.com/input-output-hk/mithril/pull/2189) has been created and reviewed, it will be merged shortly. The other developments have been pushed to the [ensemble/2151/create-ancillary-archive](https://github.com/input-output-hk/mithril/compare/main...ensemble/2151/create-ancillary-archive) branch. We will create a new PR shortly.
  * [Implement artifact routes for Incremental Cardano DB in aggregator REST API #2152](https://github.com/input-output-hk/mithril/issues/2152): the PR [Feat: implement CardanoDatabase artifact routes #2187](https://github.com/input-output-hk/mithril/pull/2187) has been completed and merged. The issue is closed
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the signer version compatible with the era switch
  * [Run nightly Aggregator Stress Test and Client Multi Platform workflows #2177](https://github.com/input-output-hk/mithril/issues/2177): the draft PR [Feat: add workflows to Nightly Dispatcher #2188](https://github.com/input-output-hk/mithril/pull/2188) will be ready to be reviewed shortly
  * [Design mithril-common split & re-organization in repository #2175](https://github.com/input-output-hk/mithril/issues/2175): we have kept working on the issue
  * We have also checked that none of the tests SPOS we are running needed to have their KES keys rotated

## 2024-12-19

* Today, we have worked on these issues:
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): the PR [Experimental: Cache in client certificate verification (lib and wasm) #2166](https://github.com/input-output-hk/mithril/pull/2166) has been reviewed and merged. The issue is closed
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): the developments have been pushed to the [ensemble/2151/create-ancillary-archive](https://github.com/input-output-hk/mithril/compare/main...ensemble/2151/create-ancillary-archive) branch. We will create a new PR shortly
  * [Implement artifact routes for Incremental Cardano DB in aggregator REST API #2152](https://github.com/input-output-hk/mithril/issues/2152): the PR [Feat: implement CardanoDatabase artifact routes #2187](https://github.com/input-output-hk/mithril/pull/2187) has been reviewed and will be merged shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the signer version compatible with the era switch
  * [Run nightly Aggregator Stress Test and Client Multi Platform workflows #2177](https://github.com/input-output-hk/mithril/issues/2177): we have started to work on the issue and the draft PR [Feat: add workflows to Nightly Dispatcher #2188](https://github.com/input-output-hk/mithril/pull/2188) has been created. It will be ready to be reviewed shortly
  * [Design mithril-common split & re-organization in repository #2175](https://github.com/input-output-hk/mithril/issues/2175): we have started to work on the issue

## 2024-12-18

* The team worked on these issues:
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): the PR [Experimental: Cache in client certificate verification (lib and wasm) #2166](https://github.com/input-output-hk/mithril/pull/2166) has been reviewed and some modifications are still being made. It will be merged shortly
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): the developments have been pushed to the [ensemble/2151/create-ancillary-archive](https://github.com/input-output-hk/mithril/compare/main...ensemble/2151/create-ancillary-archive) branch. We will create a new PR shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the signer version compatible with the era switch
  * [Support stable and unstable versions of the explorer #2172](https://github.com/input-output-hk/mithril/issues/2172): the PR [ci: publish packaged explorer in latest release #2185](https://github.com/input-output-hk/mithril/pull/2185) has been reviewed and merged. The issue is closed
  * [Implement artifact routes for Incremental Cardano DB in aggregator REST API #2152](https://github.com/input-output-hk/mithril/issues/2152): the draft PR [Feat: implement CardanoDatabase artifact routes #2187](https://github.com/input-output-hk/mithril/pull/2187) has been created and will be ready to be reviewed shortly

## 2024-12-17

* The team worked on these topics:
  * [Release 2450 distribution #2124](https://github.com/input-output-hk/mithril/issues/2124): we have released the [`2450`](https://github.com/input-output-hk/mithril/releases/tag/2450.0) which has been deployed on the `release-mainnet` and `release-preprod` networks. The issue is closed
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): the PR [Experimental: Cache in client certificate verification (lib and wasm) #2166](https://github.com/input-output-hk/mithril/pull/2166) has been reviewed and some modifications are being made
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): the PR [Feat: implement the Ancillary sub builder for Incremental Cardano DB #2180](https://github.com/input-output-hk/mithril/pull/2180) has been created, reviewed and merged. We will create a new PR shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: the era switch on the `release-preprod` network took place as expected at the transition to epoch `186`. We have created a dev blog post [Era switch to Pythagoras](https://mithril.network/doc/dev-blog/2024/12/17/era-switch-pythagoras) about the era switch
    * [Support stable and unstable versions of the explorer #2172](https://github.com/input-output-hk/mithril/issues/2172): the PR [Build and publish an unstable explorer version #2181](https://github.com/input-output-hk/mithril/pull/2181) has been created, reviewed and merged. The PR [ci: publish packaged explorer in latest release #2185](https://github.com/input-output-hk/mithril/pull/2185) has been created and is pending review
    * [Implement artifact routes for Incremental Cardano DB in aggregator REST API #2152](https://github.com/input-output-hk/mithril/issues/2152): we have started to work on the issue and the developments have been pushed to the [jpraynaud/2152-cardano-db-artifact-routes](https://github.com/input-output-hk/mithril/compare/main...jpraynaud/2152-cardano-db-artifact-routes) branch. A PR will be created shortly

## 2024-12-16

* Today, we have worked on these issues:
  * [Release 2450 distribution #2124](https://github.com/input-output-hk/mithril/issues/2124): we have monitored the adoption of the new [`2450.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2450.0-pre) on the `pre-release-preview` network before we can release the `2450` distribution
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): the PR [Experimental: Cache in client certificate verification (lib and wasm) #2166](https://github.com/input-output-hk/mithril/pull/2166) has been reviewed and some modifications are being done and will be merged shortly
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): we have kept pairing on the issue and developments have been pushed to the [ensemble/2151/implement-sub-builders](https://github.com/input-output-hk/mithril/compare/main...ensemble/2151/implement-sub-builders) branch. A new PR will be created shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras on `release-mainnet`. We have also kept monitoring the upcoming era switch on the `release-preprod` network for the transition to epoch `186`
    * [Support stable and unstable versions of the explorer #2172](https://github.com/input-output-hk/mithril/issues/2172): we have kept working on the issue and a PR will be created shortly
  * [Make devnet bootstrap errors retryable #2176](https://github.com/input-output-hk/mithril/issues/2176): the issue has been created and groomed. We have created the PR [Feat: retryable devnet bootstrap errors in e2e tests #2179](https://github.com/input-output-hk/mithril/pull/2179) which has been created, reviewed and merged. The issue is closed
  * [Implement digests route for Incremental Cardano DB in aggregator REST API #2174](https://github.com/input-output-hk/mithril/issues/2174): the issue has been created and groomed
  * [Design mithril-common split & re-organization in repository #2175](https://github.com/input-output-hk/mithril/issues/2175): the issue has been created and groomed
  * [Run nightly Aggregator Stress Test and Client Multi Platform workflows #2177](https://github.com/input-output-hk/mithril/issues/2177): the issue has been created and groomed
  * [Build Linux ARM binaries in the CI #2178](https://github.com/input-output-hk/mithril/issues/2178): the issue has been created and groomed

## 2024-12-13

* Today, we have worked on these issues:
  * [Release 2450 distribution #2124](https://github.com/input-output-hk/mithril/issues/2124): we have monitored the adoption of the new [`2450.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2450.0-pre) on the `pre-release-preview` network before we can release the `2450` distribution
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): the PR [Experimental: Cache in client certificate verification (lib and wasm) #2166](https://github.com/input-output-hk/mithril/pull/2166) has been reviewed and some modifications are being done before we can merge it
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): we have kept pairing on the issue and developments have been pushed to the [ensemble/2151/implement-sub-builders](https://github.com/input-output-hk/mithril/compare/main...ensemble/2151/implement-sub-builders) branch. A new PR will be created shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras on `release-mainnet`. We have also kept monitoring the upcoming era switch on the `release-preprod` network for the transition to epoch `186`
    * [Support stable and unstable versions of the explorer #2172](https://github.com/input-output-hk/mithril/issues/2172): the issue has been created and groomed. We have started to work on it and a PR will be created shortly
  * We have also rotated the KES keys of the SPOs on the `testing-preview` and `release-preprod` networks

## 2024-12-12

* Today, we have worked on these issues:
  * [Re-compute certificate chain on dev-preview leads to an epoch gap #2173](https://github.com/input-output-hk/mithril/issues/2173): we have created the bug issue and investigated it. We have understood the source of the problem and we have made sure that this will not be an issue with the release of distribution `2450`
  * [Release 2450 distribution #2124](https://github.com/input-output-hk/mithril/issues/2124): we have monitored the adoption of the new [`2450.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2450.0-pre) on the `pre-release-preview` network before we can release the `2450` distribution
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): we have kept pairing on the issue and developments have been pushed to the [ensemble/2151/implement-sub-builders](https://github.com/input-output-hk/mithril/compare/main...ensemble/2151/implement-sub-builders) branch. A new PR will be created shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras on `release-mainnet`. We have also kept monitoring the upcoming era switch on the `release-preprod` for the transition to epoch `186`
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): the draft PR [Experimental: Cache in client certificate verification (lib and wasm) #2166](https://github.com/input-output-hk/mithril/pull/2166) is pending review
  * We have also prepared the sprint planning for the next iteration

## 2024-12-11

* The team worked on these issues:
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): the draft PR [Experimental: Cache in client certificate verification (lib and wasm) #2166](https://github.com/input-output-hk/mithril/pull/2166) has been created and is pending review
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras on `release-mainnet`. We have scheduled the era switch on the `release-preprod` for the transition to epoch `186`.
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): we have kept pairing on the issue. The refactoring PR [Refactor: rework snapshot_uploaders module to improve genericity #2165](https://github.com/input-output-hk/mithril/pull/2165) has been reviewed and merged. Another PR will be created shortly
  * [Release 2450 distribution #2124](https://github.com/input-output-hk/mithril/issues/2124): the pre-release distribution [2450.0-pre](https://github.com/input-output-hk/mithril/releases/tag/2450.0-pre) has been created and we expect to release the `2450` distribution next week. The PR [Fix: recompute certificate chain hash #2168](https://github.com/input-output-hk/mithril/pull/2168) has been created, reviewed and merged. The PR [Docs: enhance recompute certificates hash runbook #2171](https://github.com/input-output-hk/mithril/pull/2171) has been created and is pending review

## 2024-12-10

* The team worked on these issues:
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): we have kept working on the issue and the developments have been pushed to the [djo/1484/cache-in-client-certificate-verification](https://github.com/input-output-hk/mithril/compare/main...djo/1484/cache-in-client-certificate-verification) branch. A PR will be created shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras on `release-mainnet`. We will schedule the era switch on the `release-preprod` for the transition to epoch `186`.
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): the document has been reviewed. The issue is closed
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): we have kept working on the issue and a PR will be created shortly. In the mean time, the developments have been pushed on the [dlachaume/2151/sub-builders-for-cardano-db-artifact-builder](https://github.com/input-output-hk/mithril/compare/main...dlachaume/2151/sub-builders-for-cardano-db-artifact-builder) branch. A refactoring PR [Refactor: rework snapshot_uploaders module to improve genericity #2165](https://github.com/input-output-hk/mithril/pull/2165) has been created and is pending review
  * [Release 2450 distribution #2124](https://github.com/input-output-hk/mithril/issues/2124): we have kept working on the issue. The PRs [Chore: update dependencies for distribution 2450 #2164](https://github.com/input-output-hk/mithril/pull/2164) and [Docs: update CHANGELOG for 2450.0 distribution release #2163](https://github.com/input-output-hk/mithril/pull/2163) have been created, reviewed and merged. The draft PR [Docs: rotate documentation for 2450 distribution #2162](https://github.com/input-output-hk/mithril/pull/2162) has been created and reviewed. We will create the pre-release of the distribution tomorrow
  * We have also held our Office Hours weekly meeting in Discord

## 2024-12-09

* We have worked on these topics:
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): we have kept working on the issue and the developments have been pushed to the [djo/1484/cache-in-client-certificate-verification](https://github.com/input-output-hk/mithril/compare/main...djo/1484/cache-in-client-certificate-verification) branch. A PR will be created shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): the document is pending review
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): we have kept working on the issue and a PR will be created shortly. In the mean time, the developments have been pushed on the [dlachaume/2151/sub-builders-for-cardano-db-artifact-builder](https://github.com/input-output-hk/mithril/compare/main...dlachaume/2151/sub-builders-for-cardano-db-artifact-builder) branch
  * [Release 2450 distribution #2124](https://github.com/input-output-hk/mithril/issues/2124): we have kept working on the issue. The PR [Chore: update dependencies for distribution 2448 #2157](https://github.com/input-output-hk/mithril/pull/2157) has been merged
  * [Accelerate signer fixtures creation in tests with pre-computation #2153](https://github.com/input-output-hk/mithril/issues/2153): the draft PR [Accelerate signer fixtures creation in tests #2161](https://github.com/input-output-hk/mithril/pull/2161) has been merged. The issue is closed

## 2024-12-06

* We have worked on these topics:
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): we have kept working on the issue and the developments have been pushed to the [djo/1484/cache-in-client-certificate-verification](https://github.com/input-output-hk/mithril/compare/main...djo/1484/cache-in-client-certificate-verification) branch. A PR will be created shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): the document is pending review
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): the PR [Feat: implement artifact builder for CardanoDatabase #2159](https://github.com/input-output-hk/mithril/pull/2159) has been merged. A new PR will be created shortly
  * [Release 2450 distribution #2124](https://github.com/input-output-hk/mithril/issues/2124): we have kept working on the issue. The PR [Chore: update dependencies for distribution 2448 #2157](https://github.com/input-output-hk/mithril/pull/2157) is ready to be merged
  * [Reorganize the About Mithril section in the documentation website #2154](https://github.com/input-output-hk/mithril/issues/2154): the PR [Docs: reorganize About Mithril section in docs website #2160](https://github.com/input-output-hk/mithril/pull/2160) has been merged. This closes the issue
  * [Accelerate signer fixtures creation in tests with pre-computation #2153](https://github.com/input-output-hk/mithril/issues/2153): the draft PR [Accelerate signer fixtures creation in tests #2161](https://github.com/input-output-hk/mithril/pull/2161) has been reviewed and will be merged shortly
  * We have also verified that no test SPOs we run needed their KES keys rotated

## 2024-12-05

* The team has worked on these issues:
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): we have kept working on the issue and the developments have been pushed to the [djo/1484/cache-in-client-certificate-verification](https://github.com/input-output-hk/mithril/compare/main...djo/1484/cache-in-client-certificate-verification) branch. A PR will be created shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): the document is pending review
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): the PR [Feat: implement artifact builder for CardanoDatabase #2159](https://github.com/input-output-hk/mithril/pull/2159) has been reviewed is ready to be merged shortly
  * [Release 2448 distribution #2124](https://github.com/input-output-hk/mithril/issues/2124): we have kept working on the issue. The PR [Chore: update dependencies for distribution 2448 #2157](https://github.com/input-output-hk/mithril/pull/2157) is ready to be merged
  * [Reorganize the About Mithril section in the documentation website #2154](https://github.com/input-output-hk/mithril/issues/2154): the PR [Docs: reorganize About Mithril section in docs website #2160](https://github.com/input-output-hk/mithril/pull/2160) has been created and reviewed. It will be merged shortly
  * [Accelerate signer fixtures creation in tests with pre-computation #2153](https://github.com/input-output-hk/mithril/issues/2153): the draft PR [Accelerate signer fixtures creation in tests #2161](https://github.com/input-output-hk/mithril/pull/2161) has been created and will be ready to be reviewed shortly

## 2024-12-04

* Today, we have worked on:
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): we have kept working on the issue and the developments have been pushed to the [djo/1484/cache-in-client-certificate-verification](https://github.com/input-output-hk/mithril/compare/main...djo/1484/cache-in-client-certificate-verification) branch. A PR will be created shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we have kept redacting the document with the explored options
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): we have worked on the issue. The PR [Feat: implement artifact builder for CardanoDatabase #2159](https://github.com/input-output-hk/mithril/pull/2159) has been reviewed and it will be ready to be merged shortly. We have also worked on designing the target architecture for creating the artifacts and synchronizing them to multiple storage types
  * [Release 2448 distribution #2124](https://github.com/input-output-hk/mithril/issues/2124): we have kept working on the issue. The PR [Chore: update dependencies for distribution 2448 #2157](https://github.com/input-output-hk/mithril/pull/2157) is being reviewed and the PR [Chore: upgrade to cardano node 10.1.3 #2158](https://github.com/input-output-hk/mithril/pull/2158) has been merged
  * [Reorganize the About Mithril section in the documentation website #2154](https://github.com/input-output-hk/mithril/issues/2154): we have kept working on the issue
  * [Accelerate signer fixtures creation in tests with pre-computation #2153](https://github.com/input-output-hk/mithril/issues/2153): we have started to work on the issue
  * [Feat: add execute rights on pre-built binaries in CI #2156](https://github.com/input-output-hk/mithril/pull/2156): the PR has been created, reviewed and merged

## 2024-12-03

* Today, we have worked on these topics:
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): we have kept working on the issue and the developments have been pushed to the [djo/1484/cache-in-client-certificate-verification](https://github.com/input-output-hk/mithril/compare/main...djo/1484/cache-in-client-certificate-verification) branch. A PR will be created shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we have kept redacting the document with the explored options
  * [How to record origin of client requests? #2077](https://github.com/input-output-hk/mithril/issues/2077): we have kept working on the issue and we have answered all the interrogations we had. We will implement the feature in a new issue. This issue is closed
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): we have worked on the issue and the PR [Feat: implement artifact builder for CardanoDatabase #2159](https://github.com/input-output-hk/mithril/pull/2159) has been created. It will be ready for review shortly
  * [Implement artifact routes for Incremental Cardano DB in aggregator REST API #2152](https://github.com/input-output-hk/mithril/issues/2152): we have created and groomed the issue
  * [Release 2448 distribution #2124](https://github.com/input-output-hk/mithril/issues/2124): we have started working on the issue. The PRs [Chore: update dependencies for distribution 2448 #2157](https://github.com/input-output-hk/mithril/pull/2157) and [Chore: upgrade to cardano node 10.1.3 #2158](https://github.com/input-output-hk/mithril/pull/2158) have been created and are pending review. They will be merged shortly
  * [Reorganize the About Mithril section in the documentation website #2154](https://github.com/input-output-hk/mithril/issues/2154): we have started working on the issue
  * We have also held our weekly Office Hours meeting on Discord

## 2024-12-02

* We have worked on these issues:
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): we have kept working on the issue and the developments have been pushed to the [djo/1484/cache-in-client-certificate-verification](https://github.com/input-output-hk/mithril/compare/main...djo/1484/cache-in-client-certificate-verification) branch. A PR will be created shortly
  * [Implement signable builder for Incremental Cardano DB #2122](https://github.com/input-output-hk/mithril/issues/2122): the PR [Feat: implement signable builder for incremental Cardano DB #2146](https://github.com/input-output-hk/mithril/pull/2146) has been reviewed and merged. The issue is closed
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we have kept redacting the document with the explored options
  * [How to record origin of client requests? #2077](https://github.com/input-output-hk/mithril/issues/2077): we have kept working on the issue
  * [Implement artifacts builder for Incremental Cardano DB #2151](https://github.com/input-output-hk/mithril/issues/2151): we have created and groomed the issue. We have also started working on it and a PR will be created shortly
  * [Implement artifact routes for Incremental Cardano DB in aggregator REST API #2152](https://github.com/input-output-hk/mithril/issues/2152): we have created and groomed the issue
  * [Accelerate signer fixtures creation in tests with pre-computation #2153](https://github.com/input-output-hk/mithril/issues/2153): we have created and groomed the issue
  * [Reorganize the About Mithril section in the documentation website #2154](https://github.com/input-output-hk/mithril/issues/2154): we have created and groomed the issue

# November 2024

## 2024-11-29

* The team worked on these issues:
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): we have kept working on the issue and the developments have been pushed to the [djo/1484/cache-in-client-certificate-verification](https://github.com/input-output-hk/mithril/compare/main...djo/1484/cache-in-client-certificate-verification) branch. A PR will be created shortly
  * [Implement signable builder for Incremental Cardano DB #2122](https://github.com/input-output-hk/mithril/issues/2122): the PR [Feat: implement signable builder for incremental Cardano DB #2146](https://github.com/input-output-hk/mithril/pull/2146) has been reviewed and is ready to be merged
  * [Implement retries in e2e tests in CI #2123](https://github.com/input-output-hk/mithril/issues/2123): the PR [Feat: support retries in e2e tests in CI #2145](https://github.com/input-output-hk/mithril/pull/2145) has been reviewed and merged. The issue is closed
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we have kept redacting the document with the explored options
  * [Add the Cardano network in the status page #2144](https://github.com/input-output-hk/mithril/issues/2144): the PR [Cardano network on aggregator status and explorer #2149](https://github.com/input-output-hk/mithril/pull/2149) has been created, reviewed and merged. The issue is closed
  * [Fix clippy warnings with Rust 1.83.0 #2147](https://github.com/input-output-hk/mithril/issues/2147): the PR [Fix Rust 1.83 clippy warnings #2148](https://github.com/input-output-hk/mithril/pull/2148) has been created, reviewed and merged. The issue is closed
  * [How to record origin of client requests? #2077](https://github.com/input-output-hk/mithril/issues/2077): we have kept working on the issue
  * [Chore: update aggregator in examples #2150](https://github.com/input-output-hk/mithril/pull/2150): the PR has been created, reviewed and merged
  * Additionally, we have made sure that none of our test SPOs needed their KES keys rotated

## 2024-11-28

* Today, we have worked on these issues:
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): we have kept working on the issue and a PR will be created shortly
  * [Implement signable builder for Incremental Cardano DB #2122](https://github.com/input-output-hk/mithril/issues/2122): the PR [Feat: implement signable builder for incremental Cardano DB #2146](https://github.com/input-output-hk/mithril/pull/2146) has been created and is pending review
  * [Implement retries in e2e tests in CI #2123](https://github.com/input-output-hk/mithril/issues/2123): the PR [Feat: support retries in e2e tests in CI #2145](https://github.com/input-output-hk/mithril/pull/2145) is being reviewed and will be merged shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we have kept redacting the document with the explored options
  * [Add the Cardano network in the status page #2144](https://github.com/input-output-hk/mithril/issues/2144): we have started to work on the issue and a PR will be created shortly
  * [Fix clippy warnings with Rust 1.83.0 #2147](https://github.com/input-output-hk/mithril/issues/2147): the issue has been created and groomed. We have started to work on it and a PR will be created shortly
  * [How to record origin of client requests? #2077](https://github.com/input-output-hk/mithril/issues/2077): we have started to work on the issue
  * Additionally, we have completed the sprint planning for the next iteration

## 2024-11-27

* Today, we have worked on these topics:
  * [Get rid of store adapters in signer and aggregator #2118](https://github.com/input-output-hk/mithril/issues/2118):the PR [Get rid of store adapter in aggregator #2143](https://github.com/input-output-hk/mithril/pull/2143) has been reviewed and merged. The issue is closed
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): we have kept working on the issue and a PR will be created shortly
  * [Implement signable builder for Incremental Cardano DB #2122](https://github.com/input-output-hk/mithril/issues/2122): we have started working on the issue and a PR will be created shortly
  * [Implement retries in e2e tests in CI #2123](https://github.com/input-output-hk/mithril/issues/2123): the draft PR [Feat: support retries in e2e tests in CI #2145](https://github.com/input-output-hk/mithril/pull/2145) has been created and will be ready to be reviewed shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we have kept redacting the document with the explored options
  * [Add the Cardano network in the status page #2144](https://github.com/input-output-hk/mithril/issues/2144): the issue has been created and groomed
  * Additionally, we have prepared the sprint planning for the next iteration

## 2024-11-26

* We have worked on these topics:
  * [Get rid of store adapters in signer and aggregator #2118](https://github.com/input-output-hk/mithril/issues/2118): we have kept working on the issue and the PR [Get rid of store adapter in aggregator #2143](https://github.com/input-output-hk/mithril/pull/2143) has been reviewed and will be ready to be merged shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have kept monitoring the adoption of the versions of the signers compatible with the era switch to Pythagoras
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we have kept redacting the document with the explored options
  * [Create new signed entity type for Incremental Cardano DB #2121](https://github.com/input-output-hk/mithril/issues/2121): the PR [Feat: create new signed entity type for Incremental Cardano DB #2142](https://github.com/input-output-hk/mithril/pull/2142) has been merged. The issue is closed
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): we have kept working on the issue and a PR will be created shortly
  * We have also held our Office Hours weekly meeting on Discord

## 2024-11-25

* Today, the team worked on these issues:
  * [Get rid of store adapters in signer and aggregator #2118](https://github.com/input-output-hk/mithril/issues/2118): we have kept working on the issue and the draft PR [Get rid of store adapter in aggregator #2143](https://github.com/input-output-hk/mithril/pull/2143) has been created
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: the PR [Feat: one line installation script for Mithril nodes #2136](https://github.com/input-output-hk/mithril/pull/2136) has been merged and the PR [Docs: dev blog post for one line installer #2139](https://github.com/input-output-hk/mithril/pull/2139) has also been created, reviewed and merged
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we have kept working on designing the possible architectures
  * [Make client WASM npm package compatible with NodeJS #2091](https://github.com/input-output-hk/mithril/issues/2091): the PR [Client wasm multiple targets #2135](https://github.com/input-output-hk/mithril/pull/2135) has been merged which closes the issue
  * [Create new signed entity type for Incremental Cardano DB #2121](https://github.com/input-output-hk/mithril/issues/2121): the PR [Feat: create new signed entity type for Incremental Cardano DB #2142](https://github.com/input-output-hk/mithril/pull/2142) has been created and is being reviewed. It will be merged shortly
  * [Handle cache for certificate verification in WASM client #1484](https://github.com/input-output-hk/mithril/issues/1484): we have re-groomed the issue with better implementation options. We have also started working on the issue and a PR will be created shortly
  * [Also bump versions of js packages in upgrade version script #2137](https://github.com/input-output-hk/mithril/pull/2137): the PR has been reviewed and merged
  * [fix(ci): fix generation of swagger-ui page #2141](https://github.com/input-output-hk/mithril/pull/2141): the PR has been created, reviewed and merged

## 2024-11-22

* Today, we have worked on these topics:
  * [Get rid of store adapters in signer and aggregator #2118](https://github.com/input-output-hk/mithril/issues/2118): we have kept working on the issue and the developments have been pushed to the [sfa/2118/get_rid_of_store_adapter_in_aggregator](https://github.com/input-output-hk/mithril/compare/main...sfa/2118/get_rid_of_store_adapter_in_aggregator) branch
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: the era switch has occurred as expected at transition to epoch `759` on the `pre-release-preview` network. In order to increase the adoption of latest releases, we have created an installation script for all the Mithril nodes with the PR [Feat: one line installation script for Mithril nodes #2136](https://github.com/input-output-hk/mithril/pull/2136) which is pending review
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we have kept working on designing the possible designs
  * [Make client WASM npm package compatible with NodeJS #2091](https://github.com/input-output-hk/mithril/issues/2091): the PR [Client wasm multiple targets #2135](https://github.com/input-output-hk/mithril/pull/2135) has been created and reviewed. It will be merged shortly
  * [Docs: protocol security page on documentation website #2133](https://github.com/input-output-hk/mithril/pull/2133): the PR has been reviewed and merged
  * We have also verified that no test SPOs that we operate needed to have their KES keys rotated

## 2024-11-21

* The team has worked on these topics:
  * [Get rid of store adapters in signer and aggregator #2118](https://github.com/input-output-hk/mithril/issues/2118): the PR [Get rid of store adapter in signer #2126](https://github.com/input-output-hk/mithril/pull/2126) has been merged. We have kept working on the issue and the developments have been pushed to the [sfa/2118/get_rid_of_store_adapter_in_aggregator](https://github.com/input-output-hk/mithril/compare/main...sfa/2118/get_rid_of_store_adapter_in_aggregator) branch
  * [Schedule nightly builds with a workflow dispatcher #2092](https://github.com/input-output-hk/mithril/issues/2092): the PR [CI: add workflow dispatcher for nightly GitHub workflows #2131](https://github.com/input-output-hk/mithril/pull/2131) has been merged. the issue is closed
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we are waiting for the era switch to happen on`pre-release-preview`. We will monitor the network and make sure that everything is working correctly
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we have kept working on designing the possible designs
  * [Make client WASM npm package compatible with NodeJS #2091](https://github.com/input-output-hk/mithril/issues/2091): we have found a way to implement multiple distribution targets in the npm package. The developments have been pushed on the [ensemble/2091/client-wasm-multiple-targets](https://github.com/input-output-hk/mithril/compare/main...ensemble/2091/client-wasm-multiple-targets) branch. A PR will be created shortly
  * [Docs: protocol security page on documentation website #2133](https://github.com/input-output-hk/mithril/pull/2133): the PR has been reviewed and is ready to be merged

## 2024-11-20

* We worked on these issues:
  * [Get rid of store adapters in signer and aggregator #2118](https://github.com/input-output-hk/mithril/issues/2118): the PR [Get rid of store adapter in signer #2126](https://github.com/input-output-hk/mithril/pull/2126) has been updated and is ready to be merged. It will be merged shortly and we will create another PR to complete the issue
  * [Schedule nightly builds with a workflow dispatcher #2092](https://github.com/input-output-hk/mithril/issues/2092): the PR [CI: add workflow dispatcher for nightly GitHub workflows #2131](https://github.com/input-output-hk/mithril/pull/2131) has been reviewed and is ready to be merged. It will be merged shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have created the era switch transaction on `pre-release-preview` which should happen at epoch `759`. We will monitor the network and make sure that everything is working correctly
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we have kept working on designing the possible architectures
  * [Make client WASM npm package compatible with NodeJS #2091](https://github.com/input-output-hk/mithril/issues/2091): we have started working on the issue and we are investigating the best way to create a npm package compatible with both browsers and NodeJS. We will keep working on this issue
  * [Docs: protocol security page on documentation website #2133](https://github.com/input-output-hk/mithril/pull/2133): the PR has been created and is pending review

## 2024-11-19

* The team has worked on these issues:
  * [testing-preview and testing-sanchonet aggregators panic with FOREIGN KEY constraint failed error #2120](https://github.com/input-output-hk/mithril/issues/2120): the `testing-preview` and `testing-sanchonet` aggregators have been re-genesis. They should resume producing certificates tomorrow. The issue is closed
  * [Implement the new metrics in the Mithril Protocol Insights dashboard #2076](https://github.com/input-output-hk/mithril/issues/2076): we have kept working on the issue and the PR [Docs: update Protocol Insights Dashboard links #2119](https://github.com/input-output-hk/mithril/pull/2119) has been reviewed and merged. The issue is closed
  * [Failures of some STM property based tests #2109](https://github.com/input-output-hk/mithril/issues/2109): the PR [Fix for Failing STM Proptests #2125](https://github.com/input-output-hk/mithril/pull/2125) which has been merged. The issue is closed
  * [Display aggregator status information in explorer #2073](https://github.com/input-output-hk/mithril/issues/2073): the PR [Display aggregator status information in explorer #2128](https://github.com/input-output-hk/mithril/pull/2128) has been reviewed and merged. The PR [Explorer: Easier, more cohesive, aggregator controls #2132](https://github.com/input-output-hk/mithril/pull/2132) has been created, reviewed and merged. The issue is closed.
  * [Get rid of store adapters in signer and aggregator #2118](https://github.com/input-output-hk/mithril/issues/2118): the PR [Get rid of store adapter in signer #2126](https://github.com/input-output-hk/mithril/pull/2126) has been reviewed and will be ready to be merged shortly
  * [Schedule nightly builds with a workflow dispatcher #2092](https://github.com/input-output-hk/mithril/issues/2092): the PR [CI: add workflow dispatcher for nightly GitHub workflows #2131](https://github.com/input-output-hk/mithril/pull/2131) has been created and is pending review. It will be merged shortly
  * [Activate Pythagoras Mithril era #2034](https://github.com/input-output-hk/mithril/issues/2034)]: we have started working on the issue and we will activate the era switch to the Pythagoras era in `pre-release-preview` in the following days
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we have kept working on designing the possible architectures

## 2024-11-18

* Today, we have worked on these topics:
  * [testing-preview and testing-sanchonet aggregators panic with FOREIGN KEY constraint failed error #2120](https://github.com/input-output-hk/mithril/issues/2120): the bug issue has been created and we have manually fixed the problem. The aggregators of `testing-preview` and `testing-sanchonet` are back up online. We will re-genesis the networks tomorrow and expect them to resume the certification the day after tomorrow
  * [Implement the new metrics in the Mithril Protocol Insights dashboard #2076](https://github.com/input-output-hk/mithril/issues/2076): we have kept working on the issue and the PR [Docs: update Protocol Insights Dashboard links #2119](https://github.com/input-output-hk/mithril/pull/2119) has been reviewed and merged. The issue is closed
  * [Failures of some STM property based tests #2109](https://github.com/input-output-hk/mithril/issues/2109): we have created the PR [Fix for Failing STM Proptests #2125](https://github.com/input-output-hk/mithril/pull/2125) which has been reviewed. It will be merged shortly
  * [Display aggregator status information in explorer #2073](https://github.com/input-output-hk/mithril/issues/2073): the PR [Display aggregator status information in explorer #2128](https://github.com/input-output-hk/mithril/pull/2128) has been created and reviewed. It will be merged shortly
  * [Get rid of store adapters in signer and aggregator #2118](https://github.com/input-output-hk/mithril/issues/2118): the PR [Get rid of store adapter in signer #2126](https://github.com/input-output-hk/mithril/pull/2126) has been created and is pending review
  * [Schedule nightly builds with a workflow dispatcher #2092](https://github.com/input-output-hk/mithril/issues/2092): we have started working on the issue and a PR will be created shortly
  * [Create new signed entity type for Incremental Cardano DB #2121](https://github.com/input-output-hk/mithril/issues/2121): the issue has been created and groomed
  * [Implement signable builder for Incremental Cardano DB #2122](https://github.com/input-output-hk/mithril/issues/2122): the issue has been created and groomed
  * [Implement retries in e2e tests in CI #2123](https://github.com/input-output-hk/mithril/issues/2123): the issue has been created and groomed
  * [Release 2447 distribution #2124](https://github.com/input-output-hk/mithril/issues/2124): the issue has been created and groomed

## 2024-11-15

* Today, we worked on these issues:
  * [Remove network field from CardanoDbBeacon #1957](https://github.com/input-output-hk/mithril/issues/1957): the PR [Remove network from CardanoDbBeacon #2110](https://github.com/input-output-hk/mithril/pull/2110) has been reviewed and merged. The fix PR [Add a database migration to remove network from cardano immutable files full beacons #2113](https://github.com/input-output-hk/mithril/pull/2113) has been created, reviewed and merged. The issue is closed
  * [Implement the new metrics in the Mithril Protocol Insights dashboard #2076](https://github.com/input-output-hk/mithril/issues/2076): we have kept working on the issue and the PR [Docs: update Protocol Insights Dashboard links #2119](https://github.com/input-output-hk/mithril/pull/2119) has been created and is pending review. It will be merged shortly
  * [Failures of some STM property based tests #2109](https://github.com/input-output-hk/mithril/issues/2109): we have kept investigating the source of the problem
  * [Display aggregator status information in explorer #2073](https://github.com/input-output-hk/mithril/issues/2073): we have paired on t his issue and the developments have been pushed to the [ensemble/2073/display-aggregator-status-information-in-explorer](https://github.com/input-output-hk/mithril/compare/main...ensemble/2073/display-aggregator-status-information-in-explorer) branch. A PR will be created shortly
  * [Get rid of store adapters in signer and aggregator #2118](https://github.com/input-output-hk/mithril/issues/2118): we have created and groomed the issue. The developments have been pushed to the [sfa/2118/get_rid_of_store_adpater_in_signer](https://github.com/input-output-hk/mithril/compare/main...sfa/2118/get_rid_of_store_adpater_in_signer) branch. A PR will be created shortly
  * We have also rotated the KES keys of the SPO we are running on the `pre-release-preview` network 

## 2024-11-14

* We have worked on these issues:
  * [Remove network field from CardanoDbBeacon #1957](https://github.com/input-output-hk/mithril/issues/1957): the PR [Remove network from CardanoDbBeacon #2110](https://github.com/input-output-hk/mithril/pull/2110) has been reviewed and merged. The fix PR [Add a database migration to remove network from cardano immutable files full beacons #2113](https://github.com/input-output-hk/mithril/pull/2113) has been created, reviewed and merged. The issue is closed
  * [Implement the new metrics in the Mithril Protocol Insights dashboard #2076](https://github.com/input-output-hk/mithril/issues/2076): we have kept working on the issue
  * [Failures of some STM property based tests #2109](https://github.com/input-output-hk/mithril/issues/2109): we have started to investigate the source of the problem
  * [Cardano era in status page of aggregator is incorrect #2111](https://github.com/input-output-hk/mithril/issues/2111): we have created and investigated the bug issue. The PR [Fix: adjust era offset in PallasChainObserver for correct display name #2112](https://github.com/input-output-hk/mithril/pull/2112) has been created, reviewed and merged. The issue is closed
  * [Display aggregator status information in explorer #2073](https://github.com/input-output-hk/mithril/issues/2073): we have started working on the issue and a PR will be created shortly
  * We have also worked on the next sprint planning 

## 2024-11-13

* Today, the team worked on these issues:
  * [Release 2445 distribution #2030](https://github.com/input-output-hk/mithril/issues/2030): the issue is closed and the activation of the Cardano stake distribution will likely be done with the next distribution
  * [Remove network field from CardanoDbBeacon #1957](https://github.com/input-output-hk/mithril/issues/1957): we have kept working on the issue and a the PR [Remove network from CardanoDbBeacon #2110](https://github.com/input-output-hk/mithril/pull/2110) has been created and is pending review
  * [Create a new /status route in aggregator #2071](https://github.com/input-output-hk/mithril/issues/2071): the PR [Feat: implement /status route to expose aggregator information #2107](https://github.com/input-output-hk/mithril/pull/2107) has been reviewed and merged. The issue is closed
  * [Refactor pruning with upkeep service in signer/aggregator #2075](https://github.com/input-output-hk/mithril/issues/2075): the PR [Refactor signer pruning with upkeep service #2108](https://github.com/input-output-hk/mithril/pull/2108) has been reviwed and merged. The issue is closed
  * [Add command to create Genesis keypair in aggregator #2074](https://github.com/input-output-hk/mithril/issues/2074): the PR [Feat: add genesis generate-keypair command in aggregator #2106](https://github.com/input-output-hk/mithril/pull/2106) has been reviewed and merged. The issue is closed
  * [Implement the new metrics in the Mithril Protocol Insights dashboard #2076](https://github.com/input-output-hk/mithril/issues/2076): we have kept working on the issue
  * [V2445.0 w/ 10.1.2 - Reading from EraReader adapter raised an error: 'general error'. #2104](https://github.com/input-output-hk/mithril/issues/2104): the issue is closed
  * [Failures of some STM property based tests #2109](https://github.com/input-output-hk/mithril/issues/2109): the issue has been created and groomed
  * [Incremental Snapshots PoC #2047](https://github.com/input-output-hk/mithril/issues/2047): we have completed the design phase of the PoC and we have sliced the epic
  * We have also worked on the preparation of the next sprint planning 

## 2024-11-12

* Today, we have worked on these topics:
  * [Release 2445 distribution #2030](https://github.com/input-output-hk/mithril/issues/2030): we have kept monitoring the adoption rate of the signer latest versions before we can activate the certification of the Cardano stake distribution
  * [Remove network field from CardanoDbBeacon #1957](https://github.com/input-output-hk/mithril/issues/1957): we have kept working on the issue and a new PR will be created shortly
  * [Create a new /status route in aggregator #2071](https://github.com/input-output-hk/mithril/issues/2071): the PR [Feat: implement /status route to expose aggregator information #2107](https://github.com/input-output-hk/mithril/pull/2107) has been created and is pending review
  * [Refactor pruning with upkeep service in signer/aggregator #2075](https://github.com/input-output-hk/mithril/issues/2075): the PR [Refactor pruning with upkeep service #2103](https://github.com/input-output-hk/mithril/pull/2103) has been reviewed and merged. We have kept working on the issue and the draft PR [Refactor signer pruning with upkeep service #2108](https://github.com/input-output-hk/mithril/pull/2108) has been created and will be ready for review shortly
  * [Re organize the user manual in the documentation website #2101](https://github.com/input-output-hk/mithril/issues/2101): the PR [Docs: reorganize user manual section in docs website #2102](https://github.com/input-output-hk/mithril/pull/2102) has been reviewed and merged. The issue is closed
  * [Add command to create Genesis keypair in aggregator #2074](https://github.com/input-output-hk/mithril/issues/2074): the PR [Feat: add genesis generate-keypair command in aggregator #2106](https://github.com/input-output-hk/mithril/pull/2106) has been created and is pending review. It will be merged shortly
  * [Implement the new metrics in the Mithril Protocol Insights dashboard #2076](https://github.com/input-output-hk/mithril/issues/2076): we have started working on the issue
  * [V2445.0 w/ 10.1.2 - Reading from EraReader adapter raised an error: 'general error'. #2104](https://github.com/input-output-hk/mithril/issues/2104): the issue has been created and we have troubleshooted it with the user
  * We have also held our weekly Office Hours meeting on Discord 

## 2024-11-08

* The team worked on these issues:
  * [Release 2445 distribution #2030](https://github.com/input-output-hk/mithril/issues/2030): we have kept monitoring the adoption rate of the signer latest versions before we can activate the certification of the Cardano stake distribution
  * [Remove network field from CardanoDbBeacon #1957](https://github.com/input-output-hk/mithril/issues/1957): the PR [Prepare network removal from CardanoDbBeacon #2097](https://github.com/input-output-hk/mithril/pull/2097) has been created, reviewed and merged. A new PR will be created shortly
  * [Create a new /status route in aggregator #2071](https://github.com/input-output-hk/mithril/issues/2071): the PR [Feat: record informations in epoch service for status route #2100](https://github.com/input-output-hk/mithril/pull/2100) has been reviewed and will be merged shortly
  * [Refactor pruning with upkeep service in signer/aggregator #2075](https://github.com/input-output-hk/mithril/issues/2075): the draft PR [Refactor pruning with upkeep service #2103](https://github.com/input-output-hk/mithril/pull/2103) has been created and is pending review. It will be merged shortly
  * [Feat: enhance certificate chain verification #2098](https://github.com/input-output-hk/mithril/pull/2098): the PR has been merged
  * [Re organize the user manual in the documentation website #2101](https://github.com/input-output-hk/mithril/issues/2101): the PR [Docs: reorganize user manual section in docs website #2102](https://github.com/input-output-hk/mithril/pull/2102) is pending review and will be merged shortly
  * We have also verified that none of our test SPOs needed to have their KES keys rotated

## 2024-11-07

* We have worked on these issues:
  * [Release 2445 distribution #2030](https://github.com/input-output-hk/mithril/issues/2030): we have released the distribution [2445.0](https://github.com/input-output-hk/mithril/releases/tag/2445.0) which has been also deployed to the `release-mainnet` and `release-preprod` networks. We have also published a dev blog post [Mithril aggregator Prometheus endpoint is available](https://mithril.network/doc/dev-blog/2024/11/07/mithril-aggregator-prometheus-endpoint)
  * [Remove network field from CardanoDbBeacon #1957](https://github.com/input-output-hk/mithril/issues/1957): the PR [Prepare network removal from CardanoDbBeacon #2097](https://github.com/input-output-hk/mithril/pull/2097) has been created, reviewed and merged. A new PR will be created shortly
  * [Create view for registrations monitoring in aggregator #2067](https://github.com/input-output-hk/mithril/issues/2067): the PR [Refactor event message creation #2089](https://github.com/input-output-hk/mithril/pull/2089) has been merged. The issue is closed
  * [Create a new /status route in aggregator #2071](https://github.com/input-output-hk/mithril/issues/2071): the PR [Feat: add Cardano era retrieval in chain observer implementations #2094](https://github.com/input-output-hk/mithril/pull/2094) has been reviewed and merged. The draft PR [Feat: record informations in epoch service for status route #2100](https://github.com/input-output-hk/mithril/pull/2100) has been created and will be ready for review shortly
  * [Feat: enhance certificate chain verification #2098](https://github.com/input-output-hk/mithril/pull/2098): the PR has been created, reviewed and it will be merged shortly
  * [Re organize the user manual in the documentation website #2101](https://github.com/input-output-hk/mithril/issues/2101): the issue has been created and the draft PR [Docs: reorganize user manual section in docs website #2102](https://github.com/input-output-hk/mithril/pull/2102) has been created
  * [add build target nodejs #2082](https://github.com/input-output-hk/mithril/pull/2082): the PR has been reviewed and merged

## 2024-11-06

* Today, the team worked on these topics:
  * [Release 2445 distribution #2030](https://github.com/input-output-hk/mithril/issues/2030): we have kept monitoring the adoption of the pre-release and we expect to release the `2445` distribution early next week
  * [Remove network field from CardanoDbBeacon #1957](https://github.com/input-output-hk/mithril/issues/1957): the PR [Simplify tests #2090](https://github.com/input-output-hk/mithril/pull/2090) has been created, reviewed and merged. A new PR will be created shortly
  * [Create view for registrations monitoring in aggregator #2067](https://github.com/input-output-hk/mithril/issues/2067): the PR [Refactor event message creation #2089](https://github.com/input-output-hk/mithril/pull/2089) has been reviewed and will be merged shortly
  * [Create a new /status route in aggregator #2071](https://github.com/input-output-hk/mithril/issues/2071): we have kept working on the issue and the PR [Feat: add Cardano era retrieval in chain observer implementations #2094](https://github.com/input-output-hk/mithril/pull/2094) has been created and is ready to be merged. A new PR will be created shortly

## 2024-11-05

* Today, the team worked on these topics:
  * [Release 2445 distribution #2030](https://github.com/input-output-hk/mithril/issues/2030): the PRs [Chore: update dependencies for distribution 2445 #2078](https://github.com/input-output-hk/mithril/pull/2078), [Docs: update CHANGELOG for 2445.0 distribution release #2080](https://github.com/input-output-hk/mithril/pull/2080) and [Chore: upgrade to Cardano '10.1.2' #2084](https://github.com/input-output-hk/mithril/pull/2084) have been merged. The [`2445.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2445.0-pre) pre-release distribution has been created and deployed to the `pre-release-preview` network. We expect to release the `2445` distribution early next week
  * [Nightly backward compatibility testing with e2e tests #2027](https://github.com/input-output-hk/mithril/issues/2027): we have kept pairing on the issue. The PR [CI: enhance nightly backward compatibility testing workflow #2083](https://github.com/input-output-hk/mithril/pull/2083) has been merged and the PR [Feat: custom signed entity types in backward compatibility test in CI #2087](https://github.com/input-output-hk/mithril/pull/2087) has been created, reviewed and merged. The issue is closed
  * [Remove network field from CardanoDbBeacon #1957](https://github.com/input-output-hk/mithril/issues/1957): we have worked on the issue. The PR [Streamline configurations usage in aggregator #2081](https://github.com/input-output-hk/mithril/pull/2081) has been merged and we have kept working on the issue. A new PR will be created shortly
  * [Create view for registrations monitoring in aggregator #2067](https://github.com/input-output-hk/mithril/issues/2067): the PR [Create view for registrations monitoring #2086](https://github.com/input-output-hk/mithril/pull/2086) has been created, reviewed and merged. The draft PR [Refactor event message creation #2089](https://github.com/input-output-hk/mithril/pull/2089) has been created and will be ready to be reviewed shortly
  * [Update Cardano CLI calls to new interface #2072](https://github.com/input-output-hk/mithril/issues/2072): the PR [Feat: add latest shortcut as targeted era for Cardano CLI commands #2085](https://github.com/input-output-hk/mithril/pull/2085) has been reviewed and merged. The issue is closed
  * [Create a new /status route in aggregator #2071](https://github.com/input-output-hk/mithril/issues/2071): we have started working on the issue and a draft PR will be created shortly

## 2024-11-04

* Today, we have worked on these issues:
  * [Release 2445 distribution #2030](https://github.com/input-output-hk/mithril/issues/2030): we have started working on the issue with the preliminary steps for pre-releasing the distribution. The PRs [Chore: update dependencies for distribution 2445 #2078](https://github.com/input-output-hk/mithril/pull/2078), [Docs: update CHANGELOG for 2445.0 distribution release #2080](https://github.com/input-output-hk/mithril/pull/2080), [Docs: rotate documentation for 2445 distribution #2079](https://github.com/input-output-hk/mithril/pull/2079) and [Chore: upgrade to Cardano '10.1.2' #2084](https://github.com/input-output-hk/mithril/pull/2084) have been created and will be merged shortly
  * [Nightly backward compatibility testing with e2e tests #2027](https://github.com/input-output-hk/mithril/issues/2027): we have kept pairing on the issue and the PR [CI: enhance nightly backward compatibility testing workflow #2083](https://github.com/input-output-hk/mithril/pull/2083) has been created and reviewed. It will be merged shortly
  * [Remove network field from CardanoDbBeacon #1957](https://github.com/input-output-hk/mithril/issues/1957): we have worked on the issue. The PR [Streamline configurations usage in aggregator #2081](https://github.com/input-output-hk/mithril/pull/2081) has been created and is pending review. It will be merged shortly
  * [Create view for registrations monitoring in aggregator #2067](https://github.com/input-output-hk/mithril/issues/2067): we have started working on the issue and a PR will be created shortly
  * [Update Cardano CLI calls to new interface #2072](https://github.com/input-output-hk/mithril/issues/2072): we have started working on the issue and the PR [Feat: add latest shortcut as targeted era for Cardano CLI commands #2085](https://github.com/input-output-hk/mithril/pull/2085) has been created and is pending review. It will be merged shortly
  * [Create a new /status route in aggregator #2071](https://github.com/input-output-hk/mithril/issues/2071): the issue has been created and groomed
  * [Display aggregator status information in explorer #2073](https://github.com/input-output-hk/mithril/issues/2073): the issue has been created and groomed
  * [Add command to create Genesis keypair in aggregator #2074](https://github.com/input-output-hk/mithril/issues/2074): the issue has been created and groomed
  * [Refactor pruning with upkeep service in signer/aggregator #2075](https://github.com/input-output-hk/mithril/issues/2075): the issue has been created and groomed
  * [How to record origin of client requests? #2077](https://github.com/input-output-hk/mithril/issues/2077): the issue has been created and groomed
  * [Implement the new metrics in the Mithril Protocol Insights dashboard #2076](https://github.com/input-output-hk/mithril/issues/2076): the issue has been created and groomed

# October 2024

## 2024-10-29

* We have worked on these issues:
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we will keep working on the issue shortly
  * [Record aggregator metrics in event store #2023](https://github.com/input-output-hk/mithril/issues/2023): the PR [Record aggregator metrics in event store #2059](https://github.com/input-output-hk/mithril/pull/2059) has been merged. The issue is closed
  * [Remove pending certificate from explorer #2025](https://github.com/input-output-hk/mithril/issues/2025): the PR [Remove pending certificate from explorer #2061](https://github.com/input-output-hk/mithril/pull/2061) has been merged. The issue is closed
  * [Access registered signers for latest epoch in explorer #1689](https://github.com/input-output-hk/mithril/issues/1689): the PR [Access registered signers for latest epoch in explorer #2062](https://github.com/input-output-hk/mithril/pull/2062) has been merged. The issue is closed
  * [Nightly backward compatibility testing with e2e tests #2027](https://github.com/input-output-hk/mithril/issues/2027): we have kept pairing on the issue and the developments have been pushed to the [ensemble/2027/enhance-nightly-backward-compatibility-testing-workflow](https://github.com/input-output-hk/mithril/compare/main...ensemble/2027/enhance-nightly-backward-compatibility-testing-workflow) branch. A PR will be created shortly

## 2024-10-28

* The team worked on these topics:
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we will keep working on the issue shortly
  * [Record aggregator metrics in event store #2023](https://github.com/input-output-hk/mithril/issues/2023): the PR [Record aggregator metrics in event store #2059](https://github.com/input-output-hk/mithril/pull/2059) has been updated and reviewed. It will be merged shortly
  * [Refactor protocol parameters namings in signer/aggregator #1966](https://github.com/input-output-hk/mithril/issues/1966): the PR [Refactor: rename protocol parameters for consistency in signer and aggregator #2058](https://github.com/input-output-hk/mithril/pull/2058) has been merged. The issue is closed
  * [Remove pending certificate from explorer #2025](https://github.com/input-output-hk/mithril/issues/2025): the PR [Remove pending certificate from explorer #2061](https://github.com/input-output-hk/mithril/pull/2061) has been created and reviewed. It will be merged shortly
  * [Access registered signers for latest epoch in explorer #1689](https://github.com/input-output-hk/mithril/issues/1689): the PR [Access registered signers for latest epoch in explorer #2062](https://github.com/input-output-hk/mithril/pull/2062) has been created and reviewed. It will be merged shortly
  * [Docker nightly builds in GitHub Actions #2026](https://github.com/input-output-hk/mithril/issues/2026)]: the PR [CI: add scheduled Docker builds workflow #2060](https://github.com/input-output-hk/mithril/pull/2060) has merged. The issue is closed
  * [Nightly backward compatibility testing with e2e tests #2027](https://github.com/input-output-hk/mithril/issues/2027): we have paired on the issue and the PR [ci: add nightly backward compatibility testing with e2e tests #2063](https://github.com/input-output-hk/mithril/pull/2063) has been created, reviewed and merged. We will keep working on the issue shortly
  * [Upgrade to Cardano 10.1.1 #2069](https://github.com/input-output-hk/mithril/issues/2069): the PR [Feat: Support Cardano node 10.1.1 #2070](https://github.com/input-output-hk/mithril/pull/2070) has been created, reviewed and merged. The issue is closed
  * [Create view for registrations monitoring in aggregator #2067](https://github.com/input-output-hk/mithril/issues/2067): The issue has been created and groomed
  * We have also prepared the sprint planning for the next iteration

## 2024-10-27

* Today, we have worked on these issues:
  * [Release 2442 distribution #1943](https://github.com/input-output-hk/mithril/issues/1943): we are monitoring the adoption of the new signer version which is not high enough to allow the activation of the certification of the Cardano stake distribution in `release-mainnet`. It is postponed to the next distribution. The issue is closed
  * [CIP-0137? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): the PR [CIP-0137? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876) has been merged, The [CIP 137 - Decentralized Message Queue](https://cips.cardano.org/cip/CIP-0137) is now availble :tada:. The issue is closed
  * [Record aggregator metrics in event store #2023](https://github.com/input-output-hk/mithril/issues/2023): the PR [Record aggregator metrics in event store #2059](https://github.com/input-output-hk/mithril/pull/2059) has been created and is being reviewed. It will be merged shortly
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we will keep working on the issue shortly
  * [Refactor protocol parameters namings in signer/aggregator #1966](https://github.com/input-output-hk/mithril/issues/1966): the PR [Refactor: rename protocol parameters for consistency in signer and aggregator #2058](https://github.com/input-output-hk/mithril/pull/2058) has been created and reviewed. It will be merged shortly
  * [Add missing sucessful restoration cardano db in prometheus aggregator #2054](https://github.com/input-output-hk/mithril/issues/2054): the issue has been created and groomed. The PR [Feat: add aggregator metric to record the number of restoration of the Cardano database #2057](https://github.com/input-output-hk/mithril/pull/2057) has been reviewed and merged. The issue is closed
  * [Remove pending certificate from explorer #2025](https://github.com/input-output-hk/mithril/issues/2025): we have started working on the issue and a PR will be created shortly
  * [Docker nightly builds in GitHub Actions #2026](https://github.com/input-output-hk/mithril/issues/2026)]: the PR [CI: add scheduled Docker builds workflow #2060](https://github.com/input-output-hk/mithril/pull/2060) has been created and is pending review. It will be merged shortly

## 2024-10-26

* Today, the team worked on these issues:
  * [Release 2442 distribution #1943](https://github.com/input-output-hk/mithril/issues/1943): we are monitoring the adoption of the new signer version before we can activate the certification of the Cardano stake distribution on the `release-mainnet` network
  * [CIP-0137? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): we have kept working on the issue by handling the round of reviews from the CIP editors
  * [Record aggregator metrics in event store #2023](https://github.com/input-output-hk/mithril/issues/2023): we have kept working on the issue. We have pushed developments in the [sfauvel/2023/record_aggregator_metrics_in_event_store](https://github.com/input-output-hk/mithril/compare/main...sfauvel/2023/record_aggregator_metrics_in_event_store) branch. A PR will be created shortly
  * [Upgrade testing-sanchonet for respin with Cardano 10.1.0 #2045](https://github.com/input-output-hk/mithril/issues/2045): the network has now resumed the certification of data. The issue is closed
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we will keep working on the issue shortly
  * [Remove beacon field in certificate #1958](https://github.com/input-output-hk/mithril/issues/1958): the PR [Remove beacon from certificate #2055](https://github.com/input-output-hk/mithril/pull/2055) has been created, reviewed and merged. The bug fix PR [fix explorer #2056](https://github.com/input-output-hk/mithril/pull/2056) has been created, reviewed and merged. The issue is closed
  * [Refactor protocol parameters namings in signer/aggregator #1966](https://github.com/input-output-hk/mithril/issues/1966): we have kept working on the issue and the developments have been pushed to the [dlachaume/1966/refactor-protocol-parameters-naming](https://github.com/input-output-hk/mithril/compare/main...dlachaume/1966/refactor-protocol-parameters-naming) branch. A PR will be created shortly
  * [Add missing sucessful restoration cardano db in prometheus aggregator #2054](https://github.com/input-output-hk/mithril/issues/2054): the issue has been created and groomed. The PR [Feat: add aggregator metric to record the number of restoration of the Cardano database #2057](https://github.com/input-output-hk/mithril/pull/2057) has been created and is pending review. It will be merged shortly
  * [Remove pending certificate from explorer #2025](https://github.com/input-output-hk/mithril/issues/2025): we have started working on the issue and a PR will be created shortly

## 2024-10-25

* We have worked on these topics:
  * [Release 2442 distribution #1943](https://github.com/input-output-hk/mithril/issues/1943): we are monitoring the adoption of the new signer version before we can activate the certification of the Cardano stake distribution on the `release-mainnet` network
  * [CIP-0137? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): we have kept working on the issue by handling the round of reviews from the CIP editors
  * [Refactor ChainPoint conversion from pallas Point #2037](https://github.com/input-output-hk/mithril/issues/2037): the PR [Refactor ChainPoint conversion from pallas Point #2049](https://github.com/input-output-hk/mithril/pull/2049) has been created, reviewed and merged. The issue is closed
  * [Create Grafana dashboard for aggregator #2001](https://github.com/input-output-hk/mithril/issues/2001): the first version of the Grafan dashboard has been finalized and published on Grafana template directory. The issue is closed
  * [Record aggregator metrics in event store #2023](https://github.com/input-output-hk/mithril/issues/2023): we have kept working on the issue. The PR [Refactor event store to use migration mechanism #2043](https://github.com/input-output-hk/mithril/pull/2043) has been merged. We have pushed developments in the [sfauvel/2023/record_aggregator_metrics_in_event_store](https://github.com/input-output-hk/mithril/compare/main...sfauvel/2023/record_aggregator_metrics_in_event_store) branch. A PR will be created shortly
  * [Upgrade testing-sanchonet for respin with Cardano 10.1.0 #2045](https://github.com/input-output-hk/mithril/issues/2045): the PR [Fix: era markers and pool tools for Cardano 10.1 #2053](https://github.com/input-output-hk/mithril/pull/2053) has been created, reviewed and merged. The network is now back up with the respun Cardano sanchonet network. We will re-genesis the network in the next days
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we will keep working on the issue shortly
  * [Make Cardano stake distribution stable in client #2024](https://github.com/input-output-hk/mithril/issues/2024): we have created the PR [Feat: Make Cardano stake distribution stable in client #2052](https://github.com/input-output-hk/mithril/pull/2052) has been created, reviewed and merged. The issue is closed
  * [Remove beacon field in certificate #1958](https://github.com/input-output-hk/mithril/issues/1958): we have started working on the issue and a PR will be created shortly
  * [Refactor protocol parameters namings in signer/aggregator #1966](https://github.com/input-output-hk/mithril/issues/1966): we have started working on the issue and a PR will be created shortly
  * We have also checked that none of our test SPOs needed to have their KES keys rotated

## 2024-10-24

* We have worked on these topics:
  * [Release 2442 distribution #1943](https://github.com/input-output-hk/mithril/issues/1943): we are monitoring the adoption of the new signer version before we can activate the certification of the Cardano stake distribution on the `release-mainnet` network
  * [CIP-0137? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): we have kept working on the issue by handling the round of reviews from the CIP editors
  * [Refactor ChainPoint conversion from pallas Point #2037](https://github.com/input-output-hk/mithril/issues/2037): we have pushed the developments in the [djo/2037/refactor_chain_point](https://github.com/input-output-hk/mithril/compare/main...djo/2037/refactor_chain_point) branch. A PR will be created shortly
  * [Create Grafana dashboard for aggregator #2001](https://github.com/input-output-hk/mithril/issues/2001): we have kept working on the implementation of the dashboard
  * [Record aggregator metrics in event store #2023](https://github.com/input-output-hk/mithril/issues/2023): we have kept working on the issue. The PR [Refactor event store to use migration mechanism #2043](https://github.com/input-output-hk/mithril/pull/2043) has been reviewed and will be merged shortly
  * [Flakiness in e2e tests in CI #2044](https://github.com/input-output-hk/mithril/issues/2044): the issue has been created and groomed. We have created the PR [Fix: ensure epoch consistency during epoch changes when signer is signing #2046](https://github.com/input-output-hk/mithril/pull/2046) which has been reviewed and merged. The issue is closed
  * [Upgrade testing-sanchonet for respin with Cardano 10.1.0 #2045](https://github.com/input-output-hk/mithril/issues/2045): the issue has been created and groomed. The PR [Respin testing-sanchonet with Cardano 10.1.0-pre #2048](https://github.com/input-output-hk/mithril/pull/2048) has been created, reviewed and merged. We will keep working on the issue shortly
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): we have started working on the issue and drafted possible designs for the signer registration. We will keep working on the issue shortly

## 2024-10-23

* Today, the team worked on these topics:
  * [Release 2442 distribution #1943](https://github.com/input-output-hk/mithril/issues/1943): we are monitoring the adoption of the new signer version before we can activate the certification of the Cardano stake distribution on the `release-mainnet` network
  * [CIP-0137? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): we have kept working on the issue by handling the round of reviews from the CIP editors
  * [Refactor ChainPoint conversion from pallas Point #2037](https://github.com/input-output-hk/mithril/issues/2037): the issue has been created and groomed, and we have started working on it
  * [Create Grafana dashboard for aggregator #2001](https://github.com/input-output-hk/mithril/issues/2001): we have kept working on the implementation of the dashboard
  * [Devbook: upgrade crates and openapi script #2042](https://github.com/input-output-hk/mithril/pull/2042): the PR has been reviwed and merged
  * [Record aggregator metrics in event store #2023](https://github.com/input-output-hk/mithril/issues/2023): we have kept working on the issue. The PR [Refactor event store to use migration mechanism #2043](https://github.com/input-output-hk/mithril/pull/2043) has been created and is pending review. It will be merged shortly
  * We have also prepared the demo path and attended the Cardano Scaling monthly review

## 2024-10-22

* Today, the team worked on these topics:
  * [release-preprod aggregator is unavailable #2036](https://github.com/input-output-hk/mithril/issues/2036): the issue has been created and the problem has been investigated and fixed. The `release-preprod` network is back up online
  * [Release 2442 distribution #1943](https://github.com/input-output-hk/mithril/issues/1943): we are monitoring the adoption of the new signer version before we can activate the certification of the Cardano stake distribution on the `release-mainnet` network
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): the PR [Docs: enhance era markers runbook #2033](https://github.com/input-output-hk/mithril/pull/2033) has been reviewed and merged. The issue is closed
  * [Expose Prometheus metrics for aggregator #1980](https://github.com/input-output-hk/mithril/issues/1980): the PR [Activate metrics endpoint on aggregator #2022](https://github.com/input-output-hk/mithril/pull/2022) has been reviewed and merged. The issue is closed
  * [CIP-0137? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): we have kept working on the issue by handling the round of reviews from the CIP editors
  * [Fix Cardano transaction chunk importer #2021](https://github.com/input-output-hk/mithril/issues/2021): the PR [Fix unneeded rescan when importing transactions in chunk #2035](https://github.com/input-output-hk/mithril/pull/2035) has been created, reviwed and merged. The issue is closed
  * [Fix: computation of the chaining of the certificates in tests #2032](https://github.com/input-output-hk/mithril/pull/2032): the PR has been reviewed and merged
  * [Refactor ChainPoint conversion from pallas Point #2037](https://github.com/input-output-hk/mithril/issues/2037): the issue has been created and groomed, and we have started working on it
  * [Create Grafana dashboard for aggregator #2001](https://github.com/input-output-hk/mithril/issues/2001): we have started working on the issue and a first draft version of the dashboard has been created
  * [Devbook: upgrade crates and openapi script #2042](https://github.com/input-output-hk/mithril/pull/2042): the PR has been created and is pending review. It will be merged shortly
  * [Record aggregator metrics in event store #2023](https://github.com/input-output-hk/mithril/issues/2023): we have started working on the issue
  * We have also held our weekly office hours meeting on discord
  * Additionally, we have prepared the demo path for the Cardano Scaling monthly review

## 2024-10-21

* Today, we have worked on these issues:
  * [Release 2442 distribution #1943](https://github.com/input-output-hk/mithril/issues/1943): the distribution [`2442.0`](https://github.com/input-output-hk/mithril/releases/tag/2442.0) has been released and deployed to the `release-mainnet` and `release-preprod` networks. The Cardano stake distribution has been activated on the `release-preprod` network. The PRs [Docs: rotate documentation for 2442 distribution #2005](https://github.com/input-output-hk/mithril/pull/2005), [Docs: final CHANGELOG for '2442.0' distribution #2031](https://github.com/input-output-hk/mithril/pull/2031) and [Create dev blog post for certification of Cardano stake distribution #1892](https://github.com/input-output-hk/mithril/pull/1892) have been merged
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): the PR [Docs: enhance era markers runbook #2033](https://github.com/input-output-hk/mithril/pull/2033) has been created and is pending review. It will be merged shortly
  * [Expose Prometheus metrics for aggregator #1980](https://github.com/input-output-hk/mithril/issues/1980): the PR [Activate metrics endpoint on aggregator #2022](https://github.com/input-output-hk/mithril/pull/2022) has been created and reviewed. It will be merged shortly
  * [CIP-0137? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): we have kept working on the issue by handling the round of reviews from the CIP editors
  * [Fix Cardano transaction chunk importer #2021](https://github.com/input-output-hk/mithril/issues/2021): the issue has been created and groomed. We have started working on it and the developments have been pushed to the [djo/2021/tx-chunk-importer_avoid-uneeded-rescan](https://github.com/input-output-hk/mithril/compare/main...djo/2021/tx-chunk-importer_avoid-uneeded-rescan) branch. A PR will be created shortly
  * [Fix: computation of the chaining of the certificates in tests #2032](https://github.com/input-output-hk/mithril/pull/2032): the PR has been created and is pending review. It will be merged shortly
  * [Explore Signer Registration Solutions #2029](https://github.com/input-output-hk/mithril/issues/2029): the epic issue has been created and groomed
  * [Protocol usage metrics/statistics #2028](https://github.com/input-output-hk/mithril/issues/2028): the epic issue has been created and groomed
  * [Record aggregator metrics in event store #2023](https://github.com/input-output-hk/mithril/issues/2023): the issue has been created and groomed
  * [Release 2444 distribution #2030](https://github.com/input-output-hk/mithril/issues/2030): the issue has been created and groomed
  * [Make Cardano stake distribution stable in client #2024](https://github.com/input-output-hk/mithril/issues/2024): the issue has been created and groomed
  * [Remove pending certificate from explorer #2025](https://github.com/input-output-hk/mithril/issues/2025): the issue has been created and groomed
  * [Docker nightly builds in GitHub Actions #2026](https://github.com/input-output-hk/mithril/issues/2026): the issue has been created and groomed
  * [Nightly backward compatibility testing with e2e tests #2027](https://github.com/input-output-hk/mithril/issues/2027): the issue has been created and groomed

## 2024-10-18

* The team worked on these topics:
  * [Release 2442 distribution #1943](https://github.com/input-output-hk/mithril/issues/1943): we have kept monitoring the `pre-release-preview` network. We expect to release the distribution early next week
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): we will keep working on the issue shortly
  * [Enhance readability of node logs #1981](https://github.com/input-output-hk/mithril/issues/1981): the PR [Enhance logs in mithril-relay #2014](https://github.com/input-output-hk/mithril/pull/2014) has been merged. The issue is closed
  * [Expose Prometheus metrics for aggregator #1980](https://github.com/input-output-hk/mithril/issues/1980): we have kept working on the issue  and the developments have been pushed to the [ensemble/1980/expose_prometheus_metrics_for_aggregator](https://github.com/input-output-hk/mithril/compare/main...ensemble/1980/expose_prometheus_metrics_for_aggregator) branch. A PR will be created shortly
  * [CIP-0137? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): we have kept working on the issue
  * [Deprecate macOS 12 builders in CI #2016](https://github.com/input-output-hk/mithril/issues/2016): the issue has been created and closed with PR [Upgrade mac runner + Fix incorrect param #2019](https://github.com/input-output-hk/mithril/pull/2019)
  * [Fix warning log when building OpenAPI UI in CI #2017](https://github.com/input-output-hk/mithril/issues/2017): the issue has been created and closed with PR [Upgrade mac runner + Fix incorrect param #2019](https://github.com/input-output-hk/mithril/pull/2019)
  * [Update workflow github actions to node 20 #2018](https://github.com/input-output-hk/mithril/issues/2018)]: the issue has been created and closed with PR [Upgrade actions to latest #2020](https://github.com/input-output-hk/mithril/pull/2020)
  * We have also verified that no test SPO needed to have their KES keys rotated

## 2024-10-17

* The team worked on these topics:
  * [Release 2442 distribution #1943](https://github.com/input-output-hk/mithril/issues/1943): we have kept monitoring the `pre-release-preview` network. We expect to release the distribution early next week
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): the era switch on the `testing-preview` network has successfully worked at epoch `723`. We will keep working on the issue shortly
  * [Enhance readability of node logs #1981](https://github.com/input-output-hk/mithril/issues/1981): the PRs [Refactor client cli command parameters #2012](https://github.com/input-output-hk/mithril/pull/2012) and [Enhance logs in client and client-cli #2013](https://github.com/input-output-hk/mithril/pull/2013) have been created, reveiwed and merged. The PR [Enhance logs in mithril-relay #2014](https://github.com/input-output-hk/mithril/pull/2014) has been created and reviewed. It will be merged shortly
  * [Feat: implement certificate chain builder for tests #1999](https://github.com/input-output-hk/mithril/pull/1999): the PR has been merged
  * [Expose Prometheus metrics for aggregator #1980](https://github.com/input-output-hk/mithril/issues/1980): we have kept working on the issue  and the developments have been pushed to the [ensemble/1980/expose_prometheus_metrics_for_aggregator](https://github.com/input-output-hk/mithril/compare/main...ensemble/1980/expose_prometheus_metrics_for_aggregator) branch. A PR will be created shortly
  * [CIP-0137? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): we have kept working on the issue
  * We have also prepared the sprint planning for the next iteration

## 2024-10-16

* The team worked on these topics:
  * [Release 2442 distribution #1943](https://github.com/input-output-hk/mithril/issues/1943): we have kept monitoring the `pre-release-preview` network. We expect to release the distribution early next week
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): we have kept working on the issue and we have rescheduled an era switch on the `testing-preview` network for epoch `723`
  * [Enhance readability of node logs #1981](https://github.com/input-output-hk/mithril/issues/1981): the PR [Standardize logs in common, signer, and persistence #2010](https://github.com/input-output-hk/mithril/pull/2010) has been merged. We have kept working on the issue and a new PR will be created shortly
  * [Refactor Prometheus metrics for signer #1990](https://github.com/input-output-hk/mithril/issues/1990): we have kept working on the issue and the PR [refactor prometheus metrics using struct #1998](https://github.com/input-output-hk/mithril/pull/1998) has been reviewed and merged. The issue is closed
  * [Feat: implement certificate chain builder for tests #1999](https://github.com/input-output-hk/mithril/pull/1999): the PR is reviewed and ready to be merged
  * [Expose Prometheus metrics for aggregator #1980](https://github.com/input-output-hk/mithril/issues/1980): we have started pairing on the issue  and the developments have been pushed to the [ensemble/1980/expose_prometheus_metrics_for_aggregator](https://github.com/input-output-hk/mithril/compare/main...ensemble/1980/expose_prometheus_metrics_for_aggregator) branch
  * [CIP-0137? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): a CIP number has been allocated to the CIP which is now under final review by the editors

## 2024-10-15

* Today, we have worked on the issues:
  * [Release 2442 distribution #1943](https://github.com/input-output-hk/mithril/issues/1943): we have created the [`2442.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2442.0-pre) has been created and deployed on the `pre-release-preview` network. We expect to release the distribution early next week
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): we have kept working on the issue and we have scheduled an era switch on the `testing-preview` network for epoch `722`
  * [Enhance readability of node logs #1981](https://github.com/input-output-hk/mithril/issues/1981): the PR [Rework & harmonize aggregator log messages #2009](https://github.com/input-output-hk/mithril/pull/2009) has been created, reviewed and merged. The PR [Standardize logs in common, signer, and persistence #2010](https://github.com/input-output-hk/mithril/pull/2010) has been created and reviewed
  * [Refactor Prometheus metrics for signer #1990](https://github.com/input-output-hk/mithril/issues/1990): we have kept working on the issue and the PR [refactor prometheus metrics using struct #1998](https://github.com/input-output-hk/mithril/pull/1998) is pending review. It will be merged shortly
  * [setting benchmark path #1951](https://github.com/input-output-hk/mithril/pull/1951): the PR has been merged
  * [Use a new GitHub Action for creating releases #1691](https://github.com/input-output-hk/mithril/issues/1691): we have kept working on the issue. The PR [Use new GitHub action for creating unstable release #2007](https://github.com/input-output-hk/mithril/pull/2007) has been reviewed and merged. A fix PR [Fix: add missing automatically generated release note section for unstable releases #2011](https://github.com/input-output-hk/mithril/pull/2011) has been created, reviewed and merged. This closes the issue
  * [Feat: implement certificate chain builder for tests #1999](https://github.com/input-output-hk/mithril/pull/1999): the PR is pending review and will be merged shortly
  * We have also held our weekly Office Hours meeting on Discord
  * Finally, we have attended the CIP review meeting for [CIP-???? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876)

## 2024-10-14

* Today, we have worked on the issues:
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): we have kept working on the issue and we will attempt an era switch on a testing network shortly
  * [Enhance readability of node logs #1981](https://github.com/input-output-hk/mithril/issues/1981): we have kept working on the issue and a new PR will be created shortly for the aggregator. The refactoring PR [Enhance logs construction and usage in aggregator #2002](https://github.com/input-output-hk/mithril/pull/2002) has been created, reviewed and merged. The PR [Rework & harmonize aggregator log messages #2009](https://github.com/input-output-hk/mithril/pull/2009) has been created and is pending review. It will be merged shortly
  * [Refactor Prometheus metrics for signer #1990](https://github.com/input-output-hk/mithril/issues/1990): we have kept working on the issue and the draft PR [refactor prometheus metrics using struct #1998](https://github.com/input-output-hk/mithril/pull/1998) has been reviewed and is being updated. It will be merged shortly
  * [setting benchmark path #1951](https://github.com/input-output-hk/mithril/pull/1951): the PR has been reviewed. It will be merged when the fork is synchronized to allow us to bump crate versions
  * [Use a new GitHub Action for creating releases #1691](https://github.com/input-output-hk/mithril/issues/1691): we have started working on the issue. The PR [Use new GitHub action for creating releases #2000](https://github.com/input-output-hk/mithril/pull/2000) has been reviewed and merged. The PR [Use new GitHub action for creating unstable release #2007](https://github.com/input-output-hk/mithril/pull/2007) has been created and reviewed. It will be merged shortly
  * [Feat: implement certificate chain builder for tests #1999](https://github.com/input-output-hk/mithril/pull/1999): the draft PR has been updated and will be ready to review shortly
  * [Release 2442 distribution #1943](https://github.com/input-output-hk/mithril/issues/1943): 
    * [Chore: update signer preloader refresh interval #2003](https://github.com/input-output-hk/mithril/pull/2003): the PR has been created, reviewed and merged
    * [Chore: update dependencies for distribution 2442 #2004](https://github.com/input-output-hk/mithril/pull/2004): the PR has been created, reviewed and merged
    * [Docs: update CHANGELOG for 2442.0 distribution release #2006](https://github.com/input-output-hk/mithril/pull/2006): the PR has been created, reviewed and merged
    * [Fix: update dependencies runbook and script #2008](https://github.com/input-output-hk/mithril/pull/2008): the PR has been created, reviewed and it will be merged shortly
    * [Docs: rotate documentation for 2442 distribution #2005](https://github.com/input-output-hk/mithril/pull/2005): the draft PR has been created and reviewed

## 2024-10-11

* We have worked on the following topics:
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): we have kept working on the issue and we will attempt an era switch on a testing network shortly
  * [Enhance readability of node logs #1981](https://github.com/input-output-hk/mithril/issues/1981): we have kept working on the issue and a new PR will be created shortly for the aggregator. The refactoring PR [Refactor(aggregator): simplify http server dependencies #1996](https://github.com/input-output-hk/mithril/pull/1996) has been created, reviewed and merged
  * [Refactor Prometheus metrics for signer #1990](https://github.com/input-output-hk/mithril/issues/1990): we have kept working on the issue and the draft PR [refactor prometheus metrics using struct #1998](https://github.com/input-output-hk/mithril/pull/1998) has been created
  * [setting benchmark path #1951](https://github.com/input-output-hk/mithril/pull/1951): the PR has been reviewed. It will be merged shortly
  * [Use a new GitHub Action for creating releases #1691](https://github.com/input-output-hk/mithril/issues/1691): we have started working on the issue. The draft PR [Use new GitHub action for creating releases #2000](https://github.com/input-output-hk/mithril/pull/2000) has been created
  * [Feat: implement certificate chain builder for tests #1999](https://github.com/input-output-hk/mithril/pull/1999): the draft PR has been created
  * [Create Grafana dashboard for aggregator #2001](https://github.com/input-output-hk/mithril/issues/2001): the issue has been created and groomed
  * We have also checked that no test SPOs we are running needed to have their KES keys rotated

## 2024-10-10

* Today, the team worked on:
  * [Aggregator uses stored signing configurations when creating signed entity type #1961](https://github.com/input-output-hk/mithril/issues/1961): the PR [Feat: use stored signing configuration in aggregator when creating signed entity type #1988](https://github.com/input-output-hk/mithril/pull/1988) has been reviewed and merged. The issue is closed
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): we have kept working on the issue, and the PR [Feat: implement era switch in e2e tests #1974](https://github.com/input-output-hk/mithril/pull/1974) has been reviewed and merged
  * [Enhance readability of node logs #1981](https://github.com/input-output-hk/mithril/issues/1981): the PR [Enhance logs in mithril-signer and mithril-persistence #1992](https://github.com/input-output-hk/mithril/pull/1992) has been reviewed and merged
  * [Make Cardano transactions stable in client #1952](https://github.com/input-output-hk/mithril/issues/1952): the PR [Make Cardano transaction client stable #1989](https://github.com/input-output-hk/mithril/pull/1989) has been reviewed and merged. The issue is closed
  * [Remove chain calls from register-signer route #1982](https://github.com/input-output-hk/mithril/issues/1982): the PR [Optimize /register-signer route by replacing ticker service with epoch service #1991](https://github.com/input-output-hk/mithril/pull/1991) has been reviewed and merged. The issue is closed
  * [Refactor Prometheus metrics for signer #1990](https://github.com/input-output-hk/mithril/issues/1990): we have kept working on the issue and the developments have been pushed to the [sfauvel/1990/refactor_prometheus_metrics_using_struct](https://github.com/input-output-hk/mithril/compare/main...sfauvel/1990/refactor_prometheus_metrics_using_struct) branch
  * [setting benchmark path #1951](https://github.com/input-output-hk/mithril/pull/1951): the PR has been reviewed. It will be merged shortly
  * [Aggregator panics when handling discrepancies at startup in CI #1983](https://github.com/input-output-hk/mithril/issues/1983): we have paired on the issue and the PR [Fix: aggregator panics in CI #1995](https://github.com/input-output-hk/mithril/pull/1995) has been created, reviewed and merged. The issue is closed
  * [Use a new GitHub Action for creating releases #1691](https://github.com/input-output-hk/mithril/issues/1691): we have started working on the issue. A PR will be created shortly

## 2024-10-09

* Today, we worked on:
  * [Aggregator uses stored signing configurations when creating signed entity type #1961](https://github.com/input-output-hk/mithril/issues/1961): the PR [Feat: use stored signing configuration in aggregator when creating signed entity type #1988](https://github.com/input-output-hk/mithril/pull/1988) is being reviewed. It will be merged shortly
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): we have kept working on the issue, and the PR [Feat: implement era switch in e2e tests #1974](https://github.com/input-output-hk/mithril/pull/1974) is pending review. It will be merged shortly
  * [Enhance readability of node logs #1981](https://github.com/input-output-hk/mithril/issues/1981): we have started working on the issue and the PR [Enhance logs in mithril-signer and mithril-persistence #1992](https://github.com/input-output-hk/mithril/pull/1992) has been created and is pending review. It will be merged shortly
  * [Make Cardano transactions stable in client #1952](https://github.com/input-output-hk/mithril/issues/1952): the PR [Make Cardano transaction client stable #1989](https://github.com/input-output-hk/mithril/pull/1989) is pending review. It will be reviewed shortly
  * [Remove chain calls from register-signer route #1982](https://github.com/input-output-hk/mithril/issues/1982): we have created the PR [Optimize /register-signer route by replacing ticker service with epoch service #1991](https://github.com/input-output-hk/mithril/pull/1991) which is pending review. It will be merged shortly
  * [Refactor Prometheus metrics for signer #1990](https://github.com/input-output-hk/mithril/issues/1990): the issue has been created and groomed. It will be merged shortly
  * [setting benchmark path #1951](https://github.com/input-output-hk/mithril/pull/1951): we have completed the PR and it is pending review

## 2024-10-08

* Today, the team worked on:
  * [Aggregator uses stored signing configurations when creating signed entity type #1961](https://github.com/input-output-hk/mithril/issues/1961): the PR [Feat: use stored signing configuration in aggregator when creating signed entity type #1988](https://github.com/input-output-hk/mithril/pull/1988) has been created and is pending review. It will be merged shortly
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): we have kept working on the issue, and the draft PR [Feat: implement era switch in e2e tests #1974](https://github.com/input-output-hk/mithril/pull/1974)
  * [Refactor Certifier service to sign and send signatures in signer #1945](https://github.com/input-output-hk/mithril/issues/1945): the PR [Signer certifier service sign & send signatures #1979](https://github.com/input-output-hk/mithril/pull/1979) has been reviewed and merged. The issue is closed
  * [Make epoch non optional in RegisterSignerMessage #1956](https://github.com/input-output-hk/mithril/issues/1956): the PR [Make epoch mandatory in RegisterSignerMessage #1986](https://github.com/input-output-hk/mithril/pull/1986) has been reviewed and merged. The issue is closed
  * [Enhance readability of node logs #1981](https://github.com/input-output-hk/mithril/issues/1981): we have started working on the issue and a draft PR will be created shortly
  * [Make Cardano transactions stable in client #1952](https://github.com/input-output-hk/mithril/issues/1952): we have started working on the issue and the draft PR [Make Cardano transaction client stable #1989](https://github.com/input-output-hk/mithril/pull/1989) has been created. It will be reviewed shortly
  * [Feat: sign epoch in genesis certificate #1987](https://github.com/input-output-hk/mithril/pull/1987): the PR has been reviewed and merged
  * We have also held our Office Hour meeting on discord

## 2024-10-07

* The team has worked on these issues:
  * [Aggregator uses stored signing configurations when creating signed entity type #1961](https://github.com/input-output-hk/mithril/issues/1961): we have started pairing on the issue and the developments have been pushed to the [ensemble/1961/use-stored-signing-config-in-aggregator](https://github.com/input-output-hk/mithril/compare/main...ensemble/1961/use-stored-signing-config-in-aggregator) branch. A PR will be created shortly
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): we have kept working on the issue, and the draft PR [Feat: implement era switch in e2e tests #1974](https://github.com/input-output-hk/mithril/pull/1974)
  * [Chore: decommission `testing-mainnet` network #1978](https://github.com/input-output-hk/mithril/pull/1978): the PR has been reviewed and merged
  * [Refactor Certifier service to sign and send signatures in signer #1945](https://github.com/input-output-hk/mithril/issues/1945): the PR [Signer certifier service sign & send signatures #1979](https://github.com/input-output-hk/mithril/pull/1979) has been created and is pending review. It will be merged shortly
  * [Make epoch non optional in RegisterSignerMessage #1956](https://github.com/input-output-hk/mithril/issues/1956): the PR [Make epoch mandatory in RegisterSignerMessage #1986](https://github.com/input-output-hk/mithril/pull/1986) has been created and is pending review. It will be merged shortly
  * [Configuration of block producer and relays is broken in infra #1984](https://github.com/input-output-hk/mithril/issues/1984): the PR [Fix: topology computation of the Cardano nodes of the signers in infra #1985](https://github.com/input-output-hk/mithril/pull/1985) has been created, reviewed and merged. The issue is closed
  * [Aggregator panics when handling discrepancies at startup in CI #1983](https://github.com/input-output-hk/mithril/issues/1983): the bug issue has been created
  * [Expose Prometheus metrics for aggregator #1980](https://github.com/input-output-hk/mithril/issues/1980): the issue has been created and groomed
  * [Enhance readability of node logs #1981](https://github.com/input-output-hk/mithril/issues/1981): the issue has been created and groomed
  * [Remove chain calls from register-signer route #1982](https://github.com/input-output-hk/mithril/issues/1982)]: the issue has been created and groomed

## 2024-10-04

* Today, we have worked on these issues:
  * [Aggregator uses stored signing configurations when creating signed entity type #1961](https://github.com/input-output-hk/mithril/issues/1961): we have started pairing on the issue and the developments have been pushed to the [ensemble/1961/use-stored-signing-config-in-aggregator](https://github.com/input-output-hk/mithril/compare/main...ensemble/1961/use-stored-signing-config-in-aggregator) branch. A PR will be created shortly
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): we have kept working on the issue, and the draft PR [Feat: implement era switch in e2e tests #1974](https://github.com/input-output-hk/mithril/pull/1974)
  * [Chore: decommission `testing-mainnet` network #1978](https://github.com/input-output-hk/mithril/pull/1978): We have decommissioned the `testing-preview` and the PR has been created and is pending review. It will be merged shortly
  * Additionally, we have rotated the KES keys for the `release-preprod` and `testing-sanchonet` networks

## 2024-10-03

* We have worked on these topics:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): following the activation the certification of the Cardano transactions on the `release-mainnet` network, the first associated certificates have been produced :tada:. The issue is closed
  * [Signer computes what to sign on its own #1925](https://github.com/input-output-hk/mithril/issues/1925)]: the PRs [Signer self compute signed entity #1970](https://github.com/input-output-hk/mithril/pull/1970) and [Deprecate certificate pending #1972](https://github.com/input-output-hk/mithril/pull/1972) have been merged. The issue is closed
  * [Upgrade to Cardano 9.2.1 #1968](https://github.com/input-output-hk/mithril/issues/1968): the PR [Feat: Support Cardano node 9.2.1 #1969](https://github.com/input-output-hk/mithril/pull/1969) has been reviewed and merged. The issue is closed
  * [Aggregator uses stored signing configurations when creating signed entity type #1961](https://github.com/input-output-hk/mithril/issues/1961): we have started pairing on the issue and the developments have been pushed to the [ensemble/1961/use-stored-signing-config-in-aggregator](https://github.com/input-output-hk/mithril/compare/main...ensemble/1961/use-stored-signing-config-in-aggregator) branch. A PR will be created shortly
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): we have kept working on the issue, and the draft PR [Feat: implement era switch in e2e tests #1974](https://github.com/input-output-hk/mithril/pull/1974) has been created and will be ready for review shortly
  * [Handle signatures sent too late in the signer #1976](https://github.com/input-output-hk/mithril/issues/1976): the bug issue has been created. The PR [Fix signer stuck if signature already aggregated #1977](https://github.com/input-output-hk/mithril/pull/1977) has been created, reviewed and merged. The issue is closed
  * [Mithril explorer does not display properly on Chrome for Android phone #1944](https://github.com/input-output-hk/mithril/issues/1944): after investigation this issue is not a bug. This issue is now closed
  * We have also prepared the sprint planning for the next iteration

## 2024-10-02

* The team has worked on these issues:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have activated the certification of the Cardano transactions on the `release-mainnet` network: the aggregator is finalizing its import sequence and should create pending certificates shortly. We expect to see the first certificates produced likely by tomorrow
  * [Signer computes what to sign on its own #1925](https://github.com/input-output-hk/mithril/issues/1925)]: the PRs [Signer self compute signed entity #1970](https://github.com/input-output-hk/mithril/pull/1970) and [Deprecate certificate pending #1972](https://github.com/input-output-hk/mithril/pull/1972) have been reviewed and validated. They will be merged shortly
  * [Upgrade to Cardano 9.2.1 #1968](https://github.com/input-output-hk/mithril/issues/1968): We have worked on some flakiness in the CI. The PR [Feat: Support Cardano node 9.2.1 #1969](https://github.com/input-output-hk/mithril/pull/1969) has been reviewed. It will be merged shortly
  * [Aggregator uses stored signing configurations when creating signed entity type #1961](https://github.com/input-output-hk/mithril/issues/1961): we have started pairing on the issue and the developments have been pushed to the [ensemble/1961/use-stored-signing-config-in-aggregator](https://github.com/input-output-hk/mithril/compare/main...ensemble/1961/use-stored-signing-config-in-aggregator) branch. A PR will be created shortly
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): we have kept working on the issue, and the draft PR [Feat: implement era switch in e2e tests #1974](https://github.com/input-output-hk/mithril/pull/1974) has been created and will be ready for review shortly
  * We have also held worked on the sprint planning for the next iteration

## 2024-10-01

* Today, the team worked on these topics:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have kept monitoring the adoption of the new signer version which is currently `66%` of stake and we expect to activate the Cardano transactions by the end of the week
  * [Aggregator advertises constant signing configurations for an epoch #1924](https://github.com/input-output-hk/mithril/issues/1924): we have kept pairing on the issue. The PR [Make aggregator advertises constant signing configurations for an epoch #1964](https://github.com/input-output-hk/mithril/pull/1964) has been merged, but it created panics at startup of aggregators. The PR [Fix: add migration to resolve deserialization issue with cardano_transactions_signing_config #1971](https://github.com/input-output-hk/mithril/pull/1971) has been created, reviewed and merged to fix the problem. The `testing-preview` and `testing-sanchonet` are back up and have resumed producing certificates. The issue is closed
  * [Signer computes what to sign on its own #1925](https://github.com/input-output-hk/mithril/issues/1925)]: the PRs [Signer self compute signed entity #1970](https://github.com/input-output-hk/mithril/pull/1970) and [Deprecate certificate pending #1972](https://github.com/input-output-hk/mithril/pull/1972) have been created and pending review. They will be merged shortly
  * [Upgrade to Cardano 9.2.1 #1968](https://github.com/input-output-hk/mithril/issues/1968): We have worked on some flakiness in the CI. The PR [Feat: Support Cardano node 9.2.1 #1969](https://github.com/input-output-hk/mithril/pull/1969) has been created and is pending review
  * [Aggregator uses stored signing configurations when creating signed entity type #1961](https://github.com/input-output-hk/mithril/issues/1961): we have started pairing on the issue and the developments have been pushed to the [ensemble/1961/use-stored-signing-config-in-aggregator](https://github.com/input-output-hk/mithril/compare/main...ensemble/1961/use-stored-signing-config-in-aggregator) branch. A PR will be created shortly
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): we have kept working on the issue
  * We have also held our weekly Office Hours meeting on Discord

# September 2024

## 2024-09-30

* Today, we have worked on these issues:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have kept monitoring the adoption of the new signer version which is currently `65%` of stake
  * [Aggregator advertises constant signing configurations for an epoch #1924](https://github.com/input-output-hk/mithril/issues/1924): we have kept pairing on the issue. The PR [Make aggregator advertises constant signing configurations for an epoch #1964](https://github.com/input-output-hk/mithril/pull/1964) is being reviewed. It will be merged shortly
  * [Signer computes what to sign on its own #1925](https://github.com/input-output-hk/mithril/issues/1925)]: we have kept working on the issue. The developments have been pushed to the [ensemble/1925/signer_self_compute_signed_entity](https://github.com/input-output-hk/mithril/compare/main...ensemble/1925/signer_self_compute_signed_entity) branch and a PR will be created shortly
  * [Feat: sign protocol parameters and epoch in certificate #1954](https://github.com/input-output-hk/mithril/pull/1954): the PR has been merged
  * [Breaking change in crane fails Hydra CI #1928](https://github.com/input-output-hk/mithril/issues/1928): the PR [crane fix #1959](https://github.com/input-output-hk/mithril/pull/1959) has been reviewed and merged. The issue is closed
  * [Discrepancy of protocol parameters in epoch settings and pending certificates routes #1963](https://github.com/input-output-hk/mithril/issues/1963): the bug issue has been created and groomed. The PR [Fix: discrepancy protocol parameters #1967](https://github.com/input-output-hk/mithril/pull/1967) has been created, reviewed and merged. The issue is closed
  * [Upgrade to Cardano 9.2.1 #1968](https://github.com/input-output-hk/mithril/issues/1968): the issue has been created and groomed. The PR [Feat: Support Cardano node 9.2.1 #1969](https://github.com/input-output-hk/mithril/pull/1969) has been created and is pending review
  * [Refactor protocol parameters namings in signer/aggregator #1966](https://github.com/input-output-hk/mithril/issues/1966): the issue has been created and groomed

## 2024-09-27

* Today, the team worked on these issues:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have kept monitoring the adoption of the new signer version which is currently `45%` of stake
  * [Aggregator advertises constant signing configurations for an epoch #1924](https://github.com/input-output-hk/mithril/issues/1924): we have kept pairing on the issue. The draft PR [Make aggregator advertises constant signing configurations for an epoch #1964](https://github.com/input-output-hk/mithril/pull/1964) has been created and is pending review. It will be merged shortly
  * [Signer computes what to sign on its own #1925](https://github.com/input-output-hk/mithril/issues/1925)]: we have kept working on the issue. The developments have been pushed to the [ensemble/1925/signer_self_compute_signed_entity](https://github.com/input-output-hk/mithril/compare/main...ensemble/1925/signer_self_compute_signed_entity) branch and a PR will be created shortly
  * [Feat: sign protocol parameters and epoch in certificate #1954](https://github.com/input-output-hk/mithril/pull/1954): the PR has been reviewed and is ready to be merged
  * [Breaking change in crane fails Hydra CI #1928](https://github.com/input-output-hk/mithril/issues/1928): the PR [crane fix #1959](https://github.com/input-output-hk/mithril/pull/1959) is pending review and will be merged shortly
  * Additionally, we have made sure that no test SPO needed to have their KES keys rotated

## 2024-09-26

* Today, the team worked on these issues:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have kept monitoring the adoption of the new signer version which is currently `45%` of stake
  * [Aggregator advertises constant signing configurations for an epoch #1924](https://github.com/input-output-hk/mithril/issues/1924): we have kept pairing on the issue. The developments have been pushed to the [ensemble/1924/store-signing-config](https://github.com/input-output-hk/mithril/compare/main...ensemble/1924/store-signing-config) branch. A new PR will be created shortly
  * [Signer computes what to sign on its own #1925](https://github.com/input-output-hk/mithril/issues/1925)]: we have kept working on the issue. The developments have been pushed to the [ensemble/1925/signer_self_compute_signed_entity](https://github.com/input-output-hk/mithril/compare/main...ensemble/1925/signer_self_compute_signed_entity) branch and a PR will be created shortly
  * [Feat: sign protocol parameters and epoch in certificate #1954](https://github.com/input-output-hk/mithril/pull/1954): the PR is pending review and will be merged shortly
  * [Breaking change in crane fails Hydra CI #1928](https://github.com/input-output-hk/mithril/issues/1928): we have worked on the issue and the PR [crane fix #1959](https://github.com/input-output-hk/mithril/pull/1959) has been created and is pending review. It will be merged shortly. Also the PR [Fix: hydra CI error when allow lint attribute specifies a reason #1960](https://github.com/input-output-hk/mithril/pull/1960) has been created, reviewed and merged
  * [Make epoch non optional in RegisterSignerMessage #1956](https://github.com/input-output-hk/mithril/issues/1956): the issue has been created and groomed
  * [Remove network field from CardanoDbBeacon #1957](https://github.com/input-output-hk/mithril/issues/1957): the issue has been created and groomed
  * [Remove beacon field in certificate #1958](https://github.com/input-output-hk/mithril/issues/1958): the issue has been created and groomed

## 2024-09-25

* Today, we have worked on these topics:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have kept monitoring the adoption of the new signer version and created the PR [Docs: dev blog posts for 2437 distribution #1953](https://github.com/input-output-hk/mithril/pull/1953) which has been reviewed and merged
  * [Aggregator advertises constant signing configurations for an epoch #1924](https://github.com/input-output-hk/mithril/issues/1924): we have kept pairing on the issue. A new PR will be created shortly
  * [Signer computes what to sign on its own #1925](https://github.com/input-output-hk/mithril/issues/1925)]: we have kept working on the issue. The developments have been pushed to the [ensemble/1925/signer_self_compute_signed_entity](https://github.com/input-output-hk/mithril/compare/main...ensemble/1925/signer_self_compute_signed_entity) branch
  * [Refactor signable builder services to compute full protocol message in signer/aggregator #1941](https://github.com/input-output-hk/mithril/issues/1941): the PR [Refactor: signable builder services compute full protocol message #1942](https://github.com/input-output-hk/mithril/pull/1942) has been merged. The issue is closed
  * [Feat: sign protocol parameters in Genesis certificate #1950](https://github.com/input-output-hk/mithril/pull/1950): the PR has been reviewed and merged
  * We have also presented updates of the Mithril protocol during the monthly review 

## 2024-09-24

* The team worked on these topics:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have activated a new pace of signatures on the `pre-release-preview` network. We have also kept monitoring the adoption of the new signer version
  * [Aggregator advertises constant signing configurations for an epoch #1924](https://github.com/input-output-hk/mithril/issues/1924): we have kept pairing on the issue. The refactoring PR [Standardize epoch settings naming #1949](https://github.com/input-output-hk/mithril/pull/1949) has been reviewed and merged
  * [Signer computes what to sign on its own #1925](https://github.com/input-output-hk/mithril/issues/1925)]: we have kept working on the issue. The developments have been pushed to the [ensemble/1925/signer_self_compute_signed_entity](https://github.com/input-output-hk/mithril/compare/main...ensemble/1925/signer_self_compute_signed_entity) branch
  * [Refactor signable builder services to compute full protocol message in signer/aggregator #1941](https://github.com/input-output-hk/mithril/issues/1941): the PR [Refactor: signable builder services compute full protocol message #1942](https://github.com/input-output-hk/mithril/pull/1942) has been reviewed and is ready to be merged
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): the PR [Feat: create new 'Pythagoras' Mithril era #1948](https://github.com/input-output-hk/mithril/pull/1948) has been reviewed and merged
  * [Feat: sign protocol parameters in Genesis certificate #1950](https://github.com/input-output-hk/mithril/pull/1950): the PR has been reviewed and merged
  * We have also prepared the demo path for the monthly review
  *  Additionally, we have held our weekly Office Hours meeting on Discord 

## 2024-09-23

* The team worked on these issues:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have released the ditribution [`2437.1`](https://github.com/input-output-hk/mithril/releases/tag/2437.1) :rocket:. We will monitoring the network and we will activate the Cardano transactions signature once enough signer run the latest version of the node
  * [Aggregator advertises constant signing configurations for an epoch #1924](https://github.com/input-output-hk/mithril/issues/1924): we have started pairing on the issue and the developments have been pushed to the [ensemble/1924/store-ctx-signing-config-in-epoch-settings](https://github.com/input-output-hk/mithril/compare/main...ensemble/1924/store-ctx-signing-config-in-epoch-settings) branch. We have also created the refactoring PR [Standardize epoch settings naming #1949](https://github.com/input-output-hk/mithril/pull/1949) which is pending review and will be merged shortly
  * [Signer computes what to sign on its own #1925](https://github.com/input-output-hk/mithril/issues/1925)]: we have started working on the issue. A draft PR will be created shortly
  * [Refactor signable builder services to compute full protocol message in signer/aggregator #1941](https://github.com/input-output-hk/mithril/issues/1941): the PR [Refactor: signable builder services compute full protocol message #1942](https://github.com/input-output-hk/mithril/pull/1942) is pending review and will be merged shortly
  * [Prepare new Pythagoras Mithril era #1946](https://github.com/input-output-hk/mithril/issues/1946): the issue has been created and groomed. A first PR [Feat: create new 'Pythagoras' Mithril era #1948](https://github.com/input-output-hk/mithril/pull/1948) has been created and is pending review. It will be merged shortly. We will resume working on the issue
  * [Refactor Certifier service to sign and send signatures in signer #1945](https://github.com/input-output-hk/mithril/issues/1945): we have created and groomed the issue
  * [Make Cardano transactions stable in client #1952](https://github.com/input-output-hk/mithril/issues/1952): we have created and groomed the issue 
  * [Release 2440 distribution #1943](https://github.com/input-output-hk/mithril/issues/1943): we have created and groomed the issue 

## 2024-09-20

* We have worked on these subjects:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have kept monitoring the network and expect to release the `2437` distribution early next week
  * [Retrieve custom signing configurations with epoch settings in signer #1923](https://github.com/input-output-hk/mithril/issues/1923): the PR [Retrieve custom signing configuration with epoch settings in Signer #1939](https://github.com/input-output-hk/mithril/pull/1939) has been reviewed and merged. The issue is closed
  * [Enhance mithril-common logging #1940](https://github.com/input-output-hk/mithril/pull/1940): the PR has been created, reviewed and merged
  * [Aggregator advertises constant signing configurations for an epoch #1924](https://github.com/input-output-hk/mithril/issues/1924): we have started pairing on the issue and the developments have been pushed to the [ensemble/1924/store-ctx-signing-config-in-epoch-settings](https://github.com/input-output-hk/mithril/compare/main...ensemble/1924/store-ctx-signing-config-in-epoch-settings) branch
  * [Signer computes what to sign on its own #1925](https://github.com/input-output-hk/mithril/issues/1925)]: we have started working on the issue. A draft PR will be created shortly
  * [Refactor signable builder services to compute full protocol message in signer/aggregator #1941](https://github.com/input-output-hk/mithril/issues/1941): the issue has been created and groomed. the draft PR [Refactor: signable builder services compute full protocol message #1942](https://github.com/input-output-hk/mithril/pull/1942) has been created
  * We have also made sure that no test SPO needed to have their KES keys rotated

## 2024-09-19

* We have worked on these subjects:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): the new [`2437.1-pre`](https://github.com/input-output-hk/mithril/releases/tag/2437.1-pre) pre-release distribution has been created and deployed on the `pre-release-preview` network. We will keep monitoring the network and expect to release the `2437` distribution early next week
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): the PR [Aggregator single signatures buffer #1934](https://github.com/input-output-hk/mithril/pull/1934) has been reviewed and merged. The issue is closed
  * [Refactor state machine of the signer #1922](https://github.com/input-output-hk/mithril/issues/1922): the PR [refactor signer state machine #1931](https://github.com/input-output-hk/mithril/pull/1931) has been merged. The issue is closed
  * [Retrieve custom signing configurations with epoch settings in signer #1923](https://github.com/input-output-hk/mithril/issues/1923): the PR [Retrieve custom signing configuration with epoch settings in Signer #1939](https://github.com/input-output-hk/mithril/pull/1939) has been created and reviewed. Some modifications are being implemented before we can merged the PR
  * We have also worked on preparing the sprint planning for the next iteration

## 2024-09-18

* Today, we have worked on these issues:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have kept investigating the problem we have with the signature of the Cardano transactions in `pre-release-preview`. We have analyzed the logs and database extracts received from some SPOs and we have identified the origin of the problem. A detailed explanation is available at https://github.com/input-output-hk/mithril/issues/1938#issuecomment-2358850467. The fix PR [Fix: data inconsistency in Cardano transactions stores #1936](https://github.com/input-output-hk/mithril/pull/1936) has been reviewed and merged. We will create new pre-release `2437.1-pre` shipping the fix tomorrow
  * [Cardano transactions certification stopped in pre-release-preview #1938](https://github.com/input-output-hk/mithril/issues/1938): the fix PR [Fix: data inconsistency in Cardano transactions stores #1936](https://github.com/input-output-hk/mithril/pull/1936) has been reviewed and merged. The issue is closed
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): the PR [Aggregator single signatures buffer #1934](https://github.com/input-output-hk/mithril/pull/1934) has been updated with latest modification following the review. It will be merged shortly
  * [Refactor state machine of the signer #1922](https://github.com/input-output-hk/mithril/issues/1922): the PR [refactor signer state machine #1931](https://github.com/input-output-hk/mithril/pull/1931) is ready to be merged
  * [Retrieve custom signing configurations with epoch settings in signer #1923](https://github.com/input-output-hk/mithril/issues/1923): we have kept working on the issue and the developments have been pushed to the [ensemble/1923/retrieve-custom-signing-config-with-epoch-settings](https://github.com/input-output-hk/mithril/compare/main...ensemble/1923/retrieve-custom-signing-config-with-epoch-settings) branch. A new PR will be created shortly

## 2024-09-17

* We have worked on these topics:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have kept investigating the problem we have with the signature of the Cardano transactions in `pre-release-preview`. We have noticed in some SPOs database that there exists a discrepancy in the block range root computation. We will try to understand under which circumstances this can happen and create a fix
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): the PR [Aggregator single signatures buffer #1934](https://github.com/input-output-hk/mithril/pull/1934) has been reviewed. The implementation was lacking some support for authenticated messages that come from a trusted source. We have re-designed the part which was the source of the problem and some modifications have been applied to the PR. It will be reviewed shortly
  * [Refactor state machine of the signer #1922](https://github.com/input-output-hk/mithril/issues/1922): the PR [refactor signer state machine #1931](https://github.com/input-output-hk/mithril/pull/1931) has been reviewed and validated. It will be merged shortly
  * [Retrieve custom signing configurations with epoch settings in signer #1923](https://github.com/input-output-hk/mithril/issues/1923): we have started working on the issue and we will create a PR shortly

## 2024-09-16

* Today, the team worked on:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have kept investigating the Cardano transactions not being consistently signed in the `pre-release-preview` network. We have not identified yet the source of the problem. We will keep investigating tomorrow and evaluate if we need to create a new pre-release to fix the problem
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): the PR [Aggregator single signatures buffer #1934](https://github.com/input-output-hk/mithril/pull/1934) is being reviewed and will be merged shortly
  * [Refactor state machine of the signer #1922](https://github.com/input-output-hk/mithril/issues/1922): we have kept pairing on the issue and the PR [refactor signer state machine #1931](https://github.com/input-output-hk/mithril/pull/1931) has been updated and will be reviewed shortly
  * [Test multiple signer versions in the e2e test #1935](https://github.com/input-output-hk/mithril/issues/1935): the issue has been created and groomed

## 2024-09-13

* Today, we worked on these issues:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have decided to wait until almost all the signers run a version `>0.2.170` before we can activate the certification of the Cardano stake distribution. We have also noticed that the signature of the Cardano transactions stopped working on `pre-release-preview` and we suspect that a state corruption may have happened between stable and unstable versions of the Cardano transactions. We will keep investigating and probably create a fix with a new pre-release distribution
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): the PR [Aggregator single signatures buffer #1934](https://github.com/input-output-hk/mithril/pull/1934) has been created and is pending review
  * [Refactor state machine of the signer #1922](https://github.com/input-output-hk/mithril/issues/1922): we have kept pairing on the issue and the PR [refactor signer state machine #1931](https://github.com/input-output-hk/mithril/pull/1931) has been reviewed. The PR will be merged shortly
  * [Enhance Cardano transaction prover benchmark #1933](https://github.com/input-output-hk/mithril/pull/1933): the PR has been created, reviewed and merged
  * We have also checked if some of our test SPOs needed to have their KES keys rotated: this was not needed

## 2024-09-12

* Today, we have worked on these topics:
  * [Release 2437 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have released the [`2437.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2437.0-pre) which has been deployed to the `pre-release-network`. We have noticed some problem with the signers running the previous version of the signer when we have activated the certification of the Cardano stake distribution: the signers were crashing and restarted to register to the aggregator. We have deactivated the certification until we notice enough signers run the latest version in order to minimize the crashes on the signer. We have also identified where the problem lies in the code, and it is due to some `todo!()` which was shipped with previous versions. This is not something that will happen with the Cardano transactions once activated on the `release-mainnet`: outdated signers will just log an error when they see a pending certificate for a signed entity type they don't know yet. We will keep monitoring the deployment until we are ready to create the release distribution. It is expected to be the case early next week
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): we have kept working on the issue and the developments have been pushed to the [ensemble/1900/aggregator_signatures_buffer](https://github.com/input-output-hk/mithril/compare/main...ensemble/1900/aggregator_signatures_buffer) branch. A PR will be created shortly
  * [Refactor state machine of the signer #1922](https://github.com/input-output-hk/mithril/issues/1922): we have kept pairing on the issue and the draft PR [refactor signer state machine #1931](https://github.com/input-output-hk/mithril/pull/1931) has been updated is pending review: we have dealt with some flakiness in the end to end test in the CI. The PR will be merged shortly

## 2024-09-11

* Today, the team has worked on these topics:
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): we have kept working on the issue and the developments have been pushed to the [ensemble/1900/aggregator_signatures_buffer](https://github.com/input-output-hk/mithril/compare/main...ensemble/1900/aggregator_signatures_buffer) branch. A PR will be created shortly
  * [Test Cardano transaction chain rollbacks #1840](https://github.com/input-output-hk/mithril/issues/1840): we have been able to witness a successful rollback in extreme conditions on a modified e2e test. We will work in improving the testability of the feature in a near future. The issue is closed
  * [Panic on rollback on slot number not recorded in the Cardano transactions store #1929](https://github.com/input-output-hk/mithril/issues/1929): the PR [Enhance Cardano transactions rollbacks #1917](https://github.com/input-output-hk/mithril/pull/1917) has been reviewed and merged. The issue is closed
  * [Release 2436 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have prepared the preliminary PRs [Update CHANGELOG for 2437.0 distribution release #1932](https://github.com/input-output-hk/mithril/pull/1932) and [Rotate documentation for 2437 distribution #1930](https://github.com/input-output-hk/mithril/pull/1930). We expect to create the `2437.0-pre` pre-release tomorrow
  * [Refactor state machine of the signer #1922](https://github.com/input-output-hk/mithril/issues/1922): we have kept pairing on the issue and the draft PR [refactor signer state machine #1931](https://github.com/input-output-hk/mithril/pull/1931) has been created and is pending review

## 2024-09-10

* Today, we have worked on these issues:
  * [Signer retrieves registrations with epoch settings route #1897](https://github.com/input-output-hk/mithril/issues/1897): the PR [signer retrieves registrations with epoch settings route #1913](https://github.com/input-output-hk/mithril/pull/1913) has been merged. The issue is closed
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): we have kept working on the issue and the developments have been pushed to the [ensemble/1900/aggregator_signatures_buffer](https://github.com/input-output-hk/mithril/compare/main...ensemble/1900/aggregator_signatures_buffer) branch. A PR will be created shortly
  * [Test Cardano transaction chain rollbacks #1840](https://github.com/input-output-hk/mithril/issues/1840): we have kept working on the issue and kept working on the PR [Enhance Cardano transactions rollbacks #1917](https://github.com/input-output-hk/mithril/pull/1917) which is pending review
  * [Release 2436 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we will resume working on this issue when the issue #1840 is closed
  * [Refactor state machine of the signer #1922](https://github.com/input-output-hk/mithril/issues/1922): we have paired on the issue and the developments have been pushed to the [ensemble/1922/refactor-signer-state-machine](https://github.com/input-output-hk/mithril/compare/main...ensemble/1922/refactor-signer-state-machine) branch. A PR will be created shortly
  * [Breaking change in crane fails Hydra CI #1928](https://github.com/input-output-hk/mithril/issues/1928): the issue has been created
  * We have also held our weekly Office Hours meeting in Discord

## 2024-09-09

* We have worked on the following issues:
  * [Signer retrieves registrations with epoch settings route #1897](https://github.com/input-output-hk/mithril/issues/1897): we have kept working on the issue. The PR [signer retrieves registrations with epoch settings route #1913](https://github.com/input-output-hk/mithril/pull/1913) has been reviewed and it will be merged shortly
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): we have kept working on the issue and the developments have been pushed to the [ensemble/1900/aggregator_signatures_buffer](https://github.com/input-output-hk/mithril/compare/main...ensemble/1900/aggregator_signatures_buffer) branch. A PR will be created shortly
  * [Test Cardano transaction chain rollbacks #1840](https://github.com/input-output-hk/mithril/issues/1840): we have kept working on the issue and kept working on the PR [Enhance Cardano transactions rollbacks #1917](https://github.com/input-output-hk/mithril/pull/1917) as we have noticed that some work is still needed to complete the fix
  * [Release 2436 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): the PR [Update dependencies for release 2437 #1919](https://github.com/input-output-hk/mithril/pull/1919) has been reviewed and merged. The PR [Enhance upgrade dependency runbook #1926](https://github.com/input-output-hk/mithril/pull/1926) has been created, reviewed and merged. We will keep working on this issue shortly
  * [Make Cardano transactions preloading infinite in signer #1920](https://github.com/input-output-hk/mithril/issues/1920): the PR [Feat: add infinite Cardano transactions preloader in signer #1921](https://github.com/input-output-hk/mithril/pull/1921) has been reviewed and merged. The issue is closed
  * [Refactor state machine of the signer #1922](https://github.com/input-output-hk/mithril/issues/1922): the issue has been created and groomed
  * [Retrieve custom signing configurations with epoch settings in signer #1923](https://github.com/input-output-hk/mithril/issues/1923): the issue has been created and groomed
  * [Aggregator advertises constant signing configurations for an epoch #1924](https://github.com/input-output-hk/mithril/issues/1924): the issue has been created and groomed
  * [Signer computes what to sign on its own #1925](https://github.com/input-output-hk/mithril/issues/1925): the issue has been created and groomed

## 2024-09-06

* The team has worked on these topics:
  * [Signer retrieves registrations with epoch settings route #1897](https://github.com/input-output-hk/mithril/issues/1897): we have kept working on the issue. The PR [signer retrieves registrations with epoch settings route #1913](https://github.com/input-output-hk/mithril/pull/1913) has been reviewed and is being updated. It will be merged shortly
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): we have kept working on the issue and the developments have been pushed to the [ensemble/1900/aggregator_signatures_buffer](https://github.com/input-output-hk/mithril/compare/main...ensemble/1900/aggregator_signatures_buffer) branch. A PR will be created shortly
  * [Test Cardano transaction chain rollbacks #1840](https://github.com/input-output-hk/mithril/issues/1840): we have kept working on the issue and created the PR [Enhance Cardano transactions rollbacks #1917](https://github.com/input-output-hk/mithril/pull/1917) is pending review and will be merged shortly
  * [Release 2436 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): the PR [Add a script to update all dependencies #1916](https://github.com/input-output-hk/mithril/pull/1916) has also been reviewed and merged. The PR [Update dependencies for release 2437 #1919](https://github.com/input-output-hk/mithril/pull/1919) has been created and is pending review
  * [Make Cardano transactions preloading infinite in signer #1920](https://github.com/input-output-hk/mithril/issues/1920): the issue has been created and groomed. The PR [Feat: add infinite Cardano transactions preloader in signer #1921](https://github.com/input-output-hk/mithril/pull/1921) has been created and is pending review
  * [Fix clippy warnings from Rust 1.81 #1918](https://github.com/input-output-hk/mithril/pull/1918): the PR has been created, reviewed and merged
  * We have updated the configuration of the signature of the Cardano transactions on the `testing-preview` networks to `0` blocks depth from the tip and with pace of a signature every `15` blocks
  * We have also relaunched the import of the Cardano transactions from scracth on the `dev-mainnet` network and the preloading took `~7h`
  * Finally, we have rotated the KES keys of the SPOs we operate on the `tesing-preview` and `pre-release-preview` networks

## 2024-09-05

* We have worked on these topics:
  * [Signer retrieves registrations with epoch settings route #1897](https://github.com/input-output-hk/mithril/issues/1897): we have kept working on the issue. The PR [signer retrieves registrations with epoch settings route #1913](https://github.com/input-output-hk/mithril/pull/1913) is being reviewed. It will be merged shortly
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): we have kept working on the issue and the developments have been pushed to the [ensemble/1900/aggregator_signatures_buffer](https://github.com/input-output-hk/mithril/compare/main...ensemble/1900/aggregator_signatures_buffer) branch. A PR will be created shortly
  * [Test Cardano transaction chain rollbacks #1840](https://github.com/input-output-hk/mithril/issues/1840): we have kept working on the issue and created the draft PR [Enhance Cardano transactions rollbacks #1917](https://github.com/input-output-hk/mithril/pull/1917) which embeds a fix for some edge cases detected on the rollback handling. The PR will be merged shortly 
  * [Release 2436 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we kept working on the issue and the PR [update dependencies for release 2436 #1915](https://github.com/input-output-hk/mithril/pull/1915) has been updated as there is a breaking change on nix dependencies that we use. We have also noticed some problems in the deployment scenario of the Cardano transactions certification that could create delays in signature of other data. We are investigating the problem and we will adjust the plan or propose a fix shortly. In the mean time, the distribution will probably be postponed to `2437`. The PR [Add a script to update all dependencies #1916](https://github.com/input-output-hk/mithril/pull/1916) has also been created and is pending review
  * We have also prepared the sprint planning for the next iteration

## 2024-09-04

* The team worked on these issues:
  * [Follow-up Chang hard-fork #1910](https://github.com/input-output-hk/mithril/issues/1910): the PR [Chore: post Chang hard fork cleanup #1912](https://github.com/input-output-hk/mithril/pull/1912) has been reviewed and merged. The issue is closed
  * [Signer retrieves registrations with epoch settings route #1897](https://github.com/input-output-hk/mithril/issues/1897): we have kept working on the issue. The PR [signer retrieves registrations with epoch settings route #1913](https://github.com/input-output-hk/mithril/pull/1913) is being reviewed. It will be merged shortly
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): we have kept working on the issue and the developments have been pushed to the [ensemble/1900/aggregator_signatures_buffer](https://github.com/input-output-hk/mithril/compare/main...ensemble/1900/aggregator_signatures_buffer) branch. A PR will be created shortly
  * [Seamless transition of features from unstable to stable in client WASM #1911](https://github.com/input-output-hk/mithril/issues/1911): the  PR [Refactor: seamless unstable to stable transition in WASM client #1914](https://github.com/input-output-hk/mithril/pull/1914) has been reviwed and merged. This closes the issue
  * [Test Cardano transaction chain rollbacks #1840](https://github.com/input-output-hk/mithril/issues/1840): we have resumed our work on the issue and we have decided to create some test scenario on the `devnet` in order to witness a rollback as we haven't seen any in month on the `mainnet` test networks we run. We have achieved to witness a full rollback triggered on the `devnet` and we have discovered an edge cased which is not correctly handled: if the slot number on which the rollback is done is not registered in the Cardano transactions store (this happens if no transaction were recorded on the block), this creates a panic on the aggregator/signer. We will fix the problem and keep on investigating how rollbacks operate
  * [Release 2436 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): we have started working on the issue, and the PR [update dependencies for release 2436 #1915](https://github.com/input-output-hk/mithril/pull/1915) has been created and is pending review

## 2024-09-03

* Today, we have worked on these topics:
  * [Follow-up Chang hard-fork #1910](https://github.com/input-output-hk/mithril/issues/1910): we have prepared the upgrade of the Cardano nodes to `9.1.1` with the creation of the PR [Chore: post Chang hard fork cleanup #1912](https://github.com/input-output-hk/mithril/pull/1912) which is pending review. The PR also brings some cleanup on the CI and devnet code following the `Chang` hard-fork on the `mainnet`. It will be merged shortly
  * [Signer retrieves registrations with epoch settings route #1897](https://github.com/input-output-hk/mithril/issues/1897): we have kept working on the issue. The PR [signer retrieves registrations with epoch settings route #1913](https://github.com/input-output-hk/mithril/pull/1913) has been created and is pending review. It will be merged shortly
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): we have kept working on the issue and the developments have been pushed to the [ensemble/1900/aggregator_signatures_buffer](https://github.com/input-output-hk/mithril/compare/main...ensemble/1900/aggregator_signatures_buffer) branch. A PR will be created shortly
  * [Cargo Deny complains about LGPL-3.0 licenses #1786](https://github.com/input-output-hk/mithril/issues/1786): the PR [feat: Make rug-backend optional for mithril-client crate #1884](https://github.com/input-output-hk/mithril/pull/1884) has been merged. This closes the issue
  * [Seamless transition of features from unstable to stable in client WASM #1911](https://github.com/input-output-hk/mithril/issues/1911): the issue has been created and groomed. The draft PR [Refactor: seamless unstable to stable transition in WASM client #1914](https://github.com/input-output-hk/mithril/pull/1914) has been created and is pending review. It will be merged shortly
  * [CIP-???? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): we have kept answering the comments received during the review process and we have updated the CIP accordingly. We have also attended the CIP review meeting of the week
  * Finally, we have attended the Mithril Office hours meeting on Discord

## 2024-09-02

* The team worked on these issues:
  * [Follow-up Chang hard-fork #1910](https://github.com/input-output-hk/mithril/issues/1910): the issue has been created and groomed. We have followed-up on the Chang hardfork problems with the ledger state computation: all the Cardano nodes we operate on the `mainnet` have been restarted to avoid the problem
  * [Signer retrieves registrations with epoch settings route #1897](https://github.com/input-output-hk/mithril/issues/1897): we have kept working on the issue. The developments have been pushed to the branch [ensemble/1897/signer_retrieves_registrations_with_epoch_settings_route](https://github.com/input-output-hk/mithril/compare/main...ensemble/1897/signer_retrieves_registrations_with_epoch_settings_route). A new PR will be created shortly
  * [Add message signed in signature HTTP messages #1899](https://github.com/input-output-hk/mithril/issues/1899): the PR [Optional signed message in registered signatures #1909](https://github.com/input-output-hk/mithril/pull/1909) has been reviewed and merged. The issue is closed
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): we have started working on the issue and the developments have been pushed to the [ensemble/1900/aggregator_signatures_buffer](https://github.com/input-output-hk/mithril/compare/main...ensemble/1900/aggregator_signatures_buffer) branch. A PR will be created shortly
  * [Cargo Deny complains about LGPL-3.0 licenses #1786](https://github.com/input-output-hk/mithril/issues/1786): the PR [feat: Make rug-backend optional for mithril-client crate #1884](https://github.com/input-output-hk/mithril/pull/1884) will be merged once the commits are signed
  * [CIP-???? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): we have kept answering the comments received during the review process and we have updated the CIP accordingly

# August 2024

## 2024-08-30

* We have worked on the following issues:
  * [Signer retrieves registrations with epoch settings route #1897](https://github.com/input-output-hk/mithril/issues/1897): we have kept working on the issue. The developments have been pushed to the branch [ensemble/1897/signer_retrieves_registrations_with_epoch_settings_route](https://github.com/input-output-hk/mithril/compare/main...ensemble/1897/signer_retrieves_registrations_with_epoch_settings_route). A new PR will be created shortly
  * [Add message signed in signature HTTP messages #1899](https://github.com/input-output-hk/mithril/issues/1899): the PR [Optional signed message in registered signatures #1909](https://github.com/input-output-hk/mithril/pull/1909) has been created and is pending review. It will be merged shortly
  * [Cargo Deny complains about LGPL-3.0 licenses #1786](https://github.com/input-output-hk/mithril/issues/1786): we have reviewed the PR [feat: Make rug-backend optional for mithril-client crate #1884](https://github.com/input-output-hk/mithril/pull/1884). It will be merged shortly
  * [CIP-???? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): we have kept answering the comments received during the review process and we will keep updating the CIP shortly
  * We have also scaffold a repository for the Mithril technical working group: https://github.com/cardano-scaling/wg-mithril
  * Finally, we have check that no test SPOs needed to have their KES keys rotated

## 2024-08-29

* Today, the team worked on the following issues:
  * [Optimize memory usage of signer for Cardano transactions #1903](https://github.com/input-output-hk/mithril/issues/1903): the PR [Optimize memory usage of signer for Cardano transactions #1904](https://github.com/input-output-hk/mithril/pull/1904) has been reviewed and merged. Als the PR [docs: update signer footprint in SPO setup guide #1907](https://github.com/input-output-hk/mithril/pull/1907) has been created, reviewed and merged. The issue is closed
  * [Signer retrieves registrations with epoch settings route #1897](https://github.com/input-output-hk/mithril/issues/1897): we have kept working on the issue. The developments have been pushed to the branch [ensemble/1897/signer_retrieves_registrations_with_epoch_settings_route](https://github.com/input-output-hk/mithril/compare/main...ensemble/1897/signer_retrieves_registrations_with_epoch_settings_route). A new PR will be created shortly
  * [Aggregator exposes Cardano transactions signing configuration #1898](https://github.com/input-output-hk/mithril/issues/1898): the PR [Add Cardano transactions signing configuration in Aggregator '/' route #1905](https://github.com/input-output-hk/mithril/pull/1905) has been created, reviewed and merged. The issue is closed
  * [Reorganize signer dependencies #1906](https://github.com/input-output-hk/mithril/issues/1906): the issue has been created and groomed. We have created, reviewed and merged the PR [Reorganize signer dependencies #1908](https://github.com/input-output-hk/mithril/pull/1908). The issue is closed
  * [Add message signed in signature HTTP messages #1899](https://github.com/input-output-hk/mithril/issues/1899): we have started working on the issue. A PR will be created shortly
  * [Cargo Deny complains about LGPL-3.0 licenses #1786](https://github.com/input-output-hk/mithril/issues/1786): we have reviewed the PR [feat: Make rug-backend optional for mithril-client crate #1884](https://github.com/input-output-hk/mithril/pull/1884). It will be merged shortly
  * [CIP-???? | Decentralized Message Queue #876](https://github.com/cardano-foundation/CIPs/pull/876): we have kept answering the comments received during the review process and we will keep updating the CIP shortly

## 2024-08-28

* Today, we have worked on the following topics:
  * [Mithril signature diffusion with Cardano network layer PoC #1837](https://github.com/input-output-hk/mithril/issues/1837): the draft prototype PR [POC - Mithril signature diffusion with a "fake Cardano network layer" #1902](https://github.com/input-output-hk/mithril/pull/1902) has been reviewed. The issue is closed
  * [Optimize memory usage of signer for Cardano transactions #1903](https://github.com/input-output-hk/mithril/issues/1903): the PR [Optimize memory usage of signer for Cardano transactions #1904](https://github.com/input-output-hk/mithril/pull/1904) has been reviewed and it will be merged shortly
  * [Signer retrieves registrations with epoch settings route #1897](https://github.com/input-output-hk/mithril/issues/1897): we have kept working on the issue. A new PR will be created shortly
  * [Aggregator exposes Cardano transactions signing configuration #1898](https://github.com/input-output-hk/mithril/issues/1898): we have kept working on the issue. The developments have been pushed to the [djo/1898/aggregator_root_route-cardano_transactions_signing_config](https://github.com/input-output-hk/mithril/compare/main...djo/1898/aggregator_root_route-cardano_transactions_signing_config) branch. A PR will be created shortly
  * Finally, we have held our Monthly Review meeting

## 2024-08-27

* We have worked on the following issues:
  * [Mithril signature diffusion with Cardano network layer PoC #1837](https://github.com/input-output-hk/mithril/issues/1837): the draft prototype PR [POC - Mithril signature diffusion with a "fake Cardano network layer" #1902](https://github.com/input-output-hk/mithril/pull/1902) has been created and is pending review
  * [Optimize memory usage of signer for Cardano transactions #1903](https://github.com/input-output-hk/mithril/issues/1903): the issue has been created and groomed. We have also created the draft PR [Optimize memory usage of signer for Cardano transactions #1904](https://github.com/input-output-hk/mithril/pull/1904) which is pending review
  * [Signer retrieves registrations with epoch settings route #1897](https://github.com/input-output-hk/mithril/issues/1897): we have kept working on the issue. A new PR will be created shortly
  * [Aggregator exposes Cardano transactions signing configuration #1898](https://github.com/input-output-hk/mithril/issues/1898): we have started to work on the issue. A new PR will be created shortly
  * Finally, we have held our weekly Office Hours meeting on Discord

## 2024-08-26

* Today, the team has worked on the following issues:
  * [Mithril signature diffusion with Cardano network layer PoC #1837](https://github.com/input-output-hk/mithril/issues/1837): we have kept working on the implementation of the fake cardano network layer and developments have been pushed to the [djo/1837/POC/multisig_diffusion_network_layer](https://github.com/input-output-hk/mithril/compare/main...djo/1837/POC/multisig_diffusion_network_layer) branch
  * [Cardano stake distribution is not signed on the correct epoch #1895](https://github.com/input-output-hk/mithril/issues/1895): the PR [Fix: Cardano stake distribution certification epoch discrepancy #1896](https://github.com/input-output-hk/mithril/pull/1896) has been reviewed and merged, which closes the issue
  * [Signer retrieves registrations with epoch settings route #1897](https://github.com/input-output-hk/mithril/issues/1897): we have created and groomed the issue. We have also started working on the issue
  * [Aggregator exposes Cardano transactions signing configuration #1898](https://github.com/input-output-hk/mithril/issues/1898): the issue has been created and groomed
  * [Add message signed in signature HTTP messages #1899](https://github.com/input-output-hk/mithril/issues/1899): the issue has been created and groomed
  * [Aggregator buffers signatures for unknown open message #1900](https://github.com/input-output-hk/mithril/issues/1900): the issue has been created and groomed
  * [Release 2436 distribution #1901](https://github.com/input-output-hk/mithril/issues/1901): the issue has been created and groomed 
  * We have also worked on preparing the demo for the next monthly review meeting
  * Finally, we have experimented on different strategies to minimize the memory usage of the signer when signing the Cardano transactions

## 2024-08-23

* Today, we have worked on the following topics:
  * [Mithril signature diffusion with Cardano network layer PoC #1837](https://github.com/input-output-hk/mithril/issues/1837): we have kept working on the implementation of the fake cardano network layer and developments will be pushed to a new branch shortly
  * [Create repository dependencies upgrade runbook #1813](https://github.com/input-output-hk/mithril/issues/1813): the PR [Create repository dependencies upgrade runbook #1893](https://github.com/input-output-hk/mithril/pull/1893) has been merged. The issue is closed
  * [feat: support file:// URLs for snapshot locations #1885](https://github.com/input-output-hk/mithril/pull/1885): the PR has been reviewed and merged
  * [Cardano stake distribution is not signed on the correct epoch #1895](https://github.com/input-output-hk/mithril/issues/1895): the bug issue has been created and the PR [Fix: Cardano stake distribution certification epoch discrepancy #1896](https://github.com/input-output-hk/mithril/pull/1896) has been created and is pending review. It will be merged shortly
  * We have also worked on preparing the demo for the next monthly review meeting
  * Finally, we have checked if some test SPOs needed their KES keys to be rotated, which was not the case

## 2024-08-22

* We have worked on the following topics:
  * [Mithril signature diffusion with Cardano network layer PoC #1837](https://github.com/input-output-hk/mithril/issues/1837): we are working on the implementation of the fake cardano network layer and developments will be pushed to a new branch shortly
  * [Future proof options for mithril client #1878](https://github.com/input-output-hk/mithril/issues/1878): the PR [Add support for custom HTTP Headers in Mithril client WASM library #1890](https://github.com/input-output-hk/mithril/pull/1890) has been reviewed and merged. The issue is closed
  * [Document Cardano Stake Distribution #1844](https://github.com/input-output-hk/mithril/issues/1844): the issue is closed
  * [Create repository dependencies upgrade runbook #1813](https://github.com/input-output-hk/mithril/issues/1813): the PR [Create repository dependencies upgrade runbook #1893](https://github.com/input-output-hk/mithril/pull/1893) has been reviewed and will be merged shortly
  * [fix: macOS e2e local tests fails on M3 silicon processors #1767](https://github.com/input-output-hk/mithril/pull/1767): the PR has been reviewed and merged
  * We have also prepared the sprint planning for the next iteration

## 2024-08-21

* Today, the team has worked on these topics:
  * [Mithril signature diffusion with Cardano network layer PoC #1837](https://github.com/input-output-hk/mithril/issues/1837): we've continued to work on the issue.
  * [Future proof options for mithril client #1878](https://github.com/input-output-hk/mithril/issues/1878): the PR [Add support for custom HTTP Headers in Mithril client WASM library #1890](https://github.com/input-output-hk/mithril/pull/1890) has been reviewed. It will be merged soon.
  * [Document Cardano Stake Distribution #1844](https://github.com/input-output-hk/mithril/issues/1844): 
    * The PR [Add missing Cardano stake distribution example in developer documentation #1891](https://github.com/input-output-hk/mithril/pull/1891) has been reviewed and merged.  The issue will be closed when the blog post will be published.
    * The draft PR [Create dev blog post for certification of Cardano stake distribution #1892](https://github.com/input-output-hk/mithril/pull/1892) has been created.
  * [Create repository dependencies upgrade runbook #1813](https://github.com/input-output-hk/mithril/issues/1813): the PR [Create repository dependencies upgrade runbook #1893](https://github.com/input-output-hk/mithril/pull/1893) has been created and is ready for review.

## 2024-08-20

* The team worked on these issues today:
  * [Mithril signature diffusion with Cardano network layer PoC #1837](https://github.com/input-output-hk/mithril/issues/1837): we've continued to work on the issue.
  * [Future proof options for mithril client #1878](https://github.com/input-output-hk/mithril/issues/1878): the PR [Add support for custom HTTP Headers in Mithril client WASM library #1890](https://github.com/input-output-hk/mithril/pull/1890) has been created and is ready for review.
  * [Document Cardano Stake Distribution #1844](https://github.com/input-output-hk/mithril/issues/1844): the PR [Add missing Cardano stake distribution example in developer documentation #1891](https://github.com/input-output-hk/mithril/pull/1891) has been created and is ready for review.

## 2024-08-19

* Today, we have worked on these topics:
  * [Mithril signature diffusion with Cardano network layer PoC #1837](https://github.com/input-output-hk/mithril/issues/1837): we have started working on the issue.
  * [Future proof options for mithril client #1878](https://github.com/input-output-hk/mithril/issues/1878): we keep working on the issue, and the developments have been pushed to the [dlachaume/1878/mithril-client-future-proof-options](https://github.com/input-output-hk/mithril/tree/dlachaume/1878/mithril-client-future-proof-options) branch.
  * [Document Cardano Stake Distribution #1844](https://github.com/input-output-hk/mithril/issues/1844): the PR [Document Cardano Stake Distribution #1889](https://github.com/input-output-hk/mithril/pull/1889) has been reviewed and merged. The issue will be closed when the blog post will be published.

## 2024-08-16

* The team worked on these issues today:
  * [Future proof options for mithril client #1878](https://github.com/input-output-hk/mithril/issues/1878): we have started working on the issue, and the developments have been pushed to the [dlachaume/1878/mithril-client-future-proof-options](https://github.com/input-output-hk/mithril/tree/dlachaume/1878/mithril-client-future-proof-options) branch.
  * [Document Cardano Stake Distribution #1844](https://github.com/input-output-hk/mithril/issues/1844): the PR [Document Cardano Stake Distribution #1889](https://github.com/input-output-hk/mithril/pull/1889) is pending review.

## 2024-08-14

* We have worked on these topics today:
  * [Implement Cardano Stake Distribution in WASM client #1881](https://github.com/input-output-hk/mithril/issues/1881): the PR [Implement Cardano stake distribution in mithril-client WASM #1887](https://github.com/input-output-hk/mithril/pull/1887) has been reviewed and merged. The issue is closed.
  * [Update explorer for Cardano Stake Distribution #1843](https://github.com/input-output-hk/mithril/issues/1843): the PR [Add new tab Cardano Stake Distribution in the explorer #1888](https://github.com/input-output-hk/mithril/pull/1888) has been reviewed and merged. The issue is closed.
  * [Document Cardano Stake Distribution #1844](https://github.com/input-output-hk/mithril/issues/1844): the PR [Document Cardano Stake Distribution #1889](https://github.com/input-output-hk/mithril/pull/1889) has been created and is ready for review.

## 2024-08-13

* Today, the team worked on these issues:
  * [Implement Cardano Stake Distribution in WASM client #1881](https://github.com/input-output-hk/mithril/issues/1881): the PR [Implement Cardano stake distribution in mithril-client WASM #1887](https://github.com/input-output-hk/mithril/pull/1887) is pending review.
  * [Update explorer for Cardano Stake Distribution #1843](https://github.com/input-output-hk/mithril/issues/1843): the PR [Add new tab Cardano Stake Distribution in the explorer #1888](https://github.com/input-output-hk/mithril/pull/1888) has been created and is ready for review.

## 2024-08-12

* Today we have worked on these topics:
  * [Implement Cardano Stake Distribution in client CLI #1880](https://github.com/input-output-hk/mithril/issues/1880): the PR [Implement Cardano stake distribution commands in mithril-client CLI #1883](https://github.com/input-output-hk/mithril/pull/1883) has been updated, reviewed and merged. The issue is closed.
  * [Implement Cardano Stake Distribution in WASM client #1881](https://github.com/input-output-hk/mithril/issues/1881): the PR [Implement Cardano stake distribution in mithril-client WASM #1887](https://github.com/input-output-hk/mithril/pull/1887) has been created updated and is ready for review.

## 2024-08-09

* The team worked on these issues today:
  * [Implement Cardano Stake Distribution in WASM client #1881](https://github.com/input-output-hk/mithril/issues/1881): the draft PR [Implement Cardano stake distribution in mithril-client WASM #1887](https://github.com/input-output-hk/mithril/pull/1887) has been created to verify the Mithril Client multi-platform test with the new features. The work is still in progress.
  * [Implement Cardano Stake Distribution in client CLI #1880](https://github.com/input-output-hk/mithril/issues/1880): the PR [Implement Cardano stake distribution commands in mithril-client CLI #1883](https://github.com/input-output-hk/mithril/pull/1883) is pending review.

## 2024-08-08

* We have worked on these topics:
  * [Implement Cardano Stake Distribution in client CLI #1880](https://github.com/input-output-hk/mithril/issues/1880): the PR [Implement Cardano stake distribution commands in mithril-client CLI #1883](https://github.com/input-output-hk/mithril/pull/1883) has been created and is pending review.
  * [Implement Cardano Stake Distribution in WASM client #1881](https://github.com/input-output-hk/mithril/issues/1881): we have started working on the issue, and the developments have been pushed to the [dlachaume/1881/implement-cardano-stake-distribution-in-client-wasm](https://github.com/input-output-hk/mithril/tree/dlachaume/1881/implement-cardano-stake-distribution-in-client-wasm) branch.

## 2024-08-07

* Today, we have worked on these issues:
  * [Implement Cardano Stake Distribution in client library #1842](https://github.com/input-output-hk/mithril/issues/1842): the PR [Implement Cardano stake distribution in mithril-client library #1882](https://github.com/input-output-hk/mithril/pull/1882) has been merged. The issue is closed
  * [Implement Cardano Stake Distribution in client CLI #1880](https://github.com/input-output-hk/mithril/issues/1880): we have started working on the issue, and the developments have been pushed to the [dlachaume/1880/implement-cardano-stake-distribution-in-client-cli](https://github.com/input-output-hk/mithril/tree/dlachaume/1880/implement-cardano-stake-distribution-in-client-cli) branch.

## 2024-08-06

* Today, the team has worked on these topics:
  * [Implement Cardano Stake Distribution in client library #1842](https://github.com/input-output-hk/mithril/issues/1842): the PR [Implement Cardano stake distribution in mithril-client library #1882](https://github.com/input-output-hk/mithril/pull/1882) has been created and reviewed. It will be merged soon
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): the buffer PR on the Cardano Scaling CIPs fork [Draft Cardano Decentralized Message Queue CIP #1](https://github.com/cardano-scaling/CIPs/pull/1) has been updated following the review comments. The draft CIP PR has been created on the CIPs repository [CIP-???? | Decentralized Message Queue](https://github.com/cardano-foundation/CIPs/pull/876). The issue is closed

## 2024-08-05

* Today we have worked on these topics:
  * [Test Cardano transaction chain rollbacks #184](https://github.com/input-output-hk/mithril/issues/1840): We have kept monitoring the rollbacks, but we did not record one yet. We will try to make modifications on the pre-loader to import transactions along the way in a test branch and see if we notice some rollbacks
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): the buffer PR on the Cardano Scaling CIPs fork [Draft Cardano Decentralized Message Queue CIP #1](https://github.com/cardano-scaling/CIPs/pull/1) is being reviewed. We will update it following some review comments. It will be converted as a PR on the CIP repository shortly
  * [Implement routes for Cardano Stake Distribution in aggregator REST API #1841](https://github.com/input-output-hk/mithril/issues/1841): the PR [Implement Cardano stake distribution HTTP routes #1872](https://github.com/input-output-hk/mithril/pull/1872) has been updated, reviewed and merged. The issue is closed
  * [Future proof options for mithril client #1878](https://github.com/input-output-hk/mithril/issues/1878): the issue has been created and groomed
  * We have also kept prototyping new Merkle tree data stores backends to minimize the memory usage on the SPO infrastructure

## 2024-08-02

* The team worked on these issues today:
  * [Test Cardano transaction chain rollbacks #184](https://github.com/input-output-hk/mithril/issues/1840): We have kept monitoring if a roll backward is recorded. If we don't see one, we will probably have to make modification on the pre-loader to import transactions along the way
  * [dev-mainnet not signing Cardano transaction after full import #1875](https://github.com/input-output-hk/mithril/issues/1875): the `dev-mainnet` has resumed producing certificates for the Cardano transaction consistently. We have also upgraded the `dev-mainnet` and `testing-mainnet` to Cardano node `9.1.0`
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have created a buffer PR on the Cardano Scaling CIPs fork [Draft Cardano Decentralized Message Queue CIP #1](https://github.com/cardano-scaling/CIPs/pull/1)
  * [Implement routes for Cardano Stake Distribution in aggregator REST API #1841](https://github.com/input-output-hk/mithril/issues/1841): the PR [Implement Cardano stake distribution HTTP routes #1872](https://github.com/input-output-hk/mithril/pull/1872) has been updated and will be ready for final review shortly
  * We have also started prototyping new Merkle tree data stores backends to minimize the memory usage on the SPO infrastructure
  * Finally, we have checked that none of our test SPOs needed their KES keys to be rotated

## 2024-08-01

* We have worked on these topics today:
  * [Test Cardano transaction chain rollbacks #184](https://github.com/input-output-hk/mithril/issues/1840): the issue was blocked by issue #1875 which has been fixed. We have reset the `dev-mainnet` networks stores for the Cardano transactions. We'll keep monitoring if a roll back is recorded on the Mithril importers
  * [dev-mainnet not signing Cardano transaction after full import #1875](https://github.com/input-output-hk/mithril/issues/1875): the PR [Fix: ChainReaderBlockStreamer skips RollForward blocks at the tip #1877](https://github.com/input-output-hk/mithril/pull/1877) has been created, reviewed and merged
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we are creating a new buffer PR on the Cardano Scaling repository on which we will ask for a first round of review from the contributors before we move forward to the CIPs repository PR creation
  * [Implement routes for Cardano Stake Distribution in aggregator REST API #1841](https://github.com/input-output-hk/mithril/issues/1841): the PR [Implement Cardano stake distribution HTTP routes #1872](https://github.com/input-output-hk/mithril/pull/1872) has updated and will be ready for final review shortly
  * [Add a trend line showing long-term evolution of Cardano DB restorations #1876](https://github.com/input-output-hk/mithril/issues/1876): the issue has been created and fixed. It is now closed

# July 2024

## 2024-07-31

* We have worked on these issues:
  * [Benchmark signer footprint on SPO infrastructure #1826](https://github.com/input-output-hk/mithril/issues/1826): the PR [Monitor Mithril nodes footprint](https://github.com/input-output-hk/mithril/pull/1871) and the PR [Update Mithril signer footprint with Cardano transactions #1874](https://github.com/input-output-hk/mithril/pull/1874) have been reviewed and merged. This closes the issue
  * [Test Cardano transaction chain rollbacks #184](https://github.com/input-output-hk/mithril/issues/1840): we are still trying to witness a rollback recorded by the Chain Reader. In the mean time, we have discovered a bug which occurs when the depth from the tip of the chain is `0` (see issue #1875). We will work on a fix shortly and keep trying to observe a rollback
  * [dev-mainnet not signing Cardano transaction after full import #1875](https://github.com/input-output-hk/mithril/issues/1875): the bug issue has been created and we have investigated the source of the problem. We will create a fix PR shortly
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we are creating a new buffer PR on the Mithril repository on which we will ask for a first round of review from the contributors before we move forward to the CIPs repository PR creation
  * [Make SignedEntityType in RegisterSignatureMessage non optional #1863](https://github.com/input-output-hk/mithril/issues/1863): the PR [Make signed_entity_type non optional in RegisterSignatureMessage #1870](https://github.com/input-output-hk/mithril/pull/1870) has been merged, the issue is closed
  * [Implement routes for Cardano Stake Distribution in aggregator REST API #1841](https://github.com/input-output-hk/mithril/issues/1841): the PR [Implement Cardano stake distribution HTTP routes #1872](https://github.com/input-output-hk/mithril/pull/1872) has been created and is pending review. It will be merged shortly
  * [Duplicate page on /index.html of website #1867](https://github.com/input-output-hk/mithril/issues/1867): the PR [Add a redirection on index.html to clean url #1869](https://github.com/input-output-hk/mithril/pull/1869) has been reviewed and merged. The issue is closed

## 2024-07-30

* Today, the team has worked on these topics:
  * [Release 2430 distribution #1830](https://github.com/input-output-hk/mithril/issues/1830): we have released the [2430.0](https://github.com/input-output-hk/mithril/releases/tag/2430.0) distribution which has been deployed on the `release-mainnet` and `release-preprod` networks. The Cardano transaction certification has been activated on the `release-preprod` network and has started to produce its first certificates for this type of data. The issue is closed
  * [Benchmark signer footprint on SPO infrastructure #1826](https://github.com/input-output-hk/mithril/issues/1826): we have kept working on the issue and the PR [Monitor Mithril nodes footprint](https://github.com/input-output-hk/mithril/pull/1871) has been created and is pending review. It will be merged shortly
  * [Test Cardano transaction chain rollbacks #184](https://github.com/input-output-hk/mithril/issues/1840): we have hard times witnessing a rollback which is probably due to the fact that we don't constantly scan the chain: the few rollbacks on the Cardano chain are 1 block long so this is transparent for the Mithirl nodes. We will try another attempt shortly
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the draft branch on a fork [jpraynaud:CIPs:cip-decentralized-message-queue](https://github.com/cardano-foundation/CIPs/compare/master...jpraynaud:CIPs:cip-decentralized-message-queue). Once it is ready, we will create a draft PR on the CIPs repository
  * [Make SignedEntityType in RegisterSignatureMessage non optional #1863](https://github.com/input-output-hk/mithril/issues/1863): the PR [Make signed_entity_type non optional in RegisterSignatureMessage #1870](https://github.com/input-output-hk/mithril/pull/1870) has been created and is pending review. It will be merged shortly
  * [Implement routes for Cardano Stake Distribution in aggregator REST API #1841](https://github.com/input-output-hk/mithril/issues/1841): we have started to work on the issue and we have pushed the first developments on the [dlachaume/1841/implement-cardano-stake-distribution-routes](https://github.com/input-output-hk/mithril/compare/main...dlachaume/1841/implement-cardano-stake-distribution-routes) branch. A PR will be created shortly
  * [Duplicate page on /index.html of website #1867](https://github.com/input-output-hk/mithril/issues/1867): we have created and groomed the issue. The draft PR [Add a redirection on index.html to clean url #1869](https://github.com/input-output-hk/mithril/pull/1869) has been created and is pending review
  * We have also held our weekly office hours meeting on Discord

## 2024-07-29

* Today, the team has worked on these topics:
  * [Release 2430 distribution #1830](https://github.com/input-output-hk/mithril/issues/1830): the pre-release is working correctly and we will release it shortly
  * [Implement signable and artifacts builders for Cardano Stake Distribution #1832](https://github.com/input-output-hk/mithril/issues/1832): we have kept pairing on the PR [Implement signable and artifact builders for Cardano Stake Distribution #1847](https://github.com/input-output-hk/mithril/pull/1847) which has been reviewed and merged. The issue is closed
  * [Benchmark signer footprint on SPO infrastructure #1826](https://github.com/input-output-hk/mithril/issues/1826): we have kept working on the issue, and the developments have been pushed to the [jpraynaud/1826-mithril-nodes-footprint](https://github.com/input-output-hk/mithril/compare/main...jpraynaud/1826-mithril-nodes-footprint) branch. A PR will be created shortly
  * [Test Cardano transaction chain rollbacks #184](https://github.com/input-output-hk/mithril/issues/1840): we are still monitoring the `dev-mainnet` network and we will complete the test shortly
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have started creating a draft branch on a fork [jpraynaud:CIPs:cip-decentralized-message-queue](https://github.com/cardano-foundation/CIPs/compare/master...jpraynaud:CIPs:cip-decentralized-message-queue). Once it is ready, we will create a draft PR on the CIPs repository
  * [Make SignedEntityType in RegisterSignatureMessage non optional #1863](https://github.com/input-output-hk/mithril/issues/1863): the issue has been created and groomed
  * [Typos in repository #1862](https://github.com/input-output-hk/mithril/issues/1862): the issue has been created and groomed. The PR [Fix typos #1865](https://github.com/input-output-hk/mithril/pull/1865) has been created, reviewed and merged

## 2024-07-26

* Today, the team has worked on these topics:
  * [Release 2430 distribution #1830](https://github.com/input-output-hk/mithril/issues/1830): the issue has been groomed. We have created the [2430.0-pre](https://github.com/input-output-hk/mithril/releases/tag/2430.0-pre) pre-release distribution. It has been deployed on the `pre-release-preview` network on which we have activated the certification of Cardano transaction and deployed Cardano node `9.1.0`. We expect to have the first certificate created for this new type of data in a few days once enough SPOs have upgraded their Mithril signer node. The release is expected for early next week. The following PRs have been created, reviewed and merged: [Upgrade Rust dependencies #1858](https://github.com/input-output-hk/mithril/pull/1858), [Upgrade release-mainnet aggregator VM data disk #1859](https://github.com/input-output-hk/mithril/pull/1859) and [Update CHANGELOG for 2430 distribution release #1860](https://github.com/input-output-hk/mithril/pull/1860)
  * [Implement signable and artifacts builders for Cardano Stake Distribution #1832](https://github.com/input-output-hk/mithril/issues/1832): we have kept pairing on the PR [Implement signable and artifact builders for Cardano Stake Distribution #1847](https://github.com/input-output-hk/mithril/pull/1847) to fix some problem due to offset needed to sign correctly the Cardano stake distribution. It will be merged shortly
  * [Refactor SlotNumber type #1851](https://github.com/input-output-hk/mithril/issues/1851): the PR [Replace SlotNumber alias with dedicated structure #1854](https://github.com/input-output-hk/mithril/pull/1854) has been reviewed and merged. The issue is closed
  * [Slow import of Cardano transactions in testing-mainnet #1849](https://github.com/input-output-hk/mithril/issues/1849): The issue is closed
  * [Benchmark signer footprint on SPO infrastructure #1826](https://github.com/input-output-hk/mithril/issues/1826): we have started working on the issue, and the first developments have been pushed to the [jpraynaud/1826-mithril-nodes-footprint](https://github.com/input-output-hk/mithril/compare/main...jpraynaud/1826-mithril-nodes-footprint) branch. A PR will be created shortly
  * [Test Cardano transaction chain rollbacks #184](https://github.com/input-output-hk/mithril/issues/1840): we are still monitoring the `dev-mainnet` network and we will complete the test shortly
  * [Upgrade Cardano node 9.1.0 #1855](https://github.com/input-output-hk/mithril/issues/1855): the deployment of Cardano node `9.1.0` on the`testing-preview` and `testing-sanchonet` has worked successfully. The issue is closed
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we will a draft branch before we create a draft PR on the CIP repository
  * Finally, we have checked that none of our test SPOs needed KES key rotation

## 2024-07-25

* Today, the team has worked on these topics:
  * [Implement signable and artifacts builders for Cardano Stake Distribution #1832](https://github.com/input-output-hk/mithril/issues/1832): the PR [Implement signable and artifact builders for Cardano Stake Distribution #1847](https://github.com/input-output-hk/mithril/pull/1847) is being updated before final review. It will be merged shortly
  * [Refactor SlotNumber type #1851](https://github.com/input-output-hk/mithril/issues/1851): the PR [Replace SlotNumber alias with dedicated structure #1854](https://github.com/input-output-hk/mithril/pull/1854) has been created and is pending review. It will be merged shortly
  * [Slow import of Cardano transactions in testing-mainnet #1849](https://github.com/input-output-hk/mithril/issues/1849): We have made another test of disk upgrade on the `testing-mainnet` network and have prepared the upgrade process
  * [Test Cardano transaction chain rollbacks #184](https://github.com/input-output-hk/mithril/issues/1840): we have decided to run the test on the `dev-mainnet` network where a rollback is more likely to occur. We are monitoring and will complete the test shortly
  * [Upgrade Cardano node 9.1.0 #1855](https://github.com/input-output-hk/mithril/issues/1855): the issue has been created and groomed. We have paired on the issue and we have created the PR [Support Cardano node 9.1.0 #1856](https://github.com/input-output-hk/mithril/pull/1856) has been created, reviewed and merged
  * [fix: clippy warnings with Rust 1.80.0](https://github.com/input-output-hk/mithril/pull/1857) the PR has been created, reviewed and merged
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we will a draft branch before we create d draft PR on the CIP repository
  * Finally, we have prepared the sprint planning for the next iteration

## 2024-07-24

* Today, we have worked on these issues:
  * [Implement signable and artifacts builders for Cardano Stake Distribution #1832](https://github.com/input-output-hk/mithril/issues/1832): the PR [Implement signable and artifact builders for Cardano Stake Distribution #1847](https://github.com/input-output-hk/mithril/pull/1847) is being updated before we can merge it. We have investigated the source of some flakiness in the CI and we have worked in a fix that should be merged shortly
  * [Refactor SlotNumber type #1851](https://github.com/input-output-hk/mithril/issues/1851): the issue has been created and we have started pairing on it. A PR will be created shortly
  * [ChainReader is stuck in Agency is theirs error #1836](https://github.com/input-output-hk/mithril/issues/1836): the PR [fix: ChainReader fails on find_intersect_point without agency #1852](https://github.com/input-output-hk/mithril/pull/1852) has been reviewed and merged, which closes the issue
  * [Slow import of Cardano transactions in testing-mainnet #1849](https://github.com/input-output-hk/mithril/issues/1849): the PR [Upgrade infrastructure deployment with disk configurations #1850](https://github.com/input-output-hk/mithril/pull/1850) as been updated as we have noticed some problem during a test upgrade on `testing-mainnet`. We will make another test shortly and complete the upgrade process
  * [Test Cardano transaction chain rollbacks #184](https://github.com/input-output-hk/mithril/issues/1840): we are still waiting for a rollback to happen in the `testing-preview`. We will likely make the test on the `dev-mainnet` network where the probability of having a fork is higher
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the redaction of the draft CIP

## 2024-07-23

* We have worked on these topics:
  * [Implement signable and artifacts builders for Cardano Stake Distribution #1832](https://github.com/input-output-hk/mithril/issues/1832): the PR [Implement signable and artifact builders for Cardano Stake Distribution #1847](https://github.com/input-output-hk/mithril/pull/1847) has been created and is pending review. We are investigating some flakiness in the CI and we will merge the PR as soon as it is fixed
  * [Refactor BlockNumber type #1755](https://github.com/input-output-hk/mithril/issues/1755): the PR [Replace BlockNumber alias with dedicated structure #1846](https://github.com/input-output-hk/mithril/pull/1846) has been updated and merged. The issue is closed
  * [Refactor SlotNumber type #1851](https://github.com/input-output-hk/mithril/issues/1851): the issue has been created and we have started pairing on it. A PR will be created shortly
  * [ChainReader is stuck in Agency is theirs error #1836](https://github.com/input-output-hk/mithril/issues/1836): the PR [fix: ChainReader fails on find_intersect_point without agency #1852](https://github.com/input-output-hk/mithril/pull/1852) has been created and is pending review. It will be merged shortly
  * [Slow import of Cardano transactions in testing-mainnet #1849](https://github.com/input-output-hk/mithril/issues/1849): we have created the PR [Upgrade infrastructure deployment with disk configurations #1850](https://github.com/input-output-hk/mithril/pull/1850) which extends the configuration of the disks in the terraform deployments. We have also bootstrapped a new `dev-mainnet` network to properly test the upgrade pbefore activating it in production
  * [fix: Resource not Reset when given back to Pool #1848](https://github.com/input-output-hk/mithril/pull/1848): the PR has been reviewed and merged
  * [Test Cardano transaction chain rollbacks #184](https://github.com/input-output-hk/mithril/issues/1840): we have started working on the issue and we should have results shortly
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the redaction of the draft CIP
  * Finally, we have held our weekly Office hours meeting in Discord

## 2024-07-22

* We have worked on these topics:
  * [Implement signable and artifacts builders for Cardano Stake Distribution #1832](https://github.com/input-output-hk/mithril/issues/1832): the PR [Implement signable and artifact builders for Cardano Stake Distribution #1847](https://github.com/input-output-hk/mithril/pull/1847) has been created and is pending review. It will be merged shortly
  * [Refactor BlockNumber and SlotNumber types #1755](https://github.com/input-output-hk/mithril/issues/1755): the PR [Replace BlockNumber alias with dedicated structure #1846](https://github.com/input-output-hk/mithril/pull/1846) has been created and is being reviewed. It will be merged shortly
  * [testing-sanchonet does not sign Cardano transactions #1845](https://github.com/input-output-hk/mithril/issues/1845): we have investigated the problem and we have found that it is happening only on `testing-sanchonet` network. We have completed the issue with some explanation and we will optimize the chunk importer of the signer which is responsible for this problem in a separate issue. This issue is closed
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the redaction of the draft CIP
  * [ChainReader is stuck in Agency is theirs error #1836](https://github.com/input-output-hk/mithril/issues/1836): we have started investigating the problem in the chain reader
  * [Slow import of Cardano transactions in testing-mainnet #1849](https://github.com/input-output-hk/mithril/issues/1849): the issue has been created and investigated. We will keep working on it to upgrade the disks of the VMs
  * [fix: Resource not Reset when given back to Pool #1848](https://github.com/input-output-hk/mithril/pull/1848): the PR has been created and is pending review. It will be merged shortly
  * Finally, we have worked on the demo path for the monthly review meeting

## 2024-07-19

* The team has worked on these issues:
  * [Implement signable and artifacts builders for Cardano Stake Distribution #1832](https://github.com/input-output-hk/mithril/issues/1832): we have kept pairing on the issue and developments have been pushed to the [dlachaume/1832/implement-signable-artifact-builders-for-cardano-stake-distribution](https://github.com/input-output-hk/mithril/compare/main...dlachaume/1832/implement-signable-artifact-builders-for-cardano-stake-distribution) branch. A PR will be created shortly
  * [Refactor BlockNumber and SlotNumber types #1755](https://github.com/input-output-hk/mithril/issues/1755): we have kept working on the issue. The developments ahve been published to the [ensemble/1755/block_slot_number_type](https://github.com/input-output-hk/mithril/compare/main...ensemble/1755/block_slot_number_type) branch and a PR will be created shortly
  * [testing-mainnet and testing-sanchonet do not sign Cardano transactions #1845](https://github.com/input-output-hk/mithril/issues/1845): the bug issue has been created and is being investigated
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the redaction of the draft CIP
  * [ChainReader is stuck in Agency is theirs error #1836](https://github.com/input-output-hk/mithril/issues/1836): we are still investigating the bug
  * We have also proceeded to the rotation of the KES keys of the test SPO running in the `release-preprod` network
  * Finally, we have worked on the demo path for the monthly review meeting

## 2024-07-18

* We have worked on these issues:
  * [Upgrade testing-sanchonet for respin with Cardano 9.0.0 #1822](https://github.com/input-output-hk/mithril/issues/1822): the genesis certificate has been created and the network has resumed producing certificates. The issue is closed
  * [Implement signable and artifacts builders for Cardano Stake Distribution #1832](https://github.com/input-output-hk/mithril/issues/1832): we have kept working on the issue and developments have been pushed to the [dlachaume/1832/implement-signable-artifact-builders-for-cardano-stake-distribution](https://github.com/input-output-hk/mithril/compare/main...dlachaume/1832/implement-signable-artifact-builders-for-cardano-stake-distribution) branch. A PR will be created shortly
  * [Refactor BlockNumber and SlotNumber types #1755](https://github.com/input-output-hk/mithril/issues/1755): we have started working on the issue and a PR will be created shortly
  * [Make Certificate messages beacon field optional #1807](https://github.com/input-output-hk/mithril/issues/1807): the PR [Make deprecated beacon field optional in Certificate & CertificateList messages #1839](https://github.com/input-output-hk/mithril/pull/1839) has been reviewed and merged. The issue is closed
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the redaction of the draft CIP
  * [ChainReader is stuck in Agency is theirs error #1836](https://github.com/input-output-hk/mithril/issues/1836): we are still investigating the bug
  * [Test Cardano transaction chain rollbacks #1840](https://github.com/input-output-hk/mithril/issues/1840): the issue has been created and groomed
  * [Cardano Stake Distribution Certification #955](https://github.com/input-output-hk/mithril/issues/955): the epic has been sliced and groomed
    * [Implement routes for Cardano Stake Distribution in aggregator REST API #1841](https://github.com/input-output-hk/mithril/issues/1841): the issue has been created and groomed
    * [Implement sub-commands for Cardano Stake Distribution in client #1842](https://github.com/input-output-hk/mithril/issues/1842): the issue has been created and groomed
    * [Update explorer for Cardano Stake Distribution #1843](https://github.com/input-output-hk/mithril/issues/1843): the issue has been created and groomed
    * [Document Cardano Stake Distribution #1844](https://github.com/input-output-hk/mithril/issues/1844): the issue has been created and groomed

## 2024-07-17

* Today, the team worked on these topics:
  * [Cleanup Immutable File in Cardano transaction #1825](https://github.com/input-output-hk/mithril/issues/1825): the PR [cleanup immutable file in cardano transation #1838](https://github.com/input-output-hk/mithril/pull/1838) has been created, reviewed and merged. The issue is closed
  * [Upgrade testing-sanchonet for respin with Cardano 9.0.0 #1822](https://github.com/input-output-hk/mithril/issues/1822): the test SPO has successfully registered to the protocol and we should be able to create a genesis certificate tomorrow
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the redaction of the draft CIP
  * [Implement signable and artifacts builders for Cardano Stake Distribution #1832](https://github.com/input-output-hk/mithril/issues/1832): we have kept working on the issue and developments have been pushed to the [dlachaume/1832/implement-signable-artifact-builders-for-cardano-stake-distribution](https://github.com/input-output-hk/mithril/compare/main...dlachaume/1832/implement-signable-artifact-builders-for-cardano-stake-distribution) branch. A PR will be created shortly
  * [A recorded but non certified Cardano transaction creates an error in prover #1819](https://github.com/input-output-hk/mithril/issues/1819): the issue has been fixed and closed
  * [Make Certificate messages beacon field optional #1807](https://github.com/input-output-hk/mithril/issues/1807): we have paired on the issue and the PR [Make deprecated beacon field optional in Certificate & CertificateList messages #1839](https://github.com/input-output-hk/mithril/pull/1839) has been created and is pending review
  * [ChainReader is stuck in Agency is theirs error #1836](https://github.com/input-output-hk/mithril/issues/1836): we are still investigating the bug
  * [Mithril signature diffusion with Cardano network layer PoC #1837](https://github.com/input-output-hk/mithril/issues/1837): the epic has been created and groomed

## 2024-07-16

* Today, the team has worked on these issues:
  * [Cardano transaction importer does not import the last block advertised as certified #1785](https://github.com/input-output-hk/mithril/issues/1785): the PR [Bugfix: Block range computation ignored last block range & last block range if it finished with empty blocks #1820](https://github.com/input-output-hk/mithril/pull/1820) has been reviewed and merged, and the PR [Make upper bound of ChainReaderBlockStreamer inclusive #1835](https://github.com/input-output-hk/mithril/pull/1835) has been created, reviewed and merged. The issue is closed
  * [Non blocking artifact production in aggregator #1792](https://github.com/input-output-hk/mithril/issues/1792): the PR [non blocking artifact production in aggregator #1828](https://github.com/input-output-hk/mithril/pull/1828) has been reviewed and merged. This closes the issue
  * [Upgrade testing-sanchonet for respin with Cardano 9.0.0 #1822](https://github.com/input-output-hk/mithril/issues/1822): the `testing-sanchonet` has been respun, era markers have been set in the chain and the test SPO has been created. We need to wait for few epochs before the network resumes signing
  * [Document Prometheus metrics and Grafana Dahsboard for signer #1834](https://github.com/input-output-hk/mithril/issues/1834): the issue has been created and groomed. The PR [Add metrics table in the "Activate Prometheus endpoint" section #1833](https://github.com/input-output-hk/mithril/pull/1833) has been created, reviewed and merged, and it closes the issue
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the redaction of the draft CIP
  * [Implement signable and artifacts builders for Cardano Stake Distribution #1832](https://github.com/input-output-hk/mithril/issues/1832): the issue has been created and groomed. We have started working on it and a draft PR will be created shortly
  * [ChainReader is stuck in Agency is theirs error #1836](https://github.com/input-output-hk/mithril/issues/1836): the bug issue has been created. A fix PR will created shortly
  * [Release 2430 distribution #1830](https://github.com/input-output-hk/mithril/issues/1830): the issue has been created and groomed
  * We have also held our weekly office hours meeting on discord

## 2024-07-15

* We have worked on these issues:
  * [Release 2428 distribution #1810](https://github.com/input-output-hk/mithril/issues/1810): the distribution [2428.0](https://github.com/input-output-hk/mithril/releases/tag/2428.0) has been released and deployed on the `release-mainnet` and `release-preprod` networks
  * [Cardano transaction importer does not import the last block advertised as certified #1785](https://github.com/input-output-hk/mithril/issues/1785): the PR [Bugfix: Block range computation ignored last block range & last block range if it finished with empty blocks #1820](https://github.com/input-output-hk/mithril/pull/1820) is being reviewed. It will be merged shortly
  * [Non blocking artifact production in aggregator #1792](https://github.com/input-output-hk/mithril/issues/1792): we have kept pairing on the issue and the PR [non blocking artifact production in aggregator #1828](https://github.com/input-output-hk/mithril/pull/1828) has been created and is pending review. It will be merged shortly
  * [Upgrade testing-sanchonet for respin with Cardano 9.0.0 #1822](https://github.com/input-output-hk/mithril/issues/1822): the PR [Respin testing-sanchonet with Cardano 9.0.0 #1829](https://github.com/input-output-hk/mithril/pull/1829) has been created, reviewed and merged. The `testing-sanchonet` network is being respun
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the redaction of the draft CIP
  * [Benchmark signer footprint on SPO infrastructure #1826](https://github.com/input-output-hk/mithril/issues/1826): the issue has been created and groomed

## 2024-07-12

* Today the team worked on the following topics:
  * [Release 2428 distribution #1810](https://github.com/input-output-hk/mithril/issues/1810): we have created the PR [Rotate documentation for 2423 distribution #1732](https://github.com/input-output-hk/mithril/pull/1732). It will be merged with the expected release of the new distribution next week
  * [Cardano transaction importer does not import the last block advertised as certified #1785](https://github.com/input-output-hk/mithril/issues/1785): the PR [Bugfix: Block range computation ignored last block range & last block range if it finished with empty blocks #1820](https://github.com/input-output-hk/mithril/pull/1820) has been created and is pending review. It will be merged shortly
  * [Non blocking artifact production in aggregator #1792](https://github.com/input-output-hk/mithril/issues/1792): we have paired on the issue and the developments have been pushed to the [ensemble/1792/non-blocking-artifact-production-in-aggregator](https://github.com/input-output-hk/mithril/compare/main...ensemble/1792/non-blocking-artifact-production-in-aggregator) branch. A PR will be created shortly
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the redaction of the draft CIP
  * [Calibrate Cardano transaction signature parameters #1814](https://github.com/input-output-hk/mithril/issues/1814): the PR [Configure Cardano transaction signing parameters with CI/CD #1815](https://github.com/input-output-hk/mithril/pull/1815) has been reviewed and merged. The issue is closed
  * [Signer make test command fails #1816](https://github.com/input-output-hk/mithril/issues/1816): the bug issue has been created. The PR [Fix Signer make test command errors #1817](https://github.com/input-output-hk/mithril/pull/1817) has been created, reviewed and merged, which closes the issue
  * Finally, we have checked if some test SPOs needed to have their KES keys rotated, which was not the case

## 2024-07-11

* We have worked on the following issues:
  * [Release 2428 distribution #1810](https://github.com/input-output-hk/mithril/issues/1810): we have released the pre-release distribution [`2428.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2428.0-pre) which has been deployed to the `pre-release-preview` network
  * [Cardano transaction importer does not import the last block advertised as certified #1785](https://github.com/input-output-hk/mithril/issues/1785): we are still investigating the problem. A new PR will be created shortly
  * [Non blocking artifact production in aggregator #1792](https://github.com/input-output-hk/mithril/issues/1792): we have paired on the issue and the developments have been pushed to the [ensemble/1792/non-blocking-artifact-production-in-aggregator](https://github.com/input-output-hk/mithril/compare/main...ensemble/1792/non-blocking-artifact-production-in-aggregator) branch. A PR will be created shortly
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the redaction of the draft CIP
  * [Calibrate Cardano transaction signature parameters #1814](https://github.com/input-output-hk/mithril/issues/1814): the issue has been created and groomed. The PR [Configure Cardano transaction signing parameters with CI/CD #1815](https://github.com/input-output-hk/mithril/pull/1815) has been created and is pending review

## 2024-07-10

* Today, we have worked on these issues:
  * [Release 2428 distribution #1810](https://github.com/input-output-hk/mithril/issues/1810): we have prepared the new distrobution pre-release with the PRs [Upgrade dependencies #1811](https://github.com/input-output-hk/mithril/pull/1811) and [Update CHANGELOG with 2428 distribution release #1812](https://github.com/input-output-hk/mithril/pull/1812) which have been created, reviewed and merged. We have also prepared some warmup node for fast switch to Cardano `9.0.0` on the `pre-release-preview`, `release-preprod` and `release-mainnet` networks
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the redaction of the draft CIP
  * [Cardano transaction importer does not import the last block advertised as certified #1785](https://github.com/input-output-hk/mithril/issues/1785): we are still investigating the problem. A new PR will be created shortly
  * [Non blocking artifact production in aggregator #1792](https://github.com/input-output-hk/mithril/issues/1792): we have paired on the issue and the developments have been pushed to the [ensemble/1792/non-blocking-artifact-production-in-aggregator](https://github.com/input-output-hk/mithril/compare/main...ensemble/1792/non-blocking-artifact-production-in-aggregator) branch. A PR will be created shortly
  * [Optimize Cardano transaction prover performances with parallelization #1756](https://github.com/input-output-hk/mithril/issues/1756): the PR [Parallelize Cardano Transaction prover #1781](https://github.com/input-output-hk/mithril/pull/1781) has been closed as the performance were not improved by the parallelization. The issue is closed

## 2024-07-09

* Today, we worked on these issues:
  * [Resource exhausted on Cardano node socket #1803](https://github.com/input-output-hk/mithril/issues/1803): the bug is fixed and the issue is closed
  * [Certificate pending route overwhelms the Cardano node in aggregator #1804](https://github.com/input-output-hk/mithril/issues/1804): the PR [Remove call to chain observer on pending certificate route #1808](https://github.com/input-output-hk/mithril/pull/1808) has been created, reviewed and merged. The issue is closed
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the redaction of the draft CIP
  * [Cardano transaction importer does not import the last block advertised as certified #1785](https://github.com/input-output-hk/mithril/issues/1785): we are still investigating the problem. A new PR will be created shortly
  * [Upgrade Cardano node 9.0.0 #1787](https://github.com/input-output-hk/mithril/issues/1787): the PR [Refactor: Cardano node configuration in infra #1806](https://github.com/input-output-hk/mithril/pull/1806) has been reviewed and merged. The PR [Support Cardano node 9.0.0 #1809](https://github.com/input-output-hk/mithril/pull/1809) has been created, reviewed and merged. The issue is closed
  * [Non blocking artifact production in aggregator #1792](https://github.com/input-output-hk/mithril/issues/1792): we have paired on the issue and the developments have been pushed to the [ensemble/1792/non-blocking-artifact-production-in-aggregator](https://github.com/input-output-hk/mithril/compare/main...ensemble/1792/non-blocking-artifact-production-in-aggregator) branch. A PR will be created shortly
  * [Release 2428 distribution #1810](https://github.com/input-output-hk/mithril/issues/1810): the issue has been created and groomed

## 2024-07-08

* Today, the team has worked on the following topics:
  * [Resource exhausted on Cardano node socket #1803](https://github.com/input-output-hk/mithril/issues/1803): the bug is being fixed
  * [Certificate pending route overwhelms the Cardano node in aggregator #1804](https://github.com/input-output-hk/mithril/issues/1804): we have paired on the issue and the developments have been pushed to the [ensemble/1804/remove_call_to_chain_observer_on_pending_certificate_route](https://github.com/input-output-hk/mithril/compare/main...ensemble/1804/remove_call_to_chain_observer_on_pending_certificate_route) branch. A PR will be created shortly
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the redaction of the draft CIP
  * [Cardano transaction importer does not import the last block advertised as certified #1785](https://github.com/input-output-hk/mithril/issues/1785): we have kept working on the issue has the problem is not completely fixed
  * [Upgrade Cardano node 8.12.2 #1787](https://github.com/input-output-hk/mithril/issues/1787): the PR [Refactor: Cardano node configuration in infra #1806](https://github.com/input-output-hk/mithril/pull/1806) has been created and is pending review. It will be merged shortly
  * [Make Certificate messages beacon field optional #1807](https://github.com/input-output-hk/mithril/issues/1807): the issue has been created and groomed
  * [UpkeepService tests flakiness #1802](https://github.com/input-output-hk/mithril/pull/1802): the PR has been created, reviewed and merged

## 2024-07-05

* Today, the team has worked on these issues:
  * [Resource exhausted on Cardano node socket #1803](https://github.com/input-output-hk/mithril/issues/1803): the bug issue has been created and investigated
  * [Certificate pending route overwhelms the Cardano node in aggregator #1804](https://github.com/input-output-hk/mithril/issues/1804): the issue has been created 
  * [CIP for Mithril signature diffusion through Cardano network #1775](https://github.com/input-output-hk/mithril/issues/1775): we have kept working on the modeling of the network cost and the redaction of the n2n mini protocol in the draft CIP
  * Finally, we have checked if some test SPOs needed to have their KES keys rotated, which was not the case

## 2024-07-04

* Today, the team has worked on these issues:
  * [Upgrade Cardano node 8.12.2 #1787](https://github.com/input-output-hk/mithril/issues/1787): the PR [Fix: Support Cardano 8.12 #1799](https://github.com/input-output-hk/mithril/pull/1799) has been created, reviewed and merged. We now need to find a way to handle properly the mainnet configuration for `8.12` which is still labeled as pre-release in the Cardano books. We will create a PR shortly
  * [Cardano transaction importer does not import the last block advertised as certified #1785](https://github.com/input-output-hk/mithril/issues/1785): the PR [Bugfix: Can't generate proof for transactions on the last signed block number #1795](https://github.com/input-output-hk/mithril/pull/1795) has been reviewed and merged. We are monitoring the results on the test networks to make sure the problem is fixed
  * [Aggregator/Signer preload transactions when Cardano transactions certification is not activated #1782](https://github.com/input-output-hk/mithril/issues/1782): the PR [Preload Cardano transactions based on Aggregator's Signing Capability #1796](https://github.com/input-output-hk/mithril/pull/1796) has been reviewed and merged. The issue is closed
  * [Lint Markdown/JavaScript files in repository #1754](https://github.com/input-output-hk/mithril/issues/1754):the PR [Standardize Javascript and Markdown code formatting #1783](https://github.com/input-output-hk/mithril/pull/1783) has been reviwed and merged. The issue is closed
  * [Optimize Cardano transaction prover performances with parallelization #1756](https://github.com/input-output-hk/mithril/issues/1756): the draft PR has been updated and will be ready for review shortly
  * [fix: macOS e2e local tests fails on M3 silicon processors #1767](https://github.com/input-output-hk/mithril/pull/1767): the PR has been reviewed and needs to be updated to address the review comments

## 2024-07-03

* Today, we have worked on the following topics:
  * [Upgrade Cardano node 8.12.2 #1787](https://github.com/input-output-hk/mithril/issues/1787): we have discovered many problems with the activation of `8.12` and we have worked on it today. The `testing-preview` network is working but needs another fix on the used configurations. The `testing-sanchonet` network has been rolled back to `8.11.0-sancho`
  * [Cardano transactions import blocks aggregator and signer #1797](https://github.com/input-output-hk/mithril/issues/1797): the bug issue has been created and the PR [Fix: aggregator and signer blocked during Cardano transactions import #179](https://github.com/input-output-hk/mithril/pull/1798) has been created, reviewed and merged. The issue is closed
  * [Cardano transaction importer does not import the last block advertised as certified #1785](https://github.com/input-output-hk/mithril/issues/1785): the PR [Bugfix: Can't generate proof for transactions on the last signed block number #1795](https://github.com/input-output-hk/mithril/pull/1795) has been created and is pending review. It will be merged shortly
  * [Aggregator/Signer preload transactions when Cardano transactions certification is not activated #1782](https://github.com/input-output-hk/mithril/issues/1782): the PR [Preload Cardano transactions based on Aggregator's Signing Capability #1796](https://github.com/input-output-hk/mithril/pull/1796) has been created and is pending review. It will be merged shortly
  * [SQLite WAL files are not truncated in signer and aggregator #1707](https://github.com/input-output-hk/mithril/issues/1707): the issue is closed
  * [fix: macOS e2e local tests fails on M3 silicon processors #1767](https://github.com/input-output-hk/mithril/pull/1767): the PR has been reviewed and needs to be updated to address the review comments
  * [Lint Markdown/JavaScript files in repository #1754](https://github.com/input-output-hk/mithril/issues/1754): we have created the draft PR [Standardize Javascript and Markdown code formatting #1783](https://github.com/input-output-hk/mithril/pull/1783). It will be merged shortly
  * [Optimize Cardano transaction prover performances with parallelization #1756](https://github.com/input-output-hk/mithril/issues/1756): the draft PR has been updated and will be ready for review shortly

## 2024-07-02

* Today, we have worked on the following issues:
  * [Upgrade Cardano node 8.12.2 #1787](https://github.com/input-output-hk/mithril/issues/1787): the PR [Support Cardano node 8.12.2 #1788](https://github.com/input-output-hk/mithril/pull/1788) has been reviewed and merged
  * [SQLite WAL files are not truncated in signer and aggregator #1707](https://github.com/input-output-hk/mithril/issues/1707): the PR [Upkeep service for aggregator & signer #1791](https://github.com/input-output-hk/mithril/pull/1791) has been reviewed and merged
  * [Cardano signatures are not produced on testing-sanchonet #1750](https://github.com/input-output-hk/mithril/issues/1750): the PR [Fix sanchonet blocks parsing #1794](https://github.com/input-output-hk/mithril/pull/1794) has been created, reviewed and merged. The `testing-sanchonet` has resumed certification of the Cardano transactions. The issue is closed
  * [fix: macOS e2e local tests fails on M3 silicon processors #1767](https://github.com/input-output-hk/mithril/pull/1767): the PR has been reviewed and needs to be updated to address the review comments
  * [Lint Markdown/JavaScript files in repository #1754](https://github.com/input-output-hk/mithril/issues/1754): we have created the draft PR [Standardize Javascript and Markdown code formatting #1783](https://github.com/input-output-hk/mithril/pull/1783). It will be merged shortly
  * [Optimize Cardano transaction prover performances with parallelization #1756](https://github.com/input-output-hk/mithril/issues/1756): the draft PR has been updated and will be ready for review shortly
  * [Cardano transaction importer does not import the last block advertised as certified #1785](https://github.com/input-output-hk/mithril/issues/1785): we have kept working on the issue and the developments have been pushed to the [djo/1785/last_tx_not_proved](https://github.com/input-output-hk/mithril/compare/main...djo/1785/last_tx_not_proved) branch
  * [Aggregator/Signer preload transactions when Cardano transactions certification is not activated #1782](https://github.com/input-output-hk/mithril/issues/1782): the issue has been groomed. We have started pairing on it. The developments have been pushed to the [ensemble/1762/preload-cardano-ctx-when-ctx-not-activated](https://github.com/input-output-hk/mithril/compare/main...ensemble/1762/preload-cardano-ctx-when-ctx-not-activated) branch. A PR will be created shortly
  * Additionally, we have held our weekly Office Hours meeting on Discord

## 2024-07-01

* Today, the team has worked on the following issues:
  * [Upgrade Cardano node 8.12.1 #1787](https://github.com/input-output-hk/mithril/issues/1787): the PR [Support Cardano node 8.12.1 #1788](https://github.com/input-output-hk/mithril/pull/1788) has been updated. It will be ready for review shortly
  * [Conditional embedding of Cardano CLI in Docker images #1725](https://github.com/input-output-hk/mithril/issues/1725): the PR [Conditional embedding cardano cli in docker image #1789](https://github.com/input-output-hk/mithril/pull/1789) has been reviewed and merged. The issue is closed
  * [SQLite WAL files are not truncated in signer and aggregator #1707](https://github.com/input-output-hk/mithril/issues/1707): we have created the PR [Upkeep service for aggregator & signer #1791](https://github.com/input-output-hk/mithril/pull/1791) which is pending review
  * [Cardano signatures are not produced on testing-sanchonet #1750](https://github.com/input-output-hk/mithril/issues/1750): the PR [fix: fix CBOR decoding of Conway params update #473 ](https://github.com/txpipe/pallas/pull/473) has been created on `pallas` repository and will be merged shortly. When the `0.27.1` patched version is released, we will create a PR with the fix
  * [fix: macOS e2e local tests fails on M3 silicon processors #1767](https://github.com/input-output-hk/mithril/pull/1767): the PR has been reviewed and needs to be updated to address the review comments
  * [Lint Markdown/JavaScript files in repository #1754](https://github.com/input-output-hk/mithril/issues/1754): we have created the draft PR [Standardize Javascript and Markdown code formatting #1783](https://github.com/input-output-hk/mithril/pull/1783). It will be merged shortly
  * [Fix aggregator Cardano transaction prover benchmark tool #1790](https://github.com/input-output-hk/mithril/pull/1790): the PR has been merged
  * [Optimize Cardano transaction prover performances with parallelization #1756](https://github.com/input-output-hk/mithril/issues/1756): the draft PR has been updated and will be ready for review shortly
  * [Non blocking artifact production in aggregator #1792](https://github.com/input-output-hk/mithril/issues/1792): the issue has been created and groomed
  * [Explorer does not handle invalid transaction hashes #1784](https://github.com/input-output-hk/mithril/issues/1784): the issue has been groomed
  * [Resource Pool acquire timeout when being updated #1793](https://github.com/input-output-hk/mithril/issues/1793): the issue has been created and groomed
