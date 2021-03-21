# Hardware 
Datacenters require: power distribuition, cooling, networking and compute hardware. Hardware may or may not be the same across all datacetners. Machine (hw or vm) can run any server (sw implements a service). Resource allocation is handled by cluster operating system. 

## terminology
    Tens of machines are placed in a rack.
    Racks stand in a row.
    One or more rows form a cluster.
    Usually a datacenter building houses multiple clusters.
    Multiple datacenter buildings that are located close together form a campus.
![](https://github.com/dissatay/interview-prep/blob/main/pics/Screenshot%20from%202021-03-21%2015-18-37.png)

## Networking
Machines within a given datacenter need to be able to talk with each other, so we created a very fast virtual switch with tens of thousands of ports. We accomplished this by connecting hundreds of Google-built switches in a Clos network fabric [Clos53] named Jupiter [Sin15]. In its largest configuration, Jupiter supports 1.3 Pbps bisection bandwidth among servers.

Datacenters are connected to each other with our globe-spanning backbone network B4 [Jai13]. B4 is a software-defined networking architecture (and uses the OpenFlow open-standard communications protocol). It supplies massive bandwidth to a modest number of sites, and uses elastic bandwidth allocation to maximize average bandwidth

## sys software that organizes hardware 
Given the large number of hardware components in a cluster, hardware failures occur quite frequently. In a single cluster in a typical year, thousands of machines fail and thousands of hard disks break; when multiplied by the number of clusters we operate globally, these numbers become somewhat breathtaking. Therefore, we want to abstract such problems away from users, and the teams running our services similarly don’t want to be bothered by hardware failures. **Each datacenter campus has teams dedicated to maintaining the hardware and datacenter infrastructure.**

## managing machines
![](https://github.com/dissatay/interview-prep/blob/main/pics/Screenshot%20from%202021-03-21%2015-28-52.png)
running users’ jobs, which can either be indefinitely running servers or batch processes like a MapReduce [Dea04]. Jobs can consist of more than one (and sometimes thousands) of identical tasks, both for reasons of reliability and because a single process can’t usually handle all cluster traffic. When Borg starts a job, it **finds machines for the tasks and tells the machines to start the server program**. Borg then **continually monitors these tasks. If a task malfunctions, it is killed and restarted, possibly on a different machine.**

resource alocation for jobs. Every job needs to specify its required resources (e.g., 3 CPU cores, 2 GiB of RAM). Using the list of requirements for all jobs, Borg can binpack the tasks over the machines in an optimal way that also accounts for failure domains (for example: Borg **won’t run all of a job’s tasks on the same rack, as doing so means that the top of rack switch is a single point of failure for that job)**. **If a task tries to use more resources than it requested, Borg kills the task and restarts it**

### Networking
We solve this problem with an extra level of indirection: when starting a job, Borg allocates a name and index number to each task using the Borg Naming Service (BNS). Rather than using the IP address and port number, other processes connect to Borg tasks via the BNS name, which is translated to an IP address and port number by BNS. For example, the BNS path might be a string such as `/bns/<cluster>/<user>/<job name>/<task number>`, which would resolve to `<IP address>:<port>`.

# STORAGE
responsible for offering users easy and reliable access to the storage available for a cluster.
- Tasks can use the local disk on machines as a scratch pad,
- have several cluster storage options for permanent storage
Examples: Lustre and the Hadoop Distributed File System (HDFS)
![](https://github.com/dissatay/interview-prep/blob/main/pics/Screenshot%20from%202021-03-21%2015-38-53.png)
## Layers
bottom up
1. Block storage - disk. machine local fileserver running on almost all machines in a cluster. Fast
2. Colossus - cluster-wide filesystem that offers usual filesystem semantics, as well as **replication and encryption**. Filesharing
3. database-like services
  - NoSQL - for large databases. Sparse, distributed, persistent multidimensional sorted map indexed by row, column and timestamp. Supports eventually consistent cross-datacetner replication (ie pressing like)
  - SQL - relational lower capacity. for uses that need real consistency across the world (globally)
  - Blobstore - stores big objects. Can be retrieved easily (not necessarily fast)
  - key value db - fast, simple
  - in memory db - high velocity response

### Notes
- capacity - how much do you need. Now and expected growth
- think of locality - want to make app, data close together where users are.
- data flow - how often is data moving in/out of application. How fast I/O needs to be
- not losing data 
  1. primary copy - for usrs and applicatoin access. Take snapshot. Can rollback quickly
  2. secondary copy - backup. Alternative copy close by. In case primary is lost and need to recover
  3. Offsite - in case of emergency. Copy sealed away for emergency recovery.  
  3-2-1 rule. 3 copies, 2 in same location 1 offsite.
- compute, networking can be tweaked but data has gravity. Need to think this out straight away. Important to get right.
- as data accumulates, gains wieght, value. Data flow and relation is extremely valuable commodity. Important to protect.
- performance a function of: #read+writes, storage capacity

**Costs**
- per GB basis to store
- to move data around. Costs of sending from 1 region to another.

# monitoring and alerting 
[further read](https://sre.google/sre-book/practical-alerting/)
make sure that all services are running as required. regularly "scrapes" metrics from monitored servers.  metrics can be used instantaneously for alerting and also stored for use in historic overviews.

    Set up alerting for acute problems.
    Compare behavior: did a software update make the server faster?
    Examine how resource consumption behavior evolves over time, which is essential for capacity planning.

 To facilitate dashboards, monitoring, and debugging, every server has an HTTP server that provides diagnostics and statistics for a given task.

#NETWORK
OpenFlow-based software-defined network. Instead of using "smart" routing hardware, we rely on less expensive "dumb" switching components in combination with a central (duplicated) controller that precomputes best paths across the network. Therefore, we’re able to move compute-expensive routing decisions away from the routers and use simple switching hardware. 
**Internal net so can configure Destination based routing. Easy and fast. **  
Bandwidth needs to be allocated wisely. manages the available bandwidth to maximize the average available bandwidth. Can **implement centralized traffic management** is faster and easier to diagnose/control.

Some services have jobs running in multiple clusters, which are distributed across the world. In order to minimize latency for globally distributed services, we want to direct users to the closest datacenter with available capacity. **Need a global software load balancer**

    Geographic load balancing for DNS requests (for example, to www.google.com), described in Load Balancing at the Frontend
    Load balancing at a user service level (for example, YouTube or Google Maps)
    Load balancing at the Remote Procedure Call (RPC) level, described in Load Balancing in the Datacenter

# development cycle
### building + testing
When software is built, the build request is sent to build servers in a datacenter. This infrastructure is also used for continuous testing. Each time a CL is submitted, tests run on all software that may depend on that CL, either directly or indirectly. If the framework determines that the change likely broke other parts in the system, it notifies the owner of the submitted change. Some projects use a push-on-green system, where a new version is automatically pushed to production after passing tests.

## job analysis case study 

We can divide this system into two parts:
Suppose we want to offer a service that lets you determine where a given word is used throughout all of Shakespeare’s works.
1. A batch component that reads all of Shakespeare’s texts, creates an index, and writes the index into a Bigtable. This job need only run once, or perhaps very infrequently (as you never know if a new text might be discovered!).
2. An application frontend that handles end-user requests. This job is always up, as users in all time zones will want to search in Shakespeare’s books.

The batch component is a MapReduce comprising three phases.

The mapping phase reads Shakespeare’s texts and splits them into individual words. This is faster if performed in parallel by multiple workers.

The shuffle phase sorts the tuples by word.

In the reduce phase, a tuple of (word, list of locations) is created.

Each tuple is written to a row in a Bigtable, using the word as the key.

### life of a request 


