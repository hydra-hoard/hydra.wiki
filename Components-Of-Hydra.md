The Hydra Software will consist of the following components

Hydra will be based on the concept of nodes. The entire network of Hydra nodes will form the Hydra network.

### Hydra Node

Each Hydra Node will keep a hash table that keeps _track_ of all the hydra nodes __nearest__ to itself. This shall be implemented using the popular BitTorrent Distributed Hash Table algorithm called __Kademlia__.

This Hydra Node will have the following capabilities.

#### Server and Client

To enable Hydra to be truly decentralised , each node should be able to support being both a _server_ and a _client_. The networking for this will be handled using the combination of __GRPC__ and __Protobuf__. This enables us to transfer data very efficiently via _HTTP/2.0_.

#### DHT
The distributed hash table on each node will be an __in memory__ ,  __persistent__ data store ala _Redis_. This data store will support automatic recovery via a transaction log and periodic snapshotting . We shall strive for 99.999% availability.


