The `peer` command requires a few environment variables to work: i.e. _CORE_PEER_MSPCONFIGPATH_, _CORE_PEER_ADDRESS_, _CORE_PEER_LOCALMSPID_, _CORE_PEER_TLS_ROOTCERT_FILE_.

Unfortunately these don't seem to be documented in the peer command reference, although they do get a mention in the [Building Your First Network](https://hyperledger-fabric.readthedocs.io/en/release-1.4/build_network.html?highlight=CORE_PEER_MSPCONFIGPATH) tutorial, and the [Using the Fabric test network](https://hyperledger-fabric.readthedocs.io/en/master/test_network.html) documentation. They also appear in the basic network [docker-compose.yml](https://github.com/hyperledger/fabric-samples/blob/release-1.4/basic-network/docker-compose.yml#L105) file.

In the [fabric-devenv](https://github.com/hyperledgendary/fabric-devenv) Vagrant environment, prefixing `peer` commands with the following should work:

```
CORE_PEER_ADDRESS=0.0.0.0:7051 \
CORE_PEER_LOCALMSPID=Org1MSP \
CORE_PEER_MSPCONFIGPATH=/home/vagrant/test-network/crypto-config/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp \
peer ...
```