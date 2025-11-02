# Bridge Events

Short description  
This page documents all events, messages and requests the Bridge processes or emits. Event names and messages are shown in code spans.

## Emitted Events (BridgeEventListeners)
- `CLUSTER_READY`  
  Signature: `(cluster: BridgeClientCluster, guilds: number, members: number) => void`  
  When: When a cluster reports ready (`CLUSTER_READY` from client). Provides cluster and basic metrics.

- `CLUSTER_STOPPED`  
  Signature: `(cluster: BridgeClientCluster) => void`  
  When: When a cluster was stopped (`CLUSTER_STOPPED` from client) or the bridge clears the connection.

- `CLUSTER_SPAWNED`  
  Signature: `(cluster: BridgeClientCluster, connection: BridgeClientConnection) => void`  
  When: When the bridge delegates a cluster to an instance (on `createCluster`).

- `CLUSTER_RECLUSTER`  
  Signature: `(cluster: BridgeClientCluster, newConnection: BridgeClientConnection, oldConnection: BridgeClientConnection) => void`  
  When: When a cluster is moved from one instance to another (reclustering).

- `CLUSTER_HEARTBEAT_FAILED`  
  Signature: `(cluster: BridgeClientCluster, error: unknown) => void`  
  When: On failed heartbeat response from a cluster.

- `CLIENT_CONNECTED`  
  Signature: `(client: BridgeClientConnection) => void`  
  When: On new instance connection to the bridge.

- `CLIENT_DISCONNECTED`  
  Signature: `(client: BridgeClientConnection, reason: string) => void`  
  When: When an instance disconnects.

- `ERROR`  
  Signature: `(error: string) => void`  
  When: Internal errors during operations (e.g. reclustering without available target).

- `CLIENT_STOP`  
  Signature: `(instance: BridgeClientConnection) => void`  
  When: Before an instance is stopped (from `stopInstance`).

## Incoming Messages (from clients, via `onMessage`)
- `CLUSTER_SPAWNED`  
  Effect: Bridge marks cluster as `STARTING`.

- `CLUSTER_READY`  
  Effect: Bridge marks cluster as `CONNECTED`, sets `startedAt` and fires `CLUSTER_READY` event.

- `CLUSTER_STOPPED`  
  Effect: Bridge removes the connection from the cluster and fires `CLUSTER_STOPPED`.

- `INSTANCE_STOP`  
  Effect: Initiates stop procedure for the instance (`stopInstance`).

## Incoming Requests (from clients, via `onRequest`)
- `REDIRECT_REQUEST_TO_GUILD`  
  Payload: `{ guildID, data }`  
  Effect: Determines shard/cluster for the guild and forwards the request to the responsible cluster. Errors if cluster missing or not connected.

- `BROADCAST_EVAL`  
  Payload: `{ data }`  
  Effect: Sends request to all connected instances; responses are collected and returned as a flat array.

- `SELF_CHECK`  
  Effect: Returns a list of cluster IDs this instance currently manages (including old ones).

## Outgoing Commands (from Bridge to clients)
- `CLUSTER_CREATE`  
  Payload: `{ clusterID, instanceID, totalShards, shardList, token, intents }`  
  Purpose: Start a cluster on an instance.

- `CLUSTER_RECLUSTER`  
  Purpose: Inform old connection about recluster process.

- `CLUSTER_STOP`  
  Payload: `{ id: clusterID }`  
  Purpose: Request stop of a specific cluster.

- `INSTANCE_STOP` / `INSTANCE_STOPPED`  
  Purpose: Stop instance; confirmation after full stop.

- `CLUSTER_HEARTBEAT` (Request)  
  Purpose: Bridge requests heartbeat; expects a `HeartbeatResponse` within timeout.

## Short example: Registering a listener
Brief explanation: Registers a listener for `CLUSTER_READY` and logs a short info.

```typescript
// TypeScript
bridge.on('CLUSTER_READY', (cluster, guilds, members) => {
    console.log(`Cluster ${cluster.clusterID} ready — guilds: ${guilds}, members: ${members}`);
});
```