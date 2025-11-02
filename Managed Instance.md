![Galactic Logo](https://s3.galaxybot.app/media/galactic/bridgeBanner.png?v=2)

# Getting Started: Managed Instance

A **Managed Instance** lets you run galactic clusters on separate machines or containers, all coordinated centrally by a galactic Bridge. This setup is ideal for scaling your Discord bot horizontally across multiple servers, VPS, or cloud environments.

Unlike a standalone instance, the managed instance does not launch clusters directly. Instead, it connects to a galactic Bridge server, which centrally manages the assignment of shards and clusters. Each managed instance acts as a "worker", following the Bridge's instructions for what shards and clusters to run.

When multiple managed instances connect to the same Bridge, the Bridge automatically balances the workload—running your bot in a distributed and resilient way.

***

## 1. Start the Bridge Server

The Bridge handles all cluster and shard assignments, serving as the central coordination point.

```ts filename="bridge.ts"
import {Bridge} from "galactic.ts";

const bridge = new Bridge(3000, process.env.TEST_BOT_TOKEN!, [
    "Guilds"
], 2, 2);

bridge.start();
```

***

## 2. Connect a Managed Instance

Use the ManagedInstance class to connect a machine to your Bridge. This process can be repeated on any number of hosts.

```ts filename="index.ts"
import {ManagedInstance} from "galactic.ts";

// Connects this instance to the bridge on localhost:3000
const machine = new ManagedInstance(
    `${__dirname}/bot.js`,
    'localhost',
    3000,
    1,
    { key: "value" },
    [],
    false
);

machine.start();
```

- The instance contacts the bridge, receives cluster assignments, and launches clusters based on the bridge's instructions.

***

## 3. Implement Your Bot Logic

The bot logic is the same as for the standalone setup. Integrate `Cluster` into your extended Discord.js client as demonstrated below.

```ts filename="bot.ts"
import {Cluster} from "galactic.ts";
import {Client, ClientOptions} from "discord.js";

// Extend the Discord Client to include a reference to its Cluster
export class ExtendedClient extends Client {
    cluster: Cluster<ExtendedClient>;

    constructor(options: ClientOptions, cluster: Cluster<ExtendedClient>) {
        super(options);
        this.cluster = cluster;
    }
}

// Initialize the Cluster
const cluster = Cluster.initial<ExtendedClient>();

const client = new ExtendedClient({
    shards: cluster.shardList,
    shardCount: cluster.totalShards,
    intents: cluster.intents,
}, cluster);

cluster.client = client;

client.login(cluster.token);
```

***

## Summary

- The Bridge centrally manages all sharding and clustering decisions.
- Each managed instance listens for assignments and can run on different hosts, VMs, or containers.
- With multiple managed instances, galactic automatically distributes your bot’s workload—maximizing scalability and resilience.

***