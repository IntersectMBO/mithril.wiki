This page records a log of the team’s work, thinking, discussions, pains, joys, events, and experiences that happen on a daily basis. It’s supposed to be a kind of [Stream of consciousness](https://en.wikipedia.org/wiki/Stream_of_consciousness) that can later be searched, analyzed, reviewed in more formal retrospectives.

Rules:

* Log days in reverse chronological order, recent first

* When the stream is getting too big, such that github refuses to render do the following:

  * extract biggest logical section (half-year or quarter) out of this into a correspondingly named `Logbook-Year-Hn.md` or `Logbook-Year-Qn.md` page
  * update links on top of this page to make it easier to navigate
try to fix all links in the wiki at least
  * notify the team

* Move (and link) recurring sections to relevant dedicated pages.

* [August 2023](#august-2023)
* [July 2023](#july-2023)
* [June 2023](#june-2023)
* [May 2023](#may-2023)
* [April 2023](#april-2023)
* [March 2023](#march-2023)
* [February 2023](#february-2023)
* [January 2023](#january-2023)
* [December 2022](#december-2022)
* [November 2022](#november-2022)
* [October 2022](#october-2022)
* [September 2022](#september-2022)
* [August 2022](#august-2022)
* [July 2022](#july-2022)
* [June 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H1#june-2022)
* [May 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H1#may-2022)
* [April 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H1#april-2022)
* [March 2022](https://github.com/input-output-hk/mithril/wiki/Logbook-2022-H1#march-2022)
* [2021](https://github.com/input-output-hk/mithril/wiki/Logbook-2021#2021)

# August 2023

## 2023-08-17

* Today we have worked on the following issues:
  * [Refactor (de)serialization of crypto entities #668](https://github.com/input-output-hk/mithril/issues/668): [A PR](https://github.com/input-output-hk/mithril/pull/1161) have been submited and reviewed, it will be merged soon.
  * [Errors refactoring #798](https://github.com/input-output-hk/mithril/issues/798): [A PR](https://github.com/input-output-hk/mithril/pull/1162) has been submitted, reviewed and merged for the first task (making our common result and error alias of their anyhow equivalent).

## 2023-08-16

* Today we have worked on the following issues:
  * [ECS-3156 Review glossary. Adjust capitalization and bolding. #1158 ](https://github.com/input-output-hk/mithril/pull/1158):the PR has been reviewed and merged.
  * [fnv/core verifier #939](https://github.com/input-output-hk/mithril/pull/939): the PR has been reviewed and merged.
  * [Download latest snapshot & stake distribution if latest is mentioned in Mithril Client commands #1110](https://github.com/input-output-hk/mithril/pull/1110): the PR has been reviewed and merged.
  * [Refactor (de)serialization of crypto entities #668](https://github.com/input-output-hk/mithril/issues/668): Works have started, and good progress was made, for the Operational Certificates.
  * [Errors refactoring #798](https://github.com/input-output-hk/mithril/issues/798): Works have started, and good progress was made, on the first task (making our common result and error alias of their anyhow equivalent).

* Also the following issue have been reported:
  * [Failed to restore recent snapshot with strange error #1160](https://github.com/input-output-hk/mithril/issues/1160): investigation have started but this will probably be difficult to solve.

## 2023-08-11

* Today we have worked on the following issues:
  * [Create explorer page with registered signers #1097](https://github.com/input-output-hk/mithril/issues/1097): After some polishing and the addition of a Stake component the PR have been merged.
  * [fnv/core verifier #939](https://github.com/input-output-hk/mithril/pull/939): We provided some help on a issue with hashes of the aggregate signatures making some tests fails.
  * [ECS-3156 Review glossary. Adjust capitalization and bolding. #1158 ](https://github.com/input-output-hk/mithril/pull/1158):the PR has been created and is awaiting reviews.

## 2023-08-10

* Today we have worked on the following issues:
  * [Create Production Infrastructure Runbook #1085](https://github.com/input-output-hk/mithril/issues/1085): the issue has been closed with the merge of the PR [Add network production runbooks for Aggregator #1086](https://github.com/input-output-hk/mithril/pull/1086)
  * [Create explorer page with registered signers #1097](https://github.com/input-output-hk/mithril/issues/1097): good progress have been made and a PR should be created tomorrow
  * [Design & implement stress test tool for aggregator - phase 1 #991](https://github.com/input-output-hk/mithril/issues/991): the issue has been closed
  * [Design & implement stress test tool for aggregator - phase 2 #1155](https://github.com/input-output-hk/mithril/issues/1155): the issue has been created
  * [Update stm README - Core verifier #1156](https://github.com/input-output-hk/mithril/issues/1156): the issue has been created

* We have also worked on the demo preparation and the sprint planning preparation

## 2023-08-09

* Today, we have released the new [`2331.1`](https://github.com/input-output-hk/mithril/releases/tag/2331.1) distribution, and deployed it to the `release-mainnet` and `release-preprod` networks :muscle: 

* We have also worked on the following PRs:
  * [Upgrade explorer to next 13 #1149](https://github.com/input-output-hk/mithril/pull/1149): the PR has been reviewed and merged. This also closes the bug issue [The release-mainnet network does not show up in the explorer #1111](https://github.com/input-output-hk/mithril/issues/1111)
  * [Implement prometheus monitor for end to end tests #1139](https://github.com/input-output-hk/mithril/pull/1139): the PR has been reviewed and merged
  * [Reorganize docs folder #1150](https://github.com/input-output-hk/mithril/pull/1150): the PR has been reviewed and merged
  * [Better unpack error in client #1148](https://github.com/input-output-hk/mithril/pull/1148): the PR has been reviewed and merged
  * [Add network production runbooks for Aggregator #1086](https://github.com/input-output-hk/mithril/pull/1086): the PR will be ready to be reviewed and merged tomorrow

* Additionally, we have created the following issues:
  * [Add target networks blocks in release notes #1151](https://github.com/input-output-hk/mithril/issues/1151)
  * [Use the /signers/registered route to verify if a signer is registered #1152](https://github.com/input-output-hk/mithril/issues/1152)
  * [Core verifier feature #1153](https://github.com/input-output-hk/mithril/issues/1153)
  * [Logbook update for core verifier #1154](https://github.com/input-output-hk/mithril/issues/1154)

* Finally, we have worked on the demo path: (https://miro.com/app/board/o9J_lKq5Szc=/?moveToWidget=3458764561204820777&cot=14)
  1. **Mithril Mainnet Beta Release**: figures and showcase 
  1. **Even Faster Bootstrap**: showcase
  1. **Aggregator Stress Test**: design and showcase

## 2023-08-08

* Today we have created a new distribution pre-release [`2331.1-pre`](https://github.com/input-output-hk/mithril/releases/tag/2331.1-pre). We have deployed it to the `pre-release-preview` network, and it works as expected. We will release it tomorrow

* We have also worked on the following PRs:
  * [Add snapshot archive verification #1138](https://github.com/input-output-hk/mithril/pull/1138): the PR has been reviewed and merged. It fixes the bug issue [Client fails to unpack some snapshot archive #1137](https://github.com/input-output-hk/mithril/issues/1137)
  * [Clean ssh keys of infrastructure #1142](https://github.com/input-output-hk/mithril/pull/1142): the PR has been reviewed and merged
  * [Implement prometheus monitor for end to end tests #1139](https://github.com/input-output-hk/mithril/pull/1139): the PR is ready to be reviewed. It will be merged shortly
  * [Add network production runbooks for Aggregator #1086](https://github.com/input-output-hk/mithril/pull/1086): the PR is in draft and will be ready to be reviewed shortly
  * [Better unpack error in client #1148](https://github.com/input-output-hk/mithril/pull/1148): the PR is ready to be reviewed and will be merged shortly
  * Documentation PRs:
    * [TW review of references.md #1134](https://github.com/input-output-hk/mithril/pull/1134): the PR has been reviewed and merged
    * [TW review of: aggregator.md & signer.md #1145](https://github.com/input-output-hk/mithril/pull/1145): the PR has been reviewed and merged
    * [ECS-3077 Apply style guide, tighten some sentences. #1130](https://github.com/input-output-hk/mithril/pull/1130): the PR has been reviewed and merged
    * [ECS-3078 review certificates.md, the description of the certificate c… #1135](https://github.com/input-output-hk/mithril/pull/1135): the PR has been reviewed and merged
    * [ECS-3079 Review simulation document, apply style guide, some suggesti… #1136](https://github.com/input-output-hk/mithril/pull/1136): the PR has been reviewed and merged
    * [ECS-3111 Apply style guide, minor changes. #1143](https://github.com/input-output-hk/mithril/pull/1143): the PR has been reviewed and merged
    * [ECS-3112 Review architecture.md, apply style guide. #1144](https://github.com/input-output-hk/mithril/pull/1144): the PR has been reviewed and merged
    * [ECS-3115 Review client.md, apply IOG style guide. #1146](https://github.com/input-output-hk/mithril/pull/1146): the PR has been reviewed and merged

* Additionally, we have worked on the following issues:
  * [Create explorer page with registered signers#1097](https://github.com/input-output-hk/mithril/issues/1097): a new PR for the updated explorer will be created shortly
  * [Stabilize snapshot archive production in aggregator#1140](https://github.com/input-output-hk/mithril/issues/1140): we have groomed the issue
  * [Make mithril-client crate a library#1141](https://github.com/input-output-hk/mithril/issues/1141): the issue was created and groomed
  * [Some end to end tests are flaky in the CI#1147](https://github.com/input-output-hk/mithril/issues/1147): the issue has been created

* Finally, we have discussed about the explorer for which many ideas have been raised lately. We think that we should probably use these ideas to design a v2. We will probably need support from UI designer for this

## 2023-08-07

* Today we have worked on the following PRs:
  * [Add snapshot archive verification #1138](https://github.com/input-output-hk/mithril/pull/1138): the PR is ready to be reviewed and includes a fix for the bug [Client fails to unpack some snapshot archive #1137](https://github.com/input-output-hk/mithril/issues/1137)
  * [Add network production runbooks for Aggregator #1086](https://github.com/input-output-hk/mithril/pull/1086): the PR is almost ready to be reviewed, and should be merged shortly
  * [Implement prometheus monitor for end to end tests #1139](https://github.com/input-output-hk/mithril/pull/1139): the draft PR has been created and will be ready for reviwe shortly
  * [ECS-3077 Apply style guide, tighten some sentences. #1130](https://github.com/input-output-hk/mithril/pull/1130): the PR has been reviewed and will be merged shortly
  * [TW review of references.md #1134](https://github.com/input-output-hk/mithril/pull/1134): the PR has been reviewed and will be merged shortly
  * [ECS-3078 review certificates.md, the description of the certificate c… #1135](https://github.com/input-output-hk/mithril/pull/1135): the PR has been reviewed and will be merged shortly
  * [ECS-3079 Review simulation document, apply style guide, some suggesti… #1136](https://github.com/input-output-hk/mithril/pull/1136): the PR has been reviewed and will be merged shortly

* Also, we have created the issue [Stabilize snapshot archive production in aggregator #1140](https://github.com/input-output-hk/mithril/issues/1140) that will provide along term fix to the creation of corrupted snapshot archives

## 2023-08-04

* Today we have created the following issues:
  * [Client fails to unpack some snapshot archive #1137](https://github.com/input-output-hk/mithril/issues/1137): we have discovered a problem on the archives that are produced by the `release-mainnet` network. We have been investigating the problem: we are able to reproduce the problem locally and are trying to understand the origin of the corruption of the archive. We will keep investigating next week
  * [Display a summary of signers before the full list #1133](https://github.com/input-output-hk/mithril/issues/1133)

* We have also worked on the following PRs:
  * [Speedup node bootstrap after client download #1132](https://github.com/input-output-hk/mithril/pull/1132): reviewed and merged
  * [ECS-3077 Apply style guide, tighten some sentences. #1130](https://github.com/input-output-hk/mithril/pull/1130): ready to be reviewed
  * [TW review of references.md #1134](https://github.com/input-output-hk/mithril/pull/1134): ready to be reviewed
  * [ECS-3078 review certificates.md, the description of the certificate c… #1135](https://github.com/input-output-hk/mithril/pull/1135): ready to be reviewed
  * [ECS-3079 Review simulation document, apply style guide, some suggesti… #1136](https://github.com/input-output-hk/mithril/pull/1136): weady to be reviewed

* We had planned to create a new pre-release for the `2331` distribution, but we decide to postpone it during the investigation of the bug with the corrupted archives. We will probably create this new pre-release early next week, which will not impact the expected date of release

* Additionally, we have groomed the issues:
  * [Errors refactoring #798](https://github.com/input-output-hk/mithril/issues/798)
  * [Add a rollback workflow in CI for testing-preview #1101](https://github.com/input-output-hk/mithril/issues/1101)
  * [Make client download and extract the archive simultaneously #1115](https://github.com/input-output-hk/mithril/issues/1115)

* Finally, we have checked if KES keys needed to be rotated on the test networks, which was not the case 

## 2023-08-03

* Today we have created a new pre-relase distribution [`2331.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2331.0-pre) that we are currently testing and that we expect to be released early next week

* Additionally, we have worked on the following PRs:
  * [Ingest metrics/logs in Grafana #1128](https://github.com/input-output-hk/mithril/pull/1128): the PR has been reviewed and merged, this closes issue [Ingest mainnet metrics/logs in Grafana #1122](https://github.com/input-output-hk/mithril/issues/1122)
  * [Add signers registered route to aggregator #1129](https://github.com/input-output-hk/mithril/pull/1129): the PR has been created, reviewed and merged :muscle: 
  * [Speedup node bootstrap after client download #1132](https://github.com/input-output-hk/mithril/pull/1132): the PR has been partially reviwed and should be merged shortly
  * [ECS-3077 Apply style guide, tighten some sentences. #1130](https://github.com/input-output-hk/mithril/pull/1130): the PR has been created and partially reviewed. It should be merged shortly

* We have also created the new issue [Add a clean file to extracted database in client #1131](https://github.com/input-output-hk/mithril/issues/1131): with this issue, the client will add a `clean` file to the extracted database folder, and thus allow the Cardano node to startup much rapidly by skipping the immutable files validation (which is not mandatory). Early tests have shown a drastic improvement in the startup time from more than `1h` to less than `5min` :partying_face: :muscle: 

* Finally, we have worked with the Hydra team to prepare a workshop where Mithril andHydar will be showcased

## 2023-08-02

* Today we have worked on the following PRs:
  * [Aggregator Stress Test - Phase 1 #1062](https://github.com/input-output-hk/mithril/pull/1062): we have paired on the PR and merged it. It closes the phase 1 of the issue [Design & implement stress test tool for aggregator #991](https://github.com/input-output-hk/mithril/issues/991)
  * [Simplify epoch type by implementing Deref & TryInto<i64> #1126](https://github.com/input-output-hk/mithril/pull/1126): the PR has been reviewed and merged
  * [Ingest metrics/logs in Grafana #1128](https://github.com/input-output-hk/mithril/pull/1128): the PR is ready to be reviewed

* We have also worked on the following issues:
  * [Create explorer page with registered signers #1097](https://github.com/input-output-hk/mithril/issues/1097): we have groomed the issue, and we have also started implementing the new route of the aggregator, and we will attempt to include it in the next distribution
  * [Record statistics about downloaded snapshot in aggregator #1127](https://github.com/input-output-hk/mithril/issues/1127): we have created and groomed the issue
  * [Simplify logs on the Signer/Aggregator #1106](https://github.com/input-output-hk/mithril/issues/1106): we have groomed the issue
  * [Use zstandard compression for snapshot archives #876](https://github.com/input-output-hk/mithril/issues/876): we have groomed the issue
  * [Signer can't sign with Invalid signature for party error#1125](https://github.com/input-output-hk/mithril/issues/1125): we have closed the issue

## 2023-08-01

* Today we have worked on the following PRs:
  * [Protocol key for Multi and Genesis signature #1124](https://github.com/input-output-hk/mithril/pull/1124): we have partially paired on this PR which has been reviewed and merged
  * [Update README #1118](https://github.com/input-output-hk/mithril/pull/1118): the PR has been reviewed and merged. This closes the epic [Release mainnet Mithril network #918](https://github.com/input-output-hk/mithril/issues/918)
  * [TW review of mithril-aggregator.md #1117](https://github.com/input-output-hk/mithril/pull/1117): the PR has been reviewed and merged
  * [TW review of mithril-signer.md #1120](https://github.com/input-output-hk/mithril/pull/1120): the PR has been reviewed and merged
  * [TW review of mithril-client.md #1121](https://github.com/input-output-hk/mithril/pull/1121): the PR has been reviewed and merged
  * [Getting started: capitalization edits #1119](https://github.com/input-output-hk/mithril/pull/1119): the PR has been reviewed and merged
  * [Update current documentation #1123](https://github.com/input-output-hk/mithril/pull/1123): the PR has been reviewed and merged
  * [Simplify epoch type by implementing Deref & TryInto<i64> #1126](https://github.com/input-output-hk/mithril/pull/1126): the PR has been created and is ready to be reviewed

* We have also worked on the following issues:
  * [release-preprod network stopped producing certificates #1114](https://github.com/input-output-hk/mithril/issues/1114): a quick fix has been implemented , and a long term fix (Cardano node upgrade to `8.1.2`) will be delivered with the next distribution
  * [Signer can't sign with Invalid signature for party error #1125](https://github.com/input-output-hk/mithril/issues/1125): the issue was created following the report of a problem by a SPO on the `mainnet`. The problem was identified and a fix has been implemented. We are waiting for a confirmation that the fix works with the next snapshots produced by the network. We have also crated a new [**Troubleshooting**](https://github.com/input-output-hk/mithril/labels/troubleshooting%20%3Asos%3A) label for issues of this type that will help us build a knowledge base
  * [Ingest mainnet metrics/logs in Grafana #1122](https://github.com/input-output-hk/mithril/issues/1122): a PR will be created shortly

# July 2023

## 2023-07-31

* As expected, the `release-mainnet` has produced its first multi-signatures and certificates on the `mainnet` yesterday :tada: :muscle: :rocket: !!!

* We have noticed a bug on the `release-preprod` network which is no longer producing certificates as detailed in this bug issue [release-preprod network stopped producing certificates #1114](https://github.com/input-output-hk/mithril/issues/1114). The problem has been mitigated and 2 certificates have been produced for the epoch 85. However, we are still investigating some troubles with the Cradano nodes not synchronizing properly

* We have worked on the  following PRs:
  * [Aggregator Stress Test #1062](https://github.com/input-output-hk/mithril/pull/1062): we have mob programmed on the PR and made good progress on signing immutable files and verifying that the certificate & artifacts are produced. We'll keep working on it this week during another session
  * [Factorize hardcoded keys #1109](https://github.com/input-output-hk/mithril/pull/1109): the PR was reviewed and merged
  * [Update Mainnet Beta Launch dev blog post #1113](https://github.com/input-output-hk/mithril/pull/1113): The PR has been reviewed and merged
  * [TW review of mithril-aggregator.md #1117](https://github.com/input-output-hk/mithril/pull/1117): the PR is ready to be reviewed and will be merged shortly

* Additionally, we have created the following issues:
  * [Add HATEOAS links to aggregator API endpoings #1112](https://github.com/input-output-hk/mithril/issues/1112) (was created by a SPO)
  * [Make client download and extract the archive simultaneously #1115](https://github.com/input-output-hk/mithril/issues/1115)
  * [Warmup cache for immutables signature in signer #1116](https://github.com/input-output-hk/mithril/issues/1116)

## 2023-07-28

* Today we have worked on the following PRs:
  * [Upgrade Cardano node to 8.1.2 #1092](https://github.com/input-output-hk/mithril/pull/1092): the PR has been reviewed and merged and closes the issue [Upgrade Cardano node to 8.1.2 #1090](https://github.com/input-output-hk/mithril/issues/1090)
  * [Common protocol key type for serialization of Stm types #1108](https://github.com/input-output-hk/mithril/pull/1108): we paired and merged this PR
  * [Factorize hardcoded keys #1109](https://github.com/input-output-hk/mithril/pull/1109): we paired on this PR which is ready to be reviewed
  * [Download last snapshot if latest is mentioned as digest in Snapshot download command #1110](https://github.com/input-output-hk/mithril/pull/1110): we paired on this PR which is still in draft

* We have created an issue related to a minor bug of the explorer [The release-mainnet network does not show up in the explorer #1111](https://github.com/input-output-hk/mithril/issues/1111)

* We have also noticed soem flakiness in the CI end to end tests. We will investigate further next week

* Additionally, We have also discussed about a new feature that would allow warm-up of the cache used by the signers to compute the hash of the immutable files. This could happen during the 2 epochs period during which the signer is not eligible yet to sign

* We have also checked that no KES keys needed to be rotated on the test SPOs that we run on the test networks

## 2023-07-27

* Today, we have mainly paired on the issue [Refactor (de)serialization of crypto entities #668](https://github.com/input-output-hk/mithril/issues/668) during 2 separate sessions:
  * We have added the new `ProtocolSingleSignature` implementation and replaced the`HexEncode` type where needed
  * We have refactored the `types` module in the `crypto_helper` module of the `mithril-common` crate
  * We have started implementing a type factorization for elegantly wrapping the STM native types into new generic `ProtocolKey<T>` types. This will avoid a lot of boilerplate code and a good framework for refactoring all the other types of this refactoring
  * The PR [single signature #1107](https://github.com/input-output-hk/mithril/pull/1107) has been reviewed and merged
  * We will keep working on this ticket next week

* We have also worked on these issues:
  * [Enhance Run a Mithril Signer node (SPO) guide #1055](https://github.com/input-output-hk/mithril/issues/1055): the PR [Enhance Run a Mithril Signer as an SPO guide #1071](https://github.com/input-output-hk/mithril/pull/1071) has been reviewed and merged
  * [Simplify logs on the Signer/Aggregator #1106](https://github.com/input-output-hk/mithril/issues/1106): the issue has been created and labelled with a new `UX/DevX` label

* Finally, we have prepared the sprint planning for the next iteration

## 2023-07-26

* Today we have worked on the following PRs:
  * [fix verification key (de)serialization #1088](https://github.com/input-output-hk/mithril/pull/1088): the PR was reviewed and merged, and fixed a critical bug
  * [Aggregator Stress Test #1062](https://github.com/input-output-hk/mithril/pull/1062): we paired on this PR and made good progress. We are now able to handle seamlessly 1000 signer registration in seconds. We'll keep 
  * [TW review #1087](https://github.com/input-output-hk/mithril/pull/1087): the PR was reviewed and merged
  * [Update Mainnet Beta Launch dev blog post #1084](https://github.com/input-output-hk/mithril/pull/1084): the PR was reviewed and merged
  * [Enhance Mithril relay configuration #1089](https://github.com/input-output-hk/mithril/pull/1089): the PR was reviewed and merged
  * [Remove legacy store adapters & fix prune of stake pool & epoch settings #1076](https://github.com/input-output-hk/mithril/pull/1076): the PR was reviewed and merged
  * [Add sign sub-command in aggregator genesis command #1082](https://github.com/input-output-hk/mithril/pull/1082): the PR was reviewed and merged
  * [Update dependencies #1093](https://github.com/input-output-hk/mithril/pull/1093): the PR was reviewed and merged
  * [Enhance Run a Mithril Signer as an SPO guide #1071](https://github.com/input-output-hk/mithril/pull/1071): the PR has been reviewed and is almost ready to be merged
  * [Upgrade Cardano node to 8.1.2 #1092](https://github.com/input-output-hk/mithril/pull/1092): the PR has been reviewed and ready to be merged

* We have also created the following issues:
  * [Upgrade Cardano node to 8.1.2 #1090](https://github.com/input-output-hk/mithril/issues/1090)
  * [Post deployment mainnet infrastructure #1091](https://github.com/input-output-hk/mithril/issues/1091)
  * [Make Multi Signer stateless in Aggregator #1094](https://github.com/input-output-hk/mithril/issues/1094)
  * [Provide progress information with --json option in Client #1095](https://github.com/input-output-hk/mithril/issues/1095)
  * [Expose Prometheus metrics for Mithril Signer/Relay/Aggregator #1096](https://github.com/input-output-hk/mithril/issues/1096)
  * [Create explorer page with registered signers #1097](https://github.com/input-output-hk/mithril/issues/1097)
  * [Design Signer Retirement mechanism #1098](https://github.com/input-output-hk/mithril/issues/1098)
  * [Document complete footprint of signer #1099](https://github.com/input-output-hk/mithril/issues/1099)
  * [Implement a resume download mechanism for client #1100](https://github.com/input-output-hk/mithril/issues/1100)
  * [Add a rollback workflow in CI for testing-preview #1101](https://github.com/input-output-hk/mithril/issues/1101)
  * [Get rid of unwrap/panic in database providers in aggregator #1102](https://github.com/input-output-hk/mithril/issues/1102)
  * [Add a non 404 status code on the aggregator endpoint #1103](https://github.com/input-output-hk/mithril/issues/1103)
  * [Resolve flaky test in the stm library on the CI #3853 #1104](https://github.com/input-output-hk/mithril/issues/1104)

## 2023-07-25

* Today, we have created the genesis certificate for the `release-mainnet` network :partying_face: :muscle:. We expect the first certificates to be produced at the end of the week

* We have closed the following issues:
  * [Debian package does not install cleanly on older ubuntu versions #834](https://github.com/input-output-hk/mithril/issues/834)
  * [Handle Secrets management #989](https://github.com/input-output-hk/mithril/issues/989)
  * [Prepare mainnet Mithril infrastructure #767](https://github.com/input-output-hk/mithril/issues/767)

* And we have created the following issues:
  * [Aggregator panics with new (de)serialization of ProtocolVerificationKey #1083](https://github.com/input-output-hk/mithril/issues/1083): a critical bug that prevented `testing-preview` aggregator from working
  * [Create Production Infrastructure Runbook #1085](https://github.com/input-output-hk/mithril/issues/1085)

* Additionally, we have worked on the following PRs:
  * [Aggregator Stress Test #1062](https://github.com/input-output-hk/mithril/pull/1062): we paired on this PR and fixed the problem that prevented the load tester to work for more than 50 signers. We have optimized and refactored the code to have a cleaner bootstrap sequence. Also we need to fix a bug that blocks signature registrations when more than 256 signers are used. We will keep working on it tomorrow
  * [Enhance Run a Mithril Signer as an SPO guide #1071](https://github.com/input-output-hk/mithril/pull/1071): the PR is pending review
  * [Remove legacy store adapters & fix prune of stake pool & epoch settings #1076](https://github.com/input-output-hk/mithril/pull/1076): the PR is ready to be merged
  * [Add sign sub-command in aggregator genesis command #1082](https://github.com/input-output-hk/mithril/pull/1082): the PR is ready to be merged
  * [Update Mainnet Beta Launch dev blog post #1084](https://github.com/input-output-hk/mithril/pull/1084): the PR is ready to be merged
  * [Add network production runbooks for Aggregator #1086](https://github.com/input-output-hk/mithril/pull/1086): a draft PR with the runbook written for creating the genesis certificate in production
  * [TW review #1087](https://github.com/input-output-hk/mithril/pull/1087): the PR is ready to be merged
  * [fix verification key (de)serialization #1088](https://github.com/input-output-hk/mithril/pull/1088): the PR that should fix the crashing aggregator on `testing-preview`. Once this is merged, we will be able to merge all the other pending PRs
  * [Enhance Mithril relay configuration #1089](https://github.com/input-output-hk/mithril/pull/1089): the PR is ready to be reviewed

## 2023-07-24

* Today we have worked on the following PRs:
  * [Aggregator Stress Test #1062](https://github.com/input-output-hk/mithril/pull/1062): we have paired on this PR during the team session and we have completed 2 new steps in the stress test scenario
  * [Ensemble/668/refacto crypto entities #1075](https://github.com/input-output-hk/mithril/pull/1075): we have reviewed and merged the PR. Unfortunately, it created panics on the `testing-preview` which is now down. We try to fix the problem in order to avoid a regenesis of the network :fire: 
  * [Bundle openssl with released binaries #1079](https://github.com/input-output-hk/mithril/pull/1079): the PR was reviewed and merged, and attempts to fix the bug issue [Shared library error in CI binaries #1073](https://github.com/input-output-hk/mithril/issues/1073). We will check with some SPO to confirm that the problem is fixed on their end
  * [Remove legacy store adapters & fix prune of stake pool & epoch settings #1076](https://github.com/input-output-hk/mithril/pull/1076): the PR was reviewed and will be merged shortly
  * [Add sign sub-command in aggregator genesis command #1082](https://github.com/input-output-hk/mithril/pull/1082): the PR is pending approval and will be merged shortly
  * [nix: improve caching strategy to share deps among artifacts. #1069](https://github.com/input-output-hk/mithril/pull/1069): the PR was reviewed and merged
  * [Enhance Run a Mithril Signer as an SPO guide #1071](https://github.com/input-output-hk/mithril/pull/1071): the PR is still in draft and we will keep working on it

## 2023-07-21 :rocket: 

* Today, we have officially launched the **Mithril Protocol’s Mainnet Beta** :muscle: :tada:. The aggregator of the `release-mainnet` network is up and running and runs the newly releasedd [`2329.0`](https://github.com/input-output-hk/mithril/releases/tag/2329.0) distribution. The first step is to get signer registrations before we can genesis its certificate chain. This is likely to occur as early next week. We have defined an expected timeline for the network to start producing certificates (as explained in this [dev blog post](https://mithril.network/doc/dev-blog/2023/07/21/mainnet-beta-launch)):

![mainnet-launch-timeline](https://github.com/input-output-hk/mithril/assets/5566665/a9982dc2-9bf2-4522-a8cd-479410d6ef1c)

* We have talked about some scenario that could happen on the `mainnet`, such as having signers registered but not signing 2 epochs later. Depending on the protocol parameters and their shares in the total stakes registered, this could prevent the network to sign properly (specially when the number of signers registered is low). We all agreed that this must be considered as an edge case that is part of the risk of running the protocol on the `mainnet`.However, if this occurs, we will probably have to re-genesis the chain and/or update protocol parameters. This lead us to decide that we will work on the redaction of specific maintenance procedure that will be compiled in a **Runbook**. Also, we will work on designing a mechanism that facilitates the retirement of a signer from the network in a fashion close to what is done on the Cardano network

* Some SPO have reported a bug for which the issue [Shared library error in CI binaries #1073](https://github.com/input-output-hk/mithril/issues/1073) has been created. It appears that the problem can be easily fixed by embedding the openssl in the binary builds (with a configuration in the `Cargo.toml`). We will implement this fix and probably create a fix for the `2329` distribution

* Additionally, we have worked on the following PRs:
  * [refacto crypto entities #1075](https://github.com/input-output-hk/mithril/pull/1075): pairing on the PR that needs to be reviewed before being merged
  * [Remove legacy store adapters & fix prune of stake pool & epoch settings #1076](https://github.com/input-output-hk/mithril/pull/1076): the PR was created and will be reviewed shortly
  * [Add release-mainnet configuration in documentation and explorer #1065](https://github.com/input-output-hk/mithril/pull/1065): the PR was reviewed and merged
  * [Update current documentation #1072](https://github.com/input-output-hk/mithril/pull/1072): the PR was reviewed and merged
  * [Add dev blog post for mainnet Beta launch #1074](https://github.com/input-output-hk/mithril/pull/1074): the PR was reviewed and merged

* Finally, we have verified if the KES keys of the SPOs of the Mithril networks should be rotated: this was not needed this week

## 2023-07-20

* Today we have paired on the following issues:
  * [Design & implement basic stress test tool for aggregator #991](https://github.com/input-output-hk/mithril/issues/991): we have made good progress and are now able to register signatures from simulated signers in the scenario implementation. We have noticed few problems with the number of signers (generation of the crypto materials) and with the handling of the signer registration that currently works only with a low runtime update frequency. We will keep working on this issue shortly
  * [Refactor (de)serialization of crypto entities #668](https://github.com/input-output-hk/mithril/issues/668): we also have made good progress and are close to having a first running version of the PoC we are working on with the `ProtocolVerificationKey` type. We will keep working on it shortly

* We have also worked on the following PRs:
  * [Fix crates versions not shown in release notes #1070](https://github.com/input-output-hk/mithril/pull/1070): reviewed and merged
  * [Minor editing tweaks to 'Welcome' #1068](https://github.com/input-output-hk/mithril/pull/1068): reviewed and merged
  * [Tech writing review #1067](https://github.com/input-output-hk/mithril/pull/1067): reviewed and merged
  * [nix: improve caching strategy to share deps among artifacts. #1069](https://github.com/input-output-hk/mithril/pull/1069): reviewed and merged
  * [Enhance Run a Mithril Signer as an SPO guide #1071](https://github.com/input-output-hk/mithril/pull/1071): draft PR was created

* Finally, we have monitored the [`2329.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2329.0-pre) pre-release which is working as expected. The multi platform client [test](https://github.com/input-output-hk/mithril/actions/runs/5620191558) has been launched and was successful. We should be able to release it and open the beta `mainnet` network tomorrow :muscle: 

## 2023-07-19

* Today, we have made two pairing sessions on the issue [Refactor (de)serialization of crypto entities #668](https://github.com/input-output-hk/mithril/issues/668). We have tried 2 different approache:
  * Using a custom `serde` attribute `with` to use a specific for serializing a `ProtocolVerificationKey` as `verification_key` instead of its serialized string version
  * And another that wraps the native STM `StmVerificationKeyPoP` in the `ProtocolVerificationKey` type that would be more than just an alias
  * Both approaches have advantages and drawbacks: we will keep working in an exploratory mode to find the optimal approach that will be then implemented on the other concerned types
  * We have pushed our work on this [ensemble/668/refacto_crypto_entities]( https://github.com/input-output-hk/mithril/compare/main...ensemble/668/refacto_crypto_entities) branch
 
* We have also created the pre-release for the new distribution [`2329.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2329.0-pre). It has been successfully deployed on the `pre-release-preview` network. This is also the release candidate for the **first Mithril distribution that runs on Cardano `mainnet`** that is scheduled to be launched in beta by end of week

* Finally, we have worked on the following PRs:
  * [Add mainnet verification keys & address in infrastructure #1063](https://github.com/input-output-hk/mithril/pull/1063): the PR was reviewed and merged
  * [Add release-mainnet deployment to CD #1066](https://github.com/input-output-hk/mithril/pull/1066): the PR was reviewed and merged
  * [Tech writing review #1064](https://github.com/input-output-hk/mithril/pull/1064): the PR was reviewed and merged

## 2023-07-18

* Today, we have groomed the issue [Refactor (de)serialization of crypto entities #668](https://github.com/input-output-hk/mithril/issues/668). We have decided to split it in 3 steps:
  * Step 1: PoC on `ProtocolVerificationKey` type with `JsonHex` (de)serialization only
  * Step 2: PoC on `ProtocolVerificationKey` type with `JsonHex` and `CborHex` (de)serializations (if it does not introduce too many complications)
  * Step 3: Apply new (de)serialization to all other crypto types

* We have also paired on the issue [Design & implement basic stress test tool for aggregator #991](https://github.com/input-output-hk/mithril/issues/991):
  * Finalized step 1: with the dynamic creation of a valid stake distribution, and used it in the cardano cli mock
  * Finalized step 4: with the successful signer registration of `100` signers :muscle: 
  * Finalized step 5: with controlling the epoch from the mock cardano cli
  * We have updated the draft PR [Aggregator Stress Test #1062](https://github.com/input-output-hk/mithril/pull/1062)
  * We will keep pairing on this issue in the following days

* We have also worked on the followign PRs:
  * [Tech writing review #1061](https://github.com/input-output-hk/mithril/pull/1061): the PR has been reviewed and merged, and the onboarding guide for SPO has been aligned with Cardano docs standards
  * [Add mainnet verification keys & address in infrastructure #1063](https://github.com/input-output-hk/mithril/pull/1063): the PR is ready for review
  * [Add mainnet configuration in documentation #1065](https://github.com/input-output-hk/mithril/pull/1065): the draft PR has been created and will be ready for review shortly

## 2023-07-17

* We have spent most of the day pairing on the issue [Design & implement basic stress test tool for aggregator#991](https://github.com/input-output-hk/mithril/issues/991):
  * We have consolidated the foundations of the stress tester in a separated binary directory
  * We have implemented custom arguments (with working default values)
  * The scenario execution is now cleaner and displays logs and loaders during execution
  * We have worked on a general wait function for calls on aggregator REST API as it a recurrent need in the scenario
  * We have discussed about how to compute the stake distribution for the generated signers: we have agreed that during the signer key registration preparation step, we will also generate the associated stake distribution in the expected JSON format. This stake distribution will be used as is by the mock cardano cli
  * We have created the draft PR [Aggregator Stress Test #1062](https://github.com/input-output-hk/mithril/pull/1062)

* We have also worked on:
  * Fixing new clippy warnings with the release of Rust `1.71.0` with the PR [Upgrade Rust 1.71.0 #1060](https://github.com/input-output-hk/mithril/pull/1060) which has been closed and merged
  * Preparing the `mainnet` infrastructure in the new GCP project. We will resume once we have enough rights to givemandatory roles to the service account

## 2023-07-13

* Today we have mostly paired on the issue [Design & implement basic stress test tool for aggregator#991](https://github.com/input-output-hk/mithril/issues/991):
  * We have fixed some problems when trying to run the load tester on devs computers
  * We have groomed the issue after the first exploratory phase, and we have defined the final expectations for the first version of the stress test
  * We will resume implementing the tool next week

* We have also worked on the following PRs:
  * [Aggregator refactoring: services and dependencies container #1057](https://github.com/input-output-hk/mithril/pull/1057): the PR has been reviewed and merged, this closes the issue [Refactor aggregator dependency injection and services #1058](https://github.com/input-output-hk/mithril/issues/1058)
  * [Add run-only option in mithril-end-to-end test #1052](https://github.com/input-output-hk/mithril/pull/1052): the PR has been reviwed and merged. This closes the issue [Add a run-only option in end to end test #1048](https://github.com/input-output-hk/mithril/issues/1048)
  * [Add min libc version to distribution release note #1056](https://github.com/input-output-hk/mithril/pull/1056): the PR has been reviewed and merged, and it adds a clear mention of the supported `glibc` versions in the release notes in GitHub

## 2023-07-12

* Today, we have worked on these PRs:
  * [Add monitoring loki endpoint #1046](https://github.com/input-output-hk/mithril/pull/1046): the PR has been closed and the loki endpoint has been added to the Grafan instance
  * [CI: Build linux binaries using ubuntu 20-04 and add vulnerabilities check #1043](https://github.com/input-output-hk/mithril/pull/1043): the PR has been merged and this closes the issues [Build static binaries in CI #874](https://github.com/input-output-hk/mithril/issues/874), [Check vulnerabilities in CI #1037](https://github.com/input-output-hk/mithril/issues/1037), [SQLite compatibility in aggregator #837](https://github.com/input-output-hk/mithril/issues/837) and should also close the bug [Debian package does not install cleanly on older ubuntu versions #834](https://github.com/input-output-hk/mithril/issues/834) :muscle: 
  * [Factorize crypto operation #1045](https://github.com/input-output-hk/mithril/pull/1045): the PR has been reviewed and merged. This closes the issue [Factorize protocol crypto operations #669](https://github.com/input-output-hk/mithril/issues/669)
  * [Add SPO On-boarding Guide #1051](https://github.com/input-output-hk/mithril/pull/1051): the PR has been reviewed and merged. The associated issue [Prepare SPO on-boarding guide #1049](https://github.com/input-output-hk/mithril/issues/1049) is now closed
  * [Add run-only option in mithril-end-to-end test #1052](https://github.com/input-output-hk/mithril/pull/1052):we paired on this PR that will be merged shortly

* We have also created the issue [Enhance 'Run a Mithril Signer node (SPO)' guide #1055](https://github.com/input-output-hk/mithril/issues/1055) in order to enhance the documentation of the setup of a signer node: we received feedback from some SPOs who were having troubles understanding the steps to accomplish with the setup 

## 2023-07-11

* We have worked on the following PRs:
  * [fix flaky end-to-end tests #1050](https://github.com/input-output-hk/mithril/pull/1050): the PR has been reviewed and merged and fixes the bug issue [E2E tests are flaky in CI #1023](https://github.com/input-output-hk/mithril/issues/1023) :muscle: 
  * [Add created_at field in Mithril Stake Distribution messages #1047](https://github.com/input-output-hk/mithril/pull/1047): the PR has been reviewed and merged. It closes the issue [Add created_at in Mithril Stake Distribution messages #1030](https://github.com/input-output-hk/mithril/issues/1030)
  * [CI: Build linux binaries using ubuntu 20-04 and add vulnerabilities check #1043](https://github.com/input-output-hk/mithril/pull/1043): the PR has been reviewed and validated. It will be merged tomorrow
  * [Add monitoring loki endpoint #1046](https://github.com/input-output-hk/mithril/pull/1046): the PR has been reviewed and is ready to be merged
  * [Factorize crypto operation #1045](https://github.com/input-output-hk/mithril/pull/1045): the PR needs final review and will be merged shortly
  * [Add SPO On-boarding Guide #1051](https://github.com/input-output-hk/mithril/pull/1051): the PR needs some fixes and will be ready to be merged tomorrow

* The following issues have been created:
  * [Prepare SPO on-boarding guide #1049](https://github.com/input-output-hk/mithril/issues/1049)
  * [Add a run-only option in end to end test #1048](https://github.com/input-output-hk/mithril/issues/1048)

## 2023-07-10

* We have worked on the following PRs:
  * [check epoch when validating certificate chain #1033](https://github.com/input-output-hk/mithril/pull/1033): the PR has been reviewed and merged. This closes the issue [Aggregator does not detect certificate chain epoch gap #952](https://github.com/input-output-hk/mithril/issues/952)
  * [Update Signer Deployment Models Firewall documentation #1042](https://github.com/input-output-hk/mithril/pull/1042): the PR has been reviewed and merged. It closes the issues [Add instructions to set firewall using iptables #1040](https://github.com/input-output-hk/mithril/issues/1040) and [Update ufw command to set firewall on Mithril Signer installation instructions #1041](https://github.com/input-output-hk/mithril/issues/1041)
  * [Add monitoring persistent storage #1039](https://github.com/input-output-hk/mithril/pull/1039): the PR has been reviewed and merged, and it adds persistent storage for monitoring data
  * [Add monitoring loki endpoint #1046](https://github.com/input-output-hk/mithril/pull/1046): a draft PR has been created in order to expose an external endpoint for gathering logs in Grafana
  * [CI: Build linux binaries using ubuntu 20-04 and add vulnerabilities check](https://github.com/input-output-hk/mithril/pull/1043): this PR has been drafted and is related to the issues [Build static binaries in CI #874](https://github.com/input-output-hk/mithril/issues/874) and [Check vulnerabilities in CI #1037](https://github.com/input-output-hk/mithril/issues/1037)

* We have also paired on the issue [Factorize protocol crypto operations #669](https://github.com/input-output-hk/mithril/issues/669): we have created the PR [Factorize crypto operation #1045](https://github.com/input-output-hk/mithril/pull/1045) that will be reviewed and merged shortly :muscle: 

## 2023-07-06

* We have worked on the following PRs:
  * [Fix QA issues #1034](https://github.com/input-output-hk/mithril/pull/1034): reviewed and merged the PR. It closes the newly created issue [Q&A followup fixes #1035](https://github.com/input-output-hk/mithril/issues/1035)
  * [Update dependencies #1036](https://github.com/input-output-hk/mithril/pull/1036): reviewed and merged the PR. It is an attempt to fix some vulnerabilities that were triggered in GitHub dependabot alert. We have also created a new issue [Check vulnerabilities in CI #1037](https://github.com/input-output-hk/mithril/issues/1037) that will help us know what vulnerabilities are fixed inside a PR
  * [check epoch when validating certificate chain #1033](https://github.com/input-output-hk/mithril/pull/1033): we have reviewed the PR which is almost ready to be merged (will be after fiew typos are fixed)
  
* We have also team paired on the following issues:
  * [Factorize protocol crypto operations #669](https://github.com/input-output-hk/mithril/issues/669): we have almost finished implementing the single signer builder, after we completed tests on the multi signer builder. We have scheduled a last pairing session early next week
  * [Design & implement basic stress test tool for aggregator #991](https://github.com/input-output-hk/mithril/issues/991): we have completed a first load test on the signer registration with more than 100 signers. We will conitnue working on this PoC shortly
  
* Finally, we have released the new `2327.0`(https://github.com/input-output-hk/mithril/releases/edit/2327.0) release :tada:, and we have updated the current version of the documentation with the PR [Update current documentation #1038](https://github.com/input-output-hk/mithril/pull/1038) which has been merged

## 2023-07-05

* We have worked on the following PRs:
  * [Fix documentation #1032](https://github.com/input-output-hk/mithril/pull/1032): this PR has been reviewed and merged, and it fixes some mistakes in the documentation (especially a configuration error of the new Mithril relay that was reported by a SPO)
  * [Fix failing end to end test in Hydra CI #1031](https://github.com/input-output-hk/mithril/pull/1031): this PR fixes a test that consistently failed only on the nix CI. It has been reviewed and merged
  * [Remove certificate hash from Artifact #1027](https://github.com/input-output-hk/mithril/pull/1027): this PR has been reviewed and merged, it closes the issue [Remove certificate hash from Artifact #932](https://github.com/input-output-hk/mithril/issues/932)

* We have kept working on the issues:
  * [Factorize protocol crypto operations #669](https://github.com/input-output-hk/mithril/issues/669): we paired on the issue, a PR will be available shortly (commits have been published on the branch https://github.com/input-output-hk/mithril/tree/ensemble/669/factorize-crypto-operation)
  * [Aggregator does not detect certificate chain epoch gap #952](https://github.com/input-output-hk/mithril/issues/952): a PR will be created shortly
  * [Design & implement basic stress test tool for aggregator #991](https://github.com/input-output-hk/mithril/issues/991): we paired on this issue and we will keep pairing tomorrow. We are still in an exploratory mode. We have committed on the branch https://github.com/input-output-hk/mithril/tree/ensemble/991-stress-test-aggregator

* Additionally, we have monitored the pre-release of the distribution [`2327.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2327.0-pre): everything looks good, we will keep monitoring tomorrow and expect the release to occur by end of week)

* Finally, we have created the issue [Add created_at in Mithril Stake Distribution messages #1030](https://github.com/input-output-hk/mithril/issues/1030)

## 2023-07-04

* We have worked on the following PRs:
  * [Add infrastructure monitoring #1026](https://github.com/input-output-hk/mithril/pull/1026): reviewed and merged the PR, which closes the issue [Add infrastructure monitoring #987](https://github.com/input-output-hk/mithril/issues/987)
  * [Signer verification key discrepancy #1028](https://github.com/input-output-hk/mithril/pull/1028): reviewed and merged the PR, which closes the bug issue [testing-preview network does not create certificates #1015](https://github.com/input-output-hk/mithril/issues/1015). We will keep monitoring that the problem does not occur again
  * [nix: increase cargo verbosity to avoid hitting max-silent-time #1029](https://github.com/input-output-hk/mithril/pull/1029): reviewed and merged the PR that should fix the timeouts on some hydra ci builds when Rust compilation takes longer than usual
  * [Remove certificate hash from Artifact #1027](https://github.com/input-output-hk/mithril/pull/1027): we have reviewed and worked on this PR. It should be merged shortly

* We have also kept working on the issues:
  * [Factorize protocol crypto operations #669](https://github.com/input-output-hk/mithril/issues/669): we have continued pairing on the issue. We will continue shortly and create a PR shortly
  * [Aggregator does not detect certificate chain epoch gap #952](https://github.com/input-output-hk/mithril/issues/952): a PR will be created shortly

* We have also created the new distribution pre-release [`2327.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2327.0-pre) that we expect to release by end of week

## 2023-07-03

* We have worked on the following issues:
  * [testing-preview network does not create certificates #1015](https://github.com/input-output-hk/mithril/issues/1015): after investigation, it appears that this problem that occurs sporadically is due to the current implementation of the verification key storer. We are working on a fix and a PR should be created tomorrow
  * [Add infrastructure monitoring #987](https://github.com/input-output-hk/mithril/issues/987): the prometheus endpoint is now able to scrape metrics from Cardano nodes. We are currently implementing logs gathering with promtail and loki. The draft PR has been updated and it should be ready to be reviewed tomorrow
  * [Remove certificate hash from Artifact #932](https://github.com/input-output-hk/mithril/issues/932): a PR has been created, but we need to do some refactoring on the message adapters to avoid using Serialize/DeSerialize traits when it is not mandatory. It should be ready for review tomorrow
  * [Deploy mainnet infrastructure #988](https://github.com/input-output-hk/mithril/issues/988): we have started to prepare the new production project on GCP for the `mainnet` aggregator
  * We have also started preparing the next distribution: we have made a test on a dev network to make sure that the re-computation of the hashes of the certificate chain is working properly on real networks data. This is the case: this will avoid to re-genesis the certificate chain. We will continue preparing the distribution tomorrow

# June 2023

## 2023-06-30

* We have reviewed the following PRs:
  * [Sqlite upgrade and bundling #1024](https://github.com/input-output-hk/mithril/pull/1024): it has been merged and is the first step of the issue [SQLite compatibility in aggregator #837](https://github.com/input-output-hk/mithril/issues/837)
  * [nix: bump nixpkgs to get newer rustc #1025](https://github.com/input-output-hk/mithril/pull/1025): it has been merged and should fix the failing jobs in the Hydra CI

* Additionally, we have worked on the following issues:
  * [Add infrastructure monitoring #987](https://github.com/input-output-hk/mithril/issues/987): a PR has been created and is still in draft
  * [Aggregator does not detect certificate chain epoch gap #952](https://github.com/input-output-hk/mithril/issues/952): a PR will be created shortly
  * [testing-preview network does not create certificates #1015](https://github.com/input-output-hk/mithril/issues/1015): the origin of the problem comes probably from the verification key store legacy implementation. We will migrate it to a database provider to fix the problem shortly
  * [Factorize protocol crypto operations #669](https://github.com/input-output-hk/mithril/issues/669): a PR will be created shortly

 * Finally, we have also verified if the KES keys of the SPOs of the Mithril networks should be rotated: the operational certificate has been renewed for the `Mithril Signer 1`, `Mithril Signer 2`, `Mithril Signer 3` in the `testing-preview` network

## 2023-06-29

* We have worked on the following PRs:
  * [Signer deployment model dev blog post #1016](https://github.com/input-output-hk/mithril/pull/1016): the PR has been reviewed and merged. It closed the issue [Announce the new signer deployment model in a dev blog post #1017](https://github.com/input-output-hk/mithril/issues/1017)
  * [Aggregator Recompute cert hash command #1013](https://github.com/input-output-hk/mithril/pull/1013): the PR has been reviewed and merged, and closed the issue [Add recompute-certificates-hash command to aggregator #1001](https://github.com/input-output-hk/mithril/issues/1001)
  * [Implement Mithril Relay in infra #1021](https://github.com/input-output-hk/mithril/pull/1021): the PR has been reviewed and merged, and closed the issue [Adapt infrastructure to use Mithril Relay #1018](https://github.com/input-output-hk/mithril/issues/1018) 
  * [retry when artifact creation failed #1019](https://github.com/input-output-hk/mithril/pull/1019): the PR has been reviewed and merged. It closed the issue [refactor download code in client #1010](https://github.com/input-output-hk/mithril/issues/1010)
  * [Update openapi spec examples #1020](https://github.com/input-output-hk/mithril/pull/1020): the PR has been reviewed and merged, and closed the issue [Update OpenAPI spec examples #1000](https://github.com/input-output-hk/mithril/issues/1000)
  * [Use cargo-nextest to run test on CI and reenable tests report #1022](https://github.com/input-output-hk/mithril/pull/1022): the PR has been created and will be reviwed shortly

* We have also paired on the [Factorize protocol crypto operations #669](https://github.com/input-output-hk/mithril/issues/669): a PR will be created shortly

* Additionally, we have created the bug issue [E2E tests are flaky in CI #1023](https://github.com/input-output-hk/mithril/issues/1023)

* Finally, we have prepared the next iteration :muscle: 

## 2023-06-28

* We have reviewed the following PRs:
  * [refactor client snapshot download #1012](https://github.com/input-output-hk/mithril/pull/1012): the PR has been merged which closes the issue 
  * [Update dependencies #1014](https://github.com/input-output-hk/mithril/pull/1014): the PR has been merged and fixes a vulnerability of `openssl` in Rust
  * [Aggregator Recompute cert hash command #1013](https://github.com/input-output-hk/mithril/pull/1013): the PR needs some changes which have been implemented and will be reviewed tomorrow. We expect the PR to be merged tomorrow as well
  * [retry when artifact creation failed #1019](https://github.com/input-output-hk/mithril/pull/1019): the PR has been created and will be reviewed shortly
  * [Signer deployment model dev blog post #1016](https://github.com/input-output-hk/mithril/tree/ensemble/991-stress-test-aggregator): the PR has been created and will be reviewed shortly

* Additionally, we have worked on the following issues:
  * [Design & implement basic stress test tool for aggregator #991](https://github.com/input-output-hk/mithril/issues/991): pairing on this issue and pushed some updates on the branch https://github.com/input-output-hk/mithril/tree/ensemble/991-stress-test-aggregator. We will keep on working on this first draft ofthe benchmark tool next week
  * [testing-preview network does not create certificates #1015](https://github.com/input-output-hk/mithril/issues/1015): this bug has been created and investigated. We understand what prevents the network from signing but we are still investigating why this occurred. A re-genesis of the network has been done and we expect to have it resume the production of certificates tomorrow
  * [Add infrastructure monitoring #987](https://github.com/input-output-hk/mithril/issues/987): a PR is in progress
  * [Adapt infrastructure to use Mithril Relay #1018](https://github.com/input-output-hk/mithril/issues/1018): a PR is in progress

## 2023-06-27

* We have reviewed and merged the following PRs:
  * [Clean pending_snapshot directory of aggregator #1011](https://github.com/input-output-hk/mithril/pull/1011): this closes issue [Clean pending_snapshot directory of aggregator #983](https://github.com/input-output-hk/mithril/issues/983)
  * [Fix darwin nix build #1008](https://github.com/input-output-hk/mithril/pull/1008): this fixes the problem that we had since yesterday where some hydra builds were not working

* We have also kept working on the issues:
  * [refactor download code in client#1010](https://github.com/input-output-hk/mithril/issues/1010): the PR [refactor client snapshot download #1012](https://github.com/input-output-hk/mithril/pull/1012) has been created and is ready to be reviewed. It will be merged shortly
  * [Add recompute-certificates-hash command to aggregator #1001](https://github.com/input-output-hk/mithril/issues/1001): a PR will be created shortly, and once it is merged, we will be able to create a new distribution
  * [Add infrastructure monitoring #987](https://github.com/input-output-hk/mithril/issues/987)

## 2023-06-26

* We have worked on the following PRs:
  * [Update dependencies #1009](https://github.com/input-output-hk/mithril/pull/1009): It has been merged and fixed some vulnerability of `openssl`, another got opened. We will create another PR shortly
  * [Fix master certificate retrieval #1007](https://github.com/input-output-hk/mithril/pull/1007): merged, and closes the critical bug [Computation of master certificate of an epoch is incorrect #1006](https://github.com/input-output-hk/mithril/issues/1006)
  * [Simplify aggregator integration tests #1003](https://github.com/input-output-hk/mithril/pull/1003): merged and brings some enhancement to the integration tests of the aggregator
  * [refactoring client #998](https://github.com/input-output-hk/mithril/pull/998): merged and closes the issue [Refactoring client #982](https://github.com/input-output-hk/mithril/issues/982)
  * [Fix flaky end to end tests #977](https://github.com/input-output-hk/mithril/pull/977): merged and closes the issue [End to end tests are flaky #954](https://github.com/input-output-hk/mithril/issues/954)

## 2023-06-23

* We have paired on troubleshooting the `testing-preview` aggregator that is unable to sign following the merge of the issue [Dates format is not standardized #946](https://github.com/input-output-hk/mithril/issues/946) and the re-genesis of the certificate chain that followed. We have understood the problem and created a critical bug for it in the issue [Computation of master certificate of an epoch is incorrect #1006](https://github.com/input-output-hk/mithril/issues/1006). The aggregator should be able to sign back tomorrow

* We have also reviewed the work on the issue [Refactoring client #982](https://github.com/input-output-hk/mithril/issues/982)

* Additionally , we have verified if the KES keys of the SPOs of the Mithril networks should be rotated: this was not needed this week

## 2023-06-22

* We have reviewed and merged the PRs:
  * [Uniformise datetime usage #994](https://github.com/input-output-hk/mithril/pull/994): this PR closes the issue [Dates format is not standardized #946](https://github.com/input-output-hk/mithril/issues/946). The `testing-preview` network has been re-genesis has there were breaking changes on the certificate chain
  * [Fix rfc3339 datetime migration #1005](https://github.com/input-output-hk/mithril/pull/1005): this PR is a fix on the migration from the PR #994 that inverted 2 fields when reimporting them in the signed entity table
  * [nix: bump crane to fix build. Add basic hydraJobs. #1002](https://github.com/input-output-hk/mithril/pull/1002)

* We have also groomed and sliced the issue [Factorize protocol crypto operations# 669](https://github.com/input-output-hk/mithril/issues/669) on which we will pair next week

* Finally, we have kept working on the issues:
  * [Refactoring client #982](https://github.com/input-output-hk/mithril/issues/982)
  * [End to end tests are flaky #954](https://github.com/input-output-hk/mithril/issues/954)

## 2023-06-21

* We have reviewed the following PRs:
  * [Signer deployment model #999](https://github.com/input-output-hk/mithril/pull/999): the PR has been merged and it closes the issue [Design recommended deployment model for SPOs on mainnet and preview/preprod #961](https://github.com/input-output-hk/mithril/issues/961)
  * [Uniformise datetime usage #994](https://github.com/input-output-hk/mithril/pull/994): the PR is ready to be merged and will be merged tomorrow (as it is a breaking change)
  * [refactoring client #998](https://github.com/input-output-hk/mithril/pull/998): the PR should be completed shortly

* The production signer deployment model is now ready to be tested by some SPO: we will create a post on the discord channel inviting them to test the unstable version of the signer on the `pre-release-preview` network 

* We have also created the issue [Add recompute-certificates-hash command to aggregator #1001](https://github.com/input-output-hk/mithril/issues/1001): this feature will help us avoid breaking changes such as those introduced in [Uniformise datetime usage #994](https://github.com/input-output-hk/mithril/pull/994) that requires a re-genesis of the certificate chain. We will postpone the new distribution until the feature is implemented (expected by EOW)

## 2023-06-20

* We have reviewed and merged the following PRs:
  * [Upgrade Cardano node to 8.1.1 #997](https://github.com/input-output-hk/mithril/pull/997): this closes the issue [Upgrade Cardano node to 8.1.1 #973](https://github.com/input-output-hk/mithril/issues/973)
  * [fix hanging critical error #996](https://github.com/input-output-hk/mithril/pull/996): this closes the critical bug issue [Aggregator does not exit on critical error #993](https://github.com/input-output-hk/mithril/issues/993)
  * [Add log with node version at startup in aggregator/signer #995]: this closes the issue [Log node version at startup in Aggregator/Signer #944](https://github.com/input-output-hk/mithril/issues/944)

* We also have created the following PRs that will be reviewed shortly:
  * [Uniformise datetime usage #994](https://github.com/input-output-hk/mithril/pull/994)
  * [refactoring client #998](https://github.com/input-output-hk/mithril/pull/998)
  * [Signer deployment model #999](https://github.com/input-output-hk/mithril/pull/999)

* We have groomed the issue [Refactoring client#982](https://github.com/input-output-hk/mithril/issues/982) and we will start working on it shortly and created the issue [Update OpenAPI spec examples #1000](https://github.com/input-output-hk/mithril/issues/1000)

## 2023-06-19

* We have reviewed and approved the PR [stake distribution artifact #980](https://github.com/input-output-hk/mithril/pull/980) which should be merged shortly

* We have talked about the issue [Certificate dates in metadata are not on the same timezone #946](https://github.com/input-output-hk/mithril/issues/946) and the difficulty that arose from migrating the database version table. We have decided to attempt to do it and postpone if it is to causing too much troubles

* During our team session, we have worked on the issue [Design & implement basic stress test tool for aggregator #991](https://github.com/input-output-hk/mithril/issues/991):
  * We have designed a load test architecture:
![Mithril](https://github.com/input-output-hk/mithril/assets/5566665/35ede8f2-70f7-4bb8-8329-c8af6f7970ed)
  * We have started implementing some functionalities in the branch [ensemble/991-stress-test-aggregator](https://github.com/input-output-hk/mithril/tree/ensemble/991-stress-test-aggregator). We will continue working on it on Friday

## 2023-06-16

* We have worked on the following issues:
  * [Refactor MithrilStakeDistribution entity #967](https://github.com/input-output-hk/mithril/issues/967): the PR [Greg/967/stake distribution artifact #980](https://github.com/input-output-hk/mithril/pull/980) has been created and is under review. It will be merged shortly
  * [Certificate dates in metadata are not on the same timezone #946](https://github.com/input-output-hk/mithril/issues/946): the PR [Uniformise datetime usage #994](https://github.com/input-output-hk/mithril/pull/994) has been drafted
  * [End to end tests are flaky #954](https://github.com/input-output-hk/mithril/issues/954): we are still working on fixing the multiplke sources of flakiness

* The following issues have been created:
  * [Aggregator does not exit on critical error#993](https://github.com/input-output-hk/mithril/issues/993): a critical bug has been created that blocks the production of certificates. We will fix it very shortly
  * [PoC Stress test tool with E2E test#991](https://github.com/input-output-hk/mithril/issues/991): a simple version of the stress test tool from the existing end to end test to be tested in a PoC

## 2023-06-15

* We have kept working on the issues:
  * [Certificate dates in metadata are not on the same timezone #946](https://github.com/input-output-hk/mithril/issues/946): we have decided to work with datetimes generated only by the Rust code in order to get consistent UTC datetimes. We will create an ADR to explicit this choice shortly
  * [Refactor MithrilStakeDistribution entity #967](https://github.com/input-output-hk/mithril/issues/967): we fixed some tests that were broken and we will have a PR ready for review shortly
  * [End to end tests are flaky #954](https://github.com/input-output-hk/mithril/issues/954): a first source of flakiness has been identified and is in the process of being fixed. We ahev also identified that there exists couple of other source of flakiness that we will also try to fix

* Also we have reviewed and merged the follwoing PRs:
  * [Fix aggregator SIGNING state dead-loop #985](https://github.com/input-output-hk/mithril/pull/985): this closes the issue [Aggregator does not always detect new immutable file #953](https://github.com/input-output-hk/mithril/issues/953) :tada: 
  * [Fix snapshot download command error with --download-dir option in client #981](https://github.com/input-output-hk/mithril/pull/981): this closes the issue [Client snapshot download command fails with option --download-dir #979](https://github.com/input-output-hk/mithril/issues/979)

* Additionally, we have created the following issues:
  * [Refactoring client #982](https://github.com/input-output-hk/mithril/issues/982)
  * [Clean pending_snapshot directory of aggregator #983](https://github.com/input-output-hk/mithril/issues/983)
  * [Add a retry mechanism for artifact creation in aggregator #984](https://github.com/input-output-hk/mithril/issues/984)
  * [Add Cloudflare protection of infrastructure #986](https://github.com/input-output-hk/mithril/issues/986)
  * [Add infrastructure monitoring #987](https://github.com/input-output-hk/mithril/issues/987)
  * [Deploy mainnet infrastructure #988](https://github.com/input-output-hk/mithril/issues/988)
  * [Handle Secrets management #989](https://github.com/input-output-hk/mithril/issues/989)

* Finally, we have discussed about the performance benchmark of the aggregator, and it seems that the end to end test that we are using could be a good starting point to provide a convenient first simple stress test tool. We will investigate on this further shortly 

## 2023-06-14

* We have kept working on the issues:
  * [Refactor MithrilStakeDistribution entity #967](https://github.com/input-output-hk/mithril/issues/967): a PR will be created shortly
  * [Certificate dates in metadata are not on the same timezone #946](https://github.com/input-output-hk/mithril/issues/946): a PR will be created shortly
  * [End to end tests are flaky #954](https://github.com/input-output-hk/mithril/issues/954): we are still experimenting and investigating in order to understand where the flakiness comes from
  * [Aggregator does not always detect new immutable file #953](https://github.com/input-output-hk/mithril/issues/953): we have closed the issue once again as the problem does not occur anymore

* We have also created a bug issue on the client that has been discovered while preparing the demo path: [Client snapshot download command fails with option --download-dir #979](https://github.com/input-output-hk/mithril/issues/979)

* Finally, we have worked on the demo path that we will shocase tomorrow: `Sign & restore multiple types of data on the devnet`
```
# Setup demo

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
#or
git clone git@github.com:input-output-hk/mithril.git

## Checkout correct branch
cd mithril/
git checkout 2bc2a383765c9ae98b6fcfa8896d4b1de203b09d

## Build docker images
cd mithril/
docker rmi $(docker images -q) --force
docker rm -vf $(docker ps -a -q)

### Build docker images distribution-1 (Thales era only)
rm -f mithril-aggregator/mithril-aggregator && rm -f mithril-signer/mithril-signer && rm -f mithril-client/mithril-client
make build && cp target/release/mithril-aggregator mithril-aggregator/mithril-aggregator && cp target/release/mithril-signer mithril-signer/mithril-signer && cp target/release/mithril-client mithril-client/mithril-client
docker image rm mithril/mithril-signer-demo mithril/mithril-client-demo mithril/mithril-aggregator-demo --force
docker build -t mithril/mithril-aggregator-demo -f mithril-aggregator/Dockerfile.ci .
docker build -t mithril/mithril-signer-demo -f mithril-signer/Dockerfile.ci .
docker build -t mithril/mithril-client-demo -f mithril-client/Dockerfile.ci .

---

# Demo: Run demo 
cd ../devnet-demo

## Create functions
function stop_devnet {
	./devnet-stop.sh
	docker stop $(docker ps -a -q)
	rm -rf artifacts/node-bft1/mithril/aggregator
	rm -rf artifacts/node-pool1/mithril/signer
	rm -rf artifacts/node-pool2/mithril/signer
	rm -rf artifacts/node-pool3/mithril/signer
}

function start_devnet {
  ./devnet-stop.sh && NODES=cardano SLOT_LENGTH=0.35 EPOCH_LENGTH=120 NUM_POOL_NODES=3 ./devnet-run.sh
}

function monitor_devnet {
  watch -c "NODES=cardano ./devnet-query.sh"
}

function epoch_devnet {
	CARDANO_NODE_SOCKET_PATH=artifacts/node-bft1/ipc/node.sock ./artifacts/cardano-cli query tip --cardano-mode --testnet-magic 42 | jq '.epoch'
}

function containers_list {
  watch -c "docker ps --format '{{.Names}} - {{.Status}}' | sort"
}

function container_up {
  DISTRIBUTION_VERSION=$1 ERA_READER_ADAPTER_PARAMS=$(cat era-markers/config.json) docker-compose -f docker-compose-demo.yaml --profile $2 up --remove-orphans --force-recreate -d --no-build
}

function container_down {
  docker stop $2-$1
}

function container_run {
  DISTRIBUTION_VERSION=$1 ERA_READER_ADAPTER_PARAMS=$(cat era-markers/config.json) docker-compose -f docker-compose-demo.yaml run $2 $3 $4 $5 $6 $7 $8 $9
}

function container_exec {
  docker exec -it $2-$1 $3 $4
}

function container_logs {
  docker logs -f $2-$1 2>/dev/null
}

function era_activate_thales {
	cat > era-markers/markers.json << EOF
[
	{"name": "thales", "epoch": 1}
]
EOF
	cat era-markers/markers.json | jq .
}

## Reset demo if needed
stop_devnet

## Start Cardano network
start_devnet

## Start Mithril network
era_activate_thales
container_up demo mithril-aggregator
container_up demo mithril-signer-1
container_up demo mithril-signer-2
container_up demo mithril-signer-3
container_run demo mithril-aggregator-genesis
containers_list

## Query Aggregator database
watch_query_aggregator_db_file watch.sql

## Client
## Config
AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator

### Commands Help
container_run demo mithril-client --help
container_run demo mithril-client snapshot --help
container_run demo mithril-client mithril-stake-distribution --help

## Snapshot Command
SNAPSHOT_DIGEST=$(curl -sL $AGGREGATOR_ENDPOINT/artifact/snapshots | jq -r '.[0].digest')
container_run demo mithril-client snapshot list
container_run demo mithril-client snapshot list --json > _ && cat _ | jq .
container_run demo mithril-client snapshot show $SNAPSHOT_DIGEST
container_run demo mithril-client snapshot show $SNAPSHOT_DIGEST --json > _ && cat _ | jq .
rm -rf ./download/db && container_run demo mithril-client snapshot download $SNAPSHOT_DIGEST --download-dir=/data/download
tree ./download/db

## Mithril Stake Distribution Command
MSD_HASH=$(curl -sL $AGGREGATOR_ENDPOINT/artifact/mithril-stake-distributions | jq -r '.[0].hash')
container_run demo mithril-client mithril-stake-distribution list
container_run demo mithril-client mithril-stake-distribution list --json > _ && cat _ | jq .
container_run demo mithril-client mithril-stake-distribution download $MSD_HASH --download-dir=/data/download
cat download/mithril_stake_distribution-$MSD_HASH.json | jq .
```

## 2023-06-13

* We have worked on the following issues:
  * [Aggregator does not always detect new immutable file #953](https://github.com/input-output-hk/mithril/issues/953): the problem does not occur anymore on the `testing-preview` network. We keep watching if it happens again, if this is the case we will keep investigating or we will close the issue
  * [End to end tests are flaky #954](https://github.com/input-output-hk/mithril/issues/954): after investigation, we have noticed that the aggregator is verifying single signature against the AVK of the previous epoch than the one that is expected. We are still trying to fix the problem
  * [Certificate dates in metadata are not on the same timezone #946](https://github.com/input-output-hk/mithril/issues/946): we have started working on the issue and we will likely align the usage of all datetimes with a PR to be created shortly. This will be a breaking change and will require a re-genesis of the certificate chains
  * [Refactor MithrilStakeDistribution entity #967](https://github.com/input-output-hk/mithril/issues/967): we have worked on this issue and a PR will be created shortly
  * [Design recommended deployment model for SPOs on mainnet and preview/preprod #961](https://github.com/input-output-hk/mithril/issues/961): the idea that we had to use a relay seems to be harder to implement than what we expected and we will likely implement proxy instead (which will require an update of the signer)

* We have also started brainstorming on the epic [Benchmark performances of Mithril Aggregator #904](https://github.com/input-output-hk/mithril/issues/904):
  * We need to run aggregator on one machine and the signers on another
  * We probably need more traces
  * How can we simulate 3K signers?
    * We could spoof real SPOs from a Cardano network, but it would create bias with the signer registration and would be hard to implement
    * A better idea is to use a fake Cardano cli:
      * It would behave deterministically on multiple machines (epoch, and immutable files could be based on time)
      * We would create in advance the cryptographic materials needed to register the signers
      * The stake distribution would be computed from this pre-generated signers
    * We can test:
      * Real signers: memory usage would be higher but the network would behave as in real life (with faster epoch)
      * Simulated signers: another program that would simulate the calls to the aggregator in a less realistic way, but with a finer control on some calls
      * We will probably experiment with both (depending on the needs/time)
      * A nice to have feature is to increase the numbers of signers during the test (in order to gradually reach the limit of the system)
  * What do we measure?
    * Is the service fulfilled?
      * Check if the certificates/artifacts are created at expected pace
      * Is the aggregator working properly when clients are retrieving artifacts/certificates
    * Spot bottlenecks?
      * Monitor aggregator physical resources (load, memory, i/o)
      * Monitor real curves under stress vs expected nominal curves
      * Keep logs and resources records out in a centralized repository for further analysis
      * Explore the tools that we will probably have to develop in order to analyze and extract information along the way
  * Other questions:
    * How to automate the stress tests (fully or partially)?
    * When to run the stress tests?
    * How to keep the tests up to date with new developments features of the networks?
 

## 2023-06-12

* We have reviewed and merged the following PRs:
  * [Fix Mithril Client multi-platform test workflow #965](https://github.com/input-output-hk/mithril/pull/965) which closes the issue [Fix Mithril Client multi-platform test with new client interface #956](https://github.com/input-output-hk/mithril/issues/956)
  * [add blog article about new client API #975](https://github.com/input-output-hk/mithril/pull/975): this PR and the PR below close the issue [Update client documentation #897](https://github.com/input-output-hk/mithril/issues/897) and the epic [Handle signed entity types in client #894](https://github.com/input-output-hk/mithril/issues/894)
  * [Update Mithril Client documentation #974](https://github.com/input-output-hk/mithril/pull/974)
  * [update client architecture documentation #976](https://github.com/input-output-hk/mithril/pull/976) which closes the issue [Update architecture documentations for new types of data #898](https://github.com/input-output-hk/mithril/issues/898) and epic [Design and implement generic signing/verification entity services #780](https://github.com/input-output-hk/mithril/issues/780) :partying_face: 

* We have kept working on the following issues:
  * [Certificate dates in metadata are not on the same timezone #946](https://github.com/input-output-hk/mithril/issues/946): we are assessing the problems linked to the way dates are handled and we will create a PR that fixes the problem. We will probably have to re-genesis the certificate chains with these modifications
  * [End to end tests are flaky #954](https://github.com/input-output-hk/mithril/issues/954): We have noticed that there exists a discrepancy between the epoch used to sign the messages in the signers and the epoch that is used to verify the signature received on the aggregator. A draft PR that partially fixes the problem has been created [Fix flaky end to end tests #977](https://github.com/input-output-hk/mithril/pull/977)

* We have also created the issue [Reactivate Publish Results job in CI #978](https://github.com/input-output-hk/mithril/issues/978)

## 2023-06-09

* We have reviewed and merged the following PRs:
  * [refacto digester #972](https://github.com/input-output-hk/mithril/pull/972): this closes the issue [Refactoring client #960](https://github.com/input-output-hk/mithril/issues/960)
  * [Enhance ImmutableDigesterError::NotEnoughImmutable error #971](https://github.com/input-output-hk/mithril/pull/971): this closes the issue [Enhance ImmutableDigesterError::NotEnoughImmutable error#969](https://github.com/input-output-hk/mithril/issues/969)
  * [Enhance terraform infrastructure #957](https://github.com/input-output-hk/mithril/pull/957) which closes the issue [Enhance terraform infrastructure #930](https://github.com/input-output-hk/mithril/issues/930). All the networks have been upgraded

* Additionally, we have noticed that the issue [Aggregator does not always detect new immutable file #953](https://github.com/input-output-hk/mithril/issues/953) is not fixed after applying the fix: it has been reopened and we will investigate further on the problem shortly

* Finally, we have also verified if the KES keys of the SPOs of the Mithril networks should be rotated: this was not needed this week

## 2023-06-08

* We have paired and merged the PR [Stake distribution client subcommand #966](https://github.com/input-output-hk/mithril/pull/966) that closes the issue [Create the sub-command for Mithril Stake Distribution in client #896](https://github.com/input-output-hk/mithril/issues/896) :tada:. We have also merged the PR [ete msd command #968](https://github.com/input-output-hk/mithril/pull/968) which closes the issue [Adapt end to end tests to handle new types of data #899](https://github.com/input-output-hk/mithril/issues/899)

* The issue [Aggregator does not always detect new immutable file #953](https://github.com/input-output-hk/mithril/issues/953) has also been closed following the merge of the PRs [Fix retrieve open message from correct epoch #964](https://github.com/input-output-hk/mithril/pull/964) and [Fix clean epoch Certifier service #970](https://github.com/input-output-hk/mithril/pull/970)

* We have also reviewed and validated the PR [Enhance terraform infrastructure #957](https://github.com/input-output-hk/mithril/pull/957) which will be merged tomorrow

* The issue [Upgrade Cardano node to 8.1.1 #973](https://github.com/input-output-hk/mithril/issues/973) was created following the pre-release of the Cardano node `8.1.0`. We will work on it shortly.

* Additionally, we have kept working on the issue [Fix Mithril Client multi-platform test with new client interface #956](https://github.com/input-output-hk/mithril/issues/956). We are fixing somerights problem on the Docker images when they restore/verify artifacts

* Finally, we have started workingon the issue [Design recommended deployment model for SPOs on mainnet and preview/preprod #961](https://github.com/input-output-hk/mithril/issues/961). We have opted for a design with a relay instead of a proxy and we will use the `socat` tool that is largely distributed with Linux: this will help us keep a very light setup procedure for the `mainnet`

## 2023-06-07

* We have paired on the PR [Stake distribution client subcommand #966](https://github.com/input-output-hk/mithril/pull/966) that relates to issue [Create the sub-command for Mithril Stake Distribution in client #896](https://github.com/input-output-hk/mithril/issues/896). The PR will be ready to merge shortly

* We have also worked on the issues:
  * [Enhance terraform infrastructure #930](https://github.com/input-output-hk/mithril/issues/930): PR is ready to be reviewed
  * [Fix Mithril Client multi-platform test with new client interface #956](https://github.com/input-output-hk/mithril/issues/956): PR has been created
  * [Aggregator does not always detect new immutable file #953](https://github.com/input-output-hk/mithril/issues/953): PR has been created
  * [End to end tests are flaky #954](https://github.com/input-output-hk/mithril/issues/954): under investigation
  * [Refactor MithrilStakeDistribution entity #967](https://github.com/input-output-hk/mithril/issues/967): created and we will work on it tomorrow

## 2023-06-06

* We have paired, reviewed and merged on the PR [refactoring client #963](https://github.com/input-output-hk/mithril/pull/963) which closes on task of the issue [Refactoring client #960](https://github.com/input-output-hk/mithril/issues/960)

* We have also paired on the [Create the sub-command for Mithril Stake Distribution in client #896](https://github.com/input-output-hk/mithril/issues/896) for which a PR will be created shortly

* We have also worked and reviewed the PR [Enhance terraform infrastructure #957](https://github.com/input-output-hk/mithril/pull/957). We will merge it shortly

* We have also done a test of performance of the computation of the stake distribution on the `mainnet` following the improvements done by the Cardano team and that will be released with the new `8.1.0` versio: we have noticed a drastic improvement that made the computation much faster to execute (`<1s` when it used to take `~1h`) :tada: This closes the issue [Check performance impact of new stake distribution command on the mainnet #962](https://github.com/input-output-hk/mithril/issues/962) and epic [Compute Stake Distribution for mainnet #880](https://github.com/input-output-hk/mithril/issues/880). We will rollout the Cardano `8.1.0` version on the Mithril networks as soon as it is released

## 2023-06-05

* We have reviewed and merged the [Upgrade Rust 1.70.0 #959](https://github.com/input-output-hk/mithril/pull/959) that closes the issue [CI tests fail with Rust 1.70.0 #958](https://github.com/input-output-hk/mithril/issues/958)

* We have created and groomed the following issues:
  * [Refactoring client #960](https://github.com/input-output-hk/mithril/issues/960)
  * [Design recommended deployment model for SPOs on mainnet and preview/preprod #961](https://github.com/input-output-hk/mithril/issues/961)
  * [Check performance impact of new stake distribution command on the mainnet #962](https://github.com/input-output-hk/mithril/issues/962)

* During our team session, we talked about:
  * Stake Distribution new computation and performances: we asked if the fix on the performance will be released with the new Cardano `8.1.0` and this will be the case :tada: (see https://github.com/input-output-hk/ouroboros-consensus/pull/92#issuecomment-1576848835)
  * New P2P configuration seems to not be completely deployed on the mainnet: this requires a different configuration for `mainnet` vs `preview`/`preprod`. We are waiting for a confirmation from the Cardano team
  * Rolling update strategy: we discussed about how we could test breaking changes with a rolling update strategy early in the testing process. An idea is to use an on demand test in the Github Actions that would run a end to end test with multiple signers of 2 different distributions and would make sure that the aggregator is able to produce certificates/artifacts (with specific protocol parameters to make sure all signers contribute in order to produce a valid multi signature). Another option that we explored is a blue-green strategy, but given the epoch duration it does not look very efficient to test rapidly the upgrades
  * Hosting of `mainnet` Aggregator: the best option seems to keep ops on dev side at first with same SLO/SLA as for test networks, and work hand in hand with ops to implement best practices for monitoring/alerting and prepare for higher SLO
  * We also talked about testing the implementation of a client compiled in WASM that would run in the browser (but we need to test that this is possible with the current cryptographic backend)

## 2023-06-02

* We have noticed that the CI is broken and fails on Rust tests following upgrade to version `1.70.0`. The issue [CI tests fail with Rust 1.70.0 #958](https://github.com/input-output-hk/mithril/issues/958) has been created and we will fix the problem shortly

* We have worked on the issue [Enhance terraform infrastructure #930](https://github.com/input-output-hk/mithril/issues/930) and a PR [Enhance terraform infrastructure #957](https://github.com/input-output-hk/mithril/pull/957) has been created

* Finally, we have also verified if the KES keys of the SPOs of the Mithril networks should be rotated: the operational certificate has been renewed for the `Mithril Signer 2` in the `release-preprod` network

## 2023-06-01

* We have paired, reviewed and merged the PR [mithril client snapshot commands #951](https://github.com/input-output-hk/mithril/pull/951) which closes the issues:
  * [Create the sub-command for Cardano Immutable Files Full in client #895](https://github.com/input-output-hk/mithril/issues/895) 
  * [Add export path in Client CLI #512](https://github.com/input-output-hk/mithril/issues/512)

* We have also created the following issues for the next iteration(s):
  * [Aggregator does not detect certificate chain epoch gap #952](https://github.com/input-output-hk/mithril/issues/952)
  * [Aggregator does not always detect new immutable file #953](https://github.com/input-output-hk/mithril/issues/953)
  * [End to end tests are flaky #954](https://github.com/input-output-hk/mithril/issues/954)
  * [Fix Mithril Client multi-platform test with new client interface #956](https://github.com/input-output-hk/mithril/issues/956)
  * [Sign Cardano Stake Distribution new type of data #955](https://github.com/input-output-hk/mithril/issues/955)

# May 2023

## 2023-05-31

* We have reviewed and merged:
  * PR [Add Certificate list route to aggregator REST API #949](https://github.com/input-output-hk/mithril/pull/949) which closes the issue [Adapt the aggregator REST API to list certificates #892](https://github.com/input-output-hk/mithril/issues/892)
  * PR [Update dependencies & rotate current doc #950](https://github.com/input-output-hk/mithril/pull/950)

* We have also kept pairing on the issue [Create the sub-command for Cardano Immutable Files Full in client #895](https://github.com/input-output-hk/mithril/issues/895): we have created the PR [Ensemble/895/mithril client snapshot commands #951](https://github.com/input-output-hk/mithril/pull/951) which will be merged shortly

## 2023-05-30

* We have released the new distribution [`2321.1`](https://github.com/input-output-hk/mithril/releases/tag/2321.1) on the `release-preprod` network, and we will monitor that everything works as expected in the coming days (especially at next epoch transition)

* We have merged the following PRs:
  * [Fix curl commands for latest snapshot digest in docs #943](https://github.com/input-output-hk/mithril/pull/943)
  * [Update Mithril logo #940](https://github.com/input-output-hk/mithril/pull/940)

* Additionally, we have paired on the issues:
  * [Create the sub-command for Cardano Immutable Files Full in client #895](https://github.com/input-output-hk/mithril/issues/895): the PR is almost ready and should be created shorlty
  * [Add export path in Client CLI #512](https://github.com/input-output-hk/mithril/issues/512): done in the same PR
  * [Adapt end to end tests to handle new types of data #899](https://github.com/input-output-hk/mithril/issues/899): partially done in the same PR
  * [Update client documentation #897](https://github.com/input-output-hk/mithril/issues/897): partially done in the same PR
  * [Update architecture documentations for new types of data #898](https://github.com/input-output-hk/mithril/issues/898): partially done in the same PR

* Finally, we have also reviewed the issues:
  * [Adapt the aggregator REST API to list certificates #892](https://github.com/input-output-hk/mithril/issues/892): we reviewed and applied some review comments on the PR [Add Certificate list route to aggregator REST API #949](https://github.com/input-output-hk/mithril/pull/949). It should be ready for being merged tomorrow
  * [Switch to Pythagoras era #941](https://github.com/input-output-hk/mithril/issues/941): we will postpone this issue as we probably need a broader scope for it (and alos it is not any more required to release `2321` distribution)

## 2023-05-26

* We have noticed that there was a breaking change of the ledger state between Cardano node versions `1.35.7` and `8.0.0` which makes the node replay all blocks to rebuild the ledger state when being restored from an archive that was created by another version of the Cardano node. In order to mitigate the problem, we have created the following issues:
  * [Make Cardano node version part of the Mithril network configuration #947](https://github.com/input-output-hk/mithril/issues/947)
  * [Add aggregator Cardano node version in snapshot artifact #948](https://github.com/input-output-hk/mithril/issues/948)
  * We also think that the Cardano node update should warn from such breaking changes

* We have noticed some flakiness on the CI end to end tests, we are investigating the problem and we will create a fix shortly

* We have worked on the issue [Adapt the aggregator REST API to list certificates #892](https://github.com/input-output-hk/mithril/issues/892) and a draft PR [Add Certificate list route to aggregator REST API #949](https://github.com/input-output-hk/mithril/pull/949) has been created

* We have created the following optimization issues:
  * [Log node version at startup in Aggregator/Signer #944](https://github.com/input-output-hk/mithril/issues/944)
  * [Aggregator REST API should run if Cardano node is down #945](https://github.com/input-output-hk/mithril/issues/945)
  * [Certificate dates in metadata are not on the same timezone #946](https://github.com/input-output-hk/mithril/issues/946)

* We have created a PR [Fix curl commands for latest snapshot digest in docs #943](https://github.com/input-output-hk/mithril/pull/943) that fixes some commands of the documentation that were not working since our latest pre-release

* Finally, we have also verified if the KES keys of the SPOs of the Mithril networks should be rotated: this was not needed this week

## 2023-05-25

* We have noticed some problems on the [`2321.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2321.0-pre) pre-release :
  * A breaking change has been introduced without creating a new era (bump of Open API version): this has lead to the signers running previous version to be prevented from communicating with the aggregator on the `pre-release-preview` network
  * In order to fix the problem, a fix has been created shortly with the [`2321.1-pre`](https://github.com/input-output-hk/mithril/releases/tag/2321.1-pre), and the signers running the previous versions were back up again shortly after deployment
  * Another issue has been identified: the signature of a new type should also have been included in a new era. Given the current protocol parameters of the network, until 3 signers are running the new version the open message certifying the Mithril Stake Distribution at the beginning of epochs got stuck and blocked the queue of open messages. A manual intervention has enabled the network to resume certifying.
  * We have decided to postpone the release `2321` until the service is operating properly
  * We have created the issue [Switch to Pythagoras era #941](https://github.com/input-output-hk/mithril/issues/941) and created the associated PR [Create new Pythagoras era #942](https://github.com/input-output-hk/mithril/pull/942)
  * Also it appears that from time to time, the open message queue is stuck and that the new immutable files are not detected properly. A restart of the aggregator fixes the problem. We are investigating this problem and we will also create an issue.

* We have also created a PR to update the Mithril log on our websites [Update Mithril logo #940](https://github.com/input-output-hk/mithril/pull/940)

## 2023-05-24

* We have reviewed and merged the following issues:
  * [Enhance state machines Aggregator/Signer #933](https://github.com/input-output-hk/mithril/issues/933): the PR [Update state machines runtime in Aggregator/Signer #934](https://github.com/input-output-hk/mithril/pull/934) has been reviewed and merged
  * [Upgrade Cardano node to 8.0.0#920](https://github.com/input-output-hk/mithril/issues/920): the PR [Upgrade Cardano node to 8.0.0 #922](https://github.com/input-output-hk/mithril/pull/922) has been reviewed and merged
  * [Replace current_beacon with current_epoch in aggregator runtime #935](https://github.com/input-output-hk/mithril/issues/935): the issue has been created

* We have also continued pairing on the issue [Create the sub-command for Cardano Immutable Files Full in client #895](https://github.com/input-output-hk/mithril/issues/895) and worked on the refactoring of the commands. A PR will be created shortly.

* Finally, we have created a new distribution pre-release [`2321.0-pre`](https://github.com/input-output-hk/mithril/releases/tag/2321.0-pre) that has been deployed on the `pre-release-preview` network

## 2023-05-23

* We have continued pairing on the issue [Create the sub-command for Cardano Immutable Files Full in client #895](https://github.com/input-output-hk/mithril/issues/895) which requires a refactoring of the client. We will create the associated PR tomorrow. In the mean time, we have pushed the WIP work on this [branch](https://github.com/input-output-hk/mithril/compare/main...ensemble/895/mithril_client_snapshot_commands)

* We have also worked on the issues:
  * [Enhance state machines Aggregator/Signer #933](https://github.com/input-output-hk/mithril/issues/933): created the issue and the PR [Update state machines runtime in Aggregator/Signer #934](https://github.com/input-output-hk/mithril/pull/934) which is ready to be reviewed
  * [Upgrade Cardano node to 8.0.0 #920](https://github.com/input-output-hk/mithril/issues/920): the PR [Upgrade Cardano node to 8.0.0 #922](https://github.com/input-output-hk/mithril/pull/922) is ready to be reviewed
  * [Update architecture documentations for new types of data #898](https://github.com/input-output-hk/mithril/issues/898): in progress

## 2023-05-22

* We have reviewed and merged the PR [rename signed entity service #929](https://github.com/input-output-hk/mithril/pull/929) which closes the issue [Enhance MessageAdapter for Artifact in aggregator REST API #925](https://github.com/input-output-hk/mithril/issues/925)

* The issue [Remove certificate hash from Snapshot #932](https://github.com/input-output-hk/mithril/issues/932) has been created and we will attempt to work on it during this iteration

* We have also paired on the issues:
  * [Create the sub-command for Cardano Immutable Files Full in client #895](https://github.com/input-output-hk/mithril/issues/895): we started adapting the client to handle mutiple commands and a PR will be created shortly
  * [Upgrade Cardano node to 8.0.0 #920](https://github.com/input-output-hk/mithril/issues/920): we have worked on the modification of the 
aggregator state machine required for this update, and started implement it
![Mithril](https://github.com/input-output-hk/mithril/assets/5566665/0210024e-6fa8-4427-a510-5a66b5d8cbb4)

 
## 2023-05-17

* We have paired on the issue [Enhance MessageAdapter for Artifact in aggregator REST API#925](https://github.com/input-output-hk/mithril/issues/925) and the PR [rename signed entity service #929](https://github.com/input-output-hk/mithril/pull/929) is almost ready to be merged

* We have created a fix for the backward compatibility of the stake distribution computation with the new cardano cli command in the PR [Fix stake distribution computation for zero stake pools #931](https://github.com/input-output-hk/mithril/pull/931) which has been reviewed and merged: the zero stake pools must be removed from the computation or it could lead to a discrepancy of the AVK between new and legacy computations

* We have also created the issue [Enhance terraform infrastructure #930](https://github.com/input-output-hk/mithril/issues/930)

## 2023-05-16

* We have worked on the following issues:
  * We have fixed a problem with handling of legacy snasphot routes in the aggregator with the PR [Fix legacy snapshot routes redirect #926](https://github.com/input-output-hk/mithril/pull/926) which was reviwed and merged
  * We have created and paired on the technical issue [Enhance MessageAdapter for Artifact in aggregator REST API #925](https://github.com/input-output-hk/mithril/issues/925). The PR [rename signed entity service #929](https://github.com/input-output-hk/mithril/pull/929) has been created and we will keep working on it tomorrow
  * We have created and worked on the issue [Adapt the explorer to handle new aggregator /artifact routes #927](https://github.com/input-output-hk/mithril/issues/927), the PR [Add mithril stake distribution to explorer #928](https://github.com/input-output-hk/mithril/pull/928) has been created, reviewed and merged. The new version of the explorer is now live on https://mithril.network/explorer :rocket: 

* We have also prepared the demo path for the iteration:
1. Introduction
1. Explanation of the framework for signing multiple types of data
1. Showcase of a Mithril network signing 2 types of data on a `devnet`
1. Next steps
1. Q&A
1. Conclusion

![Mithril](https://github.com/input-output-hk/mithril/assets/5566665/b94322ea-0312-4025-83a2-b3c3f0cf458c)

```
# Demo: Sign multiple types of data

---

# Setup demo

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
#or
git clone git@github.com:input-output-hk/mithril.git

## Checkout correct branch
cd mithril/
git switch jpraynaud/920-upgrade-cardano-node-8.0.0 
git cherry-pick 180f137b4ad5be6fdaaaebbfb7dc09049e1f24e9
cargo build --release

## Build docker images
cd mithril/
docker rmi $(docker images -q) --force
docker rm -vf $(docker ps -a -q)

### Build docker images distribution-1 (Thales era only)
rm -f mithril-aggregator/mithril-aggregator && rm -f mithril-signer/mithril-signer && rm -f mithril-client/mithril-client
make build && cp target/release/mithril-aggregator mithril-aggregator/mithril-aggregator && cp target/release/mithril-signer mithril-signer/mithril-signer && cp target/release/mithril-client mithril-client/mithril-client
docker image rm mithril/mithril-signer-demo mithril/mithril-client-demo mithril/mithril-aggregator-demo --force
docker build -t mithril/mithril-aggregator-demo -f mithril-aggregator/Dockerfile.ci .
docker build -t mithril/mithril-signer-demo -f mithril-signer/Dockerfile.ci .
docker build -t mithril/mithril-client-demo -f mithril-client/Dockerfile.ci .

---

# Demo: Run demo 
cd ../devnet-demo

## Create functions
function stop_devnet {
	./devnet-stop.sh
	docker stop $(docker ps -a -q)
	rm -rf artifacts/node-bft1/mithril/aggregator
	rm -rf artifacts/node-pool1/mithril/signer
	rm -rf artifacts/node-pool2/mithril/signer
	rm -rf artifacts/node-pool3/mithril/signer
}

function start_devnet {
  ./devnet-stop.sh && NODES=cardano SLOT_LENGTH=0.35 EPOCH_LENGTH=120 NUM_POOL_NODES=3 ./devnet-run.sh
}

function monitor_devnet {
  watch -c "NODES=cardano ./devnet-query.sh"
}

function epoch_devnet {
	CARDANO_NODE_SOCKET_PATH=artifacts/node-bft1/ipc/node.sock ./artifacts/cardano-cli query tip --cardano-mode --testnet-magic 42 | jq '.epoch'
}

function containers_list {
  watch -c "docker ps --format '{{.Names}} - {{.Status}}' | sort"
}

function container_up {
  DISTRIBUTION_VERSION=$1 ERA_READER_ADAPTER_PARAMS=$(cat era-markers/config.json) docker-compose -f docker-compose-demo.yaml --profile $2 up --remove-orphans --force-recreate -d --no-build
}

function container_down {
  docker stop $2-$1
}

function container_run {
  DISTRIBUTION_VERSION=$1 ERA_READER_ADAPTER_PARAMS=$(cat era-markers/config.json) docker-compose -f docker-compose-demo.yaml run $2 $3 $4
}

function container_exec {
  docker exec -it $2-$1 $3 $4
}

function container_logs {
  docker logs -f $2-$1 2>/dev/null
}

function monitor_versions {
  watch -c "./sqlite3 -table -batch artifacts/node-bft1/mithril/aggregator/stores/monitoring.sqlite3 < stake_signer_version.sql | head -n 50"
}

function era_activate_thales {
	cat > era-markers/markers.json << EOF
[
	{"name": "thales", "epoch": 1}
]
EOF
	cat era-markers/markers.json | jq .
}

function era_announce_pythagoras {
	cat > era-markers/markers.json << EOF
[
	{"name": "thales", "epoch": 1},
	{"name": "pythagoras", "epoch": null}
]
EOF
	cat era-markers/markers.json | jq .
}

function era_activate_pythagoras {
	EPOCH_ERA_SWITCH=$(( $(epoch_devnet) + 1))
	cat > era-markers/markers.json << EOF
[
	{"name": "thales", "epoch": 1},
	{"name": "pythagoras", "epoch": $EPOCH_ERA_SWITCH}
]
EOF
	cat era-markers/markers.json | jq .
}

function era_remove_thales {
	EPOCH_ERA_SWITCH=$(( $(epoch_devnet) - 1))
	cat > era-markers/markers.json << EOF
[
	{"name": "pythagoras", "epoch": $EPOCH_ERA_SWITCH}
]
EOF
	cat era-markers/markers.json | jq .
}

function query_aggregator_db {
	sqlite3 ./artifacts/node-bft1/mithril/aggregator/stores/aggregator.sqlite3 $1
}

function query_aggregator_db_file {
	sqlite3 -table ./artifacts/node-bft1/mithril/aggregator/stores/aggregator.sqlite3 < $1
}

function watch_query_aggregator_db_file {
	watch -c "sqlite3 -table ./artifacts/node-bft1/mithril/aggregator/stores/aggregator.sqlite3 < $1"
}

function list_certificates {
	curl -s http://localhost:8080/aggregator/certificates | jq '.[0:5]'
}

function get_certificate {
	curl -s http://localhost:8080/aggregator/certificate/$1 | jq .
}

function list_artifact_cardano_immutable_files_full_snapshots {
	curl -s http://localhost:8080/aggregator/artifact/snapshots | jq '.[0:5]'
}

function get_artifact_cardano_immutable_files_full_snapshot {
	curl -s http://localhost:8080/aggregator/artifact/snapshot/$1 | jq .
}

function list_artifact_mithril_stake_distributions {
	curl -s http://localhost:8080/aggregator/artifact/mithril-stake-distributions | jq '.[0:5]'
}

function get_artifact_mithril_stake_distribution {
	curl -s http://localhost:8080/aggregator/artifact/mithril-stake-distribution/$1 | jq .
}

## Reset demo if needed
stop_devnet

## Start Cardano network
start_devnet

## Start Mithril network
era_activate_thales
container_up demo mithril-aggregator
container_up demo mithril-signer-1
container_up demo mithril-signer-2
container_up demo mithril-signer-3
container_run demo mithril-aggregator-genesis
containers_list
container_logs demo mithril-signer-1 

## Query Aggregator database
query_aggregator_db ".tables"
query_aggregator_db ".schema"
query_aggregator_db_file entity_types.sql
watch_query_aggregator_db_file watch.sql

## List Signed Artifacts / Mithril Stake Distribution
list_artifact_mithril_stake_distributions
LAST_MITHRIL_STAKE_DISTRIBUTION=$(list_artifact_mithril_stake_distributions | jq -r '.[0'])
get_artifact_mithril_stake_distribution  $(echo $LAST_MITHRIL_STAKE_DISTRIBUTION | jq -r '.hash')
get_certificate $(echo $LAST_MITHRIL_STAKE_DISTRIBUTION | jq -r '.certificate_hash')

## List Signed Artifacts / Cardano Immutable Files Full Snapshot
list_artifact_cardano_immutable_files_full_snapshots
LAST_CARDANO_IMMUTABLE_FILES_FULL_SNAPSHOT=$(list_artifact_cardano_immutable_files_full_snapshots | jq -r '.[0'])
get_artifact_cardano_immutable_files_full_snapshot $(echo $LAST_CARDANO_IMMUTABLE_FILES_FULL_SNAPSHOT | jq -r '.digest')
get_certificate $(echo $LAST_CARDANO_IMMUTABLE_FILES_FULL_SNAPSHOT | jq -r '.certificate_hash')

```

## 2023-05-15

* We have reviewed and merged the PR [Implement new Stake Distribution computation #921](https://github.com/input-output-hk/mithril/pull/921) which closes the issue [Implement new stake distribution computation in the ChainObserver #919](https://github.com/input-output-hk/mithril/issues/919)

* We have also reviewed, paired and merged the PR [Implement Artifact routes #924](https://github.com/input-output-hk/mithril/pull/924) which closes the issue [Adapt the aggregator REST API to retrieve list/detail of signed entities by signed entity type #893](https://github.com/input-output-hk/mithril/issues/893)

* Additionally, during our team session we have discussed about the following topics:
  * Cardano cli command performance issue for computing the stake distribution: even though the new command is much faster that the previous computation we used, it still takes `1 h` on the `mainnet` to be computed with `2` cores used at `100%`. This performance should be fixed when we release for the `mainnet` as we want to minimize the performance impact of a Mithril signer on a Cardano block producing node. We will file an issue on the Cardano node repository
  * We have also talked about the assumption that we can make regarding honest Cardano stakes and we will probably keep a `60-65%` assumption
  * Regarding KYC for the SPOs, we think that:
    * SPOs that will be whitelisted at launch, should benefit from a `Pioneer` badge that identifies them as "trusted" parties
    * We could probably also provide a badge for them to display on their website
    * We could work with [Pool Tool](https://pooltool.io/), [Cexplorer](https://cexplorer.io/) and [Blockforst](https://blockfrost.io/) to implement tools that provide visibility for the SPOs involved in Mithril

* Finally, we have reviewed and merged the PR [Update dependencies #923](https://github.com/input-output-hk/mithril/pull/923)

## 2023-05-12

* We have worked on the following issues:
  * [Implement new stake distribution computation in the ChainObserver #919](https://github.com/input-output-hk/mithril/issues/919): the PR [Implement new Stake Distribution computation #921](https://github.com/input-output-hk/mithril/pull/921) is ready to be reviewed
  * [Upgrade Cardano node to 8.0.0 #920](https://github.com/input-output-hk/mithril/issues/920): the end to end test has been accelerated and now takes `~1'30"`, when it used to take `2'30"` :muscle: . However, there are some modifications that need to be implemented in the signer and aggregator state machines so that the current immutable beacon is not used any more to detect state transitions. An issuewill be created shortly with the required update
  * [Adapt the aggregator REST API to retrieve list/detail of signed entities by signed entity type #893](https://github.com/input-output-hk/mithril/issues/893): the PR [Implement Artifact routes #924](https://github.com/input-output-hk/mithril/pull/924) has been drafted and we will keep working on it next week

* Also, we have created a new PR [Update dependencies #923](https://github.com/input-output-hk/mithril/pull/923) for updating the dependencies of the repository that is ready to be reviewed and merged

* Finally, we have also verified if the KES keys of the SPOs of the Mithril networks should be rotated: this was not needed this week

## 2023-05-11

* We have kept pairing on the issue [Handle multiple signed entity types in aggregator runtime #907](https://github.com/input-output-hk/mithril/issues/907) and we have merged the PR [Handle multiple Signed Entity Types in aggregator runtime #908](https://github.com/input-output-hk/mithril/pull/908). We have seen the first certificates and signed entities created on the `testing-preview` network with the first types of data to be signed: `Mithril Stake Distribution` and `Cardano Immutable Files Full Snapshot` :partying_face: 

* We have also worked on the epic [Compute Stake Distribution for mainnet #880](https://github.com/input-output-hk/mithril/issues/880):
  * [Implement new stake distribution computation in the ChainObserver #919](https://github.com/input-output-hk/mithril/issues/919): issue was crated and the associated PR [Implement new Stake Distribution computation #921](https://github.com/input-output-hk/mithril/pull/921) is ready to be reviewed
  * [Upgrade Cardano node to 8.0.0 #920](https://github.com/input-output-hk/mithril/issues/920): issue was crated and the associated PR [Upgrade Cardano node to 8.0.0 #922](https://github.com/input-output-hk/mithril/pull/922) is ready to be reviewed

## 2023-05-10

* We have mainly paired on the issue [Handle multiple signed entity types in aggregator runtime #907](https://github.com/input-output-hk/mithril/issues/907) for which we have created the PR [Handle multiple Signed Entity Types in aggregator runtime #908](https://github.com/input-output-hk/mithril/pull/908):
  * The PR is almost complete, and should be merged tomorrow
  * The end to end test are green (which means that we are now able to sign multiple types of data end to end :tada:)
  * We are still in the process of:
    * Adding missing tests in the runner of the aggregator to make sure we compute correctly the next open message to sign
    * Fixing some integration tests that need to be adapted to reflect the usage of multiple types of data

## 2023-05-09

* Following the request from a SPO, we have created a [poll](https://discord.com/channels/826816523368005654/1014019542504185876/1105400235003490314) on discord in order to check if the community is OK to modify the nomenclature of the pre-release tags by suffixing with `-pre` instead of `-prerelease`. We will follow up with this poll and create an issue if we decide to implement it

* We have worked on the following issues:
  * [Adapt runtime to use signable builder service in signer #854](https://github.com/input-output-hk/mithril/issues/854): we have reviewed and merged the associated PR [Use Signable Builder Service in signer #903](https://github.com/input-output-hk/mithril/pull/903), which closes the issue
  * [Adapt runtime to use artifact builder service in aggregator #869](https://github.com/input-output-hk/mithril/issues/869): we have reviewed, paired and merged the PR [Use Artifact Builder Service in aggregator #906](https://github.com/input-output-hk/mithril/pull/906), which closes the issue
  * [Handle multiple signed entity types in aggregator runtime #907](https://github.com/input-output-hk/mithril/issues/907): we have created this issue that was missing and we have started working on it

## 2023-05-05

* We have released the new [`2318.0`](https://github.com/input-output-hk/mithril/releases/tag/2318.0) distribution and deployed it on the `release-preprod` network. Everything is behaving as expected and we the network has already appended new certificate to the chain

* We have also created (or updated existing) epics for the `mainnet` release:
  * [Prepare Mithril Signer deployment model for SPO #862](https://github.com/input-output-hk/mithril/issues/862)
  * [Deploy mainnet Mithril infrastructure #767](https://github.com/input-output-hk/mithril/issues/767)
  * [Benchmark performances of Mithril Aggregator #904](https://github.com/input-output-hk/mithril/issues/904)
  * [Integrate Mithril with SPO tooling #905](https://github.com/input-output-hk/mithril/issues/905)
  * [Compute Stake Distribution for mainnet #880](https://github.com/input-output-hk/mithril/issues/880)

* Additionally, we have worked on the issue [Adapt runtime to use artifact builder service in aggregator #869](https://github.com/input-output-hk/mithril/issues/869) and created the PR [Use Artifact Builder Service in aggregator #906](https://github.com/input-output-hk/mithril/pull/906) that is ready to be reviewed, and that should be merged shortly

* Finally, we have also verified if the KES keys of the SPOs of the Mithril networks should be rotated: we have rotated the keys and created a new operational certificate for the `signer-2` of the `pre-release-preview` network

## 2023-05-04

* We have reviewed and merged the PR [Cardano Immutable Files Full Artifact builder in aggregator #900](https://github.com/input-output-hk/mithril/pull/900) which closes the issue [Implement artifact builder for Full Immutables Snapshot #871](https://github.com/input-output-hk/mithril/issues/871)

* We have also paired on the following issues:
  * [Adapt runtime to use signable builder service in aggregator #853](https://github.com/input-output-hk/mithril/issues/853): we reviewed and merged the PR [Use Signable Builder Service in aggregator #901](https://github.com/input-output-hk/mithril/pull/901)
  * [Adapt runtime to use signable builder service in signer #854](https://github.com/input-output-hk/mithril/issues/854): we created the PR [Use Signable Builder Service in signer #903](https://github.com/input-output-hk/mithril/pull/903) which is ready to be reviewed

* Additionally, we had a workshop about making the Signer Registration process on-chain:
  * We will use the Cardano chain as a decentralized broadcast channel for the signer registration
  * The signer and aggregator nodes will have to keep track of the latest OpCert counter for SPOs at each epoch (as explained in the issue [Verify that the OpCert used for registration is the latest #872](https://github.com/input-output-hk/mithril/issues/872)) and enforce the latest counter was used at registration epoch
  * The data will be stored in TxDatum/Metadata of a transaction that will occur through a smart contract (only needed to have a common address for the Utxos)
  * The storage requirement is at most `2KB` of compressed data per epoch to store: the `Mithril Signer Verification Key`, its `KES Signature` and the associated `Operational Certificate`
  * This translates to a cost of `~300K Lovelace` which is `~0.10 USD` per epoch, i.e `~1 USD` per month
  * We will need to have a chain observer (using txpipe crate) to observe transactions taking place for such signer registrations in the Mithril nodes
  * Here is schema of the design:
![Mithril](https://user-images.githubusercontent.com/5566665/236271822-0c1fe100-38ab-46d7-b91e-327245820aed.jpg)

* Finally, we have kept monitoring the new pre-release [`2318.0-pre-release`](https://github.com/input-output-hk/mithril/releases/tag/2318.0-prerelease): everything is still working as expected and we will release the new `2318` distribution tomorrow

## 2023-05-03

* Today, we have created the following items:
  * [Beta Release Mainnet Milestone](https://github.com/input-output-hk/mithril/milestone/1): a milestone that will help us work toward releasing to the `mainnet`
  * [Adapt the aggregator REST API to list certificates #892](https://github.com/input-output-hk/mithril/issues/892): groomed the issue
  * [Adapt the aggregator REST API to list signed entities by signed entity type #893](https://github.com/input-output-hk/mithril/issues/893): groomed the issue
  * [Handle signed entity types in client #894](https://github.com/input-output-hk/mithril/issues/894): groomed the epic and sub issues
    * [Create the sub-command for Cardano Immutable Files Full in client #895](https://github.com/input-output-hk/mithril/issues/895)
    * [Create the sub-command for Mithril Stake Distribution in client #896](https://github.com/input-output-hk/mithril/issues/896)
    * [Update client documentation #897](https://github.com/input-output-hk/mithril/issues/897): groomed the issue
    * [Adapt end to end tests to handle new types of data #899](https://github.com/input-output-hk/mithril/issues/899)

* We have also merged the PR [Mithril Stake Distribution Signable builder #885](https://github.com/input-output-hk/mithril/pull/885) which has closed the issue [Implement signable builder for Mithril Stake Distribution #851](https://github.com/input-output-hk/mithril/issues/851)

* Additionally, we have paired on the issue [Implement artifact builder for Full Immutables Snapshot #871](https://github.com/input-output-hk/mithril/issues/871) and created the PR [Cardano Immutable Files Full Artifact builder in aggregator #900](https://github.com/input-output-hk/mithril/pull/900) which is ready to be merged

* Finally, we have monitored the new pre-release [`2318.0-pre-release`](https://github.com/input-output-hk/mithril/releases/tag/2318.0-prerelease): everything is working as expected and we will probably release the new `2318` distribution tomorrow or by end of week at most

## 2023-05-02

* We have worked on the following PRs:
  * [immutable signable #886](https://github.com/input-output-hk/mithril/pull/886): it has been reviewed and merged
  * [Mithril Stake Distribution Artifact builder in aggregator #887](https://github.com/input-output-hk/mithril/pull/887): it has been reviewed and merged
  * [Make doc ci reports & fail if there's an error #890](https://github.com/input-output-hk/mithril/pull/890): it has been reviewed and merged
  * [add signable builder in signer #891](https://github.com/input-output-hk/mithril/pull/891): we have paired, reviewed and merged it
  * [Make Artifact usable as trait object #889](https://github.com/input-output-hk/mithril/pull/889): it is ready to be reviewed and merged
  * [Mithril Stake Distribution Signable builder in signer #885](https://github.com/input-output-hk/mithril/pull/885): it is ready to be reviewed and merged

* We have also created a new distribution pre-release: [`2318.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2318.0-prerelease). We have also ran the clients test workflow with success: https://github.com/input-output-hk/mithril/actions/runs/4860119493. We expect to release it by the end of the week

* During our team session, we discussed about the following subjects:
  * Q&A: we will organize a meeting with the Q&A of the Core tech tribe and conduct a sanity check with them
  * Delivery board: it is accessible [here](https://github.com/orgs/input-output-hk/projects/26/views/7)
  * Snapshot the ledger state as a new type of data (for this we will need to be able to compute ledger state deterministically, but it looks feasible)
  * Relevancy of using BitTorrent or IPFS as a peer to peer (and less expensive) artifact delivery method 
  * SPO deployment model: we will organize a meeting with the Cardano node team to explain the model we have currently designed:
    * Security impact of the Mithril Signer/Relay deployment on the SPO standard infrastructure
    * Performance impact on the Cardano Block Producing node (especially, when the stake distribution is computed)
  * Infrastructure for `mainnet` and the task we need to accomplish in order to get ready (and support we need from SRE)
  * Security audit and plans to get ready on time for release

# April 2023

## 2023-04-28

* We have created some new issues:
  * [Upgrade Cardano node to 1.35.7 #881](https://github.com/input-output-hk/mithril/issues/881)
  * [Append Next AVK to all protocol messages in Signable Builder Services #888](https://github.com/input-output-hk/mithril/issues/888): this will be implemented next week and will help minimizing the occurrences of a gap in the certificate chain

* We have worked on the following PRs:
  * [Implement Artifact Restorer #875](https://github.com/input-output-hk/mithril/pull/875): it has been reviewed and merged
  * [Update Cardano node to 1.35.7 #882](https://github.com/input-output-hk/mithril/pull/882): it has been reviewed and merged
  * [Update dependencies #883](https://github.com/input-output-hk/mithril/pull/883): it has been reviewed and merged
  * [Cleanup legacy single signature store #884](https://github.com/input-output-hk/mithril/pull/884): it has been reviewed and merged
  * [Mithril Stake Distribution Signable builder in aggregator #867](https://github.com/input-output-hk/mithril/pull/867): it has been reviewed and merged
  * [Greg/852/immutable signable #886](https://github.com/input-output-hk/mithril/pull/886): it has been reviewed and is ready to be merged
  * [Mithril Stake Distribution Artifact builder in aggregator #887](https://github.com/input-output-hk/mithril/pull/887): it has been reviewed and is ready to be merged

## 2023-04-27

* We have made a final review of the PR [Certifier service #866](https://github.com/input-output-hk/mithril/pull/866) and merged it :tada:  The issue [Implement Certifier service in aggregator #850](https://github.com/input-output-hk/mithril/issues/850) has been closed

* We have also paired and merged the issue:
  * [Add OpenMessage domain type #878](https://github.com/input-output-hk/mithril/issues/878): the PR [Add open message domain type #879](https://github.com/input-output-hk/mithril/pull/879) has been merged
  * [Verification key discrepancy between signer and aggregator #873](https://github.com/input-output-hk/mithril/issues/873): the PR [Fix Signer Registration Discrepancy #877](https://github.com/input-output-hk/mithril/pull/877) has been merged

* Additionally, we have created:
  * A [`Delivery Mainnet Board`](https://github.com/orgs/input-output-hk/projects/26/views/7) that will help us track issue that must be completed on our path to `mainnet` deployment
  * A [`Bugs Board`](https://github.com/orgs/input-output-hk/projects/26/views/9) that will help us track bugs
  * A new issue [Use new cardano-cli stake distribution command #880](https://github.com/input-output-hk/mithril/issues/880) that will be implemented after the release of the next version of the Cardano node

* Finally, we have discussed about the difficulties that we have to implement the signable builder trait for the Mithril Stake Distribution in the signer. We think that we will probably need to store signers registrations with their stakes on the signer node. This means that the epoch settings route will need to include the signers registrations for this epoch and the next epoch ; thus they will not be required in the pending certificate (same for the protocol parameters) and they would be kept only for compatibility at first. We have also talked about creating a new era once we have implemented the epic [Design and implement generic signing/verification entity services #780](https://github.com/input-output-hk/mithril/issues/780) in order to cleanup some legacy code


## 2023-04-26

* We have paired and reviewed the following issues:
  * [Implement Certifier service in aggregator #850](https://github.com/input-output-hk/mithril/issues/850): the associated PR [Certifier service #866](https://github.com/input-output-hk/mithril/pull/866) is now ready to be merged :tada:. We will merge it tomorrow as GitHub actions workflows were very busy this afternoon
  * [Verification key discrepancy between signer and aggregator #873](https://github.com/input-output-hk/mithril/issues/873) a PR is being implemented that will fix the problem

* Also, when closing the issue #850, we will close:
  * The issue [Extract the single signature registration from multi-signer #643](https://github.com/input-output-hk/mithril/issues/643)
  * The epic [Simplify the Multi Signer in Aggregator #398](https://github.com/input-output-hk/mithril/issues/398)


## 2023-04-25

* The re-genesis of the `testing-preview` has worked as expected and new certificates are appended to the chain. Also we have understood the origin of the problem of the issue [Verification key discrepancy between signer and aggregator #873](https://github.com/input-output-hk/mithril/issues/873) which has been edited with a solution for a long term fix. We will implement it shortly

* We have mainly reviewed and paired on the issue [Implement Certifier service in aggregator #850](https://github.com/input-output-hk/mithril/issues/850): we have almost finished the unit tests of the certifier service, and all the other tests (unit, integration, end to end) are green. We expect to merge the PR [Certifier service #866](https://github.com/input-output-hk/mithril/pull/866) tomorrow

## 2023-04-24

* The bug [Verification key discrepancy between signer and aggregator #873](https://github.com/input-output-hk/mithril/issues/873) has occurred during the weekend and it created a gap in the certificate chain of the `testing-preview` network. We had to re-regenesis the network and expect to get it signing back again tomorrow

* We have mainly worked on fixing the tests and the bugs in the PR [Certifier service #866](https://github.com/input-output-hk/mithril/pull/866) of the issue [Implement Certifier service in aggregator #850](https://github.com/input-output-hk/mithril/issues/850) and making the network sign correctly certificates. We have made good progress as the end to end tests are working: so far there are few unit/integration tests that need to be fixed or that are flaky, and some cleanup that will be done tomorrow. We will be able to merge the PR shortly

* During our team session, we have discussed of the following topics:
  * How Mithril can help Daedalus Turbo: 
    * Using another compression algorithm for the archive: good idea, we will try to implement it as described in this issue [Use zstandard compression for snapshot archives #876](https://github.com/input-output-hk/mithril/issues/876)
    * Incremental snapshots: this is already part of our road-map. The idea is to certify all immutable files independently and to provide range restoration
    * Using BitTorrent with Mithril: this does not sound relevant as 1/ we would build a second P2P network to synchronize blocks (which Cardano network already does), and 2/ the user downloading an archive to bootstrap a node do not want to share their node/wallet data on such a network (which would considerably limit the efficiency)
  * Signer deployment model: we will check which team we need to get in touch with to validate our design
  * Full node verifier: this is a Mithril verifier running inside a full node (i.e. which is aware of the stake distribution). It would be able to process a lighter verification process
  * Smart contracts: we have decided to design and PoC a smart contract for signer registration. This will be the subject of our next team session

## 2023-04-21

* We have reviewed and merged the PR [Add flake.nix #811](https://github.com/input-output-hk/mithril/pull/811). We have created a new issue for implementing the nix build in the CI workflow [Build static binaries in CI with nix #874](https://github.com/input-output-hk/mithril/issues/874)

* We have worked on the following PRs:
  * [Certifier service #866](https://github.com/input-output-hk/mithril/pull/866): we have fixed all the unit tests and the `simple` integration test. Also we have started fixing the remaining integration tests, which will be fixed next week
  * [Implement Artifact Restorer #875](https://github.com/input-output-hk/mithril/pull/875): we have created the PR that is related to issue [Define the interface of the generic entity service for verification #868](https://github.com/input-output-hk/mithril/issues/868) and that will be reviewed next week

* Additionally, we have noticed a bug that occurs from time to time on the `testing-preview` network as described in issue [Verification key discrepancy between signer and aggregator #873](https://github.com/input-output-hk/mithril/issues/873). We have started the investigation and we will keep investigating next week

* Finally, we have also verified if the KES keys of the SPOs of the Mithril networks should be rotated: this was not needed this week

## 2023-04-20

* We have worked on the demo path:
1. Introduction 
1. Architecture design for signing multiple types of data
1. Explanation of the new relational database design of the aggregator
1. Showcase of the new database of the aggregator in the `devnet`
1. Explanation of the new services design of the aggregator
1. Next steps
1. Q&A
1. Conclusion

* We have also paired on the issue [Implement Certifier service in aggregator #850](https://github.com/input-output-hk/mithril/issues/850) and are almost ready to merge the PR [Certifier service #866](https://github.com/input-output-hk/mithril/pull/866)

* Following a conversation with the cryptographers, we have created an issue for enhancing the security of the signer registration [Verify that the OpCert used for registration is the latest #872](https://github.com/input-output-hk/mithril/issues/872)

## 2023-04-19

* We have merged the PR [Implement Signable & Artifact Builders #865](https://github.com/input-output-hk/mithril/pull/865) of the issue [Define the interface of the generic entity service #847](https://github.com/input-output-hk/mithril/issues/847). We will keep working on this issue and implement the `Artifact Restorer` shortly

* We have also kept pairing on the issue [Implement Certifier service in aggregator #850](https://github.com/input-output-hk/mithril/issues/850) for which we have made good progress. We expect to merge the PR [Certifier service #866](https://github.com/input-output-hk/mithril/pull/866) by end of week

## 2023-04-18

* We have paired on the following issues:
  * [Implement Certifier service in aggregator #850](https://github.com/input-output-hk/mithril/issues/850): we have made good progress and we should be able to merge the PR [Certifier service #866](https://github.com/input-output-hk/mithril/pull/866) tomorrow
  * [Define the interface of the generic entity service #847](https://github.com/input-output-hk/mithril/issues/847): the PR [Implement Signable & Artifact Builders #865](https://github.com/input-output-hk/mithril/pull/865) is ready to merge and implements the Signable and Artifact builders in the signer and aggregator. It will be merged tomorrow
  * [Implement signing entity service for Mithril Stake Distribution #851](https://github.com/input-output-hk/mithril/issues/851): we have started implementing the Signable builders for this message type. A PR will be created shortly

* We have also discussed about the signer deployment model on the `mainnet`. We are waiting for an analysis from the cryptographers to understand better the risk associated with the cryptographic material that we use (KES keys)

## 2023-04-17

* We have re-genesis the `testing-preview` network as a gap in the certificate chain occurred this weekend. It appears that there was a discrepancy between the verification keys in the aggregator and in the signer. We will investigate to find out why this problem happened. In the mean time the network has started creating new certificates

* We have reviewed and merged the issue [Migrate/adapt single_signature table #829](https://github.com/input-output-hk/mithril/issues/829), which closes the epic [Implement relational store in aggregator #779](https://github.com/input-output-hk/mithril/issues/779) :tada: 

* Finally, we have paired on the issues:
  * [Implement Certifier service in aggregator #850](https://github.com/input-output-hk/mithril/issues/850): the PR [Certifier service #866](https://github.com/input-output-hk/mithril/pull/866) has been created. We will keep pairing on it tomorrow
  * [Define the interface of the generic entity service #847](https://github.com/input-output-hk/mithril/issues/847): the PR [Implement Signable & Artifact Builders #865](https://github.com/input-output-hk/mithril/pull/865) has been created as a first draft. We'll also keep pairing on it tomorrow

## 2023-04-14

* We have released the new distribution [`2315.0`](https://github.com/input-output-hk/mithril/releases/tag/2315.0) :tada: 

* Additionally, we have kept pairing on these issues today, and we will continue next week:
  * [Implement Certifier service in aggregator #850](https://github.com/input-output-hk/mithril/issues/850): The trait that the `Certifier` service must implement is defined. We will start working on its implementation next week. We have also modified the design of the state machine of the aggregator so that it can support the new Certifier service and make dynamic calls to the `SignableBuilder` and `ArtifactableBuilder` given the signed entity type.
  * [Define the interface of the generic entity service #847](https://github.com/input-output-hk/mithril/issues/847): We have almost completed the definition of the interfaces and we will complete the schema next week
  * We have decided to create a new `Signed Entity Service` whose responsibilities will be:
    * Call the artifacts builder adapters
    * Create signed entities from artifacts
    * Store signed entities

## 2023-04-13

* We have prepared the pre-release of the new `2315` distribution: [`2315.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2315.0-prerelease) that is currently tested on the `pre-release-preview` network. Everything is working as expected and we should be able to release the new distribution by end of the week

* We have reviewed and merged the PR [Create/Migrate signer store #861](https://github.com/input-output-hk/mithril/pull/861) which closes the issue [Create signer table #814](https://github.com/input-output-hk/mithril/issues/814)

* Additionally, we have kept pairing on the issues:
  * [Implement Certifier service in aggregator #850](https://github.com/input-output-hk/mithril/issues/850): we have completed the definition of the scope of the service and we will continue working on it tomorrow
  * [Define the interface of the generic entity service #847](https://github.com/input-output-hk/mithril/issues/847): we have refined the definition of the interfaces and here is a new draft
![Mithril](https://user-images.githubusercontent.com/5566665/231797841-7c461fcc-feca-43ea-afea-7d6d08cd0911.jpg)

## 2023-04-12

* We have completed the issue [Implement Tick service in aggregator #849](https://github.com/input-output-hk/mithril/issues/849) by reviewing and merging the PR [Add ticker service #860](https://github.com/input-output-hk/mithril/pull/860)

* We have also paired on the issue [Implement Certifier service in aggregator #850](https://github.com/input-output-hk/mithril/issues/850) and we started defining the responsibility of the Certifier and the associated trait. We will keep working on it tomorrow 

* Finally, we have paired on defining the scope of the entity services as described in issue [Define the interface of the generic entity service #847](https://github.com/input-output-hk/mithril/issues/847). Here is a draft that we have produced for the design of these services, that we will complete tomorrow:
![Mithril](https://user-images.githubusercontent.com/5566665/231493784-83880447-e353-473a-8f5c-223a95a56339.jpg)


## 2023-04-11

* We have worked on preparing the PI2 next steps:
  * Finalize signing generic data
  * Releasing to `mainnet` (infrastructure, testing, documentation)
  * Implementing the signing of Cardano stake distribution

* We have also reviewed and merged the following issues:
  * [Extend SignedEntityType to hold beacon or epoch #848](https://github.com/input-output-hk/mithril/issues/848): we have paired on the PR [embed beacon in open_message type #857](https://github.com/input-output-hk/mithril/pull/857) and we have merged it with the new design
  * [Migrate/adapt signed_entity table #816](https://github.com/input-output-hk/mithril/issues/816): we have made the modifications required by the updated aforementioned PR #857, and we have merged it

* We have started working on new issues:
  * [Create signer table #814](https://github.com/input-output-hk/mithril/issues/814): it should be merged tomorrow
  * [Implement Tick service in aggregator #849](https://github.com/input-output-hk/mithril/issues/849): it should be merged tomorrow

* We will then work on the following topics in pairing sessions:
  * [Define the interface of the generic actors #847](https://github.com/input-output-hk/mithril/issues/847)
  * [Implement Certifier service in aggregator #850](https://github.com/input-output-hk/mithril/issues/850)

## 2023-04-06

* We have worked on the review of this iteration, and prepared:
  * A high level architecture diagram for signing generic data:
![Mithril](https://user-images.githubusercontent.com/5566665/230435764-31072b51-ca6c-4e53-9930-5dd1150b0838.jpg)
  * A summary of the aggregator structure
![Mithril (1)](https://user-images.githubusercontent.com/5566665/230436703-2a77c5e4-3e30-4404-b36e-67ca1868ae93.jpg)
  * A timeline for the implementation
![Mithril (2)](https://user-images.githubusercontent.com/5566665/230437033-4483b0e5-f183-4e08-9ef5-17aab6e21970.jpg)

* Additionally, we have merged the following PRs:
  * [Update dependencies #855](https://github.com/input-output-hk/mithril/pull/855)
  * [Fix pruning panic #856](https://github.com/input-output-hk/mithril/pull/856)

* Finally, we have worked on the following issues:
  * [Migrate/adapt signed_entity table #816](https://github.com/input-output-hk/mithril/issues/816)
  * [Extend SignedEntityType to hold beacon or epoch #848](https://github.com/input-output-hk/mithril/issues/848)

## 2023-04-05

* We have worked on the following PRs:
  * [Create/Migrate signer_registration store #838](https://github.com/input-output-hk/mithril/pull/838): it has been merged, but there was a problem occurring during the database migration at aggregator startup 
  * [Remove store retention limit in aggregator infra #845](https://github.com/input-output-hk/mithril/pull/845): a fix to the aforementioned problem which is due to the pruning being incompatible with the use of foreign keys has been merged. The pruning has been deactivated on the test networks and will be handled with cascade delete in the SQLite database and handled at a higher level in the node
  * [Update Cardano node to 1.35.6 #844](https://github.com/input-output-hk/mithril/pull/844): it has been merged

* We have completed the first version of the design of the architecture that will provide signature for generic types of data for epic [Design and implement generic actors #780](https://github.com/input-output-hk/mithril/issues/780), and we have created the following issues:
  * [Define the interface of the generic actors #847](https://github.com/input-output-hk/mithril/issues/847)
  * [Extend SignedEntityType to hold beacon or epoch #848](https://github.com/input-output-hk/mithril/issues/848)
  * [Implement Tick service in aggregator #849](https://github.com/input-output-hk/mithril/issues/849)
  * [Implement Certifier service in aggregator #850](https://github.com/input-output-hk/mithril/issues/850)
  * [Implement actor for Mithril Stake Distribution #851](https://github.com/input-output-hk/mithril/issues/851)
  * [Implement actor Full Immutables Snapshot #852](https://github.com/input-output-hk/mithril/issues/852)
  * [Adapt runtime to use actors in aggregator #853](https://github.com/input-output-hk/mithril/issues/853)
  * [Adapt runtime to use actors in signer #854](https://github.com/input-output-hk/mithril/issues/854)

* We have discussed about an optimization that we will have to implement before going to `mainnet` and created an issue for it [Signer/Aggregator nodes sign only when Cardano node is synchronized #846](https://github.com/input-output-hk/mithril/issues/846) which alleviate the burden of bootstrapping a Cardano node and a Mithril signer node at the same time

## 2023-04-04

* Today, we have completed our work on the issues:
  * [Create open_message table #827](https://github.com/input-output-hk/mithril/issues/827): it has been merged
  * [Migrate/adapt signer_registration table #828](https://github.com/input-output-hk/mithril/issues/828): it is ready to be merged, but GitHub actions are slowed down today

* We have also continued working on grooming the next phase of signing generic data on top of the Mithril infrastructure

* Additionally, we have prepared the upgrade of the Cardano node to `1.35.6` on the test networks and the `devnet` as described in issue [Upgrade Cardano node to 1.35.6 #843](https://github.com/input-output-hk/mithril/issues/843)

## 2023-04-03

* We have reviewed and paired on the current issues:
  * [Create open_message table #827](https://github.com/input-output-hk/mithril/issues/827): it should be merged tomorrow
  * [Migrate/adapt signer_registration table #828](https://github.com/input-output-hk/mithril/issues/828): it should be merged tomorrow

* We have started grooming the epic [Design and implement generic actors #780](https://github.com/input-output-hk/mithril/issues/780) and we will continue in the following days

* During our team session we talked about:
  * The problem that a SPO met last week and that prevented him to sign on the `pre-release-preview` network because the immutable files produced by the block producer were corrupted
  * This lead us to dive deeper into the mechanism of committing blocks to the immutable files and of the security parameter `k` of the Cardano protocol
  * We talked about the possibility:
    * To sign a bigger part of the latest immutable files that are currently being built
    * To deliver a snapshot that does not embed the ledger state and the latest immutable files
  * Overall, the Cardano node has a security mechanism that avoids using corrupted files so this should not be a problem to embed the latest immutable files
  * We discussed about the dev SPO that was created on the `preview` Cardano network and that is referenced as root peer: we will try to retire the SPO
  * Also, we talked about deploying to the `mainnet` and the a priori unnecessary SLA to put in place during the ramp up period

# March 2023

## 2023-03-31

* We have released the [`2313.0`](https://github.com/input-output-hk/mithril/releases/tag/2313.0) distribution on the `release-preprod` network :rocket:. The documentation has been rotated as well with the merge of the PR [Update current documentation #842](https://github.com/input-output-hk/mithril/pull/842)

* We have fixed a panic on the aggregator node of the `testing-preview` network because a function was not implemented yet. The problem has been fixed with the merge of the PR [Fix Epoch Setting store panic #841](https://github.com/input-output-hk/mithril/pull/841)

* Additionally, we have kept working on the implementation of the issues:
  * [Create open_message table #827](https://github.com/input-output-hk/mithril/issues/827): first review done, should be ready to merge early next week
  * [Migrate/adapt signer_registration table #828](https://github.com/input-output-hk/mithril/issues/828): first review done, should be ready to merge early next week

* Finally, we have proceeded to the rotation of the KES keys for some signers of the `testing-preview` and `release-preprod` networks

## 2023-03-30

* We have reviewed and merged the following issues:
  * [Refactor Dependency Injection in Aggregator #823](https://github.com/input-output-hk/mithril/issues/823)
  * [Migrate/adapt epoch_setting table #813](https://github.com/input-output-hk/mithril/issues/813)
  * [Create signed_entity_type table #815](https://github.com/input-output-hk/mithril/issues/815)
  * [Migrate/adapt certificate table #817](https://github.com/input-output-hk/mithril/issues/817)

* We have also worked on the following issues:
  * [Create open_message table#827](https://github.com/input-output-hk/mithril/issues/827)
  * [Migrate/adapt signer_registration table#828](https://github.com/input-output-hk/mithril/issues/828)

* During the test phase of the issue [Migrate/adapt certificate table #817](https://github.com/input-output-hk/mithril/issues/817), we have noticed that the SQLite version running on the GitHub runners is not the same as the minimum version that we advertise (i.e. `3.40+`). An issue has been created to address this problem: [SQLite compatibility in aggregator#837](https://github.com/input-output-hk/mithril/issues/837)

* The [`2313.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2313.0-prerelease) is running as expected on `88%` of the stakes of the `pre-release-preview` network and will be released tomorrow

## 2023-03-29

* Today, we continued working on the issues:
  * [Refactor Dependency Injection in Aggregator #823](https://github.com/input-output-hk/mithril/issues/823) ready to be merged, but will be merged tomorrow because of an incident on Github Actions
  * [Migrate/adapt epoch_setting table #813](https://github.com/input-output-hk/mithril/issues/813) will be merged tomorrow after [Refactor Dependency Injection in Aggregator #823](https://github.com/input-output-hk/mithril/issues/823) is merged
  * [Create signed_entity_type table#815](https://github.com/input-output-hk/mithril/issues/815) will be merged tomorrow after [Refactor Dependency Injection in Aggregator #823](https://github.com/input-output-hk/mithril/issues/823) is merged
  * [Migrate/adapt certificate table#817](https://github.com/input-output-hk/mithril/issues/817) will be reviewed and probably merged tomorrow after [Refactor Dependency Injection in Aggregator #823](https://github.com/input-output-hk/mithril/issues/823) is merged

* We have additionally created the new distribution pre-release [`2313.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2313.0-prerelease):
  * It is deployed on the `pre-release-preview` network and SPOs are currently in the process of upgraing their nodes
  * We have verified that the client work as expected (including the Docker version) in this run of the workflow: https://github.com/input-output-hk/mithril/actions/runs/4551634889
  * We expect the distribution to be released by end of the week

* Also, the SPO that had hard times signing the snapshots because of discrepancy on the immutable files is now signing snapshots :tada: 

## 2023-03-28

* Today, we have kept working on the issues:
  * [Refactor Dependency Injection in Aggregator #823](https://github.com/input-output-hk/mithril/issues/823) is almost completed and expected to be merged tomorrow
  * [Migrate/adapt certificate table#817](https://github.com/input-output-hk/mithril/issues/817) migration of the certificates has been reviewed and provider development are in progress

* We have also investigated a weird behavior on a SPO signer node which was unable to sign the messages correctly although its block producer Cardano node was working properly and producing new blocks:
  * The error message received is `core error: 'A provided signature is invalid'`
  * We noticed that one set of immutable files `02705` was different between the block producer and:
    * The associated relay on the SPO infrastructure
    * The block producers and relays of the `testing-preview` and `pre-release-preview` Cardano nodes that we operate
  * After restarting its block producer, it appears that the node found out that there was a discrepancy with the immutable files and fixed it
  * We are waiting the feedback from the SPO to check that its signer node is now able to sign snapshots

## 2023-03-27

* We have worked on the following issues:
  * [Cleanup multi-signer in Aggregator #824](https://github.com/input-output-hk/mithril/issues/824) has been reviewed and merged
  * [Refactor Dependency Injection in Aggregator #823](https://github.com/input-output-hk/mithril/issues/823) is almost ready for final review and merge :tada: 
  * [Migrate/adapt epoch_setting table #813](https://github.com/input-output-hk/mithril/issues/813) has been reviewed. The wiring into the new dependency injector will be done once [Refactor Dependency Injection in Aggregator #823](https://github.com/input-output-hk/mithril/issues/823) is merged
  * [Create signed_entity_type table#815](https://github.com/input-output-hk/mithril/issues/815) is ready for review. The wiring into the new dependency injector will be done once [Refactor Dependency Injection in Aggregator #823](https://github.com/input-output-hk/mithril/issues/823) is merged
  * [Migrate/adapt certificate table#817](https://github.com/input-output-hk/mithril/issues/817) is in progress and should be ready to be reviewed tomorrow
  * We have fixed a security issue on OpenSSL with merging the PR [Update Rust dependencies #832](https://github.com/input-output-hk/mithril/pull/832)

* A bug has been reported regarding static builds: [Debian package does not install cleanly on older ubuntu versions #834](https://github.com/input-output-hk/mithril/issues/834). We will try to fix it shortly

* During our team sessions we discussed about:
  * The PR [Add flake.nix #811](https://github.com/input-output-hk/mithril/pull/811):
    * This will help us build static binaries 
    * This is normal that the build does not work before it is merged
    * We lack some documentation: it will be added to the PR and then some explanation on how to use the nix shell will be added on the documentation website
    * We keep it for Linux and mac OS at the moment. We will work on Windows adaptation later if it makes sense
    * We will also implement the nix shell in the CI to benefit from the static builds
  * We have also talked about the new use case which will certify the Cardano stake distribution:
    * We need to make the difference between the Mithril stake distribution (that needs to be signed prior to being used and that represents only the SPOs running signer nodes) and the Cardano stake distribution (that lists all the SPOs)
    * We will be able to sign the most recent version of the stake distribution (end of previous epoch)
    * We will provide a JSON map of the stake distribution (`pool id <-> stake in lovelace` and sign a Merkle tree representation of it):
      * We need to see which pool id needs to be used (hash or bech32 versions) in order to make sense for the widest usage (or maybe provide both)
      * We will provide an interface so that some internal developers can start using it and build some PoC
      * Some use cases could be a very light node that verifies incoming blocks with certified stake distribution or network relays 

## 2023-03-24

* We have reviewed and merged the PR [Update dependencies #830](https://github.com/input-output-hk/mithril/pull/830)

* We have worked and talked about the following issues:
  * [Refactor Dependency Injection in Aggregator #823](https://github.com/input-output-hk/mithril/issues/823)
  * [Cleanup multi-signer in Aggregator #824](https://github.com/input-output-hk/mithril/issues/824)
  * [Migrate/adapt epoch_setting table #813](https://github.com/input-output-hk/mithril/issues/813)
  * [Create signed_entity_type table #815](https://github.com/input-output-hk/mithril/issues/815)
  * [Migrate/adapt signed_entity table #816](https://github.com/input-output-hk/mithril/issues/816)

## 2023-03-23

* We have reviewed and merged the PR [stake pool service #800](https://github.com/input-output-hk/mithril/pull/800) that closes the issue [Create a Stake Distribution service #799](https://github.com/input-output-hk/mithril/issues/799) :tada: 

* We have also reviewed and merged the PR [Enhance Key Registration errors #822](https://github.com/input-output-hk/mithril/pull/822) that closes the issue [Panic signer when KES keys expired #820](https://github.com/input-output-hk/mithril/issues/820)

* Additionally, we have worked on the following issues:
  * [Refactor Dependency Injection in Aggregator #823](https://github.com/input-output-hk/mithril/issues/823) which should be ready to be merged early next week
  * [Migrate/adapt epoch_setting table #813](https://github.com/input-output-hk/mithril/issues/813) which is ready to be reviewed and that will be merged once the new dependency injection is available
  * [Migrate/adapt signed_entity_type table #815](https://github.com/input-output-hk/mithril/issues/815) onwhich we started to work
  * [Cleanup multi-signer in Aggregator #824](https://github.com/input-output-hk/mithril/issues/824) in which we have removed some dead code as well as some data from the multi-signer state. We will also work on simplifying the `MultiSigner`, replace beacon state with an epoch state and try to remove the current message form the state in the following days

* Finally, we have created the following issues for the next iteration:
  * [Create open_message table #827](https://github.com/input-output-hk/mithril/issues/827)
  * [Migrate/adapt signer_registration table #828](https://github.com/input-output-hk/mithril/issues/828)
  * [Migrate/adapt single_signature table #829](https://github.com/input-output-hk/mithril/issues/829)

## 2023-03-22

* We have reviewed the PR [stake pool service #800](https://github.com/input-output-hk/mithril/pull/800) and we have decided to rollback a part of it:
  * There was too many modifications that made the PR too unstable
  * We have kept the modifications that did not modify the multi-signer
  * We will merge it shortly but it will not use the Stake Pool service yet
  * We have created new issues:
    * [Refactor Dependency Injection in Aggregator #823](https://github.com/input-output-hk/mithril/issues/823) which will facilitate the addition of new dependencies
    * [Cleanup multi-signer in Aggregator #824](https://github.com/input-output-hk/mithril/issues/824) which will skim as much as possible the multi-signer with unused code and state. A draft PR [Cleanup multi-signer #825](https://github.com/input-output-hk/mithril/pull/825) has been created

* We have completed the issue [Run a mainnet test Mithril network #777](https://github.com/input-output-hk/mithril/issues/777):
  * We were able to compute a snapshot, certify it and restore it later with the client :tada: 
  * Database: Compressed ~60GB / Uncompressed ~115GB
  * Snapshot restored in 1h15 (download in 15 min, restore in 15 min and Cardano node restart in 45 min)

* Finally, we have reviewed the PR [Enhance Key Registration errors #822](https://github.com/input-output-hk/mithril/pull/822) which will be merged shortly

## 2023-03-21

* We have reviewed and merged the PR [Handle API version with Era Switch #812](https://github.com/input-output-hk/mithril/pull/812) which closes the issue [Handle API Version with Era switch #727](https://github.com/input-output-hk/mithril/issues/727) and the epic [Implement eras behavior switch #707](https://github.com/input-output-hk/mithril/issues/707)

* We have mainly paired on the issue [Create a Stake Distribution service #799](https://github.com/input-output-hk/mithril/issues/799) and we are facing some difficulties with the refactoring. We will try to use a slightly different approach tomorrow on how to refactor the multi-signer

* Additionally, we have re-genesis the `pre-release-preview` network which should resume certificate production tomorrow. Also the participation arte has increased since yesterday. However, we are still in the process of understanding what could explain the sudden drop: KES expiration is a good candidate, and we have also noticed some signer nodes that got stuck fro some SPOs. We will keep on investigating the problem

* We have also created the following PRs:
  * [Enhance Key Registration errors #822](https://github.com/input-output-hk/mithril/pull/822) which should be merged shortly
  * [Clean Genesis Verification Key #821](https://github.com/input-output-hk/mithril/pull/821) which should be merged shortly

## 2023-03-20

* We have reviewed the issues of the sprint and created the next issues:
  * [Migrate/adapt epoch_settings table #813](https://github.com/input-output-hk/mithril/issues/813)
  * [Create signer table #814](https://github.com/input-output-hk/mithril/issues/814)
  * [Migrate/adapt certificate table #817](https://github.com/input-output-hk/mithril/issues/817)
  * [Create signed_entity table #816](https://github.com/input-output-hk/mithril/issues/816)
  * [Migrate/adapt signed_entity_type table#815](https://github.com/input-output-hk/mithril/issues/815)

* We have noticed that an epoch gap occurred on the `pre-release-preview` network this weekend:
  * The machine went OOM which lead the Cardano node used by the aggregator to be stuck in epoch `144`
  * We have manually upgraded the machine (which should have happened automatically with the next pre-release)
  * We have prepared the re-genesis of the network which is scheduled tomorrow with and expected certificate production resumed on Wednesday (issue [Re-genesis pre-release-preview #818](https://github.com/input-output-hk/mithril/issues/818))
  * The `release-preprod` network which is running the same distribution is not impacted and is running as expected
  * We have also noticed that the participation arte has dropped suddenly last week. It seems that it is probably due to expiration of the KES keys on the signer nodes. We have created the issue [Panic signer when KES keys expired #820](https://github.com/input-output-hk/mithril/issues/820) in order to panic the signer node with a Critical error when that happens

* Additionally, we have paired on the refactoring of the multi-signer of the aggregator by implementing the Stake Distribution service to refactor the stake distribution usage in it. This is a bit complicated as it breaks a lot of things. We will continue tomorrow

* Finally, we have completed the PR [Handle API version with Era Switch #812](https://github.com/input-output-hk/mithril/pull/812) which will close the issue [Handle API Version with Era switch #727](https://github.com/input-output-hk/mithril/issues/727) which will be merged shortly. We have found a solution to handle the era switch (when a breaking change in the API occurs) by implementing a retry mechanism (with version update)

## 2023-03-17

* We have reviewed the PR [Handle API version with Era Switch #812](https://github.com/input-output-hk/mithril/pull/812):
  * The PR is almost ready to merge and close issue [Handle API Version with Era switch #727](https://github.com/input-output-hk/mithril/issues/727)
  * We have found a way to implement a route that receives different request bodies before/after era switch (see comments at https://github.com/input-output-hk/mithril/pull/812#issue-1627961199)
  * We have found a way to handle era switch with breaking chages of API version without having access to the on chain era reader: for this we will implement a mechanism that checks which API version is ran by the aggregator (when multiple are available) and uses this version if it is available. We will implement it shortly

* We have also paired on the issue [Create a Stake Distribution service #799](https://github.com/input-output-hk/mithril/issues/799) with the PR [stake pool service #800](https://github.com/input-output-hk/mithril/pull/800). We have completed the implementation of the stake pool service and we will use it in the state machine and the multi-signer

* We have noticed that very few signers are registered on the `pre-release-preview` network since the problem that we had on the machine earlier this week. We will investigate further this issue with the SPOs next week if it keeps happening

* We have also completed the issue [Qualify new stake distribution computation #810](https://github.com/input-output-hk/mithril/issues/810)

* Finally, we have created the genesis certificate for the `testing-mainnet` network and we expect to create the first certificates at the next epoch `401`

## 2023-03-16

* We have worked following PRs:
  * [Update KES #783](https://github.com/input-output-hk/mithril/pull/783) has been merged
  * [799/pruning #808](https://github.com/input-output-hk/mithril/pull/808) has been reviewed and merged
  * [799/refactor sqlite connection #809](https://github.com/input-output-hk/mithril/pull/809) has been reviewed and merged
  * [799 stake pool service #800](https://github.com/input-output-hk/mithril/pull/800) we have paired on it
  * [Handle API version with Era Switch #812](https://github.com/input-output-hk/mithril/pull/812) has been created

* The `testing-preview` has created new snapshots after the re-genesis and the network works correctly

* We have created and worked the issue [Qualify new stake distribution computation #810](https://github.com/input-output-hk/mithril/issues/810)

* The `testing-mainnet` network created for issue [Run a mainnet test Mithril network #777](https://github.com/input-output-hk/mithril/issues/777) has now been able to compute stake distribution and to register a signer. We need to wait `2` epochs until we can test the signature of a snapshot

## 2023-03-15

* Following the problems encountered yesterday with the `testing-preview` and `pre-release-preview` networks:
  * It appears that the machines were OOM
  * The startup time is very long which did not give enough time for the nodes to register sign a message
  * We have created the following issues to fix the problem:
    * [Re-genesis testing-preview #803](https://github.com/input-output-hk/mithril/issues/803): it has been completed
    * [Fix Stake Distribution done multiple times per epoch #804](https://github.com/input-output-hk/mithril/issues/804): the PR [Avoid compute stake distribution multiple times per epoch #805](https://github.com/input-output-hk/mithril/pull/805) has been merged
    * [Upgrade VM testing-preview & pre-release-preview #801](https://github.com/input-output-hk/mithril/issues/801): the PR [Upgrade VM testing-preview & pre-release-preview networks #802](https://github.com/input-output-hk/mithril/pull/802) has been merged

* We have also:
  * Completed the issue [Add Docker image in Mithril Client multi-platform test #794](https://github.com/input-output-hk/mithril/issues/794)
  * Created and paired on the issue [Fix SQLite connection deadlock #807](https://github.com/input-output-hk/mithril/issues/807) which should be merged tomorrow
  * Worked on issue [Create a Stake Distribution service #799](https://github.com/input-output-hk/mithril/issues/799)
  * Worked on issue [Handle API Version with Era switch #727](https://github.com/input-output-hk/mithril/issues/727)

## 2023-03-14

* We have noticed that the Cardano nodes running on the `preview` network suddenly were not responding through the socket. The result is that the service has been very erratic on the `testing-preview` and `pre-release-preview` networks today. We hope that a gap in the certificate chain will not occur. The `release-preprod` is working as expected. We will keep monitoring the networks tomorrow. It appears that the way we compute the stake distribution is very problematic: 
  * We need to compute the stake distribution only once per epoch (this will be addressed in the issue [Create a Stake Distribution service #799](https://github.com/input-output-hk/mithril/issues/799))
  * The computation of the stake distribution (without the unreleased optimization of the cardano-cli) is taking ~2 hours and is very compute intensive

* We have reviewed and merged the issue [Migrate/adapt stake_pool tables #787](https://github.com/input-output-hk/mithril/issues/787). The migration worked as expected on the `testing-preview` network :tada: Following this issue we have created the issue [Create a Stake Distribution service #799](https://github.com/input-output-hk/mithril/issues/799)

* We have worked on the issue [Add Docker image in Mithril Client multi-platform test #794](https://github.com/input-output-hk/mithril/issues/794) and a PR is ready to be merged [Update Mithril Client multi-platform test workflow #793](https://github.com/input-output-hk/mithril/pull/793). We have noticed that the usage of cache on the digest computation in the client brings many problems with rights on the creation of the cache directory when it does not bring a lot of added value. We will probably remove it in the near future. In the mean time we have implemented the Docker client test with the `--disable-digests-cache` option to overcome this problem on the runners in the CI

## 2023-03-13

* We have reviewed the work on the issue [Handle API Version with Era switch #727](https://github.com/input-output-hk/mithril/issues/727): in order to handle multiple versions of the Open API, we need to compute a build scirpt that pre-compiles a Rust file responsible for gathering api versions available in eachspec file. This is the first foundation that is used to handle API version depending on the era. Thi s issue is a bit more difficult that what was expected and we will keep working on it tomorrow

* We have made a review and paired on the issue [Migrate/adapt stake_pool tables #787](https://github.com/input-output-hk/mithril/issues/787). We have noticed some weird behavior on the store migration and we will investigate on that matter. In the mean time we have achieed the migration script for the stake store. During this pairing sessionw e have identified that:
  * We will need to refactor further errors as explained in the created issue [Errors refactoring #798](https://github.com/input-output-hk/mithril/issues/798)
  * We will probably need to enhance the dependency injection mechanism that is getting a bit cumbersome. A first PoC has been worked on https://play.rust-lang.org/?version=stable&mode=debug&edition=2021&gist=46d228db0f33adaae9adb899e791474a

* During our team session, we have discussed about the following subjects:
  * Advertise the usage of Mithril for internal and/or external developers to restore Cardano nodes on `preview` and `preprod`
  * This will be probably done during the Dapp and SPO calls
  * Put in place some API usage statistics (basic data regarding API routes calls + snapshots downloads)
  * New computation of the Stake Distribution is OK and execution delay is acceptable for `mainnet`
  * We need to work an specifying the Signer node deployment on the Cardano SPO infrastructure for `mainnet`
  * We also to make sure there is no security impact: signer node should not be able to write in the Cardano database folder and also regarding the access to the KES keys

## 2023-03-10

* The new distribution [`2310.0`](https://github.com/input-output-hk/mithril/releases/tag/2310.0) has been released :tada: 

* We have merged the following PRs:
  * [Fix clippy warnings from Rust 1.68.0 #795](https://github.com/input-output-hk/mithril/pull/795)
  * [Update dependencies #796](https://github.com/input-output-hk/mithril/pull/796)
  * [Update dev blog post Era Switch #797](https://github.com/input-output-hk/mithril/pull/797)

* We have also continued working on the following issues:
  * [Migrate/adapt stake_pool tables #787](https://github.com/input-output-hk/mithril/issues/787)
  * [Handle API Version with Era switch #727](https://github.com/input-output-hk/mithril/issues/727)
  * [Add Docker image in Mithril Client multi-platform test #794](https://github.com/input-output-hk/mithril/issues/794)
  * [Run a mainnet test Mithril network #777](https://github.com/input-output-hk/mithril/issues/777)

## 2023-03-09

* We have worked on the following issues:
  * [Mithril client fails to restore snapshot. #791](https://github.com/input-output-hk/mithril/issues/791): the bug has been fixed with the merged PR [Fix Docker Client crash #792](https://github.com/input-output-hk/mithril/pull/792). We have updated the documentation to detail the usage of the Docker client image (available in the **next** version currently): [Mithril Client Node](https://mithril.network/doc/manual/developer-docs/nodes/mithril-client) developers doc
  and [Bootstrap a Cardano Node](https://mithril.network/doc/manual/getting-started/bootstrap-cardano-node) user guide. Also a new issue [Add Docker image in Mithril Client multi-platform test #794](https://github.com/input-output-hk/mithril/issues/794) has been created in order to prevent this problem from occurring again
  * [Migrate/adapt stake_pool tables #787](https://github.com/input-output-hk/mithril/issues/787): We reviewed and discussed about the PR [add stake_pool provider #789](https://github.com/input-output-hk/mithril/pull/789)
  * We created the PR [Fix clippy warnings from Rust 1.68.0 #795](https://github.com/input-output-hk/mithril/pull/795) that should be merged shortly
  * We also created the PR [Update dependencies #796](https://github.com/input-output-hk/mithril/pull/796) that should be merged shortly
  * [Run a mainnet test Mithril network#777](https://github.com/input-output-hk/mithril/issues/777): we found that there is a problem with the fact that the stake distribution gets recomputed many times on the aggregator when the certificate chain is not (yet) valid. This make the signer registration closed most of the time: the result is that the signer never succeeds in getting registered and the network is stuck. We will work on a fix shortly

* The distribution pre-release `2310.0-prerelease` is working as expected on the `pre-release-network`. We will proceed to the release of the `2310.0` release tomorrow

## 2023-03-08

* Following the test that we operated on the unreleased cardano-cli `1.36.0` that does not have the `128` bytes size limitation for the `bytes` fields of datum submitted in a transaction, we have decided to implement a temporary mechanism that chunks automatically the `bytes` fields generated from the `era generate-tx-datum` command of the aggregator cli and to read all the `bytes` fields available in the datum from the Cardano chain era reader adapter. Once the new cardano-cli will be released, we will remove the chunking mechanism. However the full compatibility is guaranteed which is a mandatory requirement for rolling out the feature. Alos we have decided to keep the JSON serialization format instead of switching to CBOR. The PR [Fix Datum generation for era markers #788](https://github.com/input-output-hk/mithril/pull/788) has been reviewed and merged. It fixes the issue [Enhance Datum generation for Era Markers #786](https://github.com/input-output-hk/mithril/issues/786). The era markers have then been deployed to the era addresses of the `testing-preview`, `pre-release-preview` and `release-preprod` networks

* A new distribution pre-release [`2310.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2310.0-prerelease) that activates the Era Switch to the networks. Also a dev blog post [Mithril Era Switch](https://mithril.network/doc/dev-blog/2023/03/02/era-switch-feature) has been released. We expect to release the dsitribution by end of week or early next week

* Additionally, we have reviewed the PR in progress for migrating the stake distribution of the aggregator [add stake_pool provider #789](https://github.com/input-output-hk/mithril/pull/789) that should be merged shortly

## 2023-03-07

* We have worked on the following PRs:
  * [handling errors better #776](https://github.com/input-output-hk/mithril/pull/776) has been reviewed and merged :tada: 
  * [Fix test Docker image workflow #784](https://github.com/input-output-hk/mithril/pull/784) has been reviewed and merged
  * [Fix Datum generation for era markers #788](https://github.com/input-output-hk/mithril/pull/788) which fixes the problem due to the limited size of the `bytes` fields in datum from issue [Enhance Datum generation for Era Markers#786](https://github.com/input-output-hk/mithril/issues/786). The unreleased version `1.36.0` of the Cardano cli does not raise this error with the same datum file that is rejected by `1.35.5`. The fix consists in chunking the `bytes` fields in `128` bytes chunks. This will allow to get full compatibility of the era reader on the Cardano chain. The PR should be merged shortly

* We have also continued grooming the new `generic-data` feature. We have decided to implement the simplification of the multi signer in the epic [Implement relational store in aggregator #779](https://github.com/input-output-hk/mithril/issues/779). We have defined a methodology for implementing the migration/adaptation of the tables in the store of the aggregator. We have created the first issue of the epic [Migrate/adapt stake_pool tables #787](https://github.com/input-output-hk/mithril/issues/787) to validate the methodology. Once this is done, we will create the other issues

## 2023-03-06

* We have reviewed the following PRs:
  * [Fix test Docker image workflow #781](https://github.com/input-output-hk/mithril/pull/781) that attempted to fix the test Docker images workflow. The PR was merged, but there were still some glitches that needed to be addressed. This is the case  in the PR [Fix test Docker image workflow #784](https://github.com/input-output-hk/mithril/pull/784)
  * [Deploy era reader on chain #775](https://github.com/input-output-hk/mithril/pull/775) that deploys the first version of the era reader on chain has been merged
  * [handling errors better #776](https://github.com/input-output-hk/mithril/pull/776) is approved and will be merged tomorrow
  * [:fire: Test mainnet setup #782](https://github.com/input-output-hk/mithril/pull/782) was used to create artifacts used to build test Docker images that were used to compute the stake distribution of a test network running on the Cardano `mainnet`. The computation of the stake distribution took `~1h`. Some complimentary tests will be cnducted to validate that there is no blocking issue to move forward to `mainnet` deployment

* During our team session, we have talked about the following topics:
  * A possible new use case for Mithril could be to certify the stake distribution only (which could be helpful for side chains). This is perfectly possible and will be the case when the signing of generic data is implemented. We will need to add a new route that helps retrieve the full stake distribution and a client command to verify the associated certificates
  * Some other teams also need to use a pub/sub mechanism in a peer to peer context, and as the Cardano network layer is probably not the best option, libp2p seems to be a good candidate. There are still question regarding the vulnerability to some attacks
  * We have talked about the security audit for Mithril that should probbaly be done only on the cryptographic primitives. We expect a formal approval of this strategy soon
  * In order to get ready for the release to the `mainnet`, we will prepare an `Operational Plan` for first release, +6 months and +1 year perspective. This will help us define the scope of the resources that we need to have allocated to the project from the release to the end of the ramp up phase
  * Also, we have investigated the problem that was raised last week regarding the limits of the `bytes` fields size in the transaction datum. A possible long term fix is to implement an encoding in CBOR indefinite bytes (chunks of `64` bytes). We have created an issue for this subject [Enhance Datum generation for Era Markers #786](https://github.com/input-output-hk/mithril/issues/786)

## 2023-03-03

* We have mainly worked on the issue [Run a mainnet test Mithril network #777](https://github.com/input-output-hk/mithril/issues/777):
  * Created a PR [Fix test Docker image workflow #781](https://github.com/input-output-hk/mithril/pull/781 that fixes the Docker test images workflow. It should be merged shortly and will allow us to build test Docker images that can be used without having to merge branches into main
  * Created a PR [:fire: Test mainnet setup #782](https://github.com/input-output-hk/mithril/pull/782) that **must not be merged**. This PR includes a test implementation of the network that runs on the unreleased Cardano node/cli `1.36.0` and that makes use of the new `query stake-snapshot --all-stake-pools` command to compute efficiently the stake distribution. The artifacts built from this PR will be used to create test Docker images that will be ran on a test `mainnet` Mithril network
  * Tested the new `query stake-snapshot --all-stake-pools` command on the Cardano `mainnet`: it took `1h05min` to compute the stake distribution instead of multiple days :tada: 

## 2023-03-02

* We have worked on the following issues:
  * [Add context to errors #665](https://github.com/input-output-hk/mithril/issues/665): We have paired on fixing a bug that occurred when multiple tests are created in a integration test (because of a shared logger). The PR [handling errors better #776](https://github.com/input-output-hk/mithril/pull/776) is almost complete and should be merged shortly
  * [Deploy Era Behavior Switch #752](https://github.com/input-output-hk/mithril/issues/752): We encountered a problem with the size of fields inside datum files which are limited to 128 bytes. The era markers that we originally prepared could not fit (as the signature is already 128 bytes long). We made a fix and stored the era markers in one byte field and the signature in another. It worked, but we will try to challenge the implementation shortly. Also the PR [Deploy era reader on chain #775](https://github.com/input-output-hk/mithril/pull/775) is under review and should be merged very shortly. Once this is the case, we will create a new distribution and we will coordinate ourselves with the SPOs to update their signer nodes configuration

* We have also continued grooming the signing of generic data in Mithril networks. We have created the following epic issues:
  * [Implement relational store in aggregator #779](https://github.com/input-output-hk/mithril/issues/779)
  * [Design and implement generic actors #780](https://github.com/input-output-hk/mithril/issues/780)
  * We will work on them sequentially and slice the first tickets out of them next week

## 2023-03-01

* We have worked on the following topics:
  * Issue [Add context to errors #665](https://github.com/input-output-hk/mithril/issues/665): Separating the critical errors from th e recoverable ones and implement the same mechanism in the signer
  * Reviewed and merged the PR [Prepare run mainnet Mithril test network #778](https://github.com/input-output-hk/mithril/pull/778). The workflow is not working yet and we are working on a fix
  * Issue [Deploy Era Behavior Switch #752](https://github.com/input-output-hk/mithril/issues/752)

* We have also started grooming the new feature "Signing generic data":
  * Our strategy is to rollout the new aggregator stores with 3 phases:
    1. Migrate/adapt `stake_pool`, `signer`, `epoch_settings` tables
    1. Migrate/adapt `certificate`, `signed_entity` and `signed_entity_type`
    1. Migrate/adapt `open_message`, `signer_registration`, `single_signature`
  * This progressive rollout will attempt to have the minimum impact to the existing code at first:
    * This will be a strong foundation on which we will build the new usecases
    * At first, we will process open messages sequentially, but the system will be evolved to a parallel runtimes setup (one for each type of message)
  * We will determine what interfaces need to be implemented when signing new types of data (like how to sign a message and from which beacon it can be computed deterministically). With this design, the mechanism of signing/verifying the message will not change with the type of message
  * We will also determine what optional implementation needs to be done (e.g. adding routes to the aggregator for retrieving proofs, and new features to handle them in the client)
  * The aggregator REST API will be also modified in order to host new types of data (e.g. list the certificates by type of data)
  * The explorer will also need to be adjusted to handle this new REST API
  * The certificate chain needs also to be slightly modified in order to handle these new types of data
  * We will start with the following types of data:
    * Sign the stake distribution once per epoch (as the first certificate of the epoch)
    * Then, sign the immutable snapshots when new immutable files are produced
  * We will keep working on this grooming tomorrow and we will then create the associated epics and issues

# February 2023

## 2023-02-28

* We have kept pairing on the issue [Add context to errors #665](https://github.com/input-output-hk/mithril/issues/665):
  * We have managed to gracefully kill the aggregator when a critical error is encountered from the runtime
  * We have kept working on bringing business errors instead of technical errors
  * The current PR is [handling errors better #776](https://github.com/input-output-hk/mithril/pull/776) should be merged tomorrow

* We have created the issue [Run a mainnet test Mithril network #777](https://github.com/input-output-hk/mithril/issues/777):
  * A first PR has been created [Prepare run mainnet Mithril test network #778](https://github.com/input-output-hk/mithril/pull/778) that leverages the infrastructure and the CI to run custom versions of Mithril and Cardano on a network. It should be merged tomorrow
  * A testing `mainnet` network is being synchronized
  * The next step is to use the new command of the Cardano cli to compute the stake distribution all at once and try to produce the first test snpashots

* Also, we have kept working on the issue [Deploy Era Behavior Switch #752](https://github.com/input-output-hk/mithril/issues/752) by creating all the cryptographic material needed for the deployment

## 2023-02-27

* We have paired on the issue [Add context to errors #665](https://github.com/input-output-hk/mithril/issues/665) and a PR has been created 
[handling errors better #776](https://github.com/input-output-hk/mithril/pull/776) that should be merged shortly

* We have reviewed and merged the following PRs:
  * [Fix client Docker image crash #770](https://github.com/input-output-hk/mithril/pull/770) which closes the bug [Docker image of client crashes #769](https://github.com/input-output-hk/mithril/issues/769)
  * [Update dependencies #771](https://github.com/input-output-hk/mithril/pull/771) which fixes some security warnings

* During our team session, we have discussed about:
  * The issue [Add context to errors #665](https://github.com/input-output-hk/mithril/issues/665) and the best way to catch a failure from a tokio thread and abort all other threads with a `JoinSet`
  * How we could compute deterministically the Utxo set:
    * We will not be able to rely on the cardano CLI (as it gives real time results)
    * We could use the [`kupo`](https://github.com/CardanoSolutions/kupo) chain indexer
    * We could use the [`oura`](https://github.com/txpipe/oura) chain indexer or directly the [`pallas`](https://github.com/txpipe/pallas) library and its `chainsync` mini protocol implementation
    * These solutions could work, but would require to store a lot of data and handle the chain rollbacks that happen quite often
    * Another option is to use the immutable files to read directly the blocks from them and reconstruct the Utxo once the transaction are final (i.e. stored in an immutable). With this solution we would just need to read from the chunk files which format is available [here](https://input-output-hk.github.io/ouroboros-network/pdfs/report/report.pdf#section.8.2) and to use pallas capability to parse blocks from cbor

## 2023-02-23

* We have worked on the demo path for showcasing the era switch behavior:

![01-demo-path](https://user-images.githubusercontent.com/5566665/220923424-ae1b10c5-2355-49e6-83f9-d1b58abaf87b.jpg)

```
# Setup demo

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
#or
git clone git@github.com:input-output-hk/mithril.git

## Build docker images
cd mithril/

### Build docker images distribution-1 (Thales era only)
git switch distribution_1
rm -f mithril-aggregator/mithril-aggregator && rm -f mithril-signer/mithril-signer && rm -f mithril-client/mithril-client
make build && cp target/release/mithril-aggregator mithril-aggregator/mithril-aggregator && cp target/release/mithril-signer mithril-signer/mithril-signer && cp target/release/mithril-client mithril-client/mithril-client
docker image rm mithril/mithril-signer-distribution-1 mithril/mithril-client-distribution-1 mithril/mithril-aggregator-distribution-1 --force
docker build -t mithril/mithril-aggregator-distribution-1 -f mithril-aggregator/Dockerfile.ci .
docker build -t mithril/mithril-signer-distribution-1 -f mithril-signer/Dockerfile.ci .
docker build -t mithril/mithril-client-distribution-1 -f mithril-client/Dockerfile.ci .

### Build docker images distribution-2 (Thales & Pythagoras eras)
git switch distribution_2
git rebase distribution_1
rm -f mithril-aggregator/mithril-aggregator && rm -f mithril-signer/mithril-signer && rm -f mithril-client/mithril-client
make build && cp target/release/mithril-aggregator mithril-aggregator/mithril-aggregator && cp target/release/mithril-signer mithril-signer/mithril-signer && cp target/release/mithril-client mithril-client/mithril-client
docker image rm mithril/mithril-signer-distribution-2 mithril/mithril-client-distribution-2 mithril/mithril-aggregator-distribution-2 --force
docker build -t mithril/mithril-aggregator-distribution-2 -f mithril-aggregator/Dockerfile.ci .
docker build -t mithril/mithril-signer-distribution-2 -f mithril-signer/Dockerfile.ci .
docker build -t mithril/mithril-client-distribution-2 -f mithril-client/Dockerfile.ci .

### Build docker images distribution-3 (Pythagoras era only)
git switch distribution_3
git rebase distribution_2
rm -f mithril-aggregator/mithril-aggregator && rm -f mithril-signer/mithril-signer && rm -f mithril-client/mithril-client
make build && cp target/release/mithril-aggregator mithril-aggregator/mithril-aggregator && cp target/release/mithril-signer mithril-signer/mithril-signer && cp target/release/mithril-client mithril-client/mithril-client
docker image rm mithril/mithril-signer-distribution-3 mithril/mithril-client-distribution-3 mithril/mithril-aggregator-distribution-3 --force
docker build -t mithril/mithril-aggregator-distribution-3 -f mithril-aggregator/Dockerfile.ci .
docker build -t mithril/mithril-signer-distribution-3 -f mithril-signer/Dockerfile.ci .
docker build -t mithril/mithril-client-distribution-3 -f mithril-client/Dockerfile.ci .

---

# Demo: Run demo 
cd ../devnet-demo

## Create functions
function stop_devnet {
	./devnet-stop.sh
	docker stop $(docker ps -a -q)
	rm -rf artifacts/node-bft1/mithril/aggregator
	rm -rf artifacts/node-pool1/mithril/signer
	rm -rf artifacts/node-pool2/mithril/signer
	rm -rf artifacts/node-pool3/mithril/signer
}

function start_devnet {
  ./devnet-stop.sh && NODES=cardano EPOCH_LENGTH=60 NUM_POOL_NODES=3 ./devnet-run.sh
}

function monitor_devnet {
  watch -c "NODES=cardano ./devnet-query.sh"
}

function epoch_devnet {
	CARDANO_NODE_SOCKET_PATH=artifacts/node-bft1/ipc/node.sock ./artifacts/cardano-cli query tip --cardano-mode --testnet-magic 42 | jq '.epoch'
}

function containers_list {
  watch -c "docker ps --format '{{.Names}} - {{.Status}}' | sort"
}

function container_up {
  DISTRIBUTION_VERSION=$1 ERA_READER_ADAPTER_PARAMS=$(cat era-markers/config.json) docker-compose -f docker-compose-demo.yaml --profile $2 up --remove-orphans --force-recreate -d --no-build
}

function container_down {
  docker stop $2-$1
}

function container_run {
  DISTRIBUTION_VERSION=$1 ERA_READER_ADAPTER_PARAMS=$(cat era-markers/config.json) docker-compose -f docker-compose-demo.yaml run $2 $3 $4
}

function container_exec {
  docker exec -it $2-$1 $3 $4
}

function container_logs {
  docker logs -f $2-$1 2>/dev/null
}

function monitor_versions {
  watch -c "./sqlite3 -table -batch artifacts/node-bft1/mithril/aggregator/stores/monitoring.sqlite3 < stake_signer_version.sql | head -n 50"
}

function era_activate_thales {
	cat > era-markers/markers.json << EOF
[
	{"name": "thales", "epoch": 1}
]
EOF
	cat era-markers/markers.json | jq .
}

function era_announce_pythagoras {
	cat > era-markers/markers.json << EOF
[
	{"name": "thales", "epoch": 1},
	{"name": "pythagoras", "epoch": null}
]
EOF
	cat era-markers/markers.json | jq .
}

function era_activate_pythagoras {
	EPOCH_ERA_SWITCH=$(( $(epoch_devnet) + 1))
	cat > era-markers/markers.json << EOF
[
	{"name": "thales", "epoch": 1},
	{"name": "pythagoras", "epoch": $EPOCH_ERA_SWITCH}
]
EOF
	cat era-markers/markers.json | jq .
}

function era_remove_thales {
	EPOCH_ERA_SWITCH=$(( $(epoch_devnet) - 1))
	cat > era-markers/markers.json << EOF
[
	{"name": "pythagoras", "epoch": $EPOCH_ERA_SWITCH}
]
EOF
	cat era-markers/markers.json | jq .
}

## Reset demo if needed
stop_devnet

## Start Cardano network
start_devnet
monitor_devnet
containers_list

## Start network with version distribution-1
era_activate_thales
container_up distribution-1 mithril-aggregator
container_up distribution-1 mithril-signer-1
container_up distribution-1 mithril-signer-2
container_up distribution-1 mithril-signer-3
container_run distribution-1 mithril-aggregator-genesis
container_logs distribution-1 mithril-signer-1 | grep "Current Era"
container_logs distribution-1 mithril-signer-2 | grep "Current Era"
container_logs distribution-1 mithril-signer-3 | grep "Current Era"

## Update network partially with version distribution-2
container_up distribution-2 mithril-aggregator
container_up distribution-2 mithril-signer-1
era_announce_pythagoras
container_logs distribution-1 mithril-signer-1 | grep "Upcoming Era"
container_logs distribution-1 mithril-signer-2 | grep "Upcoming Era"
container_logs distribution-1 mithril-signer-3 | grep "Upcoming Era"
container_up distribution-2 mithril-signer-2
container_logs distribution-2 mithril-signer-2 | grep "Upcoming Era"
container_logs distribution-1 mithril-signer-3 | grep "Upcoming Era"
era_activate_pythagoras
container_logs distribution-2 mithril-signer-1 | grep "Current Era"
container_logs distribution-2 mithril-signer-2 | grep "Current Era"
container_logs distribution-1 mithril-signer-3 | grep "UnsupportedEraError"
container_up distribution-2 mithril-signer-3
container_logs distribution-2 mithril-signer-3 | grep "Current Era"

```

* We have also paired on the following subjects:
  * Merged the PR [make signer warn when coming era is unsupported #768](https://github.com/input-output-hk/mithril/pull/768) that adds a missing warning message when a node is not supporting the upcoming era
  * Discussed about the issue [Add a pruning mechanism for events #744](https://github.com/input-output-hk/mithril/issues/744) which we have decided to postpone as it is not mandatory at the moment as we are only expecting `<250K` events par year on the `mainnet` which is very low
  * Closed the epic [Implement signer versions deployment monitoring #718](https://github.com/input-output-hk/mithril/issues/718)

* Finally, we have met with `Quvik` team in order to give them some explanation about the protocol and its current implementation so that they can evaluate what could be the scope of model based testing for Mithril 

## 2023-02-22

* We have reviewed and merged the PR [Add dynamic matrix in CI for end to end tests #761](https://github.com/input-output-hk/mithril/pull/761) that activates the dynamic runs of the end to end tests in the CI depending on the supported eras

* We have noticed some problems with the monitoring on the `testing-preview` network:
  * We created the bug issue [Fix SQLite query bug #762](https://github.com/input-output-hk/mithril/issues/762) that was patched with the PR [fix sqlite sprintf bug #763](https://github.com/input-output-hk/mithril/pull/763)
  * We also noticed that the version of SQLite needed to be upgraded on the aggregator. We created the issue [Update SQLite version to 3.40 in aggregator infra#765](https://github.com/input-output-hk/mithril/issues/765) and the PR [Upgrade SQLite to 3.40 in aggregator infra #766](https://github.com/input-output-hk/mithril/pull/766). However, when we merged the PR and ran the terraform application the VM of the `testing-preview` network was recreated and failed to start. This incident resulted in a loss of some data (as we were able to recover from a snapshot taken automatically in the morning). We also achieved to restart the service on the network after some manual intervention. We have created an issue to make the infra more robust [Enhance Mithril infra #767](https://github.com/input-output-hk/mithril/issues/767). Given these circumstances, we have decided to postpone the release of a new distribution

* Finally, we have also paired on preparing the demo for the review that will take place tomorrow and that will showcase the era switch mechanism that allows Mithril hard forks

## 2023-02-21

* We have worked on the following issues:
  * [Implement Era cli command in aggregator #755](https://github.com/input-output-hk/mithril/issues/755): Reviewed and merged the PR [Add era command in aggregator cli #756](https://github.com/input-output-hk/mithril/pull/756). We now have the ability to retrieve the list of eras implemented in the nodes and to generateTxDatum that will be stored when submitting a transaction on-chain
  * [Create a query to extract the node versions stakes distribution #743](https://github.com/input-output-hk/mithril/issues/743): Paired and merged the PR [monitor stake distribution Vs Signer version #759](https://github.com/input-output-hk/mithril/pull/759). This allows us to monitor the penetration of the signer node versions (with stakes shares by epoch for each version) and decide when we can switch eras
  * [Make dynamic matrix in CI end to end #760](https://github.com/input-output-hk/mithril/issues/760): Created this reviewed that will be merged shortly. It allows us to compute dynamically the test lab matrix of cases depending on the available eras given by the era commands of the aggregator cli)

* We have also met with the **Quviq** team to start elaborating with them a strategy to test the implementation of the Mithril protocol by our nodes (and eventually other implementations in the future) with [Model Based Testing](https://en.wikipedia.org/wiki/Model-based_testing). This will help us get a higher guarantee regarding the safety of the implementation that will keep evolving

## 2023-02-20

* We have paired on:
  * Fixing a bug with the events recorded and created the issue [Fix unsupported unixepoch() function #757](https://github.com/input-output-hk/mithril/issues/757). The fix has been merged in the PR [eplace unixepoch with strftime #758](https://github.com/input-output-hk/mithril/pull/758)
  * The issue [Create a query to extract the node versions stakes distribution #743](https://github.com/input-output-hk/mithril/issues/743) which required to make some modifications on the event that is recorded at signer registration (to include the stake value as well). This issue should be finished shortly

* We have also reviewed the PR [Add era command in aggregator cli #756](https://github.com/input-output-hk/mithril/pull/756). It should be merged tomorrow

* During our technical team session, we have discussed about:
  * Cardano-cli `1.36.0` and the issue about the computation of the total stakes:
    * We are now able to build the node and cli from source. We will implement them in custom Docker images and star running a `mainnet` test Mithril network which will help us check if there are issue when we scale to compute large snasphots
    * The problem with the stakes total is not critical for us as we don't rely on those fields to compute the total stakes
  * Signing new types of data new feature:
    * We will need to update slightly the structure of the certificate chain: there will probably be one certificate for the stake distribution (the first of an epoch, the only required for an epoch) and one certificate for each new message that has beensigned (that will have a specific type) linking to the first of the epoch. This will allow us to avoid breaking changes to introduce new types of data: certificates for these new types will be produced as soon as enough signer run the new version(and are bale to sign) so that a multi signature can be produced
    * A good example to start working with is signing the Utxo set (which will help us design the interface needed to add a new type of data): we will work on this subject with the wallet team soon to get a better understanding of their needs. In the meantime, we know that we will have to retrieve the Utxo set from the Cardano node:
      * First with the Cardano cli which is able to produce this set for small networks (e.g. `preview` and `preprod`)
      * Than with a better suited way of retrieving it for the `mainnet`: we will investigate if it is possible to do it with some internal tools used for accessing the internal database of the Cardano node or with third party tools such as https://github.com/sierkov/daedalus-turbo
  * Testing strategy:
    * In to order to get an even better testing strategy, we will try to investigate the possibility of doing model based testing with Mithril protocol implementation
    * This will help us test some edgy scenarios like network partition. We will see what can Rust bring to the table, probably with the crate [`madsim`](https://crates.io/crates/madsim). We will try to pair on these subjects during the next team sessions

## 2023-02-16

* We have discussed about:
  * The event store and the fact that we need to add metadata along with the content of the event. We agreed that this will be done by the event creator that will take another parameter "headers" and that will wrap them with the actual content of the event
  * The way to implement easily the `SupportedEra` enum with the use of macros to avoid modification of the code at multiple places each time we add/remove an era. The first draft implementation custom made is a bit cumbersome so we have decided to use the macros from the [`strum`](https://crates.io/crates/strum) crate

* We have worked on the following PRs:
  * [send event message on signer registration #753](https://github.com/input-output-hk/mithril/pull/753): the PR has been reviewed and merged and closes the following issues [Create the signer registration event #742](https://github.com/input-output-hk/mithril/issues/742) and [Add the signer node version in a header NODE_VERSION #737](https://github.com/input-output-hk/mithril/issues/737)
  * [Add era command in aggregator cli #756](https://github.com/input-output-hk/mithril/pull/756): the PR is in draft as it is not completed yet. It should be ready to merge shortly

## 2023-02-15

* We have merged the following PRs:
  * [Load era reader adapters from config #751](https://github.com/input-output-hk/mithril/pull/751) which closes issue [Load era reader adapters from config in signer and aggregator #732](https://github.com/input-output-hk/mithril/issues/732)
  * [create a producer/consumer event channel to monitor signers version #750](https://github.com/input-output-hk/mithril/pull/750) which closes the following issues: [Create events and send them on the channel on the producer side #741](https://github.com/input-output-hk/mithril/issues/741), [Implement an event producer/consumer via channel #738](https://github.com/input-output-hk/mithril/issues/738) and [Create database and configuration to save the events on the consumer side #740](https://github.com/input-output-hk/mithril/issues/740)

* We have created the following issue [Update doc for Era Reader signer config #752](https://github.com/input-output-hk/mithril/issues/752) in order to update the documentation for the SPOs not too early

## 2023-02-14

* We have worked on the following PRs:
  * For epic [Implement signer versions deployment monitoring #718](https://github.com/input-output-hk/mithril/issues/718): [[wip] first POC #750](https://github.com/input-output-hk/mithril/pull/750). We have paired on fixing a problem with building a thread safe code that uses a SQLite connection that needs to be read or write. We should merge this PR shortly
  * For issue [Load era reader adapters from config in signer and aggregator #732](https://github.com/input-output-hk/mithril/issues/732). The PR [Load era reader adapters from config #751](https://github.com/input-output-hk/mithril/pull/751) is almost finished and should be merged tomorrow. We have added a default configuration for the era reader adapter so that we don't need to reconfigure the signer nodes until the era switch based on an on-chain transaction is completed. This PR also includes a modification of the CI so that it can handle multiple eras in the end to end test

## 2023-02-13

* We have paired on the issue [Define the structure of an event #739](https://github.com/input-output-hk/mithril/issues/739) and closed it. The outcome of the session is the following diagram that describes the design of the event store and of the events themselves:

![Mithril](https://user-images.githubusercontent.com/5566665/218520299-b2339f13-1367-4015-9b36-264df7841976.jpg)

* We have also paired on the issue [Implement an event producer/consumer via channel #738](https://github.com/input-output-hk/mithril/issues/738) to complete the first draft on which we worked last week, and to confirm that we could produce an event and receive it on a different thread

* We have reviewed and merged the following PRs:
  * [Fix 'UnregisteredInitializer' error on signer #749](https://github.com/input-output-hk/mithril/pull/749)
  * [Add always restart Cardano nodes in infra #748](https://github.com/input-output-hk/mithril/pull/748)

* During our team session, we have discussed about the following subjects:
  * Strategy to migrate the store of the aggregator: it seems like a good idea to prepare and maintain a road book to keep track of best practices when administering an aggregator (such as not upgrading to close to era transition e.g.)
  * Testing Mithril on the `mainnet`:
    * We could prepare a build of the cardano-cli, host it somewhere, and use it to test the new stake distribution computation
    * If we keep having `glibc` errors when building the cardano cli on the master branch, we will ask for support from the Cardano team
    * We have validated that the solution we have designed to stress test the network by implementing a fake cardano cli that will avoid PoolId spoofing is a good option
  * Displaying the SPO ticker on the explorer: we could do it by querying the API from `cexplorer` for example or retrieve it from the pool metadata when the signer registers (seems much more complicated)

## 2023-02-10

* We have released the new distribution [`2306.0`](https://github.com/input-output-hk/mithril/releases/tag/2306.0) which has been successfully deployed on the `release-preprod` network

* We have merged the following PRs:
  * [display better errors #746](https://github.com/input-output-hk/mithril/pull/746)
  * [Update current documentation #735](https://github.com/input-output-hk/mithril/pull/735)
  * [Update dependencies #736](https://github.com/input-output-hk/mithril/pull/736)
  * [Enhance errors catching in end to end test #747](https://github.com/input-output-hk/mithril/pull/747)

* The following PRs are ready to be reviewed:
  * [Add always restart Cardano nodes in infra #748](https://github.com/input-output-hk/mithril/pull/748): this will avoid having a crashing cardano node not attempting to restart in one of our Mithril networks
  * [Fix 'UnregisteredInitializer' error on signer #749](https://github.com/input-output-hk/mithril/pull/749): this PR fixes an error that occurs when a signer tries to sign and is not registered for the next epoch

## 2023-02-09

* We have groomed the epic [Implement signer versions deployment monitoring #718](https://github.com/input-output-hk/mithril/issues/718) and created the following issues:
  * [Add the signer node version in a header NODE_VERSION #737](https://github.com/input-output-hk/mithril/issues/737)
  * [Implement an event producer/consumer via channel#738](https://github.com/input-output-hk/mithril/issues/738): we have started pairing on a draft implementation of this issue
  * [Define the structure of an event #739](https://github.com/input-output-hk/mithril/issues/739)
  * [Create events and send them on the channel on the producer side #741](https://github.com/input-output-hk/mithril/issues/741)
  * [Create database and configuration to save the events on the consumer side #740](https://github.com/input-output-hk/mithril/issues/740)
  * [Create a query to extract the node versions stakes distribution#743](https://github.com/input-output-hk/mithril/issues/743)

* We have monitored the next distribution pre-release [`2306.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2306.0-prerelease): everything is working as expected. We have scheduled the release of the distribution tomorrow

* We have also worked on some fixes/optimizations:
  * [Fix CI flakiness with ImmutableFileObserver(Missing) error #733](https://github.com/input-output-hk/mithril/pull/733): fixed the flakiness of the CI and merged the PR 
  * [display better errors #746](https://github.com/input-output-hk/mithril/pull/746): created a PR that enhances error messages displayed by signer and aggregator when they fail. It is ready to be merged
  * [Enhance errors catching in end to end test #747](https://github.com/input-output-hk/mithril/pull/747): created a PR that uses the status code from shell commands and early stops the end to end tests when this happens. Should be merged tomorrow
  * [Update dependencies #736](https://github.com/input-output-hk/mithril/pull/736): created a PR to include project dependencies updates and fixes. It will be merged once the new distribution is released
  * [Update current documentation #735](https://github.com/input-output-hk/mithril/pull/735): created a PR to update `next` documentation to `current`. It will be merged once the new distribution is released

## 2023-02-08

* We have paired on these subjects:
  * [Handle API Version with Era switch #727](https://github.com/input-output-hk/mithril/issues/727): this is a little bit more tricky than what we expected. This raises some questions for which we need to find answers. We will keep working on this issue in the following days
  * [Define relational design of stores #476](https://github.com/input-output-hk/mithril/issues/476): reviewed and closed
  * [Implement an EraReader adapter with on chain transaction as source #710](https://github.com/input-output-hk/mithril/issues/710): reviewed and merged
  * [Fix CI flakiness with ImmutableFileObserver(Missing) error #734](https://github.com/input-output-hk/mithril/issues/734): we created this issue as we have noticed high rate of error on the test end to end on the CI. We are working on a fix that will be merged shortly

* Also, we have created a new pre-release for the next distribution [`2306.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2306.0-prerelease). We will test it with the SPOs registerd on our `pre-release-preview` network and we expect a release by end of week

## 2023-02-07

* We have kept monitoring the issue [Signer can't sign on testing-preview network #730](https://github.com/input-output-hk/mithril/issues/730): the re-genesis of the `testing-preview` worked as expected and new certificates are being produced on `testing-preview` (with the signer that did not had signing troubles). We will see tomorrow if the other signer is back in the signatures. We have not identified yet the source of the problem and we keep investigating

* We have paired on the issue [Define relational design of stores #476](https://github.com/input-output-hk/mithril/issues/476) and we have achieved a first version of the aggregator store relational design:

![Mithril](https://user-images.githubusercontent.com/5566665/217315924-c025b407-e07f-4225-bce7-c95128214a95.jpg)

* We have reviewed the PR [Implement Era Reader on chain adapter #721](https://github.com/input-output-hk/mithril/pull/721) which should be completed and merged tomorrow

* We have merged the following PRs:
  * [add era reader #720](https://github.com/input-output-hk/mithril/pull/720) which closes the issue mithril #709
[Implement an EraReader trait that gathers era activation data #709](https://github.com/input-output-hk/mithril/issues/709)
  * [Add new signer in 'testing-preview' #731](https://github.com/input-output-hk/mithril/pull/731) which closes the issue [Add a new SPO on testing-preview network #729](https://github.com/input-output-hk/mithril/issues/729)

## 2023-02-06

* We have paired on the issue [Implement an EraReader trait that gathers era activation data #709](https://github.com/input-output-hk/mithril/issues/709) and added the documentation on the updates done on the state machine of the signer. The PR is ready to merge, which should be done tomorrow :muscle: 

* We have merged the following PRs:
  * [Add security policy #728](https://github.com/input-output-hk/mithril/pull/728)
  * [Update Cardano node to 1.35.5 #726](https://github.com/input-output-hk/mithril/pull/726)

* We also have created the following issues:
  * [Signer can't sign on testing-preview network #730](https://github.com/input-output-hk/mithril/issues/730): a bug that prevents some signer to sign on the `testing-preview` network with a `ProtocolInitializerNotRegistered(CoreRegister(UnregisteredInitializer))` error. This error created a gap in the certificate chain of the `testing-preview` network which has been re-genesis. We will closely monitor the problem and see if it is reproduced in the following days. Also, we may post-pone the distribution that we have scheduled to prepare this week if we are not able to fix the problem
  * [Add a new SPO on testing-preview network #729](https://github.com/input-output-hk/mithril/issues/729): this will add a third SPO on the `testing-preview` network which will help debugging and reduce the need for re-genesis

* Finally, we have discussed about the following subjects during our team session:
  * UtxoHD compatibility with Mithril: at first sight, it appears that it is not a problem for Mithril: we currently don't sign the ledger state that is not deterministically produced on the cardano nodes. However, we will review the specs and dive deeper in order to validate that this doesn't break anything on the snapshot creation/restoration process
  * Possibilities to create a decentralized setup of the Mithril network:
    * We just have the constraint that the solution can easily be switched to another with an adapter mechanism for example
    * Use of [`libp2p`](https://github.com/libp2p/rust-libp2p) Rust implementation to create a peer to peer network (between Mithril signer relays and/or aggregators) that would implement the [`pub/sub gossip`](https://docs.libp2p.io/concepts/pubsub/overview/) protocol. We could also use the [`Kademlia`](https://en.wikipedia.org/wiki/Kademlia) implementation to provide peer to peer discovery of the nodes (this would help to bootstrap an aggregator with data from another aggregator)
    * Draft an implementation on the Cardano node with mini protocols
    * Use of IPFS only (if that alleviates the need to maintain a peer to peer network?)
    * Use a tool like [`wireguard`](https://www.wireguard.com/) to connect the nodes

## 2023-02-02

* We have mainly paired on the issue [Implement an EraReader trait that gathers era activation data #709](https://github.com/input-output-hk/mithril/issues/709) that should be completed and merged shortly

* We have also discussed about some edge cases that we have identified concerning seamless updates:
  * When releasing a new era switch enabled version, we will need to do a hot switch of the API version as well. This is something that is not currently supported. We have created an issue to address this problem: [Handle API Version with Era switch #727](https://github.com/input-output-hk/mithril/issues/727)
  * When the underlying Cardano cli used by the signer and aggregator nodes is changing its interface, we will need to be able to handle both versions in a soft update (with a switch based on the cardano cli version)

* Finally, we have worked on the issue [Upgrade Cardano node to 1.35.5 #725](https://github.com/input-output-hk/mithril/issues/725) and created a PR that should be merged shortly. It also fixes few bugs related to building develoepr Docker images and timeout management when running the `devnet`

## 2023-02-01

* The fix published with the `2304.1-prerelease` distribution has fixed the problem on the `pre-release-preview` network and signer are able to sign back. We have thus released the [`2304.1`](https://github.com/input-output-hk/mithril/releases/tag/2304.1) distribution :tada:. We will keep closely monitoring the `pre-release-preview` and `release-preprod` networks in the following days

* We have paired on defining the new relational design of the stores of issue [Define relational design of stores #476](https://github.com/input-output-hk/mithril/issues/476). This is a work in progress and we will produce a database schema as an outcome of our work

* Finally, we have continued pairing on the implementation of the issue [Implement an EraReader trait that gathers era activation data #709](https://github.com/input-output-hk/mithril/issues/709) with implementing the dummy and bootstrap adapters and wiring the era reader in the dependencies of the signer and aggregator nodes

# January 2023

## 2023-01-31

* We have followed up with the issue [Signers are unable to sign with 2304.0-prerelease #716](https://github.com/input-output-hk/mithril/issues/716):
  * We have seen in the aggregator logs that the expected behavior is occurring: no more signer is able to register with an epoch discrepancy during the update of the stake distribution
  * Some SPOs have updated their node yesterday and should therefore be able to sign as early as tomorrow. Others should be able to sign back on the day after tomorrow

* We have mainly focused our efforts in pairing on the epic [Implement eras behavior switch #707](https://github.com/input-output-hk/mithril/issues/707):
  * [Implement an EraReader trait that gathers era activation data #709](https://github.com/input-output-hk/mithril/issues/709): we have created a draft PR [add era reader #720](https://github.com/input-output-hk/mithril/pull/720) that should be merged shortly
  * [Implement an EraReader adapter with on chain transaction as source #710](https://github.com/input-output-hk/mithril/issues/710): we have created a draft PR [Implement Era Reader on chain adapter #721](https://github.com/input-output-hk/mithril/pull/721)

## 2023-01-30

* We have reviewed and merged a fix for the [Signers are unable to sign with 2304.0-prerelease #716](https://github.com/input-output-hk/mithril/issues/716): a new pre-release version of the distribution has been created [`2304.1-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2304.1-prerelease). We need to wait a `2` epochs delay before we can confirm that the fix worked as expected, and we will release the distribution then

* We have also reviewed and merged the following PRs:
  * [Fix API version sent in wrong header #712](https://github.com/input-output-hk/mithril/pull/712)
  * [Fix clippy warnings from Rust 1.67.0 #714](https://github.com/input-output-hk/mithril/pull/714)
  * [Update dependencies #715](https://github.com/input-output-hk/mithril/pull/715)

* Also, we have worked on the Era mechanism:
  * We have paired, reviewed and will merge shortly the issue [Implement an EraChecker that checks if an era is active #708](https://github.com/input-output-hk/mithril/issues/708)
  * We have started grooming the epic [Implement signer versions deployment monitoring #718](https://github.com/input-output-hk/mithril/issues/718) which relates to monitoring the stake share adoption rate of an era compatible version of the signer nodes

* Finally, we had a team session during which we addressed the following topics:
  * Need for signing the era activation marker stored in an on chain transaction, so that we can filter it out of the utxos of an address
  * We will probably use a new secret/verification keypair with the same format as the Genesis keypair
  * In the long run, it would be nice to add a multi signature for this transaction ( same as hard fork in Cardano node)
  * We have noticed that the deployment model is not completely defined and that some SPOs are running their test signer nodes on the relay nodes (probably copying their KES keys on the relay node). The next sprint review will be a good time to talk about this topic with the SPOs
  * We have also talked about the possibility of relying on a different decentralized network than the Cardano node network layer

## 2023-01-27

* We have mainly worked on the problem with almost all signer nodes not able to sign on the `pre-release-preview` network after updating to the [`2304.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2304.0-prerelease) distribution:
  * After investigation, we may have found the origin of the problem which is described in this issue [Signers are unable to sign with 2304.0-prerelease #716](https://github.com/input-output-hk/mithril/issues/716)
  * A PR with the proposed fix has been created and will be reviewed and merged early next week: [Fix signer unable to sign with 2304.0 prerelease #717](https://github.com/input-output-hk/mithril/pull/717)
  * We will postpone the release of the `2304` distribution until the problem is solved

## 2023-01-26

* There seems to be a problem with the new [`2304.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2304.0-prerelease): Many signers are receiving a `ProtocolInitializerNotRegistered(CoreRegister(UnregisteredInitializer))` error when they are trying to sign. This means that the verification key they are using is not the one that was registered `2` epochs ago (i.e. before activation of the new release). The signer node we are maintaining does not have the problem, and the certificate chain is regularly appended at the moment. However, if we had used the full security parameters there would not have been enough signers to create new multi-signatures and the chain would have been broken. We have not seen such a problem on the `testing-preview` network. We will keep investigating the issue and probably postpone the release of the distribution until we understand the source of the problem

* We have prepared the demo path of this iteration:
  1. Introduction
  1. Showcase of the backward compatibility of messages
  1. Showcase of the API version enforcement
  1. Presentation of the PoC for era activation with on chain transaction
  1. Conclusion/Next steps
  1. QA

* Showcase of the backward compatibility of messages
![01-demo-backward-compatibility](https://user-images.githubusercontent.com/5566665/214863999-de07242a-a2e8-4f41-822d-f4bcc7e64f1b.jpg)

* Showcase of the API version enforcement
![02-demo-api-version-enforcement](https://user-images.githubusercontent.com/5566665/214864315-0ab33201-2c43-4ad8-aaba-753c748337d7.jpg)

* Presentation of the PoC for era activation with on chain transaction
![03-demo-era-activation-on-chain](https://user-images.githubusercontent.com/5566665/214864375-17a5295d-73ef-4eac-ab50-33a81d070c39.jpg)

* Showcase path for backward compatibility and version enforcement:
```
# Demo: Backward compatibility and API version enforcement

---

# Setup demo

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
#or
git clone git@github.com:input-output-hk/mithril.git

## Build docker images
cd mithril/

### Build docker images 0.1.1
git switch api_0.1.1
rm -f mithril-aggregator/mithril-aggregator && rm -f mithril-signer/mithril-signer && rm -f mithril-client/mithril-client
make build && cp target/release/mithril-aggregator mithril-aggregator/mithril-aggregator && cp target/release/mithril-signer mithril-signer/mithril-signer && cp target/release/mithril-client mithril-client/mithril-client
docker image rm mithril/mithril-signer-0.1.1 mithril/mithril-client-0.1.1 mithril/mithril-aggregator-0.1.1 --force
docker build -t mithril/mithril-aggregator-0.1.1 -f mithril-aggregator/Dockerfile.ci .
docker build -t mithril/mithril-signer-0.1.1 -f mithril-signer/Dockerfile.ci .
docker build -t mithril/mithril-client-0.1.1 -f mithril-client/Dockerfile.ci .

### Build docker images 0.1.2
git switch api_0.1.2
git rebase api_0.1.1
rm -f mithril-aggregator/mithril-aggregator && rm -f mithril-signer/mithril-signer && rm -f mithril-client/mithril-client
make build && cp target/release/mithril-aggregator mithril-aggregator/mithril-aggregator && cp target/release/mithril-signer mithril-signer/mithril-signer && cp target/release/mithril-client mithril-client/mithril-client
docker image rm mithril/mithril-signer-0.1.2 mithril/mithril-client-0.1.2 mithril/mithril-aggregator-0.1.2 --force
docker build -t mithril/mithril-aggregator-0.1.2 -f mithril-aggregator/Dockerfile.ci .
docker build -t mithril/mithril-signer-0.1.2 -f mithril-signer/Dockerfile.ci .
docker build -t mithril/mithril-client-0.1.2 -f mithril-client/Dockerfile.ci .

### Build docker images 0.2.0
git switch api_0.2.0
git rebase api_0.1.2
rm -f mithril-aggregator/mithril-aggregator && rm -f mithril-signer/mithril-signer && rm -f mithril-client/mithril-client
make build && cp target/release/mithril-aggregator mithril-aggregator/mithril-aggregator && cp target/release/mithril-signer mithril-signer/mithril-signer && cp target/release/mithril-client mithril-client/mithril-client
docker image rm mithril/mithril-signer-0.2.0 mithril/mithril-client-0.2.0 mithril/mithril-aggregator-0.2.0 --force
docker build -t mithril/mithril-aggregator-0.2.0 -f mithril-aggregator/Dockerfile.ci .
docker build -t mithril/mithril-signer-0.2.0 -f mithril-signer/Dockerfile.ci .
docker build -t mithril/mithril-client-0.2.0 -f mithril-client/Dockerfile.ci .

---

# Demo: Run demo 

## Reset demo if needed
docker stop $(docker ps -a -q)
rm -rf artifacts/node-bft1/mithril/aggregator
rm -rf artifacts/node-pool1/mithril/signer
rm -rf artifacts/node-pool2/mithril/signer

## Start Cardano network
cd ../devnet-demo
./devnet-stop.sh && NODES=cardano EPOCH_LENGTH=60 ./devnet-run.sh
watch -c "NODES=cardano ./devnet-query.sh"
watch -c "docker ps --format '{{.Names}} - {{.Status}}' | sort"


## Create functions
function container_up {
  API_VERSION=$1 docker-compose -f docker-compose-demo.yaml --profile $2 up --remove-orphans --force-recreate -d --no-build
}

function container_down {
  docker stop $2-$1
}

function container_run {
  API_VERSION=$1 docker-compose -f docker-compose-demo.yaml run $2 $3 $4
}

function container_exec {
  docker exec -it $2-$1 $3 $4
}

function container_logs {
  docker logs -f $2-$1
}

## Backward compatibility

### Start network with version 0.1.1
container_up 0.1.1 mithril-aggregator
container_up 0.1.1 mithril-signer-1
container_up 0.1.1 mithril-signer-2
container_run 0.1.1 mithril-aggregator-genesis
container_logs 0.1.1 mithril-signer-1 2>/dev/null | grep "register_signer" | grep "new_field"
container_logs 0.1.1 mithril-signer-2 2>/dev/null | grep "register_signer" | grep "new_field"
container_logs 0.1.1 mithril-aggregator 2>/dev/null | grep "register_signer" | grep "new_field"
container_run 0.1.1 mithril-client list

### Update network partially with version 0.1.2
container_up 0.1.2 mithril-aggregator
container_up 0.1.2 mithril-signer-1
container_logs 0.1.2 mithril-signer-1 2>/dev/null | grep "register_signer" | grep "new_field"
container_logs 0.1.1 mithril-signer-2 2>/dev/null | grep "register_signer" | grep "new_field"
container_logs 0.1.2 mithril-aggregator 2>/dev/null | grep "register_signer" | grep "new_field"
container_run 0.1.1 mithril-client list
container_run 0.1.2 mithril-client list

## API version enforcement

### Update network fully with version 0.2.0
container_up 0.2.0 mithril-aggregator
container_up 0.2.0 mithril-signer-1
container_up 0.2.0 mithril-signer-2
container_run 0.1.1 mithril-client list
container_run 0.1.2 mithril-client list
container_run 0.2.0 mithril-client list

```

## 2023-01-25

* We have mainly paired on the issue [Implement an EraChecker that checks if an era is active #708](https://github.com/input-output-hk/mithril/issues/708). We have decided to re challenge the static implementation to make testing more straightforward. In the mean time we have also made an attempt at coding a breaking change that will probably happen when we add a new part in the message to sign (the Epoch in this illustrative example). We have used the `Either` pattern implemented by the crate [`either`](https://crates.io/crates/either) to implement both behavior (`Left` is for new era, and `Right` is for legacy era). We have published the modification made to the `mithril-common` and `mithril-aggregator` crates on this branch [ensemble/708-create-era-checker-test-new-era](https://github.com/input-output-hk/mithril/tree/ensemble/708-create-era-checker-test-new-era). We will keep publishing on this branch the `mithril-signer` adaptation and we will use this example as a real test case for the overall implementation of the era. Also it gives us some track record and experience on how to handle breaking changes and what type of modification we should not do (e.g. modifying the entities stored in a non backward compatible fashion so that it could crash the nodes at era transition)

* We have also created the pre-release of the new `2304` distribution that is available at [`2304.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2304.0-prerelease). It is being qualified and should be ready to be released by end of week.

* Finally, a problem has been identified on the API version enforcement that should be fixed by this PR [Fix API version sent in wrong header #712](https://github.com/input-output-hk/mithril/pull/712)

## 2023-01-24

* We have completed the grooming of the epic [Implement eras behavior switch #707](https://github.com/input-output-hk/mithril/issues/707) and created the following issues:
  * [Implement an EraChecker that checks if an era is active #708](https://github.com/input-output-hk/mithril/issues/708): we have paired on this issue and a PR should be ready shortly
  * [Implement an EraReader trait that gathers era activation data #709](https://github.com/input-output-hk/mithril/issues/709)
  * [Implement an EraReader trait implementation with on chain transaction as source #710](https://github.com/input-output-hk/mithril/issues/710)

## 2023-01-23

* We have reviewed the updated PoC for issue [PoC Read/Write transaction on chain (for version activation) #672](https://github.com/input-output-hk/mithril/issues/672). The second solution wich does not rely on a smart contract seems to be the best solution in terms of simplicity and maintenance. We will probably add a signature to the data embedded in the datum to be able to authenticate them

* We have reviewed and merged the issues (this closes the epic [Implement backward/forward compatible API messages #688](https://github.com/input-output-hk/mithril/issues/688)):
  * [Implement the mechanism for snapshots list #698](https://github.com/input-output-hk/mithril/issues/698)
  * [Implement the mechanism for certificate pending #696](https://github.com/input-output-hk/mithril/issues/696)
  * [Update enforcement of API version with Semver #705](https://github.com/input-output-hk/mithril/issues/705)
  * We have discussed about the proper way of handling the entities in the messages definition: we agreed that we will keep using entities in the messages and rely on their golden tests to detect problems when (if) we make changes to the entities used in the messages. This will simplify the maintenance and avoid code duplication

* We have also started grooming the epic [Implement eras behavior switch #707](https://github.com/input-output-hk/mithril/issues/707). We will finish slicing the issues tomorrow and start working on their implementation

## 2023-01-20

* We have discussed about the separation of the messages from the entities for sub fields of the message for issue [Implement backward/forward compatible API messages #688](https://github.com/input-output-hk/mithril/issues/688). We will probably have a fully separated approach: the messages will not make any reference to the entities in their definition. We will resume this work next week. Also we have noticed that the current implementation of API version enforcement is not compatible with the backward compatibility we are implementing: we have created a new issue [Update enforcement of API version with Semver #705](https://github.com/input-output-hk/mithril/issues/705) in order to refine the compatibility check with Semver

* We have talked about the PoC on which we worked for issue [PoC Read/Write transaction on chain (for version activation) #672](https://github.com/input-output-hk/mithril/issues/672) and decided to rechallenge it with a second implementation that does not use a smart contract. This has been completed and works well, with a much simpler setup. Some drawbacks / pain-points still exist and we will brainstorm about them during our team session next week

* Finally, we have discussed about the possibility of removing the `allow_non_certified_registration` Rust feature and all the dead code that we maintain with it. The only remaining point was to find a way of making stress test on a `mainnet` like environment without spoofing the pool ids (which this feature enables). It appears that a solution could be to rely on a synthetic `mainnet` (same number of SPOs and same type of immutable database, i.e. immutable files numbers and size):
  * A fake cardano node would be responsible to create a regular intervals new immutable files in the database folder that is used by the aggregator/signers
  * A fake cardano cli would be responsible for answering requests on the epoch, stake distribution, ...
  * These fake cardano node & cli would communicate with a (remote?) service to get all node synchronized, and that would be in charge of gathering the verified pool ids of the signers in order to create a usable stake distribution
  * Given the average memory usage of signer / aggregator nodes (~500MB/~1,000MB), and the number of nodes in a `mainnet` like network (~3000) it is not likely possible to host them all at once on a single computer
  * We will keep thinking about the design of such an infrastructure to host our stress tests and decide shortly of the opportunity to get rid of the `allow_non_certified_registration` feature

## 2023-01-19

* We have talked about the issue [PoC Read/Write transaction on chain (for version activation) #672](https://github.com/input-output-hk/mithril/issues/672) and the problem we have noticed regarding the possibility to have multiple utxo for the same script address that would be in conflict. We will keep investigating in order to find a solution

* We have mainly paired on the implementation of the epic [Implement backward/forward compatible API messages #688](https://github.com/input-output-hk/mithril/issues/688):
  * [Implement the mechanism for the signature registration #693](https://github.com/input-output-hk/mithril/issues/693): reviewed and merged
  * [Implement the mechanism for epoch settings #695](https://github.com/input-output-hk/mithril/issues/695): created, reviewed and merged
  * [Implement the mechanism for certificate pending #696](https://github.com/input-output-hk/mithril/issues/696): created and waiting for review
  * [Implement the mechanism for certificate #697](https://github.com/input-output-hk/mithril/issues/697): created, reviewed and ready to be mreged
  * [Implement the mechanism for snapshots list #698](https://github.com/input-output-hk/mithril/issues/698): created and pending review
  * [Implement the mechanism for snapshot #699](https://github.com/input-output-hk/mithril/issues/699): created, reviewed and ready to be merged
  * We need to work on a way to efficiently remove the `entities` dependency from the `messages` module in `mithril-common` in order to handle properly the fields of messages that are entities currently

## 2023-01-18

* We have paired on implementing the epic issue [Implement backward/forward compatible API messages #688](https://github.com/input-output-hk/mithril/issues/688):
  * [Implement the mechanism for the signer registration #689](https://github.com/input-output-hk/mithril/issues/689): The issue has been merged and closed and gave us a clear path on how to implement the following adaptation of the entities to messages
  * [Implement the mechanism for the signature registration#693](https://github.com/input-output-hk/mithril/issues/693): The issue has been created, and a PR has beeen created that will be merged shortly
  * We will create new issues for the remaining entities that need to be converted

* We have discussed about the next epic we need to groom that is related to how we will implement the eras activation and behavior switch. We will resume the grooming shortly and slice the epic into tickets

* We have closed the issue [PoC Read/Write transaction on chain (for version activation) #672](https://github.com/input-output-hk/mithril/issues/672). There are a few tricky questions that we need to investigate related to the fact that multiple utxos can be created for a script address but that it is difficult to discriminate them. We will keep on investigating on this problem and see if it is a blocker for the implementation era activation marker data source

* Also we have merged an optimization on the execution time of the end to end test with PR [Accelerate end to end test execution #692](https://github.com/input-output-hk/mithril/pull/692)

## 2023-01-17

* We have debriefed on the PoC done with `protobuf` and `avro`:
  * We have agreed that we will work on an in-house development that will allow us to leverage backward/forward compatibility for the API messages
  * This is the outcome that we expected from issue [PoC handle backward compatibility of API messages #673](https://github.com/input-output-hk/mithril/issues/673) which is now closed
  * We have worked on a Rust playground in order to test some hypothesis with `serde` [here](https://gist.github.com/rust-play/d4ae6ae4c1eb705a8ba8dfdfedd3b766), thus we don't need to make a specific PoC for this
  * We have decided to move forward with the implementation of this backward/forward compatibility with the epic [Implement backward/forward compatible API messages #688](https://github.com/input-output-hk/mithril/issues/688)
  * We have paired on the first issue of this epic [Implement the mechanism for the signer registration #689](https://github.com/input-output-hk/mithril/issues/689)

* We have also discussed about the issue [PoC Read/Write transaction on chain (for version activation) #672](https://github.com/input-output-hk/mithril/issues/672) which still under development and that should be completed shortly

* Finally, we have worked on an optimized solution for fixing the errors with the `make build` and `make test` commands when ran from the root of the repository and a PR has been created [Fix make errors from root v2 #687](https://github.com/input-output-hk/mithril/pull/687)

## 2023-01-16

* We have talked about the usage of the `portable` feature. We have decided to use it by default when building the nodes in order to maximize coverage. This will avoid the crashes encountered by some SPOs when they are building the binaries on a computer and deploying them on a different computer (with a different CPU). In the long run, SPOs will be able to build without the `portable` feature as an optimization of their node. The associated PR has been merged [Fix make build portable #685](https://github.com/input-output-hk/mithril/pull/685). Also, a fix has been merged in order to avoid SPOs receiving error messages when they run the `make build` command from the root of the repository with PR [Fix make errors from root #684](https://github.com/input-output-hk/mithril/pull/684)

* We have discussed about the PoC under development for the issue [PoC handle backward compatibility of API messages #673](https://github.com/input-output-hk/mithril/issues/673). It appears that the added value from library such as `avro` and `protobuf` is not as much as what we could have expected. In our opinion, we will be able to handle backward compatible messages with the usage of some `serde` annotations as well as a golden test strategy when updating our models. We will conduct a PoC for a in house development shortly

* We have merged the issue [Update Run Signer Node documentation #681](https://github.com/input-output-hk/mithril/issues/681) related to the incomplete documentation for building a signer node as a SPO

* During our team session:
  * We have talked about the issue [PoC Read/Write transaction on chain (for version activation) #672](https://github.com/input-output-hk/mithril/issues/672):
    * So far the PoC is working in a very basic setup and we can retrieve some Datum from the utxo of the script address with the Cardano cli
    * Possible alternatives to writing smart contracts are:
      * https://github.com/aiken-lang/aiken
      * https://demeter.run/starter-kits
    * A good entry point for using Plutus TX without nix is this repository: https://github.com/abailly/black-jack
    * We have 2 options for deploying the script address that will be used to retrieve the era activation markers:
      * Burn the address at compile time (depends on the Mithril network being used)
      * Use a configuration option for this address. In order to avoid possible attacks, it looks reasonable to sign this script address with the Mithril Genesis Keys (preferred solution)
    * Regarding the security of the smart contract:
      * We will conduct at least an internal audit
      * As the features are very simple, we shouldn't need any formal verification 
    * A solution that makes use of the possibility for an utxo to have Datum exists but would require to change the address requested after each update. We will probably not use this technique.
  * Regarding the stress testing of the network in a `mainnet` like setup. We will probably work with synthetic data. However, we will get in touch with the Ledger/Performance team of the Cardano node to get some insights/ideas on how they perform their load tests


## 2023-01-13

* We have released the new [`2303.0`](https://github.com/input-output-hk/mithril/releases/tag/2302.0) distribution:
  * It has been successfully deployed to the `release-preprod` network :rocket: 
  * However, a SPO has encountered an issue with a `SIGILL` error due to an "old" CPU (Q3'14). The quick-fix was to activate the `portable` feature at compilation. We maybe need to also force this feature in the `make build` script used by the SPOs to build their node. This will ensure that we have a higher adoption rate, even though there is a small impact on the performance

* We have reviewed the following PRs:
  * [Upgrade devnet to Cardano 1.35.4 #667](https://github.com/input-output-hk/mithril/pull/667), which has been merged 
  * [Update PR template #680](https://github.com/input-output-hk/mithril/pull/680), which has been merged
  * [Update build documentation #682](https://github.com/input-output-hk/mithril/pull/682) which will be merged shortly

## 2023-01-12

* We have prepared the demo path of this iteration:
  1. Introduction
  1. Presentation of the new Batch Verification of Mithril multi-signature
  1. Presentation of the strategy for Mithril Network Update
  1. Showcase of the Mithril Client multi-platform test workflow
  1. Conclusion/Next steps
  1. QA

* We have talked about the solution implemented in the PR [Upgrade devnet to Cardano 1.35.4 #667](https://github.com/input-output-hk/mithril/pull/667) to fix the flakiness occurring at protocol parameters transition:
  * We agreed on using `1` more offset when recording the new protocol parameters. This avoids broadcasting 2 different versions of the epoch settings during the same epoch (happens when the node restarts and the protocol parameters are updated in the aggregator)
  * We decided to activate the matrix end to end tests with `3` runs
  * The PR should be merged shortly

* We have also discussed and exchanged about the PoC under development of the issue [PoC handle backward compatibility of API messages #673](https://github.com/input-output-hk/mithril/issues/673):
  * We probably don't need many of the features provided by `protobuf` and `avro`, but it is worth assessing the feasibility of these solutions
  * We will probably work on a more advanced PoC with an in house develpment based on `serde` and default values handling

## 2023-01-11

* We have prepared the pre-release version of the new distribution: [`2302.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2302.0-prerelease), which has been deployed to the `pre-release-preview` network successfully. The distribution `2203` should be released by the end of week

* We have noticed that some SPO are building their signer nodes from the main branch which leads them to not being able to sign as expected (as they are using a version that has no been released:
  * We have created the issue [Update Run Signer Node documentation #681](https://github.com/input-output-hk/mithril/issues/681) in order to provide build instructions aligned with the release process
  * It was tricky to debug as the versions of the nodes are updated just before creating the distribution. We have decided that it is better to update the versions along the way in each PR to avoid confusion. Thus we have created a PR [Update PR template #680](https://github.com/input-output-hk/mithril/pull/680) that adds this step in he verification checklist

* We have also discussed and kept working on the PoCs in progress:
  * [PoC implementation with avro #678](https://github.com/input-output-hk/mithril/issues/678)
  * [PoC implementation with protobuf #677](https://github.com/input-output-hk/mithril/issues/677)
  * [PoC Read/Write transaction on chain (for version activation) #672](https://github.com/input-output-hk/mithril/issues/672)

## 2023-01-10

* We have reviewed the ADR created for the issue [Write ADR for graceful updates #671](https://github.com/input-output-hk/mithril/issues/671) and made adjustments following the team remarks from yesterday meeting

* We have also talked about the issue [PoC handle backward compatibility of API messages #673](https://github.com/input-output-hk/mithril/issues/673):
  * We have clearly defined the perimeter of the PoC with the scenario we want to test
  * The outcome we expect from the PoC
  * Created the first sub issues to test different implementations:
    * [PoC implementation with avro #678](https://github.com/input-output-hk/mithril/issues/678)
    * [PoC implementation with protobuf #677](https://github.com/input-output-hk/mithril/issues/677)

## 2023-01-09

* We have paired on the issue [Upgrade Cardano devnet to 1.35.4 #523](https://github.com/input-output-hk/mithril/issues/523) and tried to make the `devnet` work on all the developers computers. We have also kept on fixing the flakiness that occur

* During our team session, we have reviewed the draft ADR for the issue [Write ADR for graceful updates #671](https://github.com/input-output-hk/mithril/issues/671):
  * We could use a 2 phase commit in order to announce an upcoming era:
    * First step: announce the new era not activated yet
    * Second step: activate the new era
  * All the signers should be able to verify the adoption rate (which means that they should also be able to compute stakes era adoption rate given nodes version). This will help avoid manual errors and also avoid some attacks were the transitioned era does not exist (leading to all signer nodes down). The threshold used in that case would be hard-coded in the nodes and would be different than the activation threshold. Also, we would need to embed in the node the correspondence table of the eras included in the node versions.
  * We could use the Mithril certificate to provide the era marker and have the signers create automatically the transaction when the threshold is reached. But it is probably a better idea to keep a manual activation for the era transition
  * We definitely miss an incentive mechanism to avoid being stuck with not reaching the threshold and therefore not being able to activate an era
  * How do we handle rollbacks? What if something goes wrong?
  * Maybe a dual mode would be the solution where there would be 2 `mainnet` networks (one for preview and the other for real use), and the preview would be activated one or more epoch in advance on the enrolled nodes. In a decentralized setup, we would need to be able to discriminate all the messages by Mithril network (and also to target a Mithril network with an era activation transaction)
  * This means that every information that leaves the node should probably be labeled by the version of the node it comes from

* Finally, we discussed the possible implementations for the issue [PoC Read/Write transaction on chain (for version activation) #672](https://github.com/input-output-hk/mithril/issues/672):
  * **Transaction Metadata**: probably not the better option
  * **Transaction Data**: we create a Plutus address for a script and we use the TxOutDatum as a placeholder for the era activation information. These information could be read by the cardano cli
  * The chain could also be read with:
    * Reading the database immutable files themselves
    * Using oura or scrolls from txpipe to follow the chain
  * Regarding the secrets management, the SRE team is probably able to provide insights
  * On the long run, we will probably delegate the era activation to the governance mechanism of Cardano (Voltaire)

## 2023-01-06

* We have paired on the issue [Upgrade Cardano devnet to 1.35.4 #523](https://github.com/input-output-hk/mithril/issues/523):
  * We have aligned the use of the `portable` Rust feature that is now used in the unit tests and release builds (used by the test lab, the docker images, the debian packages). This will avoid the flakiness of the test lab
  * We have investigated the last flakiness observed that occurs at epoch transition. After investigation, it appears that this could be due to the offset applied when updating the protocol parameters: it should probably set to one more epoch (in order to avoid next protocol parameters fluctuation during an epoch). We will attempt to fix this problem shortly

## 2023-01-05

* We have mainly worked on the redaction of the issue [Write ADR for graceful updates #671](https://github.com/input-output-hk/mithril/issues/671). We have created a PR [Mithril Network Update ADR #676](https://github.com/input-output-hk/mithril/pull/676). Next steps are:
  * Make it review by all the team
  * Prepare tickets for its implementation
  * Answer remaining open questions such as:
    * What value do we need for the stake share threshold to be reached before activating a new era?
    * How to accurately compute this threshold given the evolution of the stakes on the Cardano chain (retiring/new pools)?

* We have also tried to activate the `babbage` era on the devnet. Unfortunately this is not working properly: the Cardano nodes stop producing new slots at hard fork activation. We will thus complete the issue [Upgrade Cardano devnet to 1.35.4 #523](https://github.com/input-output-hk/mithril/issues/523) with running only on the `alonzo` era. Running the babbage era is not mandatory at the moment, but we will probably need it when we implement the new Mithril network update strategy.

## 2023-01-04

* We have reviewed and merged the following PRs:
  * [Batch verify #531](https://github.com/input-output-hk/mithril/pull/531)
  * [Update kes #674](https://github.com/input-output-hk/mithril/pull/674)

* We have mainly focused on drafting the ADR for the issue [Write ADR for graceful updates #671](https://github.com/input-output-hk/mithril/issues/671):
  * We will handle breaking changes with an era mechanism similar to what is used to active a hard fork on Cardano
  * An era (which could be named differently if this creates confusion for the SPOs) is a sort able value (that will be probably represented with variants of an enum in Rust)
  * New eras are incrementally created 
  * When we need to get a minimum threshold of the stakes to activate a breaking change update, an era is used
  * When we need to make a soft update, there is no change in an era
  * A new version of the signer/aggregator node will embed code that can act differently depending on the active era
  * The era is activated for the next (or later) epoch whenever the penetration rate threshold of the version is reached
  * The era transition will not be associated to a database upgrade for simplicity (we will soft update the database first if needed)
  * The era activation is setup in an on chain transaction
  * An updated node will activate the new era once the associated epoch is transitioned to
  * A non updated node will detect era transitions once they are scheduled:
    * Before it is activated: it will display warning in logs, asking for update
    * After it is activated: it will crash, and display a clear error message asking for update
  * If we need to add new configuration parameters, it will be done in the first version of the node that embeds the new era (and the configuration will be used when the era is activated)
  * This mechanism will be used in situations such as:
    * Signing a new type of message (to avoid not reaching the Mithril protocol quorum)
    * Whenever a new version of the cryptographic library requires that all signer use the same version for the network to produce valid multi-signatures/certificates
    * Previous case, including the case where a re-genesis of the certificate chain is needed (to avoid failed re-genesis)
    * When we will change from a centralized setup to a decentralized setup:
      * Transition to on-chain signer key registration
      * Switch to Cardano network backend
  * Regarding the monitoring:
    * We will use versions of the signer/aggregator nodes to monitor the adoption rate of an era enabled nodes (expressed in %age of the Mithril stakes)
    * Each version of the nodes will be mapped to their associated enabled era(s) in a dedicated wiki page of the repository
    * We will rely on the signer registration call made by the signer to the aggregator to record the versions of the node:
      * By adding a HTTP header with the version to the request sent in the centralized setup
      * By appending the version to the transaction written on chain in the decentralized setup
    * We will probably need to use a relational database model to compute accurately the adoption rate (and eventually display it on the explorer)
  * We will probably need to think about the way we could update the certificate chain transparently to be more resistant to cryptographic updates (will be done separately) 

## 2023-01-03

* We had discussions about the issues regarding flakiness of the test lab in the CI. There are 3 options:
  * Compile with `portable` feature all the binaries and use GitHub runners:
    * We lose ~20% of performance on the STM computations
    * We avoid ~30% of flakiness of the test lab
    * We could add a matrix test lab with 5/10 runs in order to early detect flakiness
  * Compile without `portable` feature all the binaries and use GitHub runners (current): 
    * We have optimum performance on the STM computations
    * We have ~30% of flakiness of the test lab
    * No matrix test lab in this situation
  * Compile without `portable` feature all the binaries and use hosted runners (possible?): 
    * We have optimum performance on the STM computations
    * We avoid ~30% of flakiness of the test lab
    * We could add a matrix test lab with 5/10 runs in order to early detect flakiness

* We have created some new issues related to the **Graceful Updates on Mithril Network**:
  * [Write ADR for graceful updates #671](https://github.com/input-output-hk/mithril/issues/671):
    * We have paired on this issue and have discussed the design of the ADR
    * We will allocate 1-2 h a day to discuss on this topic during this iteration and probably the next
    * We have already come to the conclusion that we should use a mechanism of feature flag in order to silently deploy a new breaking change version of the nodes that will be activated later, once enough signers have installed it. Soft updates will be deployed similarly as today as different versions will be compatible
    * We will not implement an automatic update feature as it brings too many security issues
    * This means that we will have to rely on an incentive mechanism of the SPOs in order to reach the adoption rate mandatory to activate a new version. If not, we could get stuck in the position where the threshold is never reached and the new version can not be activated
    * We will probably have the signer and aggregator state machines perform an update of the version activation data when an epoch transition is detected (or at node startup). This will allow us to activate a new version for the very next epoch easily (even though there could be a transitory period during which activation occurs)
    * We will need to trigger database migration as well at new version activation
    * We still have to determine which version will be used to provide feature activation
    * Also the testing strategy still needs to be defined for the test lab 
  * [PoC Read/Write transaction on chain (for version activation) #672](https://github.com/input-output-hk/mithril/issues/672)
  * [PoC handle backward compatibility of API messages #673](https://github.com/input-output-hk/mithril/issues/673)

## 2023-01-02

* We have reviewed and discussed about the issues that we have created before the holiday break

* We have dedicated our efforts to debugging some flakiness on the CI that were discovered during the implementation of issue [Upgrade Cardano devnet to 1.35.4 #523](https://github.com/input-output-hk/mithril/issues/523):
  * 30% of the run were blocked on the signer nodes at the "signer registration" step: nothing happened after this step. We have found the problem that was related to the `portable` feature that should be used when we run pre-compiled binaries in the test lab
  * We still have some flakiness due to many immutable files being created at very close timestamps around epoch `10`. We will try fine tuning the Cardano node genesis configuration and the Mithril nodes in order to void this effect
  * We have also investigated the problem that prevents the end to end test to run on some local development environments

# December 2022

## 2022-12-22 :santa: 

#### Mithril session

* We have talked about the issue [Upgrade Cardano devnet to 1.35.4 #523](https://github.com/input-output-hk/mithril/issues/523). The upgrade to the latest version of the Cardano node has introduced flakiness in the end to end test. We are currently working on fine tuning the genesis block of the `devnet` to fix these hiccups. We have also talked about the usage of a custom environment variable that will allow us to update the url where the cardano node is downloaded without modifying the workflow

* We have paired and merged the issue [Refactoring Crypto test helpers #663](https://github.com/input-output-hk/mithril/issues/663): 
  * It introduces a more versatile & clear way of preparing protocol fixtures to feed our unit & integration tests :muscle: 
  * During our work we have identified other points that need refactoring:
    * [Refactor (de)serialization of crypto entities #668](https://github.com/input-output-hk/mithril/issues/668)
    * [Factorize protocol crypto operations #669](https://github.com/input-output-hk/mithril/issues/669)

* We have discussed about how we could remove the 'allow_non_certified_registration' feature and completely remove the uncertified part of the code. In order to do this, we need to investigate how we can dodge the spoofing of the Pool Ids from the signers nodes when we want to simulate stress tests in as close as possible conditions as in `mainnet` (i.e. `3K+` SPOs and `100GB+` database). We will work on this subject shortly

## 2022-12-21 :snowflake: 

#### Mithril session

* We have paired on the redaction of a document that prepares our work for [Handling Graceful Updates on Mithril Network](https://hackmd.io/9sJ6Xn7-T9eKszuRhzVT_w):
  * We have raised many questions that we need to answer
  * We will proceed with the redaction of an ADR
  * We will PoC:
    * Interaction with the Cardano chain (to activate a new version): read & write transactions
    * Handle backward compatibility of API messages (with protobuf, AVRO, in house development etc.)
  * Once these steps completed, we will move forward with the implementation

* We have continued pairing on the issue [Refactoring Crypto test helpers #663](https://github.com/input-output-hk/mithril/issues/663) for which a PR should be ready shortly

## 2022-12-20

#### Mithril session

* We have paired and merged the issue [Deactivate uncertified signer registration #621](https://github.com/input-output-hk/mithril/issues/621):
  * We have fixed the difficulties we faced yesterday regarding the usage of the Rust features when artifacts are built from the workspace. For this we have removed the usage of a feature flag that must be activated only on one crate: it must be activated for all at once. In our case, we have decided to simply not use one anymore and it lead us to refactor the protocol demo tool and make it use its own types (including direct access to `mithril-stm`types in order to keep it chain agnostic)
  * We have also deactivated the uncertified signers from the Mithril networks

* We have paired on the issue [Refactoring Crypto test helpers #663](https://github.com/input-output-hk/mithril/issues/663) and we have started implementing a PR. We will continue working on it tomorrow

* We have also discussed about the way to implement the upgrade strategy we have talked about yesterday during our team session

* Finally, we have created an issue [Add context to errors #665](https://github.com/input-output-hk/mithril/issues/665) in which we will try to provide better debugging information by adding context to errors and by providing less technical error messages

## 2022-12-19

#### Mithril session

* We have closed the following issues and PRs:
  * [Re-genesis Mithril test networks #651](https://github.com/input-output-hk/mithril/issues/651): following the re-genesis of its certificate chain, the `release-preprod` network is producing new certificates, as expected, since yesterday
  * [Optimize Snapshot Digest Computation #510](https://github.com/input-output-hk/mithril/issues/510): the cache is now available on the `testing-preview` and we already notice a speedup :muscle: 
  * [Enforcement of API Protocol versions in Client/Signer/Aggregator #633](https://github.com/input-output-hk/mithril/issues/633): the nodes now embed a verification layer that enforces the usage of compatible versions of the nodes

* We have created a new issue [Refactoring Crypto test helpers #663](https://github.com/input-output-hk/mithril/issues/663) to refactor the cryptographic test helpers used in the tests to provide easy access to protocol ready to use signers (key registration with Cardano certification, certificate chain, ...)

* We have also paired on an issue with the PR [Decommission signer registration with declarative PoolId #653](https://github.com/input-output-hk/mithril/pull/653) for which tests that were broken locally were still succeeding on the CI. After investigating the cache, we verified that they were not the source of the problem. The problem is related to the usage of features in the context of Rust workspace (and feature unification): when we build (or test) by calling `cargo` command from the root of the workspace, the features used are different that the ones used if we use the command from the crate directory. We actually were building tests and release binaries with unwanted features. We will think about how to solve this issue in the following days as no perfect solution seem to exist and probably create an ADR to set rules on how to use features in the future to avoid this pitfall

* During the team session, we discussed about:
  * How to handle upgrades of the signer as smooth as possible when we reach `mainnet`:
    * We must limit the usage of the re-genesis of the certificate chain to the strict necessary
    * When a new version of the signer is released we need to reach the quorum at least once per epoch. This means that we can't afford to have the signers split in 2 populations that would not be able to create multi signature
    * We will adopt a strategy that is close to the one used by Cardano: the idea is to deploy silently a new "big" version that gets activated once the deployment of the version is high enough (a la hard fork). This means that we need to monitor the deployment by using for example the single signatures that are regularly sent to the aggregator
    * We will use a transaction on chain that will be read by the signer nodes to proceed to a synchronous upgrade
    * Also, we will work in order to provide backward compatibility for "small" model updates:
      * We need to version all the messages exchanged (protocol version + agent version)
      * We need to provide golden tests to make sure that we can handle previous versions of the models in the newer versions
  * We have decided to postpone the work on issue [Add Stake Shares in Certificate #636](https://github.com/input-output-hk/mithril/issues/636) as we are not completely ready to move forward on this subject
   

## 2022-12-16

#### Mithril session

* We have reviewed and merged the PR:
  * [Fix clippy warnings from Rust 1.66.0 #657](https://github.com/input-output-hk/mithril/pull/657) the new version of Rust created warnings that prevented the CI from being successful
  * [Update dependencies #659](https://github.com/input-output-hk/mithril/pull/659) the fortnihtly update of dependencies of the repository

* We have reviewed the final adjustements to the PR [Optimize snapshot digest computation #652](https://github.com/input-output-hk/mithril/pull/652) and talked about the robustness of the timed tests if we compile them for release (where the optimization is less obvious on small files). It should be merged very shortly

* We have talked about some CI improvements that we need to address:
  * Find a way to optimize the use of the cache as we have a hard limit of `10GB` that is reached very often and that leads to higher computation delays of the Rust jobs
  * Find a way to add more tags to an existing Docker image on the registry instead of rebuilding them from scratch for Pre-Release and Release

* We have also created a new issue [Delete test lab monitor #658](https://github.com/input-output-hk/mithril/issues/658) to clean the code base and to avoid having come build issues for some SPOs

* Finally, we have released a new distribution [`2250.1`](https://github.com/input-output-hk/mithril/releases/tag/2250.1) :muscle: 

## 2022-12-15

#### Mithril session

* We have prepared the demo path of this iteration:
  1. Introduction
  1. Presentation of the optimization of the single signature (and why we need a re-genesis of the certificate chain)
  1. Showcase of the optimization of the snapshot digest computation
  1. Showcase of a protocol parameters transition on a `devnet` network
  1. Presentation of the road map
  1. Conclusion/Next steps
  1. QA

* We have also:
  * Merged the PR [Upgrade instances capacity infrastructure #656](https://github.com/input-output-hk/mithril/pull/656) that increases the memory of the instances VM running on the `testing-preview` and `pre-release-preview` networks
  * Merged the PR [Extract signer registration from multi-signer in Aggregator #655](https://github.com/input-output-hk/mithril/pull/655)
  * Reviewed the PR [Optimize snapshot digest computation #652](https://github.com/input-output-hk/mithril/pull/652) which will be ready to be merged by end of week
  * Reviewed the PR [check API version #641](https://github.com/input-output-hk/mithril/pull/641) which will be merged by end of week

## 2022-12-14

#### Mithril session

* We have prepared a pre-release for the next distribution: [`2250.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2250.0-prerelease). We have also made a re-genesis of the `pre-relase-preview` network for which we should see new certificates produced tomorrow, as described in issue [Re-genesis Mithril test networks #651](https://github.com/input-output-hk/mithril/issues/651)

* We have reviewed the following issues:
  * [Enforcement of API Protocol versions in Client/Signer/Aggregator #633](https://github.com/input-output-hk/mithril/issues/633): Some minor adjustments in progress and once done, it will be ready to be merged
  * [Protocol parameters transition is not working #627](https://github.com/input-output-hk/mithril/issues/627): It has been merged and we will proceed to a test update of the protocol parameters on `testing-preview` soon
  * [Optimize Snapshot Digest Computation #510](https://github.com/input-output-hk/mithril/issues/510): Some minor adjustments in progress and once done, it will be ready to be merged

* Finally, we have paired on the issue [Extract the signer registration from multi-signer #642](https://github.com/input-output-hk/mithril/issues/642). It is completed and t will be merged tomorrow. We had encountered some difficulties when working on the tests and it appears that the `mithril_common::crypto_helper::tests_setup::setup_signers` could probably be refactored in order to avoid them. We will pair on this subject while working on the issue [Deactivate uncertified signer registration #621](https://github.com/input-output-hk/mithril/issues/621) for which tests added in #642 will break after merging and rebasing

## 2022-12-13

#### Mithril session

* We have started working on moving toward mainnet. We have tried to assess the subjects that need to be addressed first:
  * The storage of the keys & signatures is currently done with a hex encoding in the database stores (especially in the certificate chain) and in the messages exchanged by the nodes, and also in the Genesis verification key file for tests. We should be ready to handle multiple types of encoding in order to:
    * Avoid breaking changes (e.g. not being able to validate the certificate chain after a change of encoding)
    * Optimize the size of the data (e.g. the size of a certificate) (this should benchmarked)
    * The solution that we have identified is to create a codec that would be able to:
      * Serialize in the default (or a specific) encoding (which can evolve in the future)
      * Deserialize the data by attempting to parse a list of maintained decoding formats
  * Activate the Mithril nodes only when the attached Cardano node is (almost) fully synced (threshold to be determined). This will avoid unnecessary computations when they are not appropriate (e.g. compute stake distribution, snapshot digest and archive)
  * Separate the objects used for communication between the nodes and the business objects they use
  * We have also discussed about adaptations that will be needed in order to handle new types of certified data (not final):
    * Associate a type to the certificates so that they can represent accurately certified data
    * Make the signer sign `2` messages for each signing round (the next stake distribution and the message associated with the signing round)
    * Let the aggregator select which message it needs to aggregate first (the next stake distribution if it has not already created a certificate for the epoch, the message of the signing round otherwise). This could also be an efficient strategy in a decentralized context
  * We will keep thinking on other features and we will also need to get a share of the iteration velocity dedicated to refactoring/technical debt

## 2022-12-12

#### Mithril session

* We have reviewed the drafts implementations of:
  * [Protocol parameters transition is not working #627](https://github.com/input-output-hk/mithril/issues/627) in the PR [Fix protocol parameters transition #650](https://github.com/input-output-hk/mithril/pull/650)
  * [Optimize Snapshot Digest Computation #510](https://github.com/input-output-hk/mithril/issues/510)

* We have merged the issue [Remove VerificationKey and Stake from individual signature #619](https://github.com/input-output-hk/mithril/issues/619). As there are some breaking changes on the encoding of the multi-signatures, we are compelled to proceed to a re-genesis of the certificate chains of the Mithril networks:
  * We have defined a short-term plan (to be reproduced whenever we have a re-genesis on the tests networks):
    * `testing-preview` re-genesis has been done. New certificates should show up tomorrow
    * `pre-release-preview` re-genesis scheduled on Wednesday with new distribution pre-release. New certificates should be up on Thursday
    * `release-preprod` re-genesis scheduled on Friday with new distribution release. New certificates should be up on Sunday
    * Communications will be done with SPOs on the discord channel when we proceed to re-genesis of `pre-release-preview` and `release-preprod`
  * We have also upgraded the version of `mithril-stm` to `0.2.0`
  * We have also talked about how we could handle the breaking changes in `mithril-stm` in the future:
    * when working on test networks, we simply re-genesis the certificate chain
    * when working on `mainnet` in `beta` version (when we have not reached a high enough adoption rate), we simply re-genesis the certificate chain
    * when working on `mainnet`: no more breaking changes, which means that the library should take care of handling compatibility as in other Cardano cryptographic libraries. The idea that we had to embed multiple versions of the library is not acceptable because of the high risk of embedding security vulnerabilities

* We also have paired on the [Extract the signer registration from multi-signer #642](https://github.com/input-output-hk/mithril/issues/642). We have extracted the signer registration responsibility to a `Signer Registerer` module last week, which we have wired to the HTTP server and the state machine of the Aggregator. The last step will be to clean the multi-signer

* Our team session has mainly been dedicated to discussing about the Security Indicator of the certificates:
  * Maybe we just need an "Unsafe" warning to be displayed in the UX (explorer and client) when the security is not full
  * We could only rely on the percentage of stakes for this (as long as the full security protocol parameters are used)
  * Using the signers list of the certificate might not be enough to guarantee security by checking that a well-known signer (or multiple) are listed. We could probably embed this list in the message that is signed, but this would only be interesting while we have not reached the 90% threshold of participation rate
  * An important information is the adoption rate for which we could provide an evolution graph in the explorer
  * Another idea, would be to have an external process (IOG hosted) that continuously checks the validity of the certificate chain produced by the aggregator, and in case of discrepancy with the actual Cardano chain, would revoke the genesis verification key used by clients to prevent them from restoring the snapshots
  * We have agreed that we will add "Security" page to the documentation website that will explain how the ramp up (aka beta) phase on the `mainnet` will work and what security will be provided. We will dedicate a team session to the redaction of this page.

## 2022-12-09

#### Mithril session

* We have reviewed the code in progress and discussed about the issue [Optimize Snapshot Digest Computation #510](https://github.com/input-output-hk/mithril/issues/510):
  * We have decided to use a `CacheProvider` trait the will be responsible to provide cache of the immutable files given its (their) `Immutable File Number`
  * This will allow us to provide the following implementations:
    * In memory at first, for being able to provide a minimal working implementation (for testing and that could also be used in the Client)
    * In memory with state stored in the SQLite database (for Signer and Aggregator nodes that already have a store)
    * In memory with state stored in a file with JSON format (that could used in the Client)
  * We still wonder how we can test the trait efficiently:
    * Use a mock to test behavior of the digester
    * Benchmark the time gained with/without cache
    * Maybe both approaches should be implemented

* We have also prepared the issue [Deactivate uncertified signer registration #621](https://github.com/input-output-hk/mithril/issues/621) by deploying tests SPOs on the `pre-release-preview` and `release-preprod` that will be able to sign in `2` epochs and that should thus be ready when we decommission the declarative signer registration


## 2022-12-08

#### Mithril session

* We have reviewed and merged the issue [Add signature of binaries in the artifacts released #587](https://github.com/input-output-hk/mithril/issues/587). This was the last issue of the epic issue [Implement Release process #500](https://github.com/input-output-hk/mithril/issues/500) that is now finalized :muscle: :tada: 

* We have continued pairing on the issue [Extract the signer registration from multi-signer #642](https://github.com/input-output-hk/mithril/issues/642) and we will keep our pairing sessions on the issue [Simplify the Multi Signer in Aggregator #398](https://github.com/input-output-hk/mithril/issues/398) next week

* We have taken some time to debug the PR [check API version #641](https://github.com/input-output-hk/mithril/pull/641) for which the test end to end is always failing

* Finally we have started designing a consistent way of handling compatibility between the Mithril nodes:
  * We want to deal as efficiently as possible with situations where:
    * We are introducing breaking changes that make nodes versions incompatible (avoid them if backward compatibility is possible or provide a way to dodge them. This is critical as we will need to get a very high level of participation of SPOs in order to provide full security for the certificates and also to avoid epoch gaps in the certificate chain)
    * We are introducing breaking changes that make validation of a part of the certificate chain impossible (new version of nodes would not be able to validate previously generated certificates and reciprocally)
  * We will create an ADR once our design is final
  * Here some ideas that have talked about:
    * We could use multiple versions of the `mithril-stm` crate and switch to the correct version to proceed to the certificate verification depending on the version embedded in the certificate. This solution is interesting but has some caveats: it is a bit cumbersome and raise questions on how to handle security issues that would be fixed in recent versions only for example. We will probably try to PoC this solution soon.
    * We could use a shift mechanism that would activate versions later at a defined epoch transition: we would embed 2 versions (current + next) in the nodes and make an announcement to the SPOs that a new critical version must be installed before the epoch transition. This would give time to upgrade the signers and maximize our chances to avoid epoch gaps. This would also be a convenient way to prepare for new use cases that involve new types of data to certify. We will probably try to PoC this solution soon.
  * We need to make some adjustments on the way we handle the detection of incompatible versions of the nodes:
    * Our current `MITHRIL_API_VERSION` that is the OpenAPI specification version does not fully reflect incompatibility between nodes which can occur when the content of fields of the data exchanged are modified (e.g. in [Optimize Snapshot Digest Computation #510](https://github.com/input-output-hk/mithril/issues/510) where the way digest are computed changes or in [Remove VerificationKey and Stake from individual signature #619](https://github.com/input-output-hk/mithril/issues/619) where single and multi-signatures formats change)
    * We could extend the "meaning" of the `MITHRIL_API_VERSION` version that would be updated when:
       * OpenAPI specification is updated
       * Encoding or values computation is modified
       * Breaking changes in the certificate chain occur (such that a version of the node is not able to validate it completely)
    * We could rely on the crates nodes versions to establish compatibility tables (e.g. this version of the aggregator is compatible with these versions of the signer node and these versions of the client node)
    * We could also rely on a baked minimum version of the distribution acceptable for a given node (e.g. aggregator running `2248.1` is compatible with signer not older than `2244` distribution)
    * Some drawbacks exist with all the solutions. Relying on the distribution looks interesting even though it will more work
    

## 2022-12-07

#### Mithril session

* We have reviewed and merged the dev blog post that describes the release process in the PR [Start blog post describing release process #533](https://github.com/input-output-hk/mithril/pull/533)

* We have paired on the issue [Simplify the Multi Signer in Aggregator #398](https://github.com/input-output-hk/mithril/issues/398):
  * Reviewed and merged the issue [Extract the Certificate creation from the multi-signer #638](https://github.com/input-output-hk/mithril/issues/638)
  * Started working on the issue [Extract the signer registration from multi-signer #642](https://github.com/input-output-hk/mithril/issues/642) on which we will continue pairing tomorrow

* We have made a test usage of the manually triggered workflow that has just been merged [Mithril Client multi-platform test](https://github.com/input-output-hk/mithril/actions/workflows/test-client.yml). We have agreed that we would use this manual workflow at least once when a pre-release distribution is created, and whenever is needed by the ongoing developments (as it is possible to target a commit from any branch)

* We have talked about how to handle the breaking changes of issue [Remove VerificationKey and Stake from individual signature#619](https://github.com/input-output-hk/mithril/issues/619):
  * The breaking changes require a re-genesis of the certificate chains of the `3` existing Mithril networks as soon as they are updated (which will not occur at the same time)
  * We will establish a short term plan in order to have a minimal impact and to communicate accordingly with the Pioneer SPOs
  * This will be a good opportunity to structure a deployment plan that will be re-used when a re-genesis is required
  * We will also organize a dedicated session in order to work on possible solutions to avoid/limit the re-genesis in the future

## 2022-12-06

#### Mithril session

* We have published a new distribution [`2248.1`](https://github.com/input-output-hk/mithril/releases/tag/2248.1) and we have also published the first version of the `mithril-stm` library on [`crates.io`](https://crates.io/crates/mithril-stm) automatically with the CI/CD :muscle: 

* We have also created the first ticket associated to the issue [Simplify the Multi Signer in Aggregator #398](https://github.com/input-output-hk/mithril/issues/398): issue [Extract the Certificate creation from the multi-signer #638](https://github.com/input-output-hk/mithril/issues/638) for which we have paired and finished a PR that will be merged shortly. We will add new sub issues in the next days and keep our efforts on this simplification.

* In order to finalize issue [Implement Release process #500](https://github.com/input-output-hk/mithril/issues/500):
  * We have reviewed and merged the issue [Create manually triggered workflow to test Client binaries of all platforms (Windows, macOS, Linux) against testing-preview network #601](https://github.com/input-output-hk/mithril/issues/601)
  * We have reviewed issue [Add signature of binaries in the artifacts released #587](https://github.com/input-output-hk/mithril/issues/587) that will be merged shortly
  * We have also updated the PR [Start blog post describing release process #533](https://github.com/input-output-hk/mithril/pull/533)
  * Once all of the issues/PR are closed, we will close issue #500

* We also had followed a presentation of the `ΔQSD` paradigm for quality and started applying it to the Mithril protocol. We will keep working on this in the next weeks

* Finally, we have done some cleaning on the repository and deleted the stale branches


## 2022-12-05

#### Mithril session

* We have groomed the following issues ofor this iteration:
  * [Optimize Snapshot Digest Computation #510](https://github.com/input-output-hk/mithril/issues/510)
  * [Enforcement of API Protocol versions in Client/Signer/Aggregator #633](https://github.com/input-output-hk/mithril/issues/633)
  * [Compute Security Level in Mithril Explorer#513](https://github.com/input-output-hk/mithril/issues/513) Needs more refinements from Product/Research
  * [Add Stake Shares in Certificate #636](https://github.com/input-output-hk/mithril/issues/636)
  * [Protocol parameters transition is not working #627](https://github.com/input-output-hk/mithril/issues/627)
  * [Deactivate uncertified signer registration #621](https://github.com/input-output-hk/mithril/issues/621)

* We have reviewed and merged the following PRs:
  * [Fix Cardano bin download URL #635](https://github.com/input-output-hk/mithril/pull/635): A change of the download location for the cardano binaries that prevented the CI to work
  * [Update dependencies #634](https://github.com/input-output-hk/mithril/pull/634): An update done at the end of each iteration to use the latest versions of the dependencies of the project

* We have created the pre-release version `2248.1-prerelease` for the `2248` distribution. It has been qualified and under deployment a final `2248.1` release has been created. It is under deployment as the GitHub actions are currently very slow 

* During our team session, we have made a final review of the issue [Prepare CIP/CPS for Mithril piggybacked on Cardano network #586](https://github.com/input-output-hk/mithril/issues/586). A draft PR [Mithril Decentralized Network CIP #637](https://github.com/input-output-hk/mithril/pull/637) has been created and for which we are expecting feedback from the Cardano network team shortly. If we ask for SPOs to register their signers on the Cardano chain at each epoch it means that we need to find a way to incentive their contribution as well

* We have also discussed about the [Compute Security Level in Mithril Explorer #513](https://github.com/input-output-hk/mithril/issues/513):
  * We will probably use pre-computed values for the Security Level of the multi-signatures as we are already using the full security parameters on the [`testing-preview`](https://mithril.network/explorer?aggregator=https%3A%2F%2Faggregator.testing-preview.api.mithril.network%2Faggregator) network
  * We could use only the Mithril Stake Share in order to get a reliable Security Indicator (if the full security protocol parameters are used and use 0 if not)
  * We have also mentioned that displaying the Pool Ids (and/or tickers) of the SPO that have signed a certificate could be a good way to leave the choice of trusting a certificate based on who signed it (at least during ramp up phase on the `mainnet`)

## 2022-12-01

#### Mithril session

* We have prepared the demo path of this iteration:
  1. Introduction
  1. Presentation of the first draft of the "CIP Mithril Decentralized Network"
  1. Showcase of the Store Automatic Migration second milestone for Signer and Aggregator
  1. Video demo of benchmark bootstrap of Daedalus on mainnet with/without Mithril
  1. Finalization/optimizations of the release process
  1. Announcement of deprecation of declarative Pool ID signer registration and next steps
  1. Conclusion/Next steps
  1. QA

* We have prepared the pre-release of the next distribution: [`2248.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2248.0-prerelease). It is currently tested and should be released tomorrow

* We have also been working on the issue [CI does not trigger for PR from forks #597](https://github.com/input-output-hk/mithril/issues/597). We are now able to run correctly the CI for a PR that comes from a fork. We agreed that it could be a good idea to separate the CI workflow in 2 parts and putting the Docker build/push and Terraform deployment steps in a new Testing workflow

# November 2022

## 2022-11-30

#### Mithril session

* We have created the following issues:
  * [Protocol parameters transition is not working #627](https://github.com/input-output-hk/mithril/issues/627): A bug is preventing correct transition when updating the protocol parameters
  * [Deactivate uncertified signer registration #621](https://github.com/input-output-hk/mithril/issues/621): Decommission of the deprecated declarative signer registration mode

* We have discussed about the [CI does not trigger for PR from forks #597](https://github.com/input-output-hk/mithril/issues/597) which is very tricky. We have decided to rollback the trigger of the artifacts recording, Docker registry, Terraform deployments on the CI only when there is a push on the main branch. In other cases, only the build and testing part will run. This means that we will have to create tags for new distributions on commits merged by collaborators of the repository. We will investigate further and try to find a better option. We aso have had many difficulties with the CI being very slow for the last few days with some delays of more than 2 hours

* The issue [Implement Mithril SPO on testing/pre-release environments #563](https://github.com/input-output-hk/mithril/issues/563) has been merged and some tests SPOs are being setup on the `testing-preview` network

* We have also reviewed and merged the PR [make SQL entities to create their projection #625](https://github.com/input-output-hk/mithril/pull/625)

* We have paired on the issue [Prepare CIP/CPS for Mithril piggybacked on Cardano network #586](https://github.com/input-output-hk/mithril/issues/586)
  * We made final adjustments of the lately redacted parts Abstract, Motivation, Specification/Overview, Rationale, Path to Active and Further Reading
  * We had a meeting with researchers regarding the issue that we ave on achieving consensus on the signer registration:
    * The best option that we have at this time is to make a transaction on chain to reach the consensus  (for every signer registration at each epoch)
    * We could probably have a KES like evolution mechanism for the Mithril keys in order to reduce the transaction frequency at once every few epochs
    * Researchers will keep on reviewing our DIP draft and trying to find other solutions

## 2022-11-29

#### Mithril session

* We have reviewed the PR [Add Mithril SPO on testing/pre-release environments #589](https://github.com/input-output-hk/mithril/pull/589) that will be ready to merge shortly after the documentation is updated. It will allow the creation/maintenance of SPOs on the Mithril test networks

* We have reviewed and paired on the [SQL automatic migration #600](https://github.com/input-output-hk/mithril/issues/600) that has been merged and will be embedded in the next distribution `2248`

* We have also reviewed and merged the [Add versioning to documentation #555](https://github.com/input-output-hk/mithril/issues/555) issue that separates the documentation website in 2 separate versions (accessible via the drop-down top right menu on the website):
  * **Current** version: that has been merged with the latest distribution
  * **Next** version: the under construction version that will be shipped with the next distribution

* We have paired on the [CI does not trigger for PR from forks #597](https://github.com/input-output-hk/mithril/issues/597) for which we are still having some troubles with the management of the build caches. We will keep on investigating on this issue in the next days

* We have continued working on the issue [Prepare CIP/CPS for Mithril piggybacked on Cardano network #586](https://github.com/input-output-hk/mithril/issues/586) which is close to get in a decent first draft status. In the next days, we will:
  * Make a full review of the document 
  * Enhance the schema overview to make it closer to the final specifications
  * Enhance the description of the handling of the several aggregators certificate chains (regarding the genesis certificate) in this decentralized setup
  * Work on dedicated sessions with researchers in order to find answers and solutions to the signer registration consensus problem that we have identified

* Regarding the publication of the `mithril-stm` crypto library to `crates.io`, we will proceed as follow:
  * First publish the crate with a crates.io `API Token` from Inigo
  * He will then invite other members of the team as co-owners of the crate
  * Finally, a team will be created in the IOHG GitHub organization that will also be added as owner of the crate (name of the team to be confirmed, e.g. `Core`, `Crypto`, `Rust`, `Mithril`, and will depend on the strategy defined regarding grouping of the published crates)

## 2022-11-28

#### Mithril session

* We have talked about the issue [CI does not trigger for PR from forks #597](https://github.com/input-output-hk/mithril/issues/597). We will probably have to trigger the CI only when a PR is created/updated/merged in order to avoid duplicate triggers. We need to make sure that this  is not a problem when we retrieve the produced artifacts from other workflows. We will conduct some tests on that matter in the following days

* We have paired on the issue [SQL automatic migration #600](https://github.com/input-output-hk/mithril/issues/600) and the associated PR should be ready to merge shortly

* We have merged the following PRs:
  * [STM Readme update #616](https://github.com/input-output-hk/mithril/pull/616): This makes the publication to crates.io ready. We just miss the `API_TOKEN` in order to create the first publication
  * [Deprecate uncertified signer registration #617](https://github.com/input-output-hk/mithril/pull/617): The stable mode of registration of signers is now the Certified Pool Id mode. We will decommission the deprecated declarative mode in a couple of weeks (see issue [Deactivate uncertified signer registration #621](https://github.com/input-output-hk/mithril/issues/621))
  * [Update 'testing-preview' protocol parameters #618](https://github.com/input-output-hk/mithril/pull/618): The `testing-preview` environment now uses the full security parameters (which will be activated in `2` epochs)

* Finally, we have paired on the [Prepare CIP/CPS for Mithril piggybacked on Cardano network #586](https://github.com/input-output-hk/mithril/issues/586):
  * We have reworked all the min protocols to follow the formalism of the [Shelley Networking Protocol](https://hydra.iohk.io/build/21553193/download/2/network-spec.pdf)
  * We have identified a difficulty with the consensus that needs to be reached on the verification keys of the signers when we broadcast the signer registration. We will work on this subject with researchers in the next days to try to find a solution
  * In the mean time, we will complete the redaction of the first draft of the CIP tomorrow in a dedicated session
  * We will also have to create a Mithril CIP in the next future as in [CIP-0035](https://github.com/cardano-foundation/CIPs/tree/master/CIP-0035). It will commit our team to be fully part of the CIP process

## 2022-11-25

#### Mithril session

* We have merged the PR [Fix KES period verification #609](https://github.com/input-output-hk/mithril/pull/609) which narrows the range of KES Period verification when a signer registers. This closes the issue [Signer registration fails with key certification mode #548](https://github.com/input-output-hk/mithril/issues/548). The next step is to deprecate the unverified signer registration as detailed in [Deprecate Signer Declarative Pool Id mode #585](https://github.com/input-output-hk/mithril/issues/585). After a few weeks period we will decommission this mode of registration

* We have reviewed the PR [Greg/600/database migration #611](https://github.com/input-output-hk/mithril/pull/611). There are still some modifications that need to be addressed such as using a separate version mechanism from the one used by the application itself in order to be compatible with the life cycle of the nodes versions. We will pair on this early next week

* We have continued pairing on the issue [Prepare CIP/CPS for Mithril piggybacked on Cardano network #586](https://github.com/input-output-hk/mithril/issues/586). We have completed a first version of the `Mithril Signer Registration Protocol` specification. We will continue with multiple pairing sessions in order duplicates this on the other mini protocols that need to be specified, as well as on the Motivation, Rationale and Path to Active sections

## 2022-11-24

#### Mithril session

* We have merged the following PRs:
  * [Deployment to crates.io #610](https://github.com/input-output-hk/mithril/pull/610): 
    * We just need to update the final `API_TOKEN` in the GitHub secrets once we receive it
    * We will wait for a cleanup of the README file of the `mithril-stm` crates (aka `mithril-core`) before activating the publication to crates.io
    * When publication tie has come, we will remove the `--dry-run` argument in the publish step of the Pre-release workflow
  * [Add Daedalus/Mithril benchmark video #614](https://github.com/input-output-hk/mithril/pull/614) that adds the YouTube video of the benchmark we have done on the `mainnet` with/without Mihtril. It is accessible on the [Bootstrap a Cardano Node](https://mithril.network/doc/manual/getting-started/bootstrap-cardano-node/) guide of the documentation website

* We have paired on the issue [Add nodes/libraries versions matrix in releases #599](https://github.com/input-output-hk/mithril/issues/599) and we have merged the PR [Produce versions table in Release description #612](https://github.com/input-output-hk/mithril/pull/612) that will add a version table in the release description automatically

* Finally we have paired on the issue [Prepare CIP/CPS for Mithril piggybacked on Cardano network #586](https://github.com/input-output-hk/mithril/issues/586):
  * We have carefully reviewed the `Mithril Signer Protocol` part and have made some refinements on it
  * :warning: We have identified a tricky issue regarding the signer registration for which we need to find a consensus among the nodes. In order to do so, we could probably use the slot leader to certify (with its VRF keys) the list of signers registered to Mithril for an epoch
  * We have also scheduled a new session tomorrow dedicated at finalizing the specifications of this mini protocol


## 2022-11-23

#### Mithril session

* We have merged a quick fix on [Store migration process does not accept a newer version #603](https://github.com/input-output-hk/mithril/issues/603) that as blocking the CI. It simply deactivates the panic that occurs when version mismatch is detected. The real fix will come with the issue [SQL automatic migration #600](https://github.com/input-output-hk/mithril/issues/600)

* We have also paired on the issue [Activate deployment to crates.io #588](https://github.com/input-output-hk/mithril/issues/588) for which:
  * We have pushed the PR [Deployment to crates.io #610](https://github.com/input-output-hk/mithril/pull/610) that should be merged shortly
  * We are waiting for the API token of the `crates.io` account of IOG that will be used to deploy. In the mean time, we have kept a `dry-run` version of the publication step in the Release workflow

* Finally, we have paired on the issue [Prepare CIP/CPS for Mithril piggybacked on Cardano network #586](https://github.com/input-output-hk/mithril/issues/586):
  * We made a full review of the CIP
  * We have agreed that a light summary of the protocol should be added at the beginning of the CIP
  * We still have to properly design the bootstrap of the certificate chain for an aggregator in this decentralized context
  * In order to complete the work during this iteration and to get a first clean version:
    * We will all re-read the document prior to new pairing sessions
    * We will schedule 3 other pairing sessions dedicated at that CIP in the following days

## 2022-11-22

#### Mithril session

* We have discussed and paired on some bugs:
  * [Computation of Stake Distribution is computed twice during Signer registration #596](https://github.com/input-output-hk/mithril/issues/596): It has been fixed and merged
  * [CI does not trigger for PR from forks #597](https://github.com/input-output-hk/mithril/issues/597):This issue is a little bit trickier than what we expected as it also has security implications. We have created a dummy PR from a fork [Remove 'clippy' file #605](https://github.com/input-output-hk/mithril/pull/605) and have made some experiments in order to prepare a plan for fixing the problem. We will continue to work on the problem in the following days
  * [Store migration process does not accept a newer version #603](https://github.com/input-output-hk/mithril/issues/603): This issue require that we make some adjustments on the way we handle database upgrades. We will rollback to a separate version for the nodes and the database. We will concentrate our efforts on this issue as it is blocking on the CI

## 2022-11-21

#### Mithril session

* We have sliced the tickets of this iteration

* We have talked about the issue [SQL automatic migration #600](https://github.com/input-output-hk/mithril/issues/600) for which we will need to embed the actual SQL upgrade files. For this we will probably make use of a macro such as [`include_bytes`](https://doc.rust-lang.org/std/macro.include_bytes.html#)

* We have discussed about he next steps for the issue [Simplify the Multi Signer in Aggregator #398](https://github.com/input-output-hk/mithril/issues/398) and about some possible enhancements in the test setup functions from the crypto helper so that they can provide a simpler usage in the integration tests

* We have also talked about the bug [CI does not trigger for PR from forks #597](https://github.com/input-output-hk/mithril/issues/597) that might be trickier than what we expected. We will pair on tomorrow in order to understand what is the bets way to fix the problem.

* A new bug has been created [Store migration process does not accept a newer version #603](https://github.com/input-output-hk/mithril/issues/603) that should be fixed shortly

* Finally, these PR have been merged:
  * [Enhance Mithril networks infra #584](https://github.com/input-output-hk/mithril/pull/584), also the environments have been migrated to handle the associated breaking change in the terraform deployment
  * [Update dependencies #602](https://github.com/input-output-hk/mithril/pull/602)

## 2022-11-17

#### Mithril session

* We have prepared the demo path of this iteration:
  1. Introduction
  1. Showcase of the Store Automatic Migration first milestone for Signer and Aggregator
  1. Showcase of the enhancements of the Explorer
  1. Showcase of live release of the `2246.1` distribution
  1. Conclusion
  1. QA

* Showcase path of the `Live release of the 2246.1 distribution`:
```
# Demo: Release distribution `2246.1`

## Open pre-release page
google-chrome https://github.com/input-output-hk/mithril/releases/tag/2246.1-prerelease

## Switch to main branch
git switch main
git fetch
git pull --rebase

## Show tag on repository
git log --oneline

## Create final tag
git tag -s 2246.1 0bff212a767399b01aef152e27782a7e7ba934f2 -m "2246.1 release"

## Show tag on repository
git log --oneline

## Push the final tag
git push origin 2246.1

## Open Pre-lease Workflow
google-chrome https://github.com/input-output-hk/mithril/actions/workflows/pre-release.yml

## Open release page
### Generate release notes
### Uncheck "Set as a pre-release"
### Check "Set as the latest release"
google-chrome https://github.com/input-output-hk/mithril/releases/tag/2246.1

## Open Release workflow
google-chrome https://github.com/input-output-hk/mithril/actions/workflows/release.yml
```

* We have also reviewed the issues of the current iteration and prepared work for the next iteration. We have created a new issue [Create manually triggered workflow to test Client binaries of all platforms (Windows, macOS, Linux) against testing-preview network #601](https://github.com/input-output-hk/mithril/issues/601) that relates to the epic [Implement Release process #500](https://github.com/input-output-hk/mithril/issues/500)

## 2022-11-16

#### Mithril session

* We have created few tickets, some of which are bugs:
  * Bug: [CI does not trigger for PR from forks #597](https://github.com/input-output-hk/mithril/issues/597)
  * Bug: [Computation of Stake Distribution is blocking on Aggregator #596](https://github.com/input-output-hk/mithril/issues/596)
  * Task: [Add nodes/libraries versions matrix in releases #599](https://github.com/input-output-hk/mithril/issues/599)
  * Task: [SQL automatic migration #600](https://github.com/input-output-hk/mithril/issues/600)

* We have created pre-releases for a new distribution `2246`:
  * [`2246.0-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2246.0-prerelease): This was missing update of the versions of the modified nodes
  * [`2246.1-prerelease`](https://github.com/input-output-hk/mithril/releases/tag/2246.1-prerelease): This pre-release is under qualification and should be released tomorrow :muscle: 

* We have paired and merged the PR [database migration framework #571](https://github.com/input-output-hk/mithril/pull/571) that implements database version update detection and that closes issue [Implement stores migration process #562](https://github.com/input-output-hk/mithril/issues/562) :tada:

* Finally, we have continued our pairing effort on the elaboration of the CIP for piggybacking Mithril nodes on the Cardano node network layer

## 2022-11-15

#### Mithril session

* We have merged the PR [add API version in HTTP headers #566](https://github.com/input-output-hk/mithril/pull/566) that closes the issue [API version #565](https://github.com/input-output-hk/mithril/issues/565). The next step is to enforce the compatibility of the nodes and as for update when an incompatibility is detected

* We have reviewed the final modifications of the PR [database migration framework #571](https://github.com/input-output-hk/mithril/pull/571) that should be merged shorty. Once this is done, we will work on the automatic upgrade of the stores of the nodes.

* We also have reviewed, requested some modifications and merged this PR [More refined list of pre-reqs #591](https://github.com/input-output-hk/mithril/pull/591) coming from the community

* Following many comments, and some confusion that we have noticed on the discord channel regarding the configuration of the nodes for the several environments, we have merged this PR [Enhance Mithril Networks documentation #593](https://github.com/input-output-hk/mithril/pull/593) which goal is to provide clear section for the configuration in every guide that requires it. This section is now centralized to provide up to date  information efficiently. Also, we have removed all the mentions to the now decommissioned previous infrastructure that used to be accessible on the `https://aggregator.api.mithril.network/aggregator` endpoint

* Finally, we have merged the PR [Upgrade to Cardano 1.35.4 #595](https://github.com/input-output-hk/mithril/pull/595) that uses the latest stable version of the cardano node as the previous `1.35.3` will not be working any more by November 16th

## 2022-11-14

#### Mithril session

* We have talked about issue [Implement stores migration process #562](https://github.com/input-output-hk/mithril/issues/562) and reviewed the PR [database migration framework #571](https://github.com/input-output-hk/mithril/pull/571). We have decided to align the version number of the database to the version number of the node. The auto upgrade mechanism will be:
  * Check if the version of the node has changed (from previously recorded in the database state)
  * If the version has changed, select the ordered list of upgrade files that need to be applied to the node
  * For each of these files (associated to a version):
    * Apply the upgrade file (first file)
    * If upgrade went OK, check the upgraded database (second file)
    * If upgrade is checked successfully, record the updated version to the database
  * Once all the upgrades have been applied, record the current version of the application and the last updated date
  * There are 2 special cases:
    * Table creation, for which a first upgrade will be a `CREATE IF NOT EXISTS` query
    * If list of upgrades to apply includes a version lower that the currently recorded version, for which a panic and error message should happen

* We have also paired on the issue [API version #565](https://github.com/input-output-hk/mithril/issues/565) for which we have added the `Mithril API Version` in the headers of the calls made to the Aggregator from the Signer/Client

* Finally, we have continued pairing on the issue [Prepare CIP/CPS for Mithril piggybacked on Cardano network #586](https://github.com/input-output-hk/mithril/issues/586). We will do another dedicated session with the whole team this week

## 2022-11-10

#### Mithril session

* We have reviewed the following PRs:
  * [Fix explorer state reload #592](https://github.com/input-output-hk/mithril/pull/592) has been merged and introduces new unit tests for the explorer
  * [Decommission legacy infra #578](https://github.com/input-output-hk/mithril/pull/578) has been reviewed and will be merged next week. At the same time the previous test infrastructure for Mithril will be destroyed
  * [database migration framework #571](https://github.com/input-output-hk/mithril/pull/571) has been reviewed and will e ready to merge next week

* We have paired on the issue [Simplify the Multi Signer in Aggregator #398](https://github.com/input-output-hk/mithril/issues/398)and almost finished the refactoring of the Certificate production out of the multi-signer. We will keep our work on it in the following days

* Finally, we have paired on the [Prepare CIP/CPS for Mithril piggybacked on Cardano network #586](https://github.com/input-output-hk/mithril/issues/586) and continued redacting the CIP. A draft is available [here](https://hackmd.io/@f641wW0dT8WNt_kpSeV-7g/r1pwMv5Hs). We have scheduled 2 dedicated sessions next week to continue our work.

## 2022-11-08

#### Mithril session

* We have reviewed, paired on a bug and merged the PR [Enhance explorer aggregator selection #590](https://github.com/input-output-hk/mithril/pull/590) that closes issue [Provide a 'copy' button for the aggregator URL in explorer #576](https://github.com/input-output-hk/mithril/issues/576) and also bring some enhancements of the [Mithril Explorer](https://mithril.network/explorer) like display of the epoch settings as well as the usage of redux storage that simplifies the code

* We have also paired on the issue [Simplify the Multi Signer in Aggregator #398](https://github.com/input-output-hk/mithril/issues/398) and worked on a first step: remove the responsibility of producing certificates form the multi-signer published on the branch [simplify_multi_signer](https://github.com/input-output-hk/mithril/tree/ensemble/simplify_multi_signer)

* We have also been experimenting with:
  * Running a test network on `mainnet` in order to evaluate the path to being live on the `mainnet`
  * Producing multi-signatures with full security parameters (k=2422, m=20973, f=0.2) on a `devnet`

## 2022-11-07

#### Mithril session

* We have prepared the tickets for the current iteration:
  * [Add signature of binaries in the artifacts released #587](https://github.com/input-output-hk/mithril/issues/587)
  * [Activate deployment to crates.io #588](https://github.com/input-output-hk/mithril/issues/588)
  * [Add versioning to documentation #555](https://github.com/input-output-hk/mithril/issues/555)
  * [Prepare CIP/CPS for Mithril piggybacked on Cardano network #586](https://github.com/input-output-hk/mithril/issues/586)
  * [Deprecate Signer Declarative Pool Id mode #585](https://github.com/input-output-hk/mithril/issues/585)

* We have reviewed the enhancements of the Mithril Explorer of issue [Provide a 'copy' button for the aggregator URL in explorer #576](https://github.com/input-output-hk/mithril/issues/576). A nice feature to have is also to be able to open the explorer to a specific Aggregator. We need to investigate if there exists security concern regarding this feature (or if it is problem to make the explorer available to potentially adversaries Aggregators)

* We will resume our work on the issue [Simplify the Multi Signer in Aggregator #398](https://github.com/input-output-hk/mithril/issues/398) tomorrow with a dedicated session

* We have also started working on the issue during the team session [Prepare CIP/CPS for Mithril piggybacked on Cardano network #586](https://github.com/input-output-hk/mithril/issues/586). A first draft of the CIP is available on the [wiki](https://github.com/input-output-hk/mithril/wiki/network-cip). We will keep iterating on it this week and next week as well.

## 2022-11-04

#### Mithril session

* We have reviewed the work in progress on the Mithril explorer for issue [Provide a 'copy' button for the aggregator URL in explorer #576](https://github.com/input-output-hk/mithril/issues/576). The associated PR should be ready to merge shortly

* We have identified some problems on the `testing-preview` and `pre-release-preview` networks that were not producing snapshot for epoch `10`. Apparently some problems may exist in the fast bootstrap genesis tools/process. We are investigating the problem. In the mean time we have:
  * Reset the `testing-preview` network with fast bootstrap genesis: new certificates are produced and no epoch gap with protocol initializers/verification keys exist in the databases of the signer and aggregator nodes. We will see if the problem occurs again in the following epochs
  * Re-genesis the `pre-release-preview` network (as fast genesis is not possible anymore once new signers have registered). New certificates should be produced in the next epoch

* Following the release of Rust `1.65.0` some `clippy` warnings occurred in the CI and were blocking the process. We have paired to apply a fix for these warnings in [Update rust dependencies #583](https://github.com/input-output-hk/mithril/pull/583)

## 2022-11-03

#### Mithril session

* The first distribution of Mithril has been released [2244.0](https://github.com/input-output-hk/mithril/releases/tag/2244.0) :rocket: :tada: :muscle: 

* We have paired and merged the PR [Add Debian packaging to CI #579](https://github.com/input-output-hk/mithril/pull/579) producing the debian packages for the installation of the Linux binaries in the CI. We will adjust the documentation to make this installation the **preferred** installation type for Mithril nodes

* We have worked on the demo path of this iteration:
  1. Introduction
  1. Showcase of the new release process and of the first Mithril distribution
  1. Presentation of single signature without Merkle path
  1. Conclusion
  1. Q&A

* Showcase path of the `new release process and of the first Mithril distribution`:
```
# Demo: Bootstrap a Cardano node from a preprod Mithril snapshot with latest Client distribution

## Download binary
rm -f mithril-client
wget https://github.com/input-output-hk/mithril/releases/download/2244.0/mithril-client_0.1.0.12bb705_amd64.deb
sudo dpkg -x mithril-client_0.1.0.12bb705_amd64.deb .
sudo mv usr/bin/mithril-client ./mithril-client

## Test installation
./mithril-client
./mithril-client --version

## Get Latest Snapshot Digest
export NETWORK=preprod
export AGGREGATOR_ENDPOINT=https://aggregator.release-preprod.api.mithril.network/aggregator
export GENESIS_VERIFICATION_KEY=$(wget -q -O - https://raw.githubusercontent.com/input-output-hk/mithril/main/TEST_ONLY_genesis.vkey)

SNAPSHOT_DIGEST=$(curl -s $AGGREGATOR_ENDPOINT/snapshots | jq -r '.[0].digest')
echo $SNAPSHOT_DIGEST

## List Snapshots
./mithril-client list

## Show Latest Snapshot
./mithril-client show $SNAPSHOT_DIGEST

## Download Latest Snapshot
./mithril-client download $SNAPSHOT_DIGEST

## Restore Latest Snapshot
./mithril-client restore $SNAPSHOT_DIGEST

## Launch a Cardano Node
docker run -v $(pwd)/ipc:/ipc -v cardano-node-data:/data --mount type=bind,source="$(pwd)/data/preprod/$SNAPSHOT_DIGEST/db",target=/data/db/ -e NETWORK=preprod inputoutput/cardano-node:1.35.3-configs

## Query tip of the chain
watch -n 1 "sudo CARDANO_NODE_SOCKET_PATH=./ipc/node.socket ./cardano-cli query tip --cardano-mode --testnet-magic 1 | jq ."
```

## 2022-11-02

#### Mithril session

* We have paired on fixing the tests not working with the PR [Single signature without merkle path #484](https://github.com/input-output-hk/mithril/pull/484). The PR is now merged, and the `release-preprod` environment has been accordingly re-genesis (as the AVK format is not anymore compatible) :tada: 

* We have merged the PR [Activate new Mithril networks #577](https://github.com/input-output-hk/mithril/pull/577) that activates the new Mithril networks for each workflow of the new release process:

| Mithril Network | Workflow | 
| ------- | ------- | 
| `testing-preview` | CI | 
| `pre-release-preview` | Pre-Release | 
| `release-preprod` | Release | 

* Tomorrow we will create the first distribution release of the repository. We ave discussed about this first release and nice to have features to implement shortly in the distribution:
  * Debian package 
  * GPG signature of the binaries
  * Better handling of Docker artifacts re-tagging
  * Manual testing of Client artifacts for macOS and Windows platforms


# October 2022

## 2022-10-28

#### Mithril session

* We have worked toward releasing the new `release-preprod` environment:
  * :heavy_check_mark: Deprecate current aggregator: it will not be updated anymore when some branches are merged on main
  * :heavy_check_mark: Use [`release-preprod`](https://mithril.network/explorer/) as the new environment that is deployed when branches are merged on main (temporarily, until the new `preview` cardano testnet is re-spun)
  * :x: Merge breaking changes of mithril-core in the PR [Single signature without merkle path #484](https://github.com/input-output-hk/mithril/pull/484). A blocking issue forced us to postpone the merge until a fix is implemented.
  * :watch: Fast re-genesis the aggregator of release-preprod  (<30 min). Will be done after the #484 merge.
  * :watch: Communicate with SPOs on discord and dev blog about the new & deprecated environments. A blog post has been created and is under review in PR [New environments documentation #575](https://github.com/input-output-hk/mithril/pull/575)

* We have paired on fixing the tests of the Aggregator of the PR [Single signature without merkle path #484](https://github.com/input-output-hk/mithril/pull/484). We did not succeed, but we found out that there is probably an issue with the registration. We will keep on investigating this problem.

* We have also discussed about how we could test that the macOS and Windows Client builds are running correctly when connected to an Aggregator that runs on Linux. We think that a good option is to create manually triggered complimentary pipelines. We will try to investigate this shortly.

* Finally, we have reviewed the work in progress on the issue [Implement stores migration process #562](https://github.com/input-output-hk/mithril/issues/562)

## 2022-10-27

#### Mithril session

* We have reviewed and merged the following PRs:
  * [Package artifacts in a archive for each environment #572](https://github.com/input-output-hk/mithril/pull/572)
  * [Fix Aggregator snapshot url #573](https://github.com/input-output-hk/mithril/pull/573)
  * [Add 'devnet' video demo #564](https://github.com/input-output-hk/mithril/pull/564)

* We have discussed about the issue [Implement Release process #500](https://github.com/input-output-hk/mithril/issues/500):
  * Some fixes/optimizations will be addressed shortly on the CI pipeline
  * We will continue our efforts on deploying the new `release-preprod` environment that should be up and running by tomorrow :muscle: 

## 2022-10-26

#### Mithril session

* We have discussed about the issue [Implement stores migration process #562](https://github.com/input-output-hk/mithril/issues/562):
  * This issue is closely linked to [Move stores to relational design with SQLite #476](https://github.com/input-output-hk/mithril/issues/476). We will start working on it once #562 is completed
  * We have agreed that it would be easier to release a first version of the system that is already handling the migration steps described by sequential migration files

* We have reviewed, paired and merged the PR [Adapt ci workflow to Release Process #557](https://github.com/input-output-hk/mithril/pull/557) :tada::
  * There is small bug regarding naming of artifacs
  * We still need to have the CI append the commit sha in the versions of the cargo.toml files
  * We need to find a way to reuse docker artifacts between pipelines
  * We must make some tests on the macOS and Windows client binaries to make sure they are working properly

* The following PRs have been also merged:
  * [Fix KES key update #569](https://github.com/input-output-hk/mithril/pull/569)
  * [Configurable Aggregator snapshot bucket #570](https://github.com/input-output-hk/mithril/pull/570)

* Finally, we have decided to spin-up the `release-preprod` environment at the EOW:
  * After merge of the breaking change PR [Single signature without merkle path #484](https://github.com/input-output-hk/mithril/pull/484) or re-spin after this merge)
  * Temporarily implement it in the [CI](https://github.com/input-output-hk/mithril/actions/workflows/ci.yml) pipeline (and then moving it to the [Release](https://github.com/input-output-hk/mithril/actions/workflows/release.yml) pipeline when it is released)
  * Communicate with the SPOs on discord and dev blog:
    * Explain that the current Aggregator running on `preview` is deprecated and will be decommissioned Nov, 1st
    * Explain that they need to move their Signer nodes to `release-preprod` environment which will be the `stable` environment
    * Encourage them to also have a Signer node running on the `pre-release-preview` environment to keep participating in the testing effort

## 2022-10-25

#### Mithril session

* We have paired on fixing partially the issue [Signer registration fails with key certification mode #548](https://github.com/input-output-hk/mithril/issues/548):
  * We will merge shortly the PR [Fix KES key update #569](https://github.com/input-output-hk/mithril/pull/569)
  * Once merged, we will make sure that the certification works as expected and that some Signers (that would have been recompiled) will show a verification on a KES Period strictly greater than `0`
  * Then we will reduce the range of KES Period verification to `[current_period - start_period - 1,current_period - start_period + 1]`
  * Later the `KES Agent` of the Cardano node will take care of signing the Operational Certificate with the correctly evolved KES Secret Key

* We have discussed about the Mithril network API version and we have stated that it should be the version of the OpenAPI specification. This will be the only version given by request/response headers of the Client/Signer/Aggregator nodes. We will continue by enforcing semver compatibility and return a`HTTP 406` error for example in case of incompatible versions

* Finally, we have continued working on the issue [Implement Release process #500](https://github.com/input-output-hk/mithril/issues/500):
  * [Adapt CI workflows to work with the new release process #543](https://github.com/input-output-hk/mithril/issues/543)
  * [Setup new hosted environments for testing-preview, pre-release-preview and release-preprod) with their terraform and GitHub environments #542](https://github.com/input-output-hk/mithril/issues/542)

* As the `preview` Cardano network will be re-spin next week (November, 1st), we will:
  * Add a deployment environment `release-preprod` temporarily on the `CI` workflow 
  * Communicate with the SPOs so that they run their test Signer nodes on this new environment

## 2022-10-24

#### Mithril session

* We have prepared the new tickets of the iteration:
  * [Implement stores migration process #562](https://github.com/input-output-hk/mithril/issues/562)
  * [Implement Mithril SPO on testing/pre-release environments #563](https://github.com/input-output-hk/mithril/issues/563)

* The PR [ADR of the release process #556](https://github.com/input-output-hk/mithril/pull/556) has been reviewed and merged. The ADR is available at https://mithril.network/doc/adr/3

* We have paired on the sub issues of [Implement Release process #500](https://github.com/input-output-hk/mithril/issues/500):
  * [Adapt CI workflows to work with the new release process #543](https://github.com/input-output-hk/mithril/issues/543)
  * [Setup new hosted environments for testing-preview, pre-release-preview and release-preprod) with their terraform and GitHub environments #542](https://github.com/input-output-hk/mithril/issues/542)

* We have also paired on the issue [API version #565](https://github.com/input-output-hk/mithril/issues/565) in order to add the communication protocol version to response headers of the Aggregator

## 2022-10-21

#### Mithril session

* We have fixed the issue with `cargo sort` that was crashing the CI with PR [Cargo update sort and dependencies #558](https://github.com/input-output-hk/mithril/pull/558)

* We have also reviewed and merged the PR [Add version information #553](https://github.com/input-output-hk/mithril/pull/553)

* The issue that we have with the Signer registration (as in issue [Signer registration fails with key certification mode #548](https://github.com/input-output-hk/mithril/issues/548)) seems to be related to the fact that KES Secret Keys evolves in memory. This explains why we can verify the signature only with a `0` value for the KES Period. In order to fix the problem some solutions exist:
  * Compute the correct KES Period when doing the signature of the Mithril Verification Key (`current_period - start_period`, `current_period` given by the cardano cli and `start_period` given by the Operational Certificate). We will pair on this solution next week
  * Update the cardano cli so that it computes the signature with the in memory KES Secret Key. We expect an estimate from the Cardano node team for this feature

## 2022-10-20

#### Mithril session

* We have worked on the demo path of this iteration:
  1. Introduction
  2. Presentation of the results of the SPO certification on the hosted Aggregator
  3. Presentation of the release process updated
  4. Showcase of the CI/CD Workflows: Testing -> Pre-Release -> Release
  5. Showcase of the bootstrapping of a deployment environment on preview
  6. Conclusion
  7. Q&A

* Showcase path of the `bootstrapping of a deployment environment on preview`:
```bash
# Mithril Bootstrap Deployment Environment
# On preview network

---

# Setup demo

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
#or
git clone git@github.com:input-output-hk/mithril.git

---

# Demo: Bootstrap Deployment Environment 

## Change directory
cd mithril/mithril-infra

## Setup environment variables
DEPLOY_ENVIRONMENT=demo-preview
API_DOMAIN=api.mithril.network


## Setup terraform variables
cat > env.$DEPLOY_ENVIRONMENT.tfvars << EOF
environment_prefix                   = "demo"
environment_suffix                   = ""
cardano_network                      = "preview"
google_project                       = "mithril-test-365514"
google_region                        = "europe-west1"
google_zone                          = "europe-west1-b"
google_machine_type                  = "e2-medium"
google_service_credentials_json      = "../gcp-credentials.json"
google_application_credentials_json  = ""
mithril_api_domain                   = "$API_DOMAIN"
mithril_image_id                     = "latest"
mithril_genesis_verification_key_url = "https://raw.githubusercontent.com/input-output-hk/mithril/main/TEST_ONLY_genesis.vkey"
mithril_genesis_secret_key           = ""
mithril_signers = {
  "1" = {
    pool_id = "pool15qde6mnkc0jgycm69ua0grwxmmu0tke54h5uhml0j8ndw3kcu9x",
  },
  "2" = {
    pool_id = "pool10g0tvpyc3phkym8r6hamdulyzd6shzjldpahyvdkljl7ur2adfe",
  }
}
EOF

## Create & init terraform workspace
terraform workspace new $DEPLOY_ENVIRONMENT
terraform init

## Plan terraform deployment
terraform plan --var-file=env.$DEPLOY_ENVIRONMENT.tfvars

## Apply terraform deployment
terraform apply --var-file=env.$DEPLOY_ENVIRONMENT.tfvars

## Connect to VM and list docker containers
ssh curry@aggregator.demo-preview.$API_DOMAIN -- docker ps
ssh curry@aggregator.demo-preview.$API_DOMAIN -- tree /home/curry/data

## Query aggregator REST API
curl -sk https://aggregator.demo-preview.$API_DOMAIN/aggregator/epoch-settings | jq .
watch -n 1 "curl -sk https://aggregator.demo-preview.$API_DOMAIN/aggregator/epoch-settings | jq ."

## Destroy terraform deployment
terraform destroy --var-file=env.$DEPLOY_ENVIRONMENT.tfvars
ssh-keygen -f "/home/jp/.ssh/known_hosts" -R "aggregator.demo-preview.$API_DOMAIN"
rm -f env.$DEPLOY_ENVIRONMENT.tfvars
rm -rf .terraform
rm -rf terraform.tfstate.d
rm -f .terraform.lock.hcl
```

## 2022-10-19

#### Mithril session

* We have discussed about how we could implement a differential download system for immutable files:
  * It would allow to download a specific range of immutable files
  * Parallelization would be easy to implement for snapshot chunks download, verify and restore
  * In this setup, we would only sign the penultimate immutable file instead of the whole immutable folder
  * We would also need to add a snapshot retrieve route by immutable file number

* We have also paired on the issue [Implement Release process #500](https://github.com/input-output-hk/mithril/issues/500):
  * Conceptualizing and formalizing the case of `hotfix` for a release (added in the [ADR of the release process #556](https://github.com/input-output-hk/mithril/pull/556))
  * Implementing multi target compilation of the nodes: the Client binaries will be available for Linux, macOS and Windows and the Signer for Linux and macOS(in the PR [Adapt ci workflow to Release Process #557](https://github.com/input-output-hk/mithril/pull/557))
  * Stabilizing the deployment environments of issue [Setup new hosted environments for testing-preview, pre-release-preview and release-preprod) with their terraform and GitHub environments #542](https://github.com/input-output-hk/mithril/issues/542)

## 2022-10-18

#### Mithril session

* We have discussed and paired on the issue [Implement Release process #500](https://github.com/input-output-hk/mithril/issues/500):
  * Following our previous discussions, we have decided all the details regarding the handling of versions
  * The decisions have been gathered in a new ADR, waiting for review in the PR [ADR of the release process #556](https://github.com/input-output-hk/mithril/pull/556)
  * We have agreed on:
    * Working on a distribution release that will package all the artifacts produced for the nodes/libraries
    * Each node will have its own version
    * A communication protocol version will be introduced to handle compatibility between nodes
    * The CI will automatically append the hash of the commit for which the artifacts are being produced. This will allow a full artifacts promotion flow
    * We will try to sign the releases with GPG e.g.

* We have also talked about:
  * Issue [Setup new hosted environments for testing-preview, pre-release-preview and release-preprod) with their terraform and GitHub environments #542](https://github.com/input-output-hk/mithril/issues/542): Work is in progress, should be completed shortly with ful `terraform` environments
  * Issue [Simplify the Multi Signer in Aggregator #398](https://github.com/input-output-hk/mithril/issues/398): We will resume work on this issue shortly as there are no breaking changes planned on the multi signer currently
    
## 2022-10-17

#### Mithril session

* We had talks about issue [Get/Show current version on Mithril nodes cli / APIs #541](https://github.com/input-output-hk/mithril/issues/541). We agreed that:
  * The Client/Signer nodes should expose the version they run in the headers when requesting the Aggregator
  * The Aggregator node should expose the version it runs in a header when it is called
  * We could implement a version check system that returns an error message stating an update is required if the Aggregator version is not compatible with the Client/Signer version

* We also discussed about the issue [Implement Release process #500](https://github.com/input-output-hk/mithril/issues/500):
  * [Adapt CI workflows to work with the new release process #543](https://github.com/input-output-hk/mithril/issues/543): In progress, has been tested in a temporary repository and new workflows will be added soon
  * A first task of extracting the documentation generation in a separate workflow is in progress
  * We think that we may need to handle the documentation a bit differently than the rest of the process:
    * We need to produce new dev blog posts without releasing a new version
    * We could use the versioning feature of `docusaurus` and publish pre-release/release versions on the same website
    * This would require some manual operations on developers end
    * There are advantages and drawbacks on this approach. Well keep on improving the design of this part of the process

* We have investigated the case of a SPO which was unable to get the `Verified Signer` badge. It appears that his pool Id was spoofed by one of the Signer nodes running on the GCP platform. We have fixed and merged the PR [Fix mithril infra configuration #554](https://github.com/input-output-hk/mithril/pull/554)

* We have talked more about the release process during the team session:
  * Regarding the versions management of the versions, we have worked on several ideas:
    * We could have an hybrid version where the major+minor would be handled by the `cargo.toml` version and the patch would be handled remotely in a "directory" of all versions
    * We could also handle the full version in a remote directory
    * We could package the version in an external file dedicated to the versioning and that would be embedded in the GitHub package
    * Another idea that looks simpler is to add a patch identifier that reflects the commit id like in `-{COMMIT_SHA1}` for example
  * Regarding the documentation website:
    * There will be only one version of the website that is deployed when a merge occurs on the main branch
    * The website will support 2 versions: `current` and `next`
    * We will create a commit post release that will update the `current` and `next` versions and also the versions in the `cargo.toml` file(s)

#### Meeting with Alex Sierkov / Daedalus Turbo project

We had an introductory call today with Alex and the Mithril team. After some presentations, we went through the current state of Mithril and the short term roadmap, emphasizing our current target is to address the specific need of fast bootstrap of a full node.

Alex asked some questions about the roadmap:
- What do we think of distributing data using "alternative" to HTTP?
  > _We think this is a good idea, we made room for it in the snapshot's schema, and we did not tackle it for want of time and because it seems something that can be contributed later_
- What's the plan for deploying to mainnet and how much stake do you need?
  > _We don't know exactly yet, one idea would be to grade the signatures according to the amount of stake while we ramp up. Beside, signers are known so that's also a possible source of trust_
- How about speeding up client's  state reconstruction process through some form of indexing (eg. think SPV + Bloom filter)?
  > _That's something we explored briefly in the initial prototype phase. We want to make mithril "extensible" in the sense that SPO could sign various artifacts beside the node's db, which could make this feature possible_
- What about the use case of a node/wallet catching up on a few months of activity?
  > _Right now we "naively" sign and store full snapshots but obviously we want to chunk those for download and snapshot signing performance reasons_

We agreed on these follow-up items:
- Answer any question Alex has on the dedicated discord channel (#moria of course)
- Alex is most welcomed to attend the bi-weekly demo/Q&A session.
  > If need be we are comfortable with the idea of "Mithril Office Hours" on a weekly basis should the community feels a need for it
- @Reza will be main contact point with the team when it comes to discussing features and roadmap

## 2022-10-14

#### Mithril session

* Following the release of the experimental certified signers mode, we can now see some green badges next to the verified `PoolIds` in the certificates of the Explorer :tada:

* We have discussed about the issue [Get/Show current version on Mithril nodes cli / APIs#541](https://github.com/input-output-hk/mithril/issues/541):
  * The node will display its version when launched
  * We will add a `version` command on the CLIs that will output the running version
  * We will add headers with versions in the Signer and Client requests as well as in the Aggregator responses

* We have talked and paired on the [Adapt CI workflows to work with the new release process#543](https://github.com/input-output-hk/mithril/issues/543). We have made a PoC of the pre-release pipeline in order to test that:
  * We catch the correct triggers :heavy_check_mark:
  * We can retrieve artifacts produced in a previous/different workflow run :heavy_check_mark:
  * We can produce GitHub releases from the workflows run :heavy_check_mark:

* During our discussions, we have talked about how to handle:
  * Adding new information that are part of the signed message (as Signers will probably not all upgrade at the same time). In that case will it be possible to produce signatures in that conditions ?
  * A solution could be to type certificates depending on what information is signed and to chain only the ones that embed the next stake distribution
  * We will probably have the same issue when we upgrade protocol versions that are not backward compatible

## 2022-10-13

#### Mithril session

* We had talks and paired on the issue [Implement Release process#500](https://github.com/input-output-hk/mithril/issues/500):
  * The process of artifacts promotion required some clarifications:
    * Each commit triggers a first `CI` workflow that builds artifacts and deploys to `testing` environment
    * Each git tag triggers a second `Pre-Release` workflow that promotes artifacts to `pre-release` environment and also creates the associated GitHub release (same name, in `pre-release` status)
    * When the release candidate is validated, the `pre release` status is removed from the GitHub release and that promotes artifacts to `release` environment
  * We have tried to define a process regarding when/how to update the versions of the crates:
    * One version for the workspace and one different version for `mithril-core`
    * Just after releasing a version `0.1.2`:
      * We commit a new `0.1.3-dev` version until we are happy with a release candidate (tagged `0.1.3-rcX`)
      * When we are ready to release a candidate, we update the version to `0.1.3` and we tag it as `0.1.3` (and re test it)
      * We then release version `0.1.3` and we start all over again this process

## 2022-10-12

#### Mithril session

* Following the activation of the experimental Signer certified registration, SPOs have reported troubles with their nodes:
  * Issue [Unhelpful Log message#546](https://github.com/input-output-hk/mithril/issues/546): The error messages provided were not helpful to the users. We paired on improving them by a giving a detailed feedback on the bad request status code from the Aggregator
  * Issue [Signer registration fails with key certification mode#548](https://github.com/input-output-hk/mithril/issues/548): Signer trying to register by using the certification mode fails because the `KES Signature` can't be verified. This is still under investigation as the underlying cryptography is complex. In the mean time, we have paired and merged a temporary fix that tries all the possible `KES Period` values: the Signer are now registered. We expect them to be able to sign the snapshots in `2` epochs (rebuild of their nodes is however mandatory)

* We have noticed some warning messages in the CI jobs and have created the issue [Update workflow github actions#550](https://github.com/input-output-hk/mithril/issues/550). A first PR will be merged shortly to update a first part of the GitHub actions. We will keep an eye on the other actions to be updated as soon as updates are released

* We have also merged the PR [remove SQL migration tool #540](https://github.com/input-output-hk/mithril/pull/540) which decommission the data stores migration tools of the Aggregator and the Signer

## 2022-10-11

#### Mithril session

* The PR [New STM registration procedure #433](https://github.com/input-output-hk/mithril/pull/433) has finally been merged :rocket:. A data store upgrade has been produced as well as some explanation about the process in a [dev blog post](https://mithril.network/doc/dev-blog/2022/10/11/keys-certification-badge/). We are monitoring the GCP network and expect feedbacks from the community soon

* We have discussed and sliced the first tasks to be done on the new release process as in issue [Implement Release process #500](https://github.com/input-output-hk/mithril/issues/500):
  * [Get/Show current version on Mithril nodes cli / APIs #541](https://github.com/input-output-hk/mithril/issues/541)
  * [Adapt CI workflows to work with the new release process #543](https://github.com/input-output-hk/mithril/issues/543)
  * [Setup new hosted environments for testing-preview, pre-release-preview and release-preprod) with their terraform and GitHub environments #542](https://github.com/input-output-hk/mithril/issues/542)

* We also had talks about:
  * The optimizations of the Docker images in issue [Optimize Docker CI images #318](https://github.com/input-output-hk/mithril/issues/318):
    * We have recreated an ad hoc builder for the `devnet` images (and thus got rid of the legacy `libssl1.1` dependency)
    * We have aligned all the source images from `ubuntu:latest` to `ubuntu:22.04`
  * Serialization/Deserialization of the keys in the `entities` models:
    * We will try to implement automatic serialization/deserialization either with `serde` annotations or with a custom behavior
    * We may have to take care of log verbosity and implementation of custom display traits


## 2022-10-10

#### Team Session

* Key certification
  We need to compute the KES range -> need to pass the KES period
  * compute range for KES period from genesis parameters
* Pb: we don't know what's really useful on mainnet
  registration process requires each signer to know the key of every other signer
* write one or more CIPs for "Mithril Decentralisation"?
  * Mithril networking CIP
  * key registration process
* What about multi-pool runners? -> no need to take care of
* Signer deployment -> which deployment model?
  Mithril Deployment Model CIP? RFC?
* TODO:
  1. draft something for each "CIP" -> 2 pager (A3) respecting somewhat the structure of a CIP
  2. check with CIP process "guardians" whether or not they would fit -> Michael, Matthias
     a. if OK -> write the full thing
     b. if NOK -> turn into a GH discussion -> invite people from Community + IOG to react/comment/propose
* Use [A3 format](https://ocw.mit.edu/courses/16-660j-introduction-to-lean-six-sigma-methods-january-iap-2012/790c29aba035c8d315706a1d4415a7f5_MIT16_660JIAP12_3-4.pdf) ?
* Edinburgh:
  * JP -> presentation 15'
  * Iñigo -> support + Q/A
  * Arnaud -> test demo w/ daedalus
  * Deadline EOW Slide deck for the talk
  * Reza + Arnaud -> presentation 1-slide for CH keynote + Slide deck

#### Mithril session

* We had discussions about the `rename` attribute in `serde` annotations. It was used in almost all of the entities fields even though they had the same as the JSON version. The redundant annotations have been removed in the PR [Enhance serde annotations #538](https://github.com/input-output-hk/mithril/pull/538) that has been merged

* We have reviewed some build time analysis that have been produced in order to understand the bottleneck of the build step of the CI. We didn't find any interesting information and we think that it is maybe due some cache loading issue within the CI. We will continue our investigations

* We have reviewed the modifications done to the PR [New STM registration procedure #433](https://github.com/input-output-hk/mithril/pull/433). We are pairing on final modifications before we can merge it tomorrow

* Also, the PR [use command and parameters for the client #536](https://github.com/input-output-hk/mithril/pull/536) has been reviewed and merged

## 2022-10-07

#### Mithril session

* We have reviewed the last version of the issue [Fix CLI args precedence in Client/Signer/Aggregator #511](https://github.com/input-output-hk/mithril/issues/511). Everything is done now, except the `digest` argument that could probably be passed without being named (as this is the case until now). This will avoid current users of the client to break their implementation. The PR should be merged early next week

* Many comments have been received on the PR [New STM registration procedure #433](https://github.com/input-output-hk/mithril/pull/433). They are currently being treated and the review should be merged early next week

* Here is the schema presented yesterday during the demo that illustrates the certification process of the Mithril verification keys:
![Mithril (1)](https://user-images.githubusercontent.com/5566665/194577137-7fa3136d-ad76-480f-9c84-bc66a4af4645.jpg)

## 2022-10-06

#### Mithril session

* We have discussed about the peer review that we have made yesterday on the PR [New STM registration procedure #433](https://github.com/input-output-hk/mithril/pull/433). All the points noted during the session have been fixed. The documentation part will be added today, stating that ths feature is experimental. We will prepare a Dev Blog post in a separate review that will explain the next steps:
  * Testing of the new feature with volunteer SPOs for a transient period that allows both `Certified` and `Non Certified` SPOs for smooth transitioning
  * Improvement of the design so that it fits well with the SPO Cardano nodes architecture (Core/Relay/Firewall/Keys security)
  * Progressive deprecation of the `Non Certified` mode

* We have talked about the issue [Fix CLI args precedence in Client/Signer/Aggregator #511](https://github.com/input-output-hk/mithril/issues/511) that will be merged very shortly once some issues with the test lab are fixed

* We have also worked on the demo path of this iteration:
  1. Introduction
  2. Showcase of the `Mithril Keys Certification` on the `devnet`
  3. Presentation of the `Evolution of arguments handling in the CLI` of the nodes
  4. Conclusion
  5. Q&A

* Showcase path of the `Mithril Keys Certification`:
```
# Mithril Keys Certification
# On devnet, with evolving undeterministic verification keys, with evolving stake distribution, with full Certificate chain, with keys certification

---

# Setup demo

## Download source (if needed)
git clone https://github.com/input-output-hk/mithril.git
#or
git clone git@github.com:input-output-hk/mithril.git

## Checkout correct branch
cd mithril/
git switch mock_certification
cd mithril-client && make build && cp mithril-client ../../ && cd ..
cd ..

---

# Demo: Run devnet

## Start explorer
cd mithril/mithril-explorer
make dev &
cd ../..
google-chrome http://localhost:3000/explorer

## Change directory
cd mithril/mithril-test-lab/mithril-devnet

## Query Cardano
watch -n 1 NODES=cardano ./devnet-query.sh

## Logs Mithril
watch -n 1 NODES=mithril LINES=100 ./devnet-log.sh

## Start devnet with 5 pools
./devnet-stop.sh && NUM_POOL_NODES=5 DELEGATE_PERIOD=100 EPOCH_LENGTH=60 ./devnet-run.sh

---
# Demo: Restore a snapshot from devnet

## Prepare vars
NETWORK=devnet
AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator
GENESIS_VERIFICATION_KEY=5b33322c3235332c3138362c3230312c3137372c31312c3131372c3133352c3138372c3136372c3138312c3138382c32322c35392c3230362c3130352c3233312c3135302c3231352c33302c37382c3231322c37362c31362c3235322c3138302c37322c3133342c3133372c3234372c3136312c36385d
LATEST_DIGEST=$(curl -s ${AGGREGATOR_ENDPOINT}/snapshots | jq -r '.[0].digest')
echo $LATEST_DIGEST

## List snasphots
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT GENESIS_VERIFICATION_KEY=$GENESIS_VERIFICATION_KEY ./mithril-client list

## Show snasphot details
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT GENESIS_VERIFICATION_KEY=$GENESIS_VERIFICATION_KEY ./mithril-client show $LATEST_DIGEST

## Download snasphot
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT GENESIS_VERIFICATION_KEY=$GENESIS_VERIFICATION_KEY ./mithril-client download $LATEST_DIGEST

## Restore snasphot
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT GENESIS_VERIFICATION_KEY=$GENESIS_VERIFICATION_KEY ./mithril-client restore $LATEST_DIGEST
```

* We have also talked about:
  * The possibility to use the Mithril Signer as a process that would not be running as daemon. It could be launched by a `cron` or the Cardano node itself at regular intervals
  * With that perspective, we could piggyback on the Cardano node which would be used to broadcast (Tx/Rx) the messages and store them in a bus. The Mithril Signer would use this bus whenever it is launched

* During the demo some interesting points were addressed:
  * The `Mithril Relay` design seems to be preferred by the SPOs as it would provide more security (the `Cardano Relay` is very likely to be subject to attack attempts)
  * We need to understand the impact of using `Operational Certificates` for `Multiple Pools` and see if this is a concern (as each server would have its own `Operational Certificate`)

## 2022-10-05

#### Mithril session

* We have paired on resolving the issue that we discovered regarding `KES Period` usage in [Implement Certification of the Mithril Verification Keys in Signer/Aggregator #455](https://github.com/input-output-hk/mithril/issues/455):
  * **Simple (but not complete) solution implemented**: store the `KES Period` along with the `SignerWithStake` in the aggregator store and send it back to the Signers for them to make a valid key registration (even if the `KES Period` has expired when used)
  * **Simple solution (next steps)**: enforce the range of valid `KES Periods` valid for an `Epoch` (which should be easily computable given the current `Slot` and the genesis parameters `slotsPerKESPeriod` and `maxKESEvolution` (could be added to the Aggregator `Beacon` in the pending certificate or computed from the `Epoch` number directly on the Signer node)
  * **More difficult solution**: build the `KeyReg` at the same time on the Signers and Aggregator and store the `CloseReg` (and use it on the Signer when the time has come). This would require a broadcatst/gossip mechanism between the nodes

* We also had some discussions on the design of the Signer (with Key Certification) given the topology of the Cardano nodes run by the SPOs:
  * We could use the `Core` node to process the signature w/ KES secret key given a message through the Cardano CLI
  * Or maybe use the `Relay` node to act as a proxy to make this operation
  * Some other discussions will take place to find the best architecture in the next weeks

* We have made a thorough peer review (with the whole team) of the PR [New STM registration procedure #433](https://github.com/input-output-hk/mithril/pull/433) that should be merged before the end of the week :muscle:

#### Mithril Research/Engineering sync

* We discussed about the security that should be applied to `Mithril Secret Keys` versus the `Cardano Secret Keys`:
  * The best option is to delete the keys as soon as the associated `Certificate` is produced
  * We must keep in mind that in case of an epoch gap in the `Certificate Chain`, we may need the keys for `1` more epoch
  * The storage of the keys is also a concern (maybe they should be on the Core node)

## 2022-10-04

#### On-boarding Reza on Mithril

* Presentation of the team
* Discovery of the GitHub repository (Project, Wiki, ...)
* Discovery of the documentation website and of the Mithril Explorer
* Q&A session
* Plan next sessions in the following days/weeks

#### Mithril session

* We have discovered a problem with `cargo2junit` plugin in the CI: the `test-mithril-core` job was not able to produce tests result file and failed. It did not make the CI fail completely which was odd behavior (green in the "Actions" tab and red in the "Pull Requests" tab). We have identified that it was apparently due to stale cache version on the CI. However, a fix has been merged with the PR [Enhance Mithril networks documentation #534](https://github.com/input-output-hk/mithril/pull/534) that will avoid failure when that situation occurs

* We have also talked about the progress of the issues:
  * [Implement Certification of the Mithril Verification Keys in Signer/Aggregator #455](https://github.com/input-output-hk/mithril/issues/455):
    * Final review will be done this week and the work can be showcased during the iteration demo
    * Many discussion have taken place in the discord channel regarding the security of the certification. They have been resumed on a discussion as well: [How should we link the Mithril identity with Cardano identity #508](https://github.com/input-output-hk/mithril/discussions/508#discussioncomment-3793493)
  * [Fix CLI args precedence in Client/Signer/Aggregator#511](https://github.com/input-output-hk/mithril/issues/511): the work merged on the Aggregator can be showcased during the iteration demo and the adaptation of the Client is in progress



## 2022-10-03

#### Mithril session

* We have reviewed the issue [Fix CLI args precedence in Client/Signer/Aggregato #511](https://github.com/input-output-hk/mithril/issues/511):
  * The adaptation needs also to be done on the Client (so that the use of the `Genesis Verification Key` is mandatory only on the `restore` command)
  * The PR [make parameters precedence on signer #529](https://github.com/input-output-hk/mithril/pull/529) has been merged
  * The PR [Fix crash on startup GCP Aggregator #535](https://github.com/input-output-hk/mithril/pull/535) has been merged to fix the GCP infrastructure

* We have paired on implementing a `Verified Signer` on the Mithril Explorer for the Signers that have registered their SPO with the certification process as in [Implement Certification of the Mithril Verification Keys in Signer/Aggregator #455](https://github.com/input-output-hk/mithril/issues/455). Also the `devnet` Docker images were not working since the merge of the PR [fix SQLite deadlocks #521](https://github.com/input-output-hk/mithril/pull/521)

* We have talked about the process of Mithril Keys Certification which was challenged on the Discord channel:
  * The `Operational Certificate` does not need to be available on the Cardano chain (which means that any pool that has not produced blocks yet can register on a Mithril network)
  * The validation mechanism works this way:
    * The `Mithril Signer Verification Key` is signed by the `KES Secret Key` of the SPO
    * This signature is verified with the `KES Verification Key` stored in the `Operational Certificate`
    * The `Operational Certificate` is signed by the `Cold Secret Key`
    * This signature is verified with the `Cold Verification Key` stored in the `Operational Certificate`
    * The `PoolId` is computed as the hash of the `Cold Verification Key` stored in the `Operational Certificate`
    * This ensures that only the holder of the SPO `Cold Secret Key` is able to register its `PoolId` and `Mithril Signer Verification Key` on a Mithril network
  * We will open a GitHub discussion regarding this subject and we will as well create clear documentation for this feature

* Following our work from last week, we have continued working on the setup of the new `Release Process`, as in issue [Implement Release process #500](https://github.com/input-output-hk/mithril/issues/500):
  * :warning: The reset of the `preview` and `preprod` networks that will occur in a near future will require a new `Genesis Certificate` for the current `testing` environment
  * We agreed that the SPO that we host on the `testing` and `pre-release` environments will be in a `naive` setup at first (only one `Core` Cardano node, a `Relay` Cardano node will be added in a second time). We won't apply heavy security requirements on the keys (cold/air-gap) and we will keep things simple and maintainable with automation
  * Once a commit artifacts are deployed on the `testing-preview` and/or `pre-release-preview` environments, we will launch automated `Smoke Tests` (to be defined) that will validate the conformity of the development (by testing the available routes and their responses, and that snapshots/certificates are produced after a deployment)
  * A `pre-release` deployment will be tested on a 24-48 hours depending if it is a minor or patch update before being qualified as releasable
  * Some selected SPOs will be running some Signer nodes on the `pre-release-testing` environment and will provide with some feedback before release
  * In case of critical bug fix, the qualification phase will be drastically shortened and the main indicator that will be used will be `MTTR` (Main Time To Repair)
  * We still have to find solutions on how to manage the window release length vs the merge locks that it could create
  * We will have to refine our vision of how to manage failing deployments with dedicated process/checklists
  * We will try to release a new version every 2 weeks, even if it only embeds crates update and small fixes
  * We have decided to implement a lightweight `Monitoring` / `Alerting` / `Status Page` solution: [`uptime robot`](https://uptimerobot.com/) that will help us monitor closely failing deployments and provide status feedback

# September 2022

## 2022-09-30

#### Mithril session

* We have reviewed the PRs on the current issues:
  * [Fix CLI args precedence in Client/Signer/Aggregator #511](https://github.com/input-output-hk/mithril/issues/511): We have paired on fixing the test lab that was not working properly and we have also made some optimizations concerning the default configurations handling. The PR is now completed and will be merged very shortly
  * [Implement Certification of the Mithril Verification Keys in Signer/Aggregator#455](https://github.com/input-output-hk/mithril/issues/455): the unit tests have been adapted so that the new key certification is properly tested along with the legacy declarative version. Some optimizations are in progress and a full pair review of the PR [New STM registration procedure #433](https://github.com/input-output-hk/mithril/pull/433) will be done early next week (as well as documentation updates)

## 2022-09-29

#### Mithril session

* We have reviewed the work in progress on the issues:
  * [Fix CLI args precedence in Client/Signer/Aggregator #511](https://github.com/input-output-hk/mithril/issues/511): some re factorization of the commands and their arguments handling is in progress and should be completed shortly. This will fix a problem of having to use unnecessary arguments for some sub commands.
  * [Implement Certification of the Mithril Verification Keys in Signer/Aggregator#455](https://github.com/input-output-hk/mithril/issues/455): the adaptation of the test setups (module `test_setup` in `mithril-common`) is under development. In particular, it requires to be able to generate on the fly `Operational Certificates`, `KES Key Pairs` and `Cold Key Pairs`

## 2022-09-28

#### Mithril session

* We have talked about the issue [Fix CLI args precedence in Client/Signer/Aggregator #511](https://github.com/input-output-hk/mithril/issues/511):
  * The problem is linked to the default value of the arguments passed by `clap` that is always used (even though an overriding value has been passed by an environment var or via a configuration file)
  * Some of the arguments used to setup the nodes are thus working only if we use the clap arguments which is not very convenient/coherent (as the vast majority of the others are set with environment vars)
  * The best solution is to not use default values for configuration that can be overridden (all except `run_mode` and `verbosity_level`)
  * We will formalize this rule in a dedicated [`ADR`](https://mithril.network/doc/adr/)

* We have also made a deep review of the PR [New STM registration procedure #433](https://github.com/input-output-hk/mithril/pull/433) that is linked to issue [Implement Certification of the Mithril Verification Keys in Signer/Aggregator #455](https://github.com/input-output-hk/mithril/issues/455):
  * The development of the first phase are close to getting ready and we hope to merge it soon
  * It will not include breaking changes as the Signer and Aggregator will be able to work on hybrid modes:
    * **Declarative mode** with a non certified `PoolId` (as already running)
    * **Certified mode** with a certified `PoolId` (activated only when a Signer is associated to an `Operational Certificate` and a `KES Secret Key`
  * A second phase will involve the development of a dedicated `Mithril Certifier` that will help handling `KES Secret Key` that will not be stored on the same Cardano node (`Core`) as the `Mithril Signer` which will be running on top of the `Relay` Cardano node

## 2022-09-27

#### Mithril session

* We had discussions about the issue [Move stores to relational design with SQLite#476](https://github.com/input-output-hk/mithril/issues/476) for which we will probably proceed in multiple phases (Signer + Aggregator):
  * Use a relational data model that will be used to implement the current `Store traits`
  * Implement a data model upgrade a la [`sqitch`](https://sqitch.org/)
  * Refactor(if needed) the several `Store traits` used to access these datas
  * Create ways of aggregating the relational data (with new routes to access them). We will need to dedicate a session for this

* We talked about the next steps following the setup of our first SPO on `preview`:
  * Automate with scripts to deploy easily with `terraform` in the different environments
  * Handle pool metadata hosting on the documentation website
  * Implement the Core/Relay nodes topology
  * Work on automating the rotation of the keys
  * We will dedicate a session to these next steps

* We also discussed about the progress of the issue [Implement Certification of the Mithril Verification Keys in Signer/Aggregator#455](https://github.com/input-output-hk/mithril/issues/455) which is close to getting ready:
  * Test adaptation to do (vs hybrid mode of the Signer/Aggregator certification for a smooth transition with SPOs)
  * Updating documentation to reflect the changes
  * Write a blog post to explain the Certification activation road map (with `Mithril Certifier` to come)

## 2022-09-26

#### Mithril session

* We have paired and merged on the issue [migrate snapshot store to SQLite#518](https://github.com/input-output-hk/mithril/issues/518). The last store has been successfully migrated on the GCP hosted Aggregator :tada: However, we faced some difficulties with dynamic libraries (`libssl`) that was different between the compiled binary and the running OS which made the `migrator` binary crash. We will have to take care of these details when ramping up the new release process (issue [Implement Release process#500](https://github.com/input-output-hk/mithril/issues/500))

* We have discussed about the progress of the issue [Implement Certification of the Mithril Verification Keys in Signer/Aggregator#455](https://github.com/input-output-hk/mithril/issues/455)

* We have also paired on setting up a SPO node from scratch on the `preview` network:
  * We have followed this [guide](https://docs.cardano.org/development-guidelines/operating-a-stake-pool/creating-a-stake-pool)
  * After few attempts, we have been able to activate a pool on the `preview` network that is [pool15qde6mnkc0jgycm69ua0grwxmmu0tke54h5uhml0j8ndw3kcu9x](https://preview.cexplorer.io/pool/pool15qde6mnkc0jgycm69ua0grwxmmu0tke54h5uhml0j8ndw3kcu9x) :muscle:
  * We will keep on working on streamlining the setup of SPOs for our `testing` and `pre-release` future environments, as well as the management tasks of a SPO to use them in the long run

## 2022-09-22

#### Mithril session

* We have paired on the issue [Fix database dead locks in Aggregator#517](https://github.com/input-output-hk/mithril/issues/517). The solution that we have implemented is the following:
  * Add a minimum version of `SQLite`: `3.35+` so that we can use `DELETE...RETURNING` statements that avoid explicit use of transactions
  * Update the CI so that it embeds this minimum version of `SQLite`
  * Add a retry mechanism to fetching data (simple but efficient with fixed sleep duration and max retry limit)
  * We have merged the PR [fix SQLite deadlocks #521](https://github.com/input-output-hk/mithril/pull/521)
  * We will keep watching if the database locks keep occurring on GCP and on the CI

* We had talks about evolution of the stores that will be required by the issue [Implement Certification of the Mithril Verification Keys in Signer/Aggregator#455](https://github.com/input-output-hk/mithril/issues/455):
  * We will probably prepare a manual update script (as only the Aggregator is concerned with this upgrade)
  * We definitely need to work with a relational data model soon to handle smoothly this type of upgrade (that could also occur on the Signer)
  * This will be addressed in issue [Move stores to relational design with SQLite#476](https://github.com/input-output-hk/mithril/issues/476)

* We have also prepared a demo path for the first demo with the members of the **Mithril Pioneer Program**:
  1. Introduction
  2. Showcase of the `Genesis Certificate` on the `devnet`
  3. Presentation of the milestone of `10` SPOs signing on our `preview` network
  4. Presentation of the `Dev Blog`
  5. Showcase of the SQLite migration
  6. Presentation of the `Store Retention` feature
  7. Presentation of the upcoming `Release Process`
  8. Conclusion
  9. Q&A

* Here is the showcase path for the `Genesis Certificate` on the `devnet`:
```
# Mithril Genesis Certificate
# On devnet, with evolving undeterministic verification keys, with evolving stake distribution, with full Certificate chain, without keys certification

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
git checkout b7069fd6281f21052f90b80d149f743471c63bbe
cd mithril-client && make build && cp mithril-client ../../ && cd ..
cd ..

---

# Demo: Run devnet

## Start explorer
cd mithril/mithril-explorer
make dev &
cd ../..
google-chrome http://localhost:3000/explorer

## Change directory
cd mithril/mithril-test-lab/mithril-devnet

## Query Cardano
watch -n 1 NODES=cardano ./devnet-query.sh

## Logs Mithril
watch -n 1 NODES=mithril LINES=100 ./devnet-log.sh

## Start devnet
./devnet-stop.sh && DELEGATE_PERIOD=100 EPOCH_LENGTH=60 ./devnet-run.sh

---
# Demo: Restore a snapshot from devnet

## Prepare vars
NETWORK=devnet
AGGREGATOR_ENDPOINT=http://localhost:8080/aggregator
GENESIS_VERIFICATION_KEY=5b33322c3235332c3138362c3230312c3137372c31312c3131372c3133352c3138372c3136372c3138312c3138382c32322c35392c3230362c3130352c3233312c3135302c3231352c33302c37382c3231322c37362c31362c3235322c3138302c37322c3133342c3133372c3234372c3136312c36385d
LATEST_DIGEST=$(curl -s ${AGGREGATOR_ENDPOINT}/snapshots | jq -r '.[0].digest')
echo $LATEST_DIGEST

## List snasphots
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT GENESIS_VERIFICATION_KEY=$GENESIS_VERIFICATION_KEY ./mithril-client list

## Show snasphot details
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT GENESIS_VERIFICATION_KEY=$GENESIS_VERIFICATION_KEY ./mithril-client show $LATEST_DIGEST

## Download snasphot
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT GENESIS_VERIFICATION_KEY=$GENESIS_VERIFICATION_KEY ./mithril-client download $LATEST_DIGEST

## Restore snasphot
NETWORK=$NETWORK AGGREGATOR_ENDPOINT=$AGGREGATOR_ENDPOINT GENESIS_VERIFICATION_KEY=$GENESIS_VERIFICATION_KEY ./mithril-client restore $LATEST_DIGEST
```

## 2022-09-21

#### Mithril session

* We have paired on the issue [Fix database dead locks in Aggregator#517](https://github.com/input-output-hk/mithril/issues/517). After investigation, it appears that although we have implemented the store adapters behind `RwLock`, in some situation a database lock is possible:
  * If a transaction is opened by an adapter, the whole database is locked. Thus an attempt to make a query will result in a `Error 5: database is locked`, until the transaction is committed or rollback
  * A first issue is that in the case an error occurred during the transaction, it was never closed and resulted in a permanent lock of the database (until the service was restarted)
  * We are working on some improvements that will make the system more resilient and efficient (although it requires some modifications on the CI to make sure the version of `sqlite` is at east `3.35`)
  * We will continue working on a this issue tomorrow as it also creates some flakiness in the CI test lab runs

#### Mithril Research/Engineering sync

* We had discussions about:
  * Signer Registration (see discussion [How should we link the Mithril identity with Cardano identity #508](https://github.com/input-output-hk/mithril/discussions/508)): it can be trusted because of the Genesis Certificate, so there is no specific problem with it
  * Stake Distribution (new discussion to be setup to share these information with the community): understanding the portion of the stakes that is required to be secure, and how to possibly ramp up Mithril on the `mainnet` in multiple phases (with the implication of IOG stakes at first until we reach the required portion of all Cardano stakes)
  * Batch verification of the Certificates multi-signatures which would be provided by a batch verification function in the core library. This would involve a slightly different way of validating the Certificate Chain to take advantage of this feature

## 2022-09-20

#### Mithril session

* We had reviewed and merged the issue [Add auto pruning in stores#504](https://github.com/input-output-hk/mithril/issues/504) :tada::

* We have discovered a bug that is responsible of deadlocks on the Aggregator database and created an issue [Fix database dead locks in Aggregator#517](https://github.com/input-output-hk/mithril/issues/517)

* We have created some issues with features that we need to implement or low priority bugs we need to fix:
  * [Fix CLI args precedence in Client/Signer/Aggregator#511](https://github.com/input-output-hk/mithril/issues/511)
  * [Add export path in Client CLI#512](https://github.com/input-output-hk/mithril/issues/512)
  * [Compute Security Level in Mithril Explorer#513](https://github.com/input-output-hk/mithril/issues/513)
  * [Optimize Snapshot Digest Computation#510](https://github.com/input-output-hk/mithril/issues/510)
  * [Handle Epoch gap in Certificate Chain#514](https://github.com/input-output-hk/mithril/issues/514)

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

* We have decided to dedicate a future session to setting up a SPO pool as explained in this [guide](https://www.coincashew.com/coins/overview-ada/guide-how-to-build-a-haskell-stakepool-node) to better understand the way SPO work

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
