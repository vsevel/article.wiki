This article aims providing a good understanding of container resource sizing in kubernetes, including (but not limited to) workloads that exhibit a resource spike at startup (such as SpringBoot).

# Running workload on traditional VMs

Running multiple workloads on traditional VMs requires to share resources between the different processes on a given VM. Processes are not protected against each other. If a process decides at some point to go through a lot of processing, it will increase its usage on, say memory and cpu, possibly starving the other processes running on the same VM. This might have an impact on these other processes, which might stop meeting their service level objectives. Conversely, the application requiring more resources might fail absorbing its peak of activity, if the other applications running on the VM are themselves in a phase where they need additional resources.

Several strategies can be used to limit the impact or probability of this happening:
* isolation: move workload that needs a higher level of guarantee, or is likely to be a bad neighbor to dedicated VMs
* carefully and progressively add new workload, making sure "it fits in"
* capacity planning: rely on observability (monitoring and metrics) to figure out if a VM has space left for new workload. If not, optionally offload some workload to other VMs.

One aspect that has worked well with traditional workload is that workloads are static: it is either installed on the VM, or not. Obviously the usage can be dynamic, but new workload does not appear suddenly. It is the result of provisioning.


[Kubernetes Resources Management – QoS, Quota, and LimitRange](https://www.cncf.io/blog/2020/06/10/kubernetes-resources-management-qos-quota-and-limitrangeb/)