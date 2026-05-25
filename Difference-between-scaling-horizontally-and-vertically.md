# Difference Between Scaling Horizontally and Vertically

<div align="center">

[![Citations](https://img.shields.io/badge/Academic_Citations-4-blue?style=for-the-badge&logo=google-scholar&logoColor=white)](#-academic--community-citations)
[![Cited In](https://img.shields.io/badge/Cited_In-Q1_Journal_·_3_Theses-purple?style=for-the-badge&logo=academia&logoColor=white)](#-academic--community-citations)

*This wiki page has been cited in **4 academic papers and community publications** across 3 continents — including a Q1 journal (Future Generation Computer Systems).*

</div>

---

## 📖 Overview

> **Horizontal scaling** means you scale by adding more machines into your pool of resources, whereas **Vertical scaling** means you scale by adding more power (CPU, RAM) to an existing machine.

An easy way to remember this: think of a machine on a server rack — we add more machines across the **horizontal** direction and add more resources to a machine in the **vertical** direction.

```mermaid
graph LR
    subgraph Vertical Scaling
        direction TB
        V1[Server] -->|Add CPU/RAM/Disk| V2[🖥️ Bigger Server]
    end

    subgraph Horizontal Scaling
        direction LR
        H1[Server 1] --- H2[Server 2] --- H3[Server 3] --- H4[Server N]
    end

    style V2 fill:#4ecdc4,stroke:#333
    style H1 fill:#ff6b6b,stroke:#333
    style H2 fill:#ff6b6b,stroke:#333
    style H3 fill:#ff6b6b,stroke:#333
    style H4 fill:#ff6b6b,stroke:#333
```

---

## ↔️ Horizontal Scaling (Scale-Out)

**Horizontal Scaling** — also referred to as **"scale-out"** — is the addition of more machines or setting up a cluster / distributed environment for your software system.

This usually requires a **load-balancer** program which is a middleware component in the standard 3-tier client-server architectural model.

### Load Balancer Architecture

```mermaid
graph TD
    Client[👤 Client Application] --> LB[⚖️ Load Balancer]
    LB --> S1[🖥️ Server 1]
    LB --> S2[🖥️ Server 2]
    LB --> S3[🖥️ Server 3]
    LB --> SN[🖥️ Server N]

    LB -.->|Health Check| S1
    LB -.->|Health Check| S2
    LB -.->|Health Check| S3
    LB -.->|Health Check| SN

    style LB fill:#ffeaa7,stroke:#333,stroke-width:2px
    style Client fill:#74b9ff,stroke:#333
    style S1 fill:#55efc4,stroke:#333
    style S2 fill:#55efc4,stroke:#333
    style S3 fill:#55efc4,stroke:#333
    style SN fill:#55efc4,stroke:#333
```

### Load Balancer Responsibilities

The Load Balancer is responsible for:

1. **Request Distribution** — distributing user requests (load) among the various back-end systems/machines/nodes in the cluster
2. **Health Checking** — using "ping-echo" protocol or heartbeat messages to ensure servers are up and running
3. **State Management** — maintaining state of each machine (how many requests being served, which machine is idle, which is overloaded)
4. **Network Optimization** — considering network overhead and choosing the server in the nearest data-center

### Request-Response Patterns

```mermaid
graph LR
    subgraph Pattern 1: LB as Intermediary
        C1[Client] -->|Request| LB1[Load Balancer]
        LB1 -->|Forward| S1A[Server]
        S1A -->|Response| LB1
        LB1 -->|Response| C1
    end

    subgraph Pattern 2: Direct Server Response
        C2[Client] -->|Request| LB2[Load Balancer]
        LB2 -->|Forward| S2A[Server]
        S2A -->|Direct Response| C2
    end

    style LB1 fill:#ffeaa7,stroke:#333
    style LB2 fill:#ffeaa7,stroke:#333
    style S1A fill:#55efc4,stroke:#333
    style S2A fill:#55efc4,stroke:#333
```

| Pattern | Description | Trade-off |
|---------|-------------|-----------|
| **LB as Intermediary** | All responses flow back through the load balancer | Simpler client logic, LB can be bottleneck |
| **Direct Server Response** | Server bypasses LB and responds directly to client | Lower latency, more complex networking |

### Critical Design Questions for Scale-Out

Setting up a cluster and load-balancer does **not** complete a scale-out architecture. Critical questions remain:

```mermaid
mindmap
  root((Scale-Out<br/>Design Questions))
    Performance
      Throughput
      Response Time
      Latency
    Availability
      Fault Tolerance
      Redundancy
      Failover
    Reliability
      Correctness
      Data Integrity
      Determinism
    Scalability
      Short-term Goals
      Long-term Growth
      Quantifiable Measures
    Consistency
      Strong vs Eventual
      CAP Theorem
      Clock Sync
```

#### 🎯 Performance
- What performance characteristics do we care about?
- Is it **overall system throughput** (maximum requests in any given time)?
- Or is it **response time** (send back response as fast as possible)?
- Both are related but require different optimization strategies.

#### 🛡️ Availability & Fault Tolerance
- Is the system fault-tolerant? What is the degree of it?
- What happens when one or more nodes go down — permanently or temporarily?

#### ✅ Reliability & Correctness
- Does the design impact correctness?
- **100% correctness is an implicit goal of any system.**

#### 📈 Scalability
- Are we meeting short-term goals but what happens long-term?
- All requirements should have **quantifiable measures** associated with them.

### Distributed Systems Design Decisions

> Whether or not the back-end nodes communicate with each other, these questions must be answered:

#### Data Consistency Models

```mermaid
graph TD
    subgraph Strong Consistency
        W1[Write to Node A] --> R1[All nodes immediately reflect write]
        R1 --> C1[✅ Read from ANY node = latest value]
    end

    subgraph Eventual Consistency
        W2[Write to Node A] --> P2[Propagation in progress...]
        P2 --> R2[Nodes converge over time]
        R2 --> C2[⏳ Read may return stale value temporarily]
    end

    style C1 fill:#55efc4,stroke:#333
    style C2 fill:#ffeaa7,stroke:#333
```

| Consistency Model | Description | Use Case |
|-------------------|-------------|----------|
| **Strong Consistency** | At any point in time, data across all nodes is consistent | Banking, inventory |
| **Eventual Consistency** | At some later point, data across all nodes will converge | Social media, DNS |

#### Key Challenges

- **Total-order of operations** — How do we achieve ordering across all nodes?
- **Clock synchronization** — Do we have a global clock? How do we handle local clock drift?
- **Stale data detection** — A machine with an out-of-order clock might join the cluster, causing us to ignore latest data
- **Network partitions** — How do we differentiate between a node being down vs. the network being down?

#### Cluster Topologies

```mermaid
graph TD
    subgraph Replica Cluster
        RA[Node A<br/>Full Data] <-->|Replicate| RB[Node B<br/>Full Data]
        RB <-->|Replicate| RC[Node C<br/>Full Data]
        RC <-->|Replicate| RD[Node D<br/>Full Data]
    end

    subgraph Sharded Cluster
        SA[Shard 1<br/>Data: A-H] ---|No replication| SB[Shard 2<br/>Data: I-P]
        SB ---|No replication| SC[Shard 3<br/>Data: Q-Z]
    end

    style RA fill:#74b9ff,stroke:#333
    style RB fill:#74b9ff,stroke:#333
    style RC fill:#74b9ff,stroke:#333
    style RD fill:#74b9ff,stroke:#333
    style SA fill:#ff7675,stroke:#333
    style SB fill:#fdcb6e,stroke:#333
    style SC fill:#55efc4,stroke:#333
```

**Replication Factor** — In a replica cluster, what is the replication factor and how do we decide it?

**Sharding Strategy** — In a sharded cluster, each shard takes care of a particular partition of data. Data across shards is not replicated, but each shard can adopt replication strategy within itself.

---

## ↕️ Vertical Scaling (Scale-Up)

**Vertical Scaling** — also referred to as **"scale-up"** — is an attempt to increase the capacity of a single machine:

```mermaid
graph BT
    Base[🖥️ Base Server] -->|+CPU| L1[⚡ More Processing Power]
    L1 -->|+RAM| L2[🧠 More Memory]
    L2 -->|+Storage| L3[💾 Faster/Larger Disks]
    L3 -->|+Network| L4[🌐 Higher Bandwidth]

    style Base fill:#dfe6e9,stroke:#333
    style L1 fill:#74b9ff,stroke:#333
    style L2 fill:#55efc4,stroke:#333
    style L3 fill:#ffeaa7,stroke:#333
    style L4 fill:#ff7675,stroke:#333
```

| Resource | Scale-Up Action |
|----------|----------------|
| 🖥️ CPU | Add more processing cores / faster processors |
| 💾 RAM | Add more memory |
| 💿 Storage | Add faster/larger disks (SSD, NVMe) |
| 🌐 Network | Upgrade network interface cards |

---

## ⚖️ Summary: Horizontal vs Vertical

```mermaid
graph LR
    subgraph Horizontal Scale-Out
        direction TB
        HW1[Commodity<br/>Hardware] --> HC[High<br/>Complexity]
        HC --> HF[Built-in<br/>Fault Tolerance]
        HF --> HU[Unlimited<br/>Ceiling]
    end

    subgraph Vertical Scale-Up
        direction TB
        VW1[High-End<br/>Hardware] --> VC[Low<br/>Complexity]
        VC --> VF[Single Point<br/>of Failure]
        VF --> VU[Hardware<br/>Limits]
    end

    style HW1 fill:#ff6b6b,stroke:#333
    style HC fill:#ff6b6b,stroke:#333
    style HF fill:#ff6b6b,stroke:#333
    style HU fill:#ff6b6b,stroke:#333
    style VW1 fill:#4ecdc4,stroke:#333
    style VC fill:#4ecdc4,stroke:#333
    style VF fill:#4ecdc4,stroke:#333
    style VU fill:#4ecdc4,stroke:#333
```

| Aspect | Horizontal (Scale-Out) | Vertical (Scale-Up) |
|--------|----------------------|---------------------|
| **Approach** | Add more machines | Add more power to existing machine |
| **Complexity** | High (distributed systems) | Low (single machine) |
| **Cost Model** | Linear (commodity hardware) | Exponential (high-end hardware) |
| **Fault Tolerance** | Built-in (redundancy) | Single point of failure |
| **Ceiling** | Theoretically unlimited | Hardware limits |
| **Data Consistency** | Complex (CAP theorem) | Simple (single node) |
| **Latency** | Network overhead | Lower (local) |
| **Best For** | Web apps, microservices, big data | Databases, legacy apps, quick wins |

### 🎯 Decision Framework

```mermaid
flowchart TD
    Start([🚀 Start]) --> Q1{Can a single machine<br/>meet requirements?}
    Q1 -->|YES| ScaleUp[↕️ Scale Up<br/>Simpler & cheaper initially]
    Q1 -->|NO| Q2{Need strong<br/>consistency?}
    Q2 -->|YES| Replica[🔄 Replica Cluster<br/>All nodes have full data]
    Q2 -->|NO| Q3{Need massive<br/>throughput?}
    Q3 -->|YES| Shard[🧩 Sharded Cluster<br/>Partitioned data]
    Q3 -->|BOTH| Hybrid[🔀 Hybrid<br/>Scale Up + Scale Out]

    ScaleUp --> Monitor{Still meeting<br/>requirements?}
    Monitor -->|NO| Q2
    Monitor -->|YES| Done([✅ Done])

    Replica --> Done
    Shard --> Done
    Hybrid --> Done

    style Start fill:#74b9ff,stroke:#333
    style Done fill:#55efc4,stroke:#333
    style ScaleUp fill:#4ecdc4,stroke:#333
    style Replica fill:#ff6b6b,stroke:#333
    style Shard fill:#fdcb6e,stroke:#333
    style Hybrid fill:#a29bfe,stroke:#333
```

> **Key Insight:** Horizontal scaling comes with overhead in the form of cluster setup, management, and maintenance costs and complexities. The design gets increasingly complex and the programming model changes. Simply throwing in new hardware and adding more nodes is **not** the way to start. First, see if requirements can be met by increasing the capacity of a single machine. If not, then go with scale-out or a **combination of both**.

---

## 📚 Academic & Community Citations

> This wiki page has been cited as a reference in academic research and technical publications:

| # | Source | Institution / Platform | Domain | Link |
|---|--------|----------------------|--------|------|
| 1 | **Master's Thesis** | 🇬🇷 National Technical University of Athens | Cloud Computing & Kubernetes — Novel autoscaling algorithms | [📄 Thesis PDF](https://dspace.lib.ntua.gr/xmlui/bitstream/handle/123456789/55903/thesis.pdf?sequence=1) |
| 2 | **Master's Thesis** | 🇨🇦 University of Toronto | Healthcare Big Data Analytics — MRI wait-time optimization (600GB dataset) | [📄 Thesis PDF](https://utoronto.scholaris.ca/bitstreams/75d5cf83-8153-43d5-bf88-858bb297dafd/download) |
| 3 | **Q1 Journal Paper** | 🌍 Multi-National Collaboration | Blockchain Scalability — Published in *Future Generation Computer Systems* | [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0167739X21002971) · [ACM](https://dl.acm.org/doi/abs/10.1016/j.future.2021.07.035) |
| 4 | **Medium Article** | 📝 Jon SY Chan | "Scaling up Concepts for Servers" — horizontal vs vertical scaling concepts | [Read](https://medium.com/@jonathansychan/scaling-up-concepts-for-servers-d510d6b3e9ca) |

```mermaid
graph LR
    Wiki[📄 This Wiki Page] --> T1[🇬🇷 NTUA Thesis<br/>Kubernetes Autoscaling]
    Wiki --> T2[🇨🇦 U of Toronto Thesis<br/>Healthcare Big Data]
    Wiki --> J1[🌍 Q1 Journal<br/>Future Gen Computer Systems]
    Wiki --> M1[📝 Medium<br/>Jon SY Chan]

    style Wiki fill:#a29bfe,stroke:#333,stroke-width:2px
    style T1 fill:#74b9ff,stroke:#333
    style T2 fill:#74b9ff,stroke:#333
    style J1 fill:#ff6b6b,stroke:#333
    style M1 fill:#55efc4,stroke:#333
```

---

## 🔗 Related Resources

- 📖 [CAP Theorem Explained](https://github.com/vaquarkhan/vaquarkhan/wiki) — Consistency, Availability, Partition Tolerance
- 🏗️ [Microservices Recipes (Free GitBook)](https://vaquarkhan.github.io/microservices-recipes-a-free-gitbook/) — 600+ ⭐ on GitHub
- 📊 [Apache Kafka POC](https://github.com/vaquarkhan/Apache-Kafka-poc-and-notes) — 243+ ⭐ distributed messaging patterns
- 🔥 [The Khan Pattern™](https://github.com/vaquarkhan/vaquarkhan) — Adaptive Granularity for Microservices

---

<div align="center">

*Written by [Vaquar Khan](https://github.com/vaquarkhan) — Senior Data Architect @ AWS Professional Services*

[![GitHub](https://img.shields.io/badge/GitHub-1.5K+_Wiki_Stars-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/vaquarkhan/vaquarkhan)
[![Stack Overflow](https://img.shields.io/badge/Stack_Overflow-7.5M+_Reach-FE7A16?style=flat-square&logo=stackoverflow&logoColor=white)](https://stackoverflow.com/users/4812170/vaquar-khan)

</div>



History :old page
---------------------------------------
Horizontal scaling means that you scale by adding more machines into your pool of resources whereas Vertical scaling means that you scale by adding more power (CPU, RAM) to an existing machine.

An easy way remember this is to think of a machine on a server rack, we add more machines across the horizontal direction and add more resources to a machine in the vertical direction.


![](https://i.stack.imgur.com/On3tO.png)




**Horizontal Scaling **- also referred to as "scale-out" is basically the addition of more machines or setting up a cluster or a distributed environment for your software system. This usually requires a load-balancer program which is a middle-ware component in the standard 3 tier client-server architectural model.

Load-Balancer is responsible to distribute user requests (load) among the various back-end systems/machines/nodes in the cluster. Each of these back-end machines run a copy of your software and hence capable of servicing requests. This is just one of the various functions that load balancer may be performing. Another very common responsibility is "health-check" where the load balancer uses the "ping-echo" protocol or exchanges heartbeat messages with all the servers to ensure they are up and running fine.

Load-Balancer distributes load by maintaining state of each machine -- how many requests are being served by each machine, which machine is idle, which machine is over-loaded with queued requests etc. So the load balancing algorithm considers such things before redirecting the request to an appropriate server machine. It also takes into account the network overhead and might choose the server in the nearest data-center provided it is available to service the requests.

The request-response can also be done in 2 different ways:

Load Balancer always acts as an intermediary program for every response - In this case, once the request has been handed over to the server by the load balancer, any response from the server to the user will go through the load balancer. So the server machines that are actually servicing the request will never directly interface with the user machine running the client application. The machine hosting the load balancer program will be handling all the requests/responses to and from the user.
Load Balancer does not act as an intermediary for the responses coming from the server machine - In this case, once the server has received the request from load-balancer, it bypasses the load balancer and communicates it responses directly to the client.
Setting up a cluster and load-balancer as a front-end interface to the client application does not really complete our scale-out architecture and design. There are still lots of critical questions to be answered and a number of key design decisions to be made which will affect the overall properties of our system.

We first need to identify our business goals and areas where we would like to add value. These goals will give rise to various requirements. We should then ask ourselves various questions with respect to different systemic properties.

Will such a design address our performance requirements ?
What performance characteristics do we care about ? Is it the overall system throughput where we are interested in serving maximum number of requests in any given time ? Or is it the system's response time where we design for sending back the response to client in as less time as possible ? Both these and many other types of performance characteristics are related to each other.
Will such a design address our availability requirements ? Is the system fault-tolerant ? If so, what is the degree of it ?
Is such a design reliable ? Does it impact the correctness ? We should not forget that 100% correctness is an implicit goal of any system.
Are we really meeting our scalability goals ? Might be achieving the short-term or immediate ones, but what is going to happen in the long run ?
All these kinds of requirements should have quantifiable measures associated with them.

We should then make important design decisions by questioning ourselves, developing prototypes, and refining the design.

Firstly, is using load-balancer the only approach to distribute load and horizontally scale the system ?
Do the various back-end servers or nodes communicate with each other ? If yes, then how does the system address the situation where one or more nodes go down -- permanently or temporarily ? If yes, then how does the system address the situation where the network connecting the nodes is down, but all the nodes are up and running ? Most importantly, do we have to differentiate between these two situations ? How ?
Whether or not the back-end nodes communicate with each other, does our system need to maintain consistent data across all the nodes ? What level of consistency do we care about ? Is it that At any point in time, data across all the nodes should be consistent. Or later some point in time, data across all the nodes will be consistent. If so, then what is this "later" ? When and how do all the nodes converge to a consistent state ? How will we achieve "total-order" of operations across all the nodes ? Do we have a global clock ? If we are relying on every node's local clock, then how do we synchronize the clocks of all machines. They can easily seem to regress or a machine with an out of order clock might join the cluster. As a consequence, we may ignore the latest data, and consider old/stale data as the latest one.
What cluster setup do we have to design for ? Is it a "replica" cluster, where data on each node is replicated to some or every other node. In case of former, what is the replication factor, and how do we decide it ? Or is it a sharded cluster where cluster is divided into various shards or units. A shard is a designated group of nodes. Each shard takes care of a particular partition of data. Data across shards is not replicated, but each shard can adopt replication strategy within itself. Whatever distributed system we design, it should ideally be able to answer the above and many other similar questions.
All this is what makes a distributed system so interesting and challenging to design and implement.

**Vertical Scaling -** also referred to as "scale-up" approach is an attempt to increase the capacity of a single machine : By adding more processing power By adding more storage More memory etc Summary:
***


What is important here is to understand the differences between these 2 scaling approaches, identify what suits our requirements, and see if the application really fits the model we choose.

As you would have understood by now, horizontal scaling comes with overhead in the form of cluster setup, management, and maintenance costs and complexities. The design gets increasingly complex and programming model changes.

So simply throwing in new hardware and adding more nodes or machines is not the way to start. First, see if the requirements can be met by increasing the capacity or tuning characteristics of a single machine. If not, then go with the scale-out approach or a combination of both.