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
1. D - disk. machine local fileserver running on almost all machines in a cluster.
2. Colossus - cluster-wide filesystem that offers usual filesystem semantics, as well as **replication and encryption**.
3. database-like services
  - NoSQL - for large databases. Sparse, distributed, persistent multidimensional sorted map indexed by row, column and timestamp. Supports eventually consistent cross-datacetner replication (ie pressing like)
  - SQL - for uses that need real consistency across the world (globally)
  - Blobstore - 
