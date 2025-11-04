![Galactic Logo](https://s3.galaxybot.app/media/galactic/bridgeBanner.png?v=2)

# Getting Started: Bridge
A **Bridge** serves as the head for a set of Galatic [Managed Instances](https://github.com/GalaxyBotTeam/galactic.ts/wiki/Managed-Instance). It distributes the clusters across the instances and restarts them as needed or redistributes them across the instances.

It starts an IPC server, through which the instances connect.
***

## 1. Start the Bridge Server

```ts filename="bridge.ts"
import {Bridge} from "galactic.ts";

const bridge = new Bridge(
    3000, // Port to run the bridge on
    "MTM1ODUzMTk2MTQ3MT...", // Your bot token
    ["Guilds"], // Intents to use
    2, // Shards per cluster
    2 // Total of clusters
);

bridge.start(); // Start the bridge
```

## 2. Listen to Events (optional)

The bridge outputs various events, which could be used for log outputs, for example.

```ts filename="bridge.ts"
this.bridge.on("EVENT_NAME", (...) => {
    console.log(...)
})
```

## 3. Send Message to Cluster (optional)

```ts filename="bridge.ts"
const shardID = 1; // Shard ID to find the cluster for
const cluster = bridge.getBridge().getClusters().find(cluster => {
    return cluster.shardList.includes(shardID);
});

// Send message to the connection of the cluster
return cluster.connection.eventManager.request({
    type: 'REDIRECT_REQUEST_TO_GUILD', // Event that has to be set
    clusterID: cluster.clusterID, // Cluster ID
    guildID: guildID, // Guild ID to redirect the request to
    data: {
        exampleKey: 'exampleValue' // Data to send
    }
}, 10000) // Timeout after 10 seconds
```

***
# Events

| Name | Signature | Occurance                                                                     |
|------|-----------|-------------------------------------------------------------------------------|
|CLUSTER_READY |`(cluster: BridgeClientCluster, guilds: number, members: number) => void`| When a cluster reports ready, with the number of guilds and members it is in. |
|CLUSTER_STOPPED|`(cluster: BridgeClientCluster) => void`| When a cluster stops.                                                         |
|CLUSTER_SPAWNED|`(cluster: BridgeClientCluster, connection: BridgeClientConnection) => void`| When a cluster is spawned.                                                    |
|CLUSTER_RECLUSTER|`(cluster: BridgeClientCluster, newConnection: BridgeClientConnection, oldConnection: BridgeClientConnection) => void`| When a cluster is moved to a new instance.                                    |
|CLUSTER_HEARTBEAT_FAILED|`(cluster: BridgeClientCluster, error: unknown) => void` | On failed heartbeat response from a cluster.                                  |
|CLIENT_CONNECTED|`(client: BridgeClientConnection) => void`| On new instance connection to the bridge.                                     |
|CLIENT_DISCONNECTED|`(client: BridgeClientConnection, reason: string) => void`|When an instance disconnects.|
|ERROR|`(error: string) => void`|Internal errors during operations (e.g. reclustering without available target).|
|CLIENT_STOP|`(instance: BridgeClientConnection) => void`|Before an instance is stopped.|