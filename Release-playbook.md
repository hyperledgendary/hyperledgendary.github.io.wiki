Rough notes for releasing programming model related Hyperledger Fabric projects

Need to think about/open Jira issues for:

- document release process in each repo (see below)
  - [x] https://jira.hyperledger.org/browse/FABCJ-290
  - [x] https://jira.hyperledger.org/browse/FABCN-422
  - [x] https://jira.hyperledger.org/browse/FABN-1591
  - [ ] https://jira.hyperledger.org/browse/FABJ-522
  - [x] https://jira.hyperledger.org/browse/FABCAG-30
  - [ ] https://jira.hyperledger.org/browse/FGJ-88
  - others? (chaincode/sdk Go?)
- decide when to release, e.g. should the trigger be
  - a regular release schedule (assuming there is something to release)
  - only to stay in sync with core Fabric
  - based on the number/severity of commits since the last release
  - do we prefer to checkpoint at the end of each sprint to see if we do or don’t want to push out a release? (Mark)
- vulnerability scans for each repo, i.e.
  - required before each release
  - could trigger a release
- Making improvements to release process
  - automating post-release version bumps
  - removing other manual steps?

Create a `RELEASING.md` file in each repo? i.e. similar to `CONTRIBUTORS.md` and `CONTRIBUTING.md` convention. Update `CONTRIBUTING.md` to explain branching model and link to the releasing guide.

## Existing documentation

- [Fabric-Chaincode-Java Release Playbook](https://dev.azure.com/Hyperledger/Fabric-Chaincode-Java/_wiki/wikis/Fabric-Chaincode-Java.wiki/1/Fabric-Chaincode-Java-Release-Playbook)
- [Fabric-Chaincode-Node Release Process](https://dev.azure.com/Hyperledger/Fabric-Chaincode-Node/_wiki/wikis/Fabric-Chaincode-Node.wiki/2/Release-Process)
- [Java SDK Release Process Document](https://github.com/hyperledger/fabric-sdk-java/blob/master/docs/java_sdk_release.md)
- [Node SDK Release Process Document](https://github.com/hyperledger/fabric-sdk-node/blob/master/docs/node_sdk_release.md)

## Previous releases

Jiras for previous releases for some background

- Chaincode/Contract go?
- Chaincode node
  - [Release v2.0.0 chaincode-node](https://jira.hyperledger.org/browse/FABCN-377)
  - [Release v2.1.0](https://jira.hyperledger.org/browse/FABCN-391)
  - [Version 2.1 Chaincode Node Patch Release](https://jira.hyperledger.org/browse/FABCN-402)
- Chaincode java
  - [Release v2.0.0 chaincode-java](https://jira.hyperledger.org/browse/FABCJ-273)
  - [Release 2.1 Chaincode Java Patch](https://jira.hyperledger.org/browse/FABCJ-286)
- Client SDK go?
- Client SDK node
  - [Release v2.2.x Node SDK](https://jira.hyperledger.org/browse/FABN-1677)
  - [Release v1.4.x Node SDK](https://jira.hyperledger.org/browse/FABN-1682)
- Client SDK java
  - [Release v2.2.x Java SDK PR](https://github.com/hyperledger/fabric-sdk-java/commit/0e455ec4b5489edf3f0d42dc80c5058a793c161b)
  - [Release v1.4.x Java SDK PR](https://github.com/hyperledger/fabric-sdk-java/commit/315a154b1b5929bc1e468bd35aed2074918a615d)

## Example release documentation

- [Leaflet](https://github.com/Leaflet/Leaflet/blob/master/RELEASE.md)
- [U.S. Web Design System](https://github.com/uswds/uswds/wiki/Release-process)

## Links

Other resources which might be useful:

- [keep a changelog](https://keepachangelog.com/en/1.0.0/)
  - Don’t let your friends dump git logs into changelogs
