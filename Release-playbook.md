Rough notes for releasing programming model related Hyperledger Fabric projects

Need to think about/open Jira issues for:

- document release process in each repo
  - chaincode go/java/node
  - client sdk go(?)/java/node
  - others?
- decide when to release, e.g. should the trigger be
  - a regular release schedule (assuming there is something to release)
  - only to stay in sync with core Fabric
  - based on the number/severity of commits since the last release
- vulnerability scans for each repo, i.e.
  - required before each release
  - could trigger a release

## Previous releases

Jiras for previous releases for some background

- [Version 2.1 Chaincode Node Patch Release](https://jira.hyperledger.org/browse/FABCN-402)
- [Release 2.1 Chaincode Java Patch](https://jira.hyperledger.org/browse/FABCJ-286)

