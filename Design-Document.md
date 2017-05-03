## XXX DHT; v0

This is an oversimplified version of kad/mainline DHTs.

For at least the v0 of our DHT we only care about storing and retrieving information about other DHT clients/servers; which we will call Peers.

Mainline separates Nodes from Peers as one is the DHT client/server and the other is a BitTorrent provider.  
We do not care about anything more than the DHT clients/servers for now, so this should simplify things a bit.

*@geoah: Kademlia mentions both nodes and peers without ever defining them properly, so my assumption on their differences might be wrong.*

### Terminology

* `Peer` - A participating client/server in the DHT network.
* `Routing table` - The routing table keeps a list of known GOOD peers. A peer is considered good if it's been able to respond to one of our queries within the last 15 minutes. A peer is also good if it has queried us within the last 15 minutes. After 15 minutes of inactivity, the peer becomes questionable. If a peer fails to respond several queries in a row it becomes bad, and it's out of the routing table.
* `Persistent` - A peer that is not being counted towards the bucket size. It will never be removed from the routing table even it it becomes bigger than k.

### Protocol

* `PING` - Verify that a peer is still alive.
* `GET_PEER` - The recipient of the request will return the k peers in his own buckets that are the closest ones to the requested ID.

Each message includes a random value from the initiator. This ensures that when the response is received it corresponds to the request previously sent.

Both Kademlia and Mailine use RPCs for this, but we should be able to use send-and-forget messages as we don't care about getting responses synchronously.

### Data structures

This is the minimum requirements for v0:

* `Peer`
  * `ID` - Unique identifier for the Peer.
  * `Addresses` - Should provide one or more addresses by which to contact the peer.

# Current state of things

## Kademlia DHT

### Terminology

* `Node` - A participating client/server in the DHT network.
* `Pair`/`KV` - DHTs store data in the form of key-value pairs. The key is an identifier to find the value on the Kademlia network and the value is the actual data that needs to be stored on the DHT.
* `Lookup` - Lookup is the procedure to find a value for a given key.

### Protocol

* `PING` - Verify that a node is still alive.
* `STORE` - Store a (key, value) pair in one node.
* `FIND_NODE` - The recipient of the request will return the k nodes in his own buckets that are the closest ones to the requested key.
* `FIND_VALUE` - Same as `FIND_NODE`, but if the recipient of the request has the requested key in its store, it will return the corresponding value.

Each RPC message includes a random value from the initiator. This ensures that when the response is received it corresponds to the request previously sent.

### XOR Metric & Distance Calculation

Each node has a 160-bit Node ID and the key of every data are also 160-bit identifiers. In order to decide which node a KV pair should be stored at, given two 160-bit identifiers, x and y, we define the distance between them as their bitwise exclusive or (XOR) interpreted as an integer d(x, y) = x XOR y. For example, the distance between 0011 and 1001 would be: 0011 XOR 1001 = 1010. 1010 is 10 when interpreted as an integer therefore the distance between these nodes is 10.

Kademlia uses 160-bit identifiers (most likely SHA1), we could explore the possibility of moving to some form of multihash at some point if we decide that this DHT does not have to be compatible with Kad.

## Mainline DHT

### Terminology

* `Peer` - A client/server listening on a TCP port that implements the BitTorrent protocol.
* `Node` - A client/server listening on a UDP port implementing the DHT protocol.
* The DHT is composed of nodes, and stores the location of peers.
* `Routing table` - The routing table keeps a list of known GOOD nodes. A node is considered good if it's been able to respond to one of our queries within the last 15 minutes. A node is also good if it has queried us within the last 15 minutes. After 15 minutes of inactivity, the node becomes questionable. If a node fails to respond several queries in a row it becomes bad, and it's out of the routing table.

### Protocol

* `PING` - Verify that a node is still alive.
* `FIND_NODE` - The recipient of the request will return the k nodes in his own buckets that are the closest ones to the requested key.
* `GET_PEERS` - Given a torrent's infohash, find the associated peers. Remember `Node` != `Peer`.
* `ANNOUNCE_PEER` - If you have the torrent and you're about to join the swarm.
* `PUT` - Part of the DHT Storage Extention: allows storing arbitrary key-value pairs; similar to `ANNOUNCE_PEER`.
* `GET` - Part of the DHT Storage Extention: allows retrieving arbitrary key-value pairs; similar to `GET_PEERS`.

Each RPC message includes a random value from the initiator. This ensures that when the response is received it corresponds to the request previously sent.

# Literature

* [Kademlia: A Peer-to-peer Information System Based on the XOR Metric](https://pdos.csail.mit.edu/~petar/papers/maymounkov-kademlia-lncs.pdf)
* [Chord: A Scalable Peer-to-peer Lookup Protocol for Internet Applications](https://pdos.csail.mit.edu/papers/ton:chord/paper-ton.pdf)
* [Pastry: Scalable, distributed object location and routing for large-scale peer-to-peer systems](https://www.cs.rice.edu/~druschel/publications/Pastry.pdf)
* [Tapestry: A resilient global-scale overlay for service deployment](http://cs.brown.edu/courses/cs138/s12/doc/papers/tapestry_jsac03.pdf)
* [BEP-5: DHT Protocol](http://www.bittorrent.org/beps/bep_0005.html)
* [Kademlia Xlaticce Specification](http://xlattice.sourceforge.net/components/protocol/kademlia/specs.html)
* [A Common Protocol for Implementing Various DHT Algorithms](https://mice.cs.columbia.edu/getTechreport.php?techreportID=425&format=pdf&)
* [Coral: Sloppy hashing and self-organizing clusters](http://iptps03.cs.berkeley.edu/final-papers/coral.pdf)
* [Improving Lookup Performance over a Widely-Deployed DHT](https://www.cs.uoregon.edu/Reports/TR-2005-005.pdf)
* [ReDS: A Framework for Reputation-Enhanced DHTs](https://www.cs.indiana.edu/~kapadia/papers/reds-tpds-preprint-2013.pdf)
* [A Kademlia-based DHT for Resource Lookup in P2PSIP](https://tools.ietf.org/html/draft-cirani-p2psip-dsip-dhtkademlia-00)
