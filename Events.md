# Events

## Bridge Events
|Name|Signature|Occurence|
|----|---------|---------|
|CLUSTER_READY|`(cluster: BridgeClientCluster, guilds: number, members: number) => void`|When a cluster reports ready (`CLUSTER_READY` from client). Provides cluster and basic metrics|
|CLUSTER_STOPPED|`(cluster: BridgeClientCluster) => void`|When a cluster was stopped (`CLUSTER_STOPPED` from client) or the bridge clears the connection.|
|CLUSTER_SPAWNED|`(cluster: BridgeClientCluster, connection: BridgeClientConnection) => void`|When the bridge delegates a cluster to an instance (on `createCluster`).|
|CLUSTER_RECLUSTER|`(cluster: BridgeClientCluster, newConnection: BridgeClientConnection, oldConnection: BridgeClientConnection) => void`|When a cluster is moved from one instance to another (reclustering).|
|CLUSTER_HEARTBEAT_FAILED|`(cluster: BridgeClientCluster, error: unknown) => void`|On failed heartbeat response from a cluster.|
|CLIENT_CONNECTED|`(client: BridgeClientConnection) => void`|On new instance connection to the bridge.|
|CLIENT_DISCONNECTED|`(client: BridgeClientConnection, reason: string) => void`|When an instance disconnects.|
|ERROR|`(error: string) => void`|Internal errors during operations (e.g. reclustering without available target).|
|CLIENT_STOP|`(instance: BridgeClientConnection) => void`|Before an instance is stopped (from `stopInstance`).|

## Bridge `onMessage` event types
|Name|Reason|
|----|------|
|CLUSTER_SPAWNED|Bridge marks cluster as `STARTING`.|
|CLUSTER_READY|Bridge marks cluster as `CONNECTED`, sets `startedAt` and fires `CLUSTER_READY` event.|
|CLUSTER_STOPPED|Bridge removes the connection from the cluster and fires `CLUSTER_STOPPED`.|
|INSTANCE_STOP|Initiates stop procedure for the instance (`stopInstance`).|

## Bridge `onRequest` event types
|Name| Payload | Reason |
|----|---------|--------|
|REDIRECT_REQUEST_TO_GUILD|`{ guildID, data }`|Determines shard/cluster for the guild and forwards the request to the responsible cluster. Errors if cluster missing or not connected.|
|BROADCAST_EVAL|`{ data }`|Sends request to all connected instances; responses are collected and returned as a flat array.|
|SELF_CHECK| |Returns a list of cluster IDs this instance currently manages (including old ones

## Client events
|Name| Payload                                                             | Reason                                         |
|----|---------------------------------------------------------------------|------------------------------------------------|
|CLUSTER_CREATE| `{ clusterID, instanceID, totalShards, shardList, token, intents }` | Start a cluster on this instance               |
|CLUSTER_RECLUSTER|                                                                     | Inform old connection about recluster process. |
|CLUSTER_STOP| `{ id: clusterID }`                                                 | Request stop of a specific cluster.            |
|INSTANCE_STOP|                                                                     | Stopping instance                              |
|INSTANCE_STOPPED|                                                                     | Confirmation after full stop.                  |
|CLUSTER_HEARTBEAT|                                                           | Bridge requests heartbeat; expects a `HeartbeatResponse` within timeout. |

## Short example: Registering a listener
Brief explanation: Registers a listener for `CLUSTER_READY` and logs a short info.

```typescript
// TypeScript
bridge.on('CLUSTER_READY', (cluster, guilds, members) => {
    console.log(`Cluster ${cluster.clusterID} ready — guilds: ${guilds}, members: ${members}`);
});
```