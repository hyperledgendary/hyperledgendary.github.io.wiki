See [Service Discovery CLI](https://hyperledger-fabric.readthedocs.io/en/release-2.0/discovery-cli.html) for more info.

Configure for test network org1 user1

```
discover --configFile=discover.yaml --peerTLSCA ~/fabric-samples/test-network/organizations/peerOrganizations/org1.example.com/users/User1@org1.example.com/tls/ca.crt --userKey ~/fabric-samples/test-network/organizations/peerOrganizations/org1.example.com/users/User1@org1.example.com/msp/keystore/priv_sk --userCert ~/fabric-samples/test-network/organizations/peerOrganizations/org1.example.com/users/User1@org1.example.com/msp/signcerts/User1@org1.example.com-cert.pem --MSP Org1MSP saveConfig
```

Show peers in the default test network channel

```
discover --configFile discover.yaml peers --channel mychannel --server localhost:7051
```

Show the test network config

```
discover --configFile discover.yaml config --channel mychannel --server localhost:7051
```

Get the first order

```
discover --configFile discover.yaml config --channel mychannel --server localhost:7051 | jq -r '.orderers[.orderers | keys | .[0]].endpoint[0] | "\(.host):\(.port)"'
```

Extract TLS certificate of first orderer

```
discover --configFile discover.yaml config --channel mychannel --server localhost:7051 | jq -r '.msps[.orderers | keys | .[0]].root_certs[0]' | base64 --decode
```

Display details of TLS certificate of first orderer

```
discover --configFile discover.yaml config --channel mychannel --server localhost:7051 | jq -r '.msps[.orderers | keys | .[0]].root_certs[0]' | base64 --decode | openssl x509 -text -noout
```

## Getting initial config (tbc)

Get peer TLS CA cert from connection profile

```
cat connection.json | jq -r '.peers[.organizations[.client.organization].peers[0]].tlsCACerts.pem'
```