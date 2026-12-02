# Glossaire Kubernetes (officiel)

> Les 162 termes du glossaire de kubernetes.io (docs/reference/glossary), Kubernetes v1.37. Généré, ne pas modifier à la main.

Chaque entrée : définition courte, puis explication longue, alias (*aka*), tags et lien vers la page de référence.

## Add-ons

*id: `addons` · tags: tool · [page de référence](https://kubernetes.io/docs/concepts/cluster-administration/addons/)*

Resources that extend the functionality of Kubernetes.

[Installing addons](https://kubernetes.io/docs/concepts/cluster-administration/addons/) explains more about using add-ons with your cluster, and lists some popular add-ons.

## Admission Controller

*id: `admission-controller` · tags: extension, security · [page de référence](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)*

A piece of code that intercepts requests to the Kubernetes API server prior to persistence of the object.

Admission controllers are configurable for the Kubernetes API server and may be "validating", "mutating", or
both. Any admission controller may reject the request. Mutating controllers may modify the objects they admit;
validating controllers may not.

* [Admission controllers in the Kubernetes documentation](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)

## Affinity

*id: `affinity` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity)*

In Kubernetes, _affinity_ is a set of rules that give hints to the scheduler about where to place pods.

There are two kinds of affinity:
* [node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#node-affinity)
* [pod-to-pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity)

The rules are defined using the Kubernetes labels,
and selectors specified in pods, 
and they can be either required or preferred, depending on how strictly you want the scheduler to enforce them.

## Aggregation Layer

*id: `aggregation-layer` · tags: architecture, extension, operation · [page de référence](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/apiserver-aggregation/)*

The aggregation layer lets you install additional Kubernetes-style APIs in your cluster.

When you've configured the Kubernetes API Server to [support additional APIs](https://kubernetes.io/docs/tasks/extend-kubernetes/configure-aggregation-layer/), you can add `APIService` objects to "claim" a URL path in the Kubernetes API.

## Annotation

*id: `annotation` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations)*

A key-value pair that is used to attach arbitrary non-identifying metadata to objects.

The metadata in an annotation can be small or large, structured or unstructured, and can include characters not permitted by labels. Clients such as tools and libraries can retrieve this metadata.

## API Group

*id: `api-group` · tags: fundamental, architecture · [page de référence](https://kubernetes.io/docs/concepts/overview/kubernetes-api/#api-groups-and-versioning)*

A set of related paths in Kubernetes API.

You can enable or disable each API group by changing the configuration of your API server. You can also disable or enable paths to specific
resources. An API group makes it easier to extend the Kubernetes API.
The API group is specified in a REST path and in the `apiVersion` field of a serialized object.

* Read [API Group](https://kubernetes.io/docs/concepts/overview/kubernetes-api/#api-groups-and-versioning) for more information.

## API resource

*id: `api-resource` · aka: Resource · tags: architecture · [page de référence](https://kubernetes.io/docs/reference/using-api/api-concepts/#standard-api-terminology)*

An entity in the Kubernetes type system, corresponding to an endpoint on the Kubernetes API.
A resource typically represents an object.
Some resources represent an operation on other objects, such as a permission check.

Each resource represents an HTTP endpoint (URI) on the Kubernetes API server, defining the schema for the objects or operations on that resource.

## API server

*id: `kube-apiserver` · aka: kube-apiserver · tags: architecture, fundamental · [page de référence](https://kubernetes.io/docs/concepts/architecture/#kube-apiserver)*

The API server is a component of the Kubernetes
control plane that exposes the Kubernetes API.
The API server is the front end for the Kubernetes control plane.

The main implementation of a Kubernetes API server is [kube-apiserver](https://kubernetes.io/docs/reference/generated/kube-apiserver/).
kube-apiserver is designed to scale horizontally&mdash;that is, it scales by deploying more instances.
You can run several instances of kube-apiserver and balance traffic between those instances.

## API-initiated eviction

*id: `api-eviction` · tags: operation · [page de référence](https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/)*

API-initiated eviction is the process by which you use the [Eviction API](https://kubernetes.io/docs/reference/generated/kubernetes-api//#create-eviction-pod-v1-core)
to create an `Eviction` object that triggers graceful pod termination.

You can request eviction either by directly calling the Eviction API 
using a client of the kube-apiserver, like the `kubectl drain` command. 
When an `Eviction` object is created, the API server terminates the Pod. 

API-initiated evictions respect your configured [`PodDisruptionBudgets`](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)
and [`terminationGracePeriodSeconds`](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/).

API-initiated eviction is not the same as [node-pressure eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/).

* See [API-initiated eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/) for more information.

## App Container

*id: `app-container` · tags: workload*

Application containers (or app containers) are the containers in a pod that are started after any init containers have completed.

An init container lets you separate initialization details that are important for the overall 
workload, and that don't need to keep running
once the application container has started.
If a pod doesn't have any init containers configured, all the containers in that pod are app containers.

## Application Architect

*id: `application-architect` · tags: user-type*

A person responsible for the high-level design of an application.

An architect ensures that an app's implementation allows it to interact with its surrounding components in a scalable, maintainable way. Surrounding components include databases, logging infrastructure, and other microservices.

## Application Developer

*id: `application-developer` · tags: user-type*

A person who writes an application that runs in a Kubernetes cluster.

An application developer focuses on one part of an application. The scale of their focus may vary significantly in size.

## Applications

*id: `applications` · tags: fundamental*

The layer where various containerized applications run.

## Approver

*id: `approver` · tags: community*

A person who can review and approve Kubernetes code contributions.

While code review is focused on code quality and correctness, approval is focused on the holistic acceptance of a contribution. Holistic acceptance includes backwards/forwards compatibility, adhering to API and flag conventions, subtle performance and correctness issues, interactions with other parts of the system, and others. Approver status is scoped to a part of the codebase. Approvers were previously referred to as maintainers.

## cAdvisor

*id: `cadvisor` · tags: tool · [page de référence](https://github.com/google/cadvisor/)*

cAdvisor (Container Advisor) provides container users an understanding of the resource
usage and performance characteristics of their running containers.

It is a running daemon that collects, aggregates, processes, and exports information about running containers. Specifically, for each container it keeps resource isolation parameters, historical resource usage, histograms of complete historical resource usage and network statistics. This data is exported by container and machine-wide.

## Certificate

*id: `certificate` · tags: security · [page de référence](https://kubernetes.io/docs/tasks/tls/managing-tls-in-a-cluster/)*

A cryptographically secure file used to validate access to the Kubernetes cluster.

Certificates enable applications within a Kubernetes cluster to access the Kubernetes API securely. Certificates validate that clients are allowed to access the API.

## cgroup (control group)

*id: `cgroup` · tags: fundamental*

A group of Linux processes with optional resource isolation, accounting and limits.

cgroup is a Linux kernel feature that limits, accounts for, and isolates the resource usage (CPU, memory, disk I/O, network) for a collection of processes.

## CIDR

*id: `cidr` · tags: networking*

CIDR (Classless Inter-Domain Routing) is a notation for describing blocks of IP addresses and is used heavily in various networking configurations.

In the context of Kubernetes, each Node is assigned a range of IP addresses through the start address and a subnet mask using CIDR. This allows Nodes to assign each Pod a unique IP address. Although originally a concept for IPv4, CIDR has also been expanded to include IPv6.

## CLA (Contributor License Agreement)

*id: `cla` · tags: community · [page de référence](https://github.com/kubernetes/community/blob/main/CLA.md)*

Terms under which a contributor grants a license to an open source project for their contributions.

CLAs help resolve legal disputes involving contributed material and intellectual property (IP).

## Cloud Controller Manager

*id: `cloud-controller-manager` · tags: architecture, operation · [page de référence](https://kubernetes.io/docs/concepts/architecture/cloud-controller/)*

A Kubernetes control plane component
that embeds cloud-specific control logic. The cloud controller manager lets you link your
cluster into your cloud provider's API, and separates out the components that interact
with that cloud platform from components that only interact with your cluster.

By decoupling the interoperability logic between Kubernetes and the underlying cloud
infrastructure, the cloud-controller-manager component enables cloud providers to release
features at a different pace compared to the main Kubernetes project.

## Cloud Native Computing Foundation (CNCF)

*id: `cncf` · tags: community · [page de référence](https://cncf.io/)*

The Cloud Native Computing Foundation (CNCF) builds sustainable ecosystems and
 fosters a community around [projects](https://www.cncf.io/projects/) that
 orchestrate containers as part of a microservices architecture.

Kubernetes is a CNCF project.

The CNCF is a sub-foundation of [the Linux Foundation](https://www.linuxfoundation.org/).
Its mission is to make cloud native computing ubiquitous.

## Cloud Provider

*id: `cloud-provider` · aka: Cloud Service Provider · tags: community*

A business or other organization that offers a cloud computing platform.

Cloud providers, sometimes called Cloud Service Providers (CSPs), offer
cloud computing platforms or services.

Many cloud providers offer managed infrastructure (also called
Infrastructure as a Service or IaaS).
With managed infrastructure the cloud provider is responsible for
servers, storage, and networking while you manage layers on top of that
such as running a Kubernetes cluster.

You can also find Kubernetes as a managed service; sometimes called
Platform as a Service, or PaaS. With managed Kubernetes, your
cloud provider is responsible for the Kubernetes control plane as well
as the nodes and the
infrastructure they rely on: networking, storage, and possibly other
elements such as load balancers.

## Cluster

*id: `cluster` · tags: fundamental, operation*

A set of worker machines, called nodes,
that run containerized applications. Every cluster has at least one worker node.

The worker node(s) host the Pods that are
the components of the application workload. The
control plane manages the worker
nodes and the Pods in the cluster. In production environments, the control plane usually
runs across multiple computers and a cluster usually runs multiple nodes, providing
fault-tolerance and high availability.

## Cluster Architect

*id: `cluster-architect` · tags: user-type*

A person who designs infrastructure that involves one or more Kubernetes clusters.

Cluster architects are concerned with best practices for distributed systems, for example&#58; high availability and security.

## Cluster Infrastructure

*id: `cluster-infrastructure` · tags: operation*

The infrastructure layer provides and maintains VMs, networking, security groups and others.

## Cluster Operations

*id: `cluster-operations` · tags: operation*

The work involved in managing a Kubernetes cluster: managing
day-to-day operations, and co-ordinating upgrades.

Examples of cluster operations work include: deploying new Nodes to
scale the cluster; performing software upgrades; implementing security
controls; adding or removing storage; configuring cluster networking;
managing cluster-wide observability; and responding to events.

## Cluster Operator

*id: `cluster-operator` · tags: user-type*

A person who configures, controls, and monitors clusters.

Their primary responsibility is keeping a cluster up and running, which may involve periodic maintenance activities or upgrades.<br>


Cluster operators are different from the [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/) that extends the Kubernetes API.

## Code Contributor

*id: `code-contributor` · tags: community, user-type · [page de référence](https://github.com/kubernetes/community/tree/main/contributors/devel)*

A person who develops and contributes code to the Kubernetes open source codebase.

They are also an active community member who participates in one or more Special Interest Groups (SIGs).

## Common Expression Language

*id: `cel` · aka: CEL · tags: extension, fundamental · [page de référence](https://cel.dev)*

A general-purpose expression language that's designed to be fast, portable, and
safe to execute.

In Kubernetes, CEL can be used to run queries and perform fine-grained
filtering. For example, you can use CEL expressions with
[dynamic admission control](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/)
to filter for specific fields in requests, and with
[dynamic resource allocation (DRA)](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/)
to select resources based on specific attributes.

## Condition

*id: `condition` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-conditions)*

A condition is a field in a Kubernetes resource's status that describes the current state of that resource.

Conditions provide a standardized way for Kubernetes components to communicate the status of resources. Each condition has a `type`, a `status` (True, False, or Unknown), and optional fields like `reason` and `message` that provide additional details. For example, a Pod might have conditions like `Ready`, `ContainersReady`, or `PodScheduled`.

## ConfigMap

*id: `configmap` · tags: core-object · [page de référence](https://kubernetes.io/docs/concepts/configuration/configmap/)*

An API object used to store non-confidential data in key-value pairs.
Pods can consume ConfigMaps as
environment variables, command-line arguments, or as configuration files in a
volume.

A ConfigMap allows you to decouple environment-specific configuration from your container images, so that your applications are easily portable.

## Container

*id: `container` · tags: fundamental, workload · [page de référence](https://kubernetes.io/docs/concepts/containers/)*

A lightweight and portable executable image that contains software and all of its dependencies.

Containers decouple applications from underlying host infrastructure to make deployment easier in different cloud or OS environments, and for easier scaling.
The applications that run inside containers are called containerized applications. The process of bundling these applications and their dependencies into a container image is called containerization.

## Container Device Interface (CDI)

*id: `cdi` · tags: extension · [page de référence](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/)*

The Container Device Interface (CDI) is a specification for how to configure
devices inside containers. Kubernetes uses CDI together with device plugins and
with Dynamic Resource Allocation so that workloads receive device setup such as
bind mounts or environment variables from the runtime.

* [Device Plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/)
* [Container Device Interface](https://github.com/cncf-tags/container-device-interface)
  specification repository

## Container Environment Variables

*id: `container-env-variables` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/containers/container-environment/)*

Container environment variables are name=value pairs that provide useful information into containers running in a pod

Container environment variables provide information that is required by the running containerized applications along with information about important related details to the containers. For example, file system details, information about the container itself, and other cluster resources such as service endpoints.

## Container Lifecycle Hooks

*id: `container-lifecycle-hooks` · tags: extension · [page de référence](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)*

The lifecycle hooks expose events in the Container management lifecycle and let the user run code when the events occur.

Two hooks are exposed to Containers: PostStart which executes immediately after a container is created and PreStop which is blocking and is called immediately before a container is terminated.

## Container network interface (CNI)

*id: `cni` · tags: networking · [page de référence](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)*

Container network interface (CNI) plugins are a type of Network plugin that adheres to the appc/CNI specification.

* For information on Kubernetes and CNI, see [**Network Plugins**](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/).

## Container Runtime

*id: `container-runtime` · tags: fundamental, workload · [page de référence](https://kubernetes.io/docs/setup/production-environment/container-runtimes)*

A fundamental component that empowers Kubernetes to run containers effectively.
 It is responsible for managing the execution and lifecycle of containers within the Kubernetes environment.

Kubernetes supports container runtimes such as
containerd, CRI-O,
and any other implementation of the [Kubernetes CRI (Container Runtime
Interface)](https://github.com/kubernetes/community/blob/main/contributors/devel/sig-node/container-runtime-interface.md).

## Container Runtime Interface (CRI)

*id: `cri` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/architecture/cri)*

The main protocol for the communication between the kubelet and Container Runtime.

The Kubernetes Container Runtime Interface (CRI) defines the main
[gRPC](https://grpc.io) protocol for the communication between the
[node components](https://kubernetes.io/docs/concepts/architecture/#node-components)
kubelet and
container runtime.

## Container Storage Interface (CSI)

*id: `csi` · tags: storage · [page de référence](https://kubernetes.io/docs/concepts/storage/volumes/#csi)*

The Container Storage Interface (CSI) defines a standard interface to expose storage systems to containers.

CSI allows vendors to create custom storage plugins for Kubernetes without adding them to the Kubernetes repository (out-of-tree plugins). To use a CSI driver from a storage provider, you must first [deploy it to your cluster](https://kubernetes-csi.github.io/docs/deploying.html). You will then be able to create a Storage Class that uses that CSI driver.

* [CSI in the Kubernetes documentation](https://kubernetes.io/docs/concepts/storage/volumes/#csi)
* [List of available CSI drivers](https://kubernetes-csi.github.io/docs/drivers.html)

## containerd

*id: `containerd` · tags: tool · [page de référence](https://containerd.io/docs/)*

A container runtime with an emphasis on simplicity, robustness and portability

containerd is a container runtime
that runs as a daemon on Linux or Windows. containerd takes care of fetching and
storing container images, executing containers, providing network access, and more.

## Contributor

*id: `contributor` · tags: community*

Someone who donates code, documentation, or their time to help the Kubernetes project or community.

Contributions include pull requests (PRs), issues, feedback, special interest groups (SIG) participation, or organizing community events.

## Control Plane

*id: `control-plane` · tags: fundamental*

The container orchestration layer that exposes the API and interfaces to define, deploy, and manage the lifecycle of containers.

This layer is composed by many different components, such as (but not restricted to):

 * etcd
 * API Server
 * Scheduler
 * Controller Manager
 * Cloud Controller Manager

 These components can be run as traditional operating system services (daemons) or as containers. The hosts running these components were historically called masters.

## Controller

*id: `controller` · tags: architecture, fundamental · [page de référence](https://kubernetes.io/docs/concepts/architecture/controller/)*

In Kubernetes, controllers are control loops that watch the state of your
cluster, then make or request
changes where needed.
Each controller tries to move the current cluster state closer to the desired
state.

Controllers watch the shared state of your cluster through the
apiserver (part of the
Control Plane).

Some controllers also run inside the control plane, providing control loops that
are core to Kubernetes' operations. For example: the deployment controller, the
daemonset controller, the namespace controller, and the persistent volume
controller (and others) all run within the
kube-controller-manager.

## CRI-O

*id: `cri-o` · tags: tool · [page de référence](https://cri-o.io/#what-is-cri-o)*

A tool that lets you use OCI container runtimes with Kubernetes CRI.

CRI-O is an implementation of the Container Runtime Interface (CRI)
to enable using container
runtimes that are compatible with the Open Container Initiative (OCI)
[runtime spec](https://www.github.com/opencontainers/runtime-spec).

Deploying CRI-O allows Kubernetes to use any OCI-compliant runtime as the container
runtime for running Pods, and to fetch
OCI container images from remote registries.

## CronJob

*id: `cronjob` · tags: core-object, workload · [page de référence](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)*

Manages a [Job](https://kubernetes.io/docs/concepts/workloads/controllers/job/) that runs on a periodic schedule.

Similar to a line in a *crontab* file, a CronJob object specifies a schedule using the [cron](https://en.wikipedia.org/wiki/Cron) format.

## CustomResourceDefinition

*id: `CustomResourceDefinition` · tags: fundamental, operation, extension · [page de référence](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)*

A kind of API object that defines a new custom API to add
to your Kubernetes API server, without building a complete custom server.

CustomResourceDefinitions let you extend the Kubernetes API for your environment if the built-in
API resources can't meet your needs.

## DaemonSet

*id: `daemonset` · tags: fundamental, core-object, workload · [page de référence](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset)*

Ensures a copy of a Pod is running across a set of nodes in a cluster.

Used to deploy system daemons such as log collectors and monitoring agents that typically must run on every Node.

## Data Plane

*id: `data-plane` · tags: fundamental*

The layer that provides capacity such as CPU, memory, network, and storage so that the containers can run and connect to a network.

## Deployment

*id: `deployment` · tags: fundamental, core-object, workload · [page de référence](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)*

An API object that manages a replicated application, typically by running Pods with no local state.

Each replica is represented by a Pod, and the Pods are distributed among the 
nodes of a cluster.
For workloads that do require local state, consider using a StatefulSet.

## Developer (disambiguation)

*id: `developer` · tags: community, user-type*

May refer to&#58; Application Developer, Code Contributor, or Platform Developer.

This overloaded term may have different meanings depending on the context

## Device

*id: `device` · tags: extension, fundamental*

One or more
infrastructure resources
that are directly or indirectly attached to your
nodes.

Devices might be commercial products like GPUs, or custom hardware like
[ASIC boards](https://en.wikipedia.org/wiki/Application-specific_integrated_circuit).
Attached devices usually require device drivers that let Kubernetes
Pods access the devices.

## Device Plugin

*id: `device-plugin` · tags: fundamental, extension · [page de référence](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/)*

Device plugins run on worker
Nodes and provide
Pods with access to
infrastructure resources,
such as local hardware, that require vendor-specific initialization or setup
steps.

Device plugins advertise resources to the
kubelet, so that workload
Pods can access hardware features that relate to the Node where that Pod is running.
You can deploy a device plugin as a DaemonSet,
or install the device plugin software directly on each target Node.

See
[Device Plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/)
for more information.

## DeviceClass

*id: `deviceclass` · tags: extension · [page de référence](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#deviceclass)*

A category of devices in the
 cluster that can be used with dynamic resource allocation (DRA).

Administrators or device owners use DeviceClasses to define a set of devices
that can be claimed and used in workloads. Devices are claimed by creating
ResourceClaims
that filter for specific device parameters in a DeviceClass.

For more information, see
[Dynamic Resource Allocation](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#deviceclass)

## Disruption

*id: `disruption` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)*

Disruptions are events that lead to one or more
Pods going out of service.
A disruption has consequences for workload management resources,
such as Deployment, that rely on the affected
Pods.

If you, as cluster operator, destroy a Pod that belongs to an application,
Kubernetes terms that a _voluntary disruption_. If a Pod goes offline
because of a Node failure, or an outage affecting a wider failure zone,
Kubernetes terms that an _involuntary disruption_.

See [Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) for more information.

## Docker

*id: `docker` · tags: fundamental · [page de référence](https://docs.docker.com/engine/)*

Docker (specifically, Docker Engine) is a software technology providing operating-system-level virtualization also known as containers.

Docker uses the resource isolation features of the Linux kernel such as cgroups and kernel namespaces, and a union-capable file system such as OverlayFS and others to allow independent containers to run within a single Linux instance, avoiding the overhead of starting and maintaining virtual machines (VMs).

## Dockershim

*id: `dockershim` · tags: fundamental · [page de référence](https://kubernetes.io/dockershim)*

The dockershim is a component of Kubernetes version 1.23 and earlier. It allows the kubelet
to communicate with Docker Engine.

Starting with version 1.24, dockershim has been removed from Kubernetes. For more information, see [Dockershim FAQ](https://kubernetes.io/dockershim).

## Downstream (disambiguation)

*id: `downstream` · tags: community*

May refer to: code in the Kubernetes ecosystem that depends upon the core Kubernetes codebase or a forked repo.

* In the **Kubernetes Community**: Conversations often use *downstream* to mean the ecosystem, code, or third-party tools that rely on the core Kubernetes codebase. For example, a new feature in Kubernetes may be adopted by applications *downstream* to improve their functionality.
* In **GitHub** or **git**: The convention is to refer to a forked repo as *downstream*, whereas the source repo is considered *upstream*.

## Downward API

*id: `downward-api` · tags: architecture · [page de référence](https://kubernetes.io/docs/concepts/workloads/pods/downward-api/)*

Kubernetes' mechanism to expose Pod and container field values to code running in a container.

It is sometimes useful for a container to have information about itself, without
needing to make changes to the container code that directly couple it to Kubernetes.

The Kubernetes downward API allows containers to consume information about themselves
or their context in a Kubernetes cluster. Applications in containers can have
access to that information, without the application needing to act as a client of
the Kubernetes API.

There are two ways to expose Pod and container fields to a running container:

- using [environment variables](https://kubernetes.io/docs/tasks/inject-data-application/environment-variable-expose-pod-information/)
- using [a `downwardAPI` volume](https://kubernetes.io/docs/tasks/inject-data-application/downward-api-volume-expose-pod-information/)

Together, these two ways of exposing Pod and container fields are called the _downward API_.

## Drain

*id: `drain` · tags: fundamental, operation*

The process of safely evicting Pods from a Node to prepare it for maintenance or removal from a cluster.

The `kubectl drain` command is used to mark a Node as going out of service. 
When executed, it evicts all Pods from the Node. 
If an eviction request is temporarily rejected, `kubectl drain` retries until all Pods are terminated or a configurable timeout is reached.

## Duration

*id: `duration` · tags: fundamental*

A string value representing an amount of time.

The format of a (Kubernetes) duration is based on the
[`time.Duration`](https://pkg.go.dev/time#Duration) type from the Go programming language.

In Kubernetes APIs that use durations, the value is expressed as series of a non-negative
integers combined with a time unit suffix. You can have more than one time quantity and
the duration is the sum of those time quantities.
The valid time units are "ns", "µs" (or "us"), "ms", "s", "m", and "h".

For example: `5s` represents a duration of five seconds, and `1m30s` represents a duration
of one minute and thirty seconds.

## Dynamic Resource Allocation

*id: `dra` · aka: DRA · tags: extension · [page de référence](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/)*

A Kubernetes feature that lets you request and share resources among Pods.
These resources are often attached
devices like hardware
accelerators.

With DRA, device drivers and cluster admins define device _classes_ that are
available to _claim_ in workloads. Kubernetes allocates matching devices to
specific claims and places the corresponding Pods on nodes that can access the
allocated devices.

## Dynamic Volume Provisioning

*id: `dynamicvolumeprovisioning` · tags: storage · [page de référence](https://kubernetes.io/docs/concepts/storage/dynamic-provisioning)*

Allows users to request automatic creation of storage  Volumes.

Dynamic provisioning eliminates the need for cluster administrators to pre-provision storage. Instead, it automatically provisions storage by user request. Dynamic volume provisioning is based on an API object, StorageClass, referring to a Volume Plugin that provisions a Volume and the set of parameters to pass to the Volume Plugin.

## Endpoints

*id: `endpoints` · tags: networking · [page de référence](https://kubernetes.io/docs/concepts/services-networking/service/#endpoints)*

A deprecated API that represents the set of all endpoints for a
Service.

Since v1.21, Kubernetes uses 
EndpointSlices
rather than Endpoints; the original Endpoints API was deprecated due to
concerns about scalability.

To learn more about Endpoints, read [Endpoints](https://kubernetes.io/docs/concepts/services-networking/service/#endpoints).

## EndpointSlice

*id: `endpoint-slice` · tags: networking · [page de référence](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)*

EndpointSlices track the IP addresses of backend endpoints.
EndpointSlices are normally associated with a
Service and the backend endpoints typically represent
Pods.

One Service can be backed by multiple Pods. Kubernetes represents the backing endpoints of a Service
with a set of EndpointSlices that are associated with that Service.
The backing endpoints are usually, but not always, pods running in the cluster.

The control plane usually manages EndpointSlices for you automatically. However,
EndpointSlices can be defined manually for Services without
selectors specified.

## Ephemeral Container

*id: `ephemeral-container` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/)*

A Container type that you can temporarily run inside a Pod.

If you want to investigate a Pod that's running with problems, you can add an ephemeral container to that Pod and carry out diagnostics.
Ephemeral containers have no resource or scheduling guarantees,
and you should not use them to run any part of the workload itself.

Ephemeral containers are not supported by static pods.

## etcd

*id: `etcd` · tags: architecture, storage · [page de référence](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)*

Consistent and highly-available key value store used as Kubernetes' backing store for all cluster data.

If your Kubernetes cluster uses etcd as its backing store, make sure you have a
[back up](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#backing-up-an-etcd-cluster) plan
for the data.

You can find in-depth information about etcd in the official [documentation](https://etcd.io/docs/).

## Event

*id: `event` · tags: core-object, fundamental · [page de référence](https://kubernetes.io/docs/reference/kubernetes-api/cluster-resources/event-v1/)*

A Kubernetes object that describes state changes
or notable occurrences in the cluster.

Events have a limited retention time and triggers and messages may evolve with time.
Event consumers should not rely on the timing of an event with a given reason reflecting a consistent underlying trigger,
or the continued existence of events with that reason.

Events should be treated as informative, best-effort, supplemental data.

In Kubernetes, [auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/) generates a different kind of
Event record (API group `audit.k8s.io`).

## Eviction

*id: `eviction` · tags: operation · [page de référence](https://kubernetes.io/docs/concepts/scheduling-eviction/)*

Eviction is the process of terminating one or more Pods on Nodes.

There are two kinds of eviction:
* [Node-pressure eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)
* [API-initiated eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/)

## Extensions

*id: `Extensions` · tags: fundamental, extension · [page de référence](https://kubernetes.io/docs/concepts/extend-kubernetes/#extensions)*

Extensions are software components that extend and deeply integrate with Kubernetes to support new types of hardware.

Many cluster administrators use a hosted or distribution instance of Kubernetes. These clusters
come with extensions pre-installed. As a result, most Kubernetes users will not need to install
[extensions](https://kubernetes.io/docs/concepts/extend-kubernetes/) and even fewer users will need to author new ones.

## Feature gate

*id: `feature-gate` · tags: fundamental, operation · [page de référence](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/)*

Feature gates are a set of keys (opaque string values) that you can use to control which
Kubernetes features are enabled in your cluster.

You can turn these features on or off using the `--feature-gates` command line flag on each Kubernetes component.
Each Kubernetes component lets you enable or disable a set of feature gates that are relevant to that component.
The Kubernetes documentation lists all current 
[feature gates](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/) and what they control.

## Finalizer

*id: `finalizer` · tags: fundamental, operation · [page de référence](https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/)*

Finalizers are namespaced keys that tell Kubernetes to wait until specific
conditions are met before it fully deletes resources
that are marked for deletion.
Finalizers alert controllers
to clean up resources the deleted object owned.

When you tell Kubernetes to delete an object that has finalizers specified for
it, the Kubernetes API marks the object for deletion by populating `.metadata.deletionTimestamp`,
and returns a `202` status code (HTTP "Accepted"). The target object remains in a terminating state while the
control plane, or other components, take the actions defined by the finalizers.
After these actions are complete, the controller removes the relevant finalizers
from the target object. When the `metadata.finalizers` field is empty,
Kubernetes considers the deletion complete and deletes the object.

You can use finalizers to control garbage collection
of resources. For example, you can define a finalizer to clean up related
API resources or infrastructure before the controller
deletes the object being finalized.

## FlexVolume

*id: `flexvolume` · tags: storage · [page de référence](https://kubernetes.io/docs/concepts/storage/volumes/#flexvolume)*

FlexVolume is a deprecated interface for creating out-of-tree volume plugins. The Container Storage Interface is a newer interface that addresses several problems with FlexVolume.

FlexVolumes enable users to write their own drivers and add support for their volumes in Kubernetes. FlexVolume driver binaries and dependencies must be installed on host machines. This requires root access. The Storage SIG suggests implementing a CSI driver if possible since it addresses the limitations with FlexVolumes.

* [FlexVolume in the Kubernetes documentation](https://kubernetes.io/docs/concepts/storage/volumes/#flexvolume)
* [More information on FlexVolumes](https://github.com/kubernetes/community/blob/main/contributors/devel/sig-storage/flexvolume.md)
* [Volume Plugin FAQ for Storage Vendors](https://github.com/kubernetes/community/blob/main/sig-storage/volume-plugin-faq.md)

## Garbage Collection

*id: `garbage-collection` · tags: fundamental, operation · [page de référence](https://kubernetes.io/docs/concepts/architecture/garbage-collection/)*

Garbage collection is a collective term for the various mechanisms Kubernetes uses to clean up
cluster resources.

Kubernetes uses garbage collection to clean up resources like
[unused containers and images](https://kubernetes.io/docs/concepts/architecture/garbage-collection/#containers-images),
[failed Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/#pod-garbage-collection),
[objects owned by the targeted resource](https://kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/),
[completed Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/ttlafterfinished/), and resources
that have expired or failed.

## Gateway API

*id: `gateway-api` · tags: networking, architecture, extension · [page de référence](https://kubernetes.io/docs/concepts/services-networking/gateway/)*

A family of API kinds for modeling service networking in Kubernetes.

Gateway API provides a family of extensible, role-oriented, protocol-aware
API kinds for modeling service networking in Kubernetes.

## Group Version Resource

*id: `gvr` · aka: GVR · tags: architecture*

Means of representing specific Kubernetes APIs uniquely.

Group Version Resources (GVRs) specify the API group, API version, and _resource_ (name for the object kind as it appears in the URI) associated with accessing a particular id of object in Kubernetes.
GVRs let you define and distinguish different Kubernetes objects, and to specify a way of accessing
objects that is stable even as APIs change.

In this usage, _resource_ refers to an HTTP resource. Because some APIs are namespaced, a GVR may
not refer to a specific API resource.

## Helm Chart

*id: `helm-chart` · tags: tool · [page de référence](https://helm.sh/docs/topics/charts/)*

A package of pre-configured Kubernetes configurations that can be managed with the Helm tool.

Charts provide a reproducible way of creating and sharing Kubernetes applications.
A single chart can be used to deploy something simple, like a memcached Pod, or something complex, like a full web app stack with HTTP servers, databases, caches, and so on.

## Horizontal Pod Autoscaler

*id: `horizontal-pod-autoscaler` · aka: HPA · tags: operation · [page de référence](docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)*

An object that automatically scales the number of Pod replicas,
based on targeted resource utilization or custom metric targets.

HorizontalPodAutoscaler (HPA) is typically used with Deployments, or ReplicaSets. It cannot be applied to objects that cannot be scaled, for example DaemonSets.

## HostAliases

*id: `HostAliases` · tags: operation · [page de référence](https://kubernetes.io/docs/reference/generated/kubernetes-api/{{< param "version" >}}/#hostalias-v1-core)*

A HostAliases is a mapping between the IP address and hostname to be injected into a Pod's hosts file.

[HostAliases](https://kubernetes.io/docs/reference/generated/kubernetes-api//#hostalias-v1-core) is an optional list of hostnames and IP addresses that will be injected into the Pod's hosts file if specified. This is only valid for non-hostNetwork Pods.

## Image

*id: `image` · tags: fundamental*

Stored instance of a Container that holds a set of software needed to run an application.

A way of packaging software that allows it to be stored in a container registry, pulled to a local system, and run as an application. Meta data is included in the image that can indicate what executable to run, who built it, and other information.

## Immutable Infrastructure

*id: `immutable-infrastructure` · tags: architecture*

Immutable Infrastructure refers to computer infrastructure (virtual machines, containers, network appliances) that cannot be changed once deployed.

Immutability can be enforced by an automated process that overwrites unauthorized changes or through a system that won’t allow changes in the first place.
Containers are a good example of immutable infrastructure because persistent changes to containers
can only be made by creating a new version of the container or recreating the existing container from its image.

By preventing or identifying unauthorized changes, immutable infrastructures make it easier to identify and mitigate security risks. 
Operating such a system becomes a lot more straightforward because administrators can make assumptions about it.
After all, they know no one made mistakes or changes they forgot to communicate.
Immutable infrastructure goes hand-in-hand with infrastructure as code where all automation needed
to create infrastructure is stored in version control (such as Git).
This combination of immutability and version control means that there is a durable audit log of every authorized change to a system.

## Ingress

*id: `ingress` · tags: networking, architecture, extension · [page de référence](https://kubernetes.io/docs/concepts/services-networking/ingress/)*

An API object that manages external access to the services in a cluster, typically HTTP.

Ingress may provide load balancing, SSL termination and name-based virtual hosting.

## Init Container

*id: `init-container` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)*

One or more initialization containers that must run to completion before any app containers run.

Initialization (init) containers are like regular app containers, with one difference: init containers must run to completion before any app containers can start. Init containers run in series: each init container must run to completion before the next init container begins.

Unlike sidecar containers, init containers do not remain running after Pod startup.

For more information, read [init containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/).

## Istio

*id: `istio` · tags: networking, architecture, extension · [page de référence](https://istio.io/latest/about/service-mesh/#what-is-istio)*

An open platform (not Kubernetes-specific) that provides a uniform way to integrate microservices, manage traffic flow, enforce policies, and aggregate telemetry data.

Adding Istio does not require changing application code. It is a layer of infrastructure between a service and the network, which when combined with service deployments, is commonly referred to as a service mesh. Istio's control plane abstracts away the underlying cluster management platform, which may be Kubernetes, Mesosphere, etc.

## Job

*id: `job` · tags: fundamental, core-object, workload · [page de référence](https://kubernetes.io/docs/concepts/workloads/controllers/job/)*

A finite or batch task that runs to completion.

Creates one or more Pod objects and ensures that a specified number of them successfully terminate. As Pods successfully complete, the Job tracks the successful completions.

## JSON Web Token (JWT)

*id: `jwt` · tags: security, architecture · [page de référence](https://www.rfc-editor.org/rfc/rfc7519)*

A means of representing claims to be transferred between two parties.

JWTs can be digitally signed and encrypted. Kubernetes uses JWTs as
authentication tokens to verify the identity of entities that want to perform
actions in a cluster.

## kOps (Kubernetes Operations)

*id: `kops` · tags: tool, operation · [page de référence](https://kubernetes.io/docs/setup/production-environment/kops/)*

`kOps` will not only help you create, destroy, upgrade and maintain production-grade, highly available, Kubernetes cluster, but it will also provision the necessary cloud infrastructure.

AWS (Amazon Web Services) is currently officially supported, with DigitalOcean, GCE and OpenStack in beta support, and Azure in alpha.


`kOps` is an automated provisioning system:
  * Fully automated installation
  * Uses DNS to identify clusters
  * Self-healing: everything runs in Auto-Scaling Groups
  * Multiple OS support (Amazon Linux, Debian, Flatcar, RHEL, Rocky and Ubuntu)
  * High-Availability support
  * Can directly provision, or generate terraform manifests

## kube-controller-manager

*id: `kube-controller-manager` · tags: architecture, fundamental · [page de référence](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/)*

Control plane component that runs controller processes.

Logically, each controller is a separate process, but to reduce complexity, they are all compiled into a single binary and run in a single process.

## kube-proxy

*id: `kube-proxy` · tags: fundamental, networking · [page de référence](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/)*

kube-proxy is a network proxy that runs on each
node in your cluster,
implementing part of the Kubernetes
Service concept.

[kube-proxy](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/)
maintains network rules on nodes. These network rules allow network
communication to your Pods from network sessions inside or outside of
your cluster.

kube-proxy uses the operating system packet filtering layer if there is one
and it's available. Otherwise, kube-proxy forwards the traffic itself.

## kube-scheduler

*id: `kube-scheduler` · tags: architecture · [page de référence](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-scheduler/)*

Control plane component that watches for newly created
Pods with no assigned
node, and selects a node for them
to run on.

Factors taken into account for scheduling decisions include:
individual and collective resource
requirements, hardware/software/policy constraints, affinity and anti-affinity specifications,
data locality, inter-workload interference, and deadlines.

## Kubeadm

*id: `kubeadm` · tags: tool, operation · [page de référence](https://kubernetes.io/docs/reference/setup-tools/kubeadm/)*

A tool for quickly installing Kubernetes and setting up a secure cluster.

You can use kubeadm to install both the control plane and the worker node components.

## Kubectl

*id: `kubectl` · aka: kubectl · tags: tool, fundamental · [page de référence](https://kubernetes.io/docs/reference/kubectl/)*

Command line tool for communicating with a Kubernetes cluster's
control plane,
using the Kubernetes API.

You can use `kubectl` to create, inspect, update, and delete Kubernetes objects.

<!-- localization note: OK to omit the rest of this entry -->
In English, `kubectl` is (officially) pronounced /kjuːb/ /kənˈtɹəʊl/ (like "cube control").

## Kubelet

*id: `kubelet` · tags: fundamental · [page de référence](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet)*

An agent that runs on each node in the cluster. It makes sure that containers are running in a Pod.

The [kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/) takes a set of PodSpecs that 
are provided through various mechanisms and ensures that the containers described in those 
PodSpecs are running and healthy. The kubelet doesn't manage containers which were not created by 
Kubernetes.

## Kubernetes API

*id: `kubernetes-api` · tags: fundamental, architecture · [page de référence](https://kubernetes.io/docs/concepts/overview/kubernetes-api/)*

The HTTP API that lets users, cluster components, and external components communicate with one another and query or manipulate the state of Kubernetes objects.

Kubernetes resources and "records of intent" are all stored as API objects, and modified via RESTful calls to the API. The API allows configuration to be managed in a declarative way. Users can interact with the Kubernetes API directly, or via tools like `kubectl`. The core Kubernetes API is flexible and can also be extended to support custom resources.

## Label

*id: `label` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels)*

Tags objects with identifying attributes that are meaningful and relevant to users.

Labels are key/value pairs that are attached to objects such as Pods. They are used to organize and to select subsets of objects.

## LimitRange

*id: `limitrange` · tags: core-object, fundamental, architecture · [page de référence](https://kubernetes.io/docs/concepts/policy/limit-range/)*

Constraints resource consumption per container or Pod,
specified for a particular namespace.

A [LimitRange](https://kubernetes.io/docs/concepts/policy/limit-range/) either limits the quantity of API resources
that can be created (for a particular resource type),
or the amount of infrastructure resources
that may be requested/consumed by individual containers or Pods within a namespace.

## Logging

*id: `logging` · tags: architecture, fundamental · [page de référence](https://kubernetes.io/docs/concepts/cluster-administration/logging/)*

Logs are the list of events that are logged by cluster or application.

Application and systems logs can help you understand what is happening inside your cluster. The logs are particularly useful for debugging problems and monitoring cluster activity.

## Managed Service

*id: `managed-service` · tags: extension*

A software offering maintained by a third-party provider.

Some examples of Managed Services are AWS EC2, Azure SQL Database, and
GCP Pub/Sub, but they can be any software offering that can be used by an application.

## Manifest

*id: `manifest` · tags: fundamental*

Specification of a Kubernetes API object in [JSON](https://www.json.org/json-en.html)
or [YAML](https://yaml.org/) format.

A manifest specifies the desired state of an object that Kubernetes will maintain when you apply the manifest.
For YAML format, each file can contain multiple manifests.

## Master

*id: `master` · tags: fundamental*

Legacy term, used as synonym for nodes hosting the control plane.

The term is still being used by some provisioning tools, such as kubeadm, and managed services, to label nodes with `kubernetes.io/role` and control placement of control plane pods.

## Member

*id: `member` · tags: community*

A continuously active contributor in the K8s community.

Members can have issues and PRs assigned to them and participate in special interest groups (SIGs) through GitHub teams. Pre-submit tests are automatically run for members' PRs. A member is expected to remain an active contributor to the community.

## Minikube

*id: `minikube` · tags: fundamental, tool · [page de référence](https://kubernetes.io/docs/tasks/tools/#minikube)*

A tool for running Kubernetes locally.

Minikube runs an all-in-one or a multi-node local Kubernetes cluster inside a VM on your computer.
You can use Minikube to
[try Kubernetes in a learning environment](https://kubernetes.io/docs/tasks/tools/#minikube).

## Mirror Pod

*id: `mirror-pod` · tags: fundamental*

A pod object that a kubelet uses
 to represent a static pod

When the kubelet finds a static pod in its configuration, it automatically tries to
create a Pod object on the Kubernetes API server for it. This means that the pod
will be visible on the API server, but cannot be controlled from there.

(For example, removing a mirror pod will not stop the kubelet daemon from running it).

## Mixed Version Proxy (MVP)

*id: `mvp` · aka: MVP · tags: architecture · [page de référence](https://kubernetes.io/docs/concepts/architecture/mixed-version-proxy/)*

Feature to let a kube-apiserver proxy a resource request to a different peer API server.

When a cluster has multiple API servers running different versions of Kubernetes, this
feature enables resource
requests to be served by the correct API server.

MVP is disabled by default and can be activated by enabling
the [feature gate](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/) named `UnknownVersionInteroperabilityProxy` when 
the API Server is started.

## Name

*id: `name` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/overview/working-with-objects/names)*

A client-provided string that refers to an object in a resource
URL, such as `/api/v1/pods/some-name`.

Only one object of a given kind can have a given name at a time. However, if you delete the object, you can make a new object with the same name.

## Namespace

*id: `namespace` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces)*

An abstraction used by Kubernetes to support isolation of groups of API resources
within a single cluster.

Namespaces are used to organize objects in a cluster and provide a way to divide cluster resources. Names of resources need to be unique within a namespace, but not across namespaces. Namespace-based scoping is applicable only for namespaced resources _(for example: Pods, Deployments, Services)_ and not for cluster-wide resources _(for example: StorageClasses, Nodes, PersistentVolumes)_.

## Network Policy

*id: `network-policy` · tags: networking, architecture, extension, core-object · [page de référence](https://kubernetes.io/docs/concepts/services-networking/network-policies/)*

A specification of how groups of Pods are allowed to communicate with each other and with other network endpoints.

NetworkPolicies help you declaratively configure which Pods are allowed to connect to each other, which namespaces are allowed to communicate,
and more specifically which port numbers to enforce each policy on. NetworkPolicy objects use labels
to select Pods and define rules which specify what traffic is allowed to the selected Pods.

NetworkPolicies are implemented by a supported network plugin provided by a network provider.
Be aware that creating a NetworkPolicy object without a controller to implement it will have no effect.

## Node

*id: `node` · tags: core-object, fundamental · [page de référence](https://kubernetes.io/docs/concepts/architecture/nodes/)*

A node is a worker machine in Kubernetes.

A worker node may be a VM or physical machine, depending on the cluster. It has local daemons or services necessary to run Pods and is managed by the control plane. The daemons on a node include kubelet, kube-proxy, and a container runtime implementing the CRI such as Docker.

In early Kubernetes versions, Nodes were called "Minions".

## Node-pressure eviction

*id: `node-pressure-eviction` · aka: kubelet eviction · tags: operation · [page de référence](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)*

Node-pressure eviction is the process by which the kubelet proactively terminates
pods to reclaim resource
on nodes.

The kubelet monitors resources like CPU, memory, disk space, and filesystem 
inodes on your cluster's nodes. When one or more of these resources reach
specific consumption levels, the kubelet can proactively fail one or more pods
on the node to reclaim resources and prevent starvation. 

Node-pressure eviction is not the same as [API-initiated eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/).

## Object

*id: `object` · tags: architecture, fundamental · [page de référence](https://kubernetes.io/docs/concepts/overview/working-with-objects/#kubernetes-objects)*

An entity in the Kubernetes system. An object is an
API resource that the Kubernetes API
uses to represent the state of your cluster.

A Kubernetes object is typically a “record of intent”—once you create the object, the Kubernetes
control plane works constantly to ensure
that the item it represents actually exists.
By creating an object, you're effectively telling the Kubernetes system what you want that part of
your cluster's workload to look like; this is your cluster's desired state.

## Operator pattern

*id: `operator-pattern` · tags: architecture · [page de référence](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)*

The [operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/) is a system
design that links a Controller to one or more custom
resources.

You can extend Kubernetes by adding controllers to your cluster, beyond the built-in
controllers that come as part of Kubernetes itself.

If a running application acts as a controller and has API access to carry out tasks
against a custom resource that's defined in the control plane, that's an example of
the Operator pattern.

## Persistent Volume

*id: `persistent-volume` · tags: core-object, storage · [page de référence](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)*

An API object that represents a piece of storage in the cluster. Representation of as a general, pluggable storage
resource that can persist beyond the lifecycle of any
individual Pod.

PersistentVolumes (PVs) provide an API that abstracts details of how storage is provided from how it is consumed.
PVs are used directly in scenarios where storage can be created ahead of time (static provisioning).
For scenarios that require on-demand storage (dynamic provisioning), PersistentVolumeClaims (PVCs) are used instead.

## Persistent Volume Claim

*id: `persistent-volume-claim` · tags: core-object, storage · [page de référence](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims)*

Claims storage resources defined in a
PersistentVolume, so that the storage can be mounted as
a volume in a container.

Specifies the amount of storage, how the storage will be accessed (read-only, read-write and/or exclusive) and how it is reclaimed (retained, recycled or deleted). Details of the storage itself are described in the PersistentVolume object.

## Platform Developer

*id: `platform-developer` · tags: user-type*

A person who customizes the Kubernetes platform to fit the needs of their project.

A platform developer may, for example, use [Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/) or
[Extend the Kubernetes API with the aggregation layer](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/apiserver-aggregation/)
to add functionality to their instance of Kubernetes, specifically for their application.
Some Platform Developers are also contributors and
develop extensions which are contributed to the Kubernetes community.
Others develop closed-source commercial or site-specific extensions.

## Pod

*id: `pod` · tags: core-object, fundamental · [page de référence](https://kubernetes.io/docs/concepts/workloads/pods/)*

The smallest and simplest Kubernetes object. A Pod represents a set of running containers on your cluster.

A Pod is typically set up to run a single primary container. It can also run optional sidecar containers that add supplementary features like logging. Pods are commonly managed by a Deployment.

## Pod Disruption

*id: `pod-disruption` · tags: operation · [page de référence](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)*

[Pod disruption](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) is the process by which 
Pods on Nodes are terminated either voluntarily or involuntarily.

Voluntary disruptions are started intentionally by application owners or cluster 
administrators. Involuntary disruptions are unintentional and can be triggered by 
unavoidable issues like Nodes running out of resources,
or by accidental deletions.

## Pod Disruption Budget

*id: `pod-disruption-budget` · aka: PDB · tags: operation · [page de référence](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)*

A [Pod Disruption Budget](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) allows an 
 application owner to create an object for a replicated application, that ensures 
 a certain number or percentage of Pods
 with an assigned label will not be voluntarily evicted at any point in time.

Involuntary disruptions cannot be prevented by PDBs; however they 
do count against the budget.

## Pod Lifecycle

*id: `pod-lifecycle` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)*

The sequence of states through which a Pod passes during its lifetime.

The [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) is defined by the states or phases of a Pod. There are five possible Pod phases: Pending, Running, Succeeded, Failed, and Unknown. A high-level description of the Pod state is summarized in the [PodStatus](https://kubernetes.io/docs/reference/generated/kubernetes-api//#podstatus-v1-core) `phase` field.

## Pod Priority

*id: `pod-priority` · tags: operation · [page de référence](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#pod-priority)*

Pod Priority indicates the importance of a Pod relative to other Pods.

[Pod Priority](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#pod-priority) gives the ability to set scheduling priority of a Pod to be higher and lower than other Pods — an important feature for production clusters workload.

## Pod Security Policy

*id: `pod-security-policy` · tags: security · [page de référence](https://kubernetes.io/docs/concepts/security/pod-security-policy/)*

A former Kubernetes API that enforced security restrictions during Pod creation and updates.

PodSecurityPolicy was deprecated as of Kubernetes v1.21, and removed in v1.25.
As an alternative, use [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/) or a 3rd party admission plugin.

## PodGroup

*id: `podgroup` · tags: core-object, workload · [page de référence](https://kubernetes.io/docs/concepts/workloads/podgroup-api/)*

A PodGroup is a runtime object that represents a group of Pods scheduled
together as a single unit. While the
[Workload API](https://kubernetes.io/docs/concepts/workloads/workload-api/) defines scheduling policy
templates, PodGroups are the runtime counterparts that carry both the policy and
the scheduling status for a specific instance of that group.

## PodTemplate

*id: `pod-template` · aka: pod template · tags: core-object*

An API object that defines a template for creating Pods.
The PodTemplate API is also embedded in API definitions for workload management, such as 
Deployment or
StatefulSets.

Pod templates allow you to define common metadata (such as labels, or a template for the name of a
new Pod) as well as to specify a pod's desired state.
[Workload management](https://kubernetes.io/docs/concepts/workloads/controllers/) controllers use Pod templates
(embedded into another object, such as a Deployment or StatefulSet)
to define and manage one or more Pods.
When there can be multiple Pods based on the same template, these are called
replicas.
Although you can create a PodTemplate object directly, you rarely need to do so.

## Preemption

*id: `preemption` · tags: operation · [page de référence](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#preemption)*

Preemption logic in Kubernetes helps a pending Pod to find a suitable Node by evicting low priority Pods existing on that Node.

If a Pod cannot be scheduled, the scheduler tries to [preempt](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#preemption) lower priority Pods to make scheduling of the pending Pod possible.

## PriorityClass

*id: `priority-class` · tags: core-object · [page de référence](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass)*

A PriorityClass is a named class for the scheduling priority that should be assigned to a Pod
in that class.

A [PriorityClass](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#how-to-use-priority-and-preemption)
is a non-namespaced object mapping a name to an integer priority, used for a Pod. The name is
specified in the `metadata.name` field, and the priority value in the `value` field. Priorities range from
-2147483648 to 1000000000 inclusive. Higher values indicate higher priority.

## Probe

*id: `probe` · tags: tool · [page de référence](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#container-probes)*

A check that the kubelet periodically performs against a container that is 
running in a pod, that will define container's state and health and informing container's lifecycle.

To learn more, read [container probes](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#container-probes).

## Proxy

*id: `proxy` · tags: networking*

In computing, a proxy is a server that acts as an intermediary for a remote
service.

A client interacts with the proxy; the proxy copies the client's data to the
actual server; the actual server replies to the proxy; the proxy sends the
actual server's reply to the client.

[kube-proxy](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/) is a
network proxy that runs on each node in your cluster, implementing part of
the Kubernetes Service concept.

You can run kube-proxy as a plain userland proxy service. If your operating
system supports it, you can instead run kube-proxy in a hybrid mode that
achieves the same overall effect using less system resources.

## QoS Class

*id: `qos-class` · tags: fundamental, architecture · [page de référence](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)*

QoS Class (Quality of Service Class) provides a way for Kubernetes to classify Pods within the cluster into several classes and make decisions about scheduling and eviction.

QoS Class of a Pod is set at creation time based on its infrastructure resource
requests and limits settings. QoS classes are used to make decisions about Pods scheduling and eviction.
Kubernetes can assign one of the following  QoS classes to a Pod: `Guaranteed`, `Burstable` or `BestEffort`.

## Quantity

*id: `quantity` · tags: fundamental*

A whole-number representation of small or large numbers using [SI](https://en.wikipedia.org/wiki/International_System_of_Units) suffixes.

Quantities are representations of small or large numbers using a compact,
whole-number notation with SI suffixes.  Fractional numbers are represented
using milli units, while large numbers can be represented using kilo,
mega, or giga units.

For instance, the number `1.5` is represented as `1500m`, while the number `1000`
can be represented as `1k`, and `1000000` as `1M`. You can also specify
[binary-notation](https://en.wikipedia.org/wiki/Binary_prefix) suffixes; the number 2048 can be written as `2Ki`.

The accepted decimal (power-of-10) units are `m` (milli), `k` (kilo,
intentionally lowercase), `M` (mega), `G` (giga), `T` (tera), `P` (peta),
`E` (exa).

The accepted binary (power-of-2) units are `Ki` (kibi), `Mi` (mebi), `Gi` (gibi),
`Ti` (tebi), `Pi` (pebi), `Ei` (exbi).

## RBAC (Role-Based Access Control)

*id: `rbac` · tags: security, fundamental · [page de référence](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)*

Manages authorization decisions, allowing admins to dynamically configure access policies through the Kubernetes API.

RBAC utilizes four kinds of Kubernetes objects:

Role
: Defines permission rules in a specific namespace.

ClusterRole
: Defines permission rules cluster-wide.

RoleBinding
: Grants the permissions defined in a role to a set of users in a specific namespace.

ClusterRoleBinding
: Grants the permissions defined in a role to a set of users cluster-wide.

For more information, see [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/).

## Replica

*id: `replica` · tags: fundamental, workload*

A copy or duplicate of a Pod or
a set of pods. Replicas ensure high availability, scalability, and fault tolerance
by maintaining multiple identical instances of a pod.

Replicas are commonly used in Kubernetes to achieve the desired application state and reliability.
They enable workload scaling and distribution across multiple nodes in a cluster.

By defining the number of replicas in a Deployment or ReplicaSet, Kubernetes ensures that
the specified number of instances are running, automatically adjusting the count as needed.

Replica management allows for efficient load balancing, rolling updates, and
self-healing capabilities in a Kubernetes cluster.

## ReplicaSet

*id: `replica-set` · tags: fundamental, core-object, workload · [page de référence](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)*

A ReplicaSet (aims to) maintain a set of replica Pods running at any given time.

Workload objects such as Deployment make use of ReplicaSets
to ensure that the configured number of Pods are
running in your cluster, based on the spec of that ReplicaSet.

## ReplicationController

*id: `replication-controller` · tags: workload, core-object*

A workload management object
that manages a replicated application, ensuring that
a specific number of instances of a Pod are running.

The control plane ensures that the defined number of Pods are running, even if some
Pods fail, if you delete Pods manually, or if too many are started by mistake.


ReplicationController is deprecated. See
Deployment, which is similar.

## Resource (infrastructure)

*id: `infrastructure-resource` · tags: architecture*

Capabilities provided to one or more nodes (CPU, memory, GPUs, etc), and made available for consumption by
Pods running on those nodes.

Kubernetes also uses the term _resource_ to describe an API resource.

Computers provide fundamental hardware facilities: processing power, storage memory, network, etc.
These resources have finite capacity, measured in a unit applicable to that resource (number of CPUs, bytes of memory, etc).
Kubernetes abstracts common [resources](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
for allocation to workloads and utilizes operating system primitives (for example, Linux cgroups) to manage consumption by workloads).

You can also use [dynamic resource allocation](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/) to
manage complex resource allocations automatically.

## ResourceClaim

*id: `resourceclaim` · tags: workload · [page de référence](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#resourceclaims-templates)*

Describes the resources that a workload needs, such as
devices. ResourceClaims are
used in
[dynamic resource allocation (DRA)](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/)
to provide Pods with access to a specific resource.

ResourceClaims can be created by workload operators or generated by Kubernetes
based on a
ResourceClaimTemplate.

## ResourceClaimTemplate

*id: `resourceclaimtemplate` · tags: workload · [page de référence](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/#resourceclaims-templates)*

Defines a template that Kubernetes uses to create
ResourceClaims.
ResourceClaimTemplates are used in
[dynamic resource allocation (DRA)](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/)
to provide _per-Pod or per-PodGroup access to separate, similar resources_.

When a ResourceClaimTemplate is referenced in a workload specification,
Kubernetes automatically creates ResourceClaim objects based on the template.
Each ResourceClaim is bound to a specific Pod or PodGroup. When the Pod
terminates or the PodGroup is deleted, Kubernetes deletes the corresponding
ResourceClaim. PodGroup ResourceClaimTemplates require the
[`DRAWorkloadResourceClaims`](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/#DRAWorkloadResourceClaims)
feature to be enabled.

## ResourceQuota

*id: `resource-quota` · tags: fundamental, operation, architecture · [page de référence](https://kubernetes.io/docs/concepts/policy/resource-quotas/)*

Object that constrains aggregate resource
consumption, per Namespace.

A ResourceQuota can either limit the quantity of API resources
that can be created in a namespace by type, or it can set a limit on the total amount of
infrastructure resources
that may be consumed on behalf of the namespace (and the objects within it).

## ResourceSlice

*id: `resourceslice` · tags: workload · [page de référence](https://kubernetes.io/docs/reference/kubernetes-api/resource/resource-slice-v1/)*

Represents one or more infrastructure resources, such as
devices, that are attached to
nodes. Drivers create and manage ResourceSlices in the cluster. ResourceSlices
are used for
[dynamic resource allocation (DRA)](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/).

When a ResourceClaim is
created, Kubernetes uses ResourceSlices to find nodes that have access to
resources that can satisfy the claim. Kubernetes allocates resources to the
ResourceClaim and schedules the Pod onto a node that can access the resources.

## Reviewer

*id: `reviewer` · tags: community*

A person who reviews code for quality and correctness on some part of the project.

Reviewers are knowledgeable about both the codebase and software engineering principles. Reviewer status is scoped to a part of the codebase.

## Secret

*id: `secret` · tags: core-object, security · [page de référence](https://kubernetes.io/docs/concepts/configuration/secret/)*

Stores sensitive information, such as passwords, OAuth tokens, and SSH keys.

Secrets give you more control over how sensitive information is used and reduces
the risk of accidental exposure. Secret values are encoded as base64 strings and
are stored unencrypted by default, but can be configured to be
[encrypted at rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/#ensure-all-secrets-are-encrypted).

A Pod can reference the Secret in
a variety of ways, such as in a volume mount or as an environment variable.
Secrets are designed for confidential data and
[ConfigMaps](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/) are
designed for non-confidential data.

## Security Context

*id: `security-context` · tags: security · [page de référence](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)*

The `securityContext` field defines privilege and access control settings for
a Pod or
container.

In a `securityContext`, you can define: the user that processes run as,
the group that processes run as, and privilege settings.
You can also configure security policies (for example: SELinux, AppArmor or seccomp).

The `PodSpec.securityContext` setting applies to all containers in a Pod.

## Selector

*id: `selector` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)*

Allows users to filter a list of API resources
 based on labels.

Selectors are applied when querying lists of resources to filter them by labels.

## Service

*id: `service` · tags: fundamental, core-object · [page de référence](https://kubernetes.io/docs/concepts/services-networking/service/)*

A method for exposing a network application that is running as one or more
Pods in your cluster.

The set of Pods targeted by a Service is (usually) determined by a
selector. If more Pods are added or removed,
the set of Pods matching the selector will change. The Service makes sure that network traffic
can be directed to the current set of Pods for the workload.

Kubernetes Services either use IP networking (IPv4, IPv6, or both), or reference an external name in
the Domain Name System (DNS).

The Service abstraction enables other mechanisms, such as Ingress and Gateway.

## Service Catalog

*id: `service-catalog` · tags: extension*

A former extension API that enabled applications running in Kubernetes clusters to easily use external managed software offerings, such as a datastore service offered by a cloud provider.

It provided a way to list, provision, and bind with external Managed Services without needing detailed knowledge about how those services would be created or managed.

## ServiceAccount

*id: `service-account` · tags: fundamental, core-object · [page de référence](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)*

Provides an identity for processes that run in a Pod.

When processes inside Pods access the cluster, they are authenticated by the API server as a particular service account, for example, `default`. When you create a Pod, if you do not specify a service account, it is automatically assigned the default service account in the same Namespace.

## Shuffle-sharding

*id: `shuffle-sharding` · tags: fundamental*

A technique for assigning requests to queues that provides better isolation than hashing modulo the number of queues.

We are often concerned with insulating different flows of requests
from each other, so that a high-intensity flow does not crowd out low-intensity flows.
A simple way to put requests into queues is to hash some
characteristics of the request, modulo the number of queues, to get
the index of the queue to use. The hash function uses as input
characteristics of the request that align with flows. For example, in
the Internet this is often the 5-tuple of source and destination
address, protocol, and source and destination port.

That simple hash-based scheme has the property that any high-intensity flow
will crowd out all the low-intensity flows that hash to the same queue.
Providing good insulation for a large number of flows requires a large
number of queues, which is problematic. Shuffle-sharding is a more
nimble technique that can do a better job of insulating the low-intensity
flows from the high-intensity flows. The terminology of shuffle-sharding uses
the metaphor of dealing a hand from a deck of cards; each queue is a
metaphorical card. The shuffle-sharding technique starts with hashing
the flow-identifying characteristics of the request, to produce a hash
value with dozens or more of bits. Then the hash value is used as a
source of entropy to shuffle the deck and deal a hand of cards
(queues). All the dealt queues are examined, and the request is put
into one of the examined queues with the shortest length. With a
modest hand size, it does not cost much to examine all the dealt cards
and a given low-intensity flow has a good chance to dodge the effects of a
given high-intensity flow. With a large hand size it is expensive to examine
the dealt queues and more difficult for the low-intensity flows to dodge the
collective effects of a set of high-intensity flows. Thus, the hand size
should be chosen judiciously.

## Sidecar Container

*id: `sidecar-container` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)*

One or more containers that are typically started before any app containers run.

Sidecar containers are like regular app containers, but with a different purpose: the sidecar provides a Pod-local service to the main app container.
Unlike init containers, sidecar containers
continue running after Pod startup.

Read [Sidecar containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) for more information.

## SIG (special interest group)

*id: `sig` · tags: community · [page de référence](https://github.com/kubernetes/community/blob/main/sig-list.md#special-interest-groups)*

Community members who collectively manage an ongoing piece or aspect of the larger Kubernetes open source project.

Members within a SIG have a shared interest in advancing a specific area, such as architecture, API machinery, or documentation.
SIGs must follow the SIG [governance guidelines](https://github.com/kubernetes/community/blob/main/committee-steering/governance/sig-governance.md), but can have their own contribution policy and channels of communication.

For more information, see the [kubernetes/community](https://github.com/kubernetes/community) repo and the current list of [SIGs and Working Groups](https://github.com/kubernetes/community/blob/main/sig-list.md).

## Spec

*id: `spec` · tags: fundamental, architecture · [page de référence](https://kubernetes.io/docs/concepts/overview/working-with-objects/#object-spec-and-status)*

Defines how each object, like Pods or Services, should be configured and its desired state.

Almost every Kubernetes object includes two nested object fields that govern the object's configuration: the object spec and the object status. For objects that have a spec, you have to set this when you create the object, providing a description of the characteristics you want the resource to have: its desired state.

It varies for different objects like Pods, StatefulSets, and Services, detailing settings such as containers, volumes, replicas, ports,
and other specifications unique to each object type. This field encapsulates what state Kubernetes should maintain for the defined
object.

## StatefulSet

*id: `statefulset` · tags: fundamental, core-object, workload, storage · [page de référence](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)*

Manages the deployment and scaling of a set of Pods, *and provides guarantees about the ordering and uniqueness* of these Pods.

Like a Deployment, a StatefulSet manages Pods that are based on an identical container spec. Unlike a Deployment, a StatefulSet maintains a sticky identity for each of its Pods. These pods are created from the same spec, but are not interchangeable&#58; each has a persistent identifier that it maintains across any rescheduling.

If you want to use storage volumes to provide persistence for your workload, you can use a StatefulSet as part of the solution. Although individual Pods in a StatefulSet are susceptible to failure, the persistent Pod identifiers make it easier to match existing volumes to the new Pods that replace any that have failed.

## Static Pod

*id: `static-pod` · tags: fundamental · [page de référence](https://kubernetes.io/docs/tasks/configure-pod-container/static-pod/)*

A pod managed directly by the kubelet
 daemon on a specific node,

without the API server observing it.

Static Pods do not support ephemeral containers.

## Storage Class

*id: `storageclass` · tags: core-object, storage · [page de référence](https://kubernetes.io/docs/concepts/storage/storage-classes)*

A StorageClass provides a way for administrators to describe different available storage types.

StorageClasses can map to quality-of-service levels, backup policies, or to arbitrary policies determined by cluster administrators. Each StorageClass contains the fields `provisioner`, `parameters`, and `reclaimPolicy`, which are used when a Persistent Volume belonging to the class needs to be dynamically provisioned. Users can request a particular class using the name of a StorageClass object.

## Subject Alternative Name

*id: `san` · tags: security · [page de référence](https://datatracker.ietf.org/doc/html/rfc4985)*

Subject Alternative Name is an X.509 certificate
extension that allows identities to be bound to the subject of the certificate.

The [standard](https://datatracker.ietf.org/doc/html/rfc4985) defines identities represented
as an email address, a DNS name, an IP address or a Uniform Resource Identifier (URI).

## sysctl

*id: `sysctl` · tags: tool · [page de référence](https://kubernetes.io/docs/tasks/administer-cluster/sysctl-cluster/)*

`sysctl` is a semi-standardized interface for reading or changing the
 attributes of the running Unix kernel.

On Unix-like systems, `sysctl` is both the name of the tool that administrators
use to view and modify these settings, and also the system call that the tool
uses.

Container runtimes and
network plugins may rely on `sysctl` values being set a certain way.

## Taint

*id: `taint` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)*

A core object consisting of three required properties: key, value, and effect. Taints prevent the scheduling of Pods on nodes or node groups.

Taints and tolerations work together to ensure that pods are not scheduled onto inappropriate nodes. One or more taints are applied to a node. A node should only schedule a Pod with the matching tolerations for the configured taints.

## Toleration

*id: `toleration` · tags: core-object, fundamental · [page de référence](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)*

A core object consisting of three required properties: key, value, and effect. Tolerations enable the scheduling of pods on nodes or node groups that have matching taints.

Tolerations and taints work together to ensure that pods are not scheduled onto inappropriate nodes. One or more tolerations are applied to a pod. A toleration indicates that the pod is allowed (but not required) to be scheduled on nodes or node groups with matching taints.

## UID

*id: `uid` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/overview/working-with-objects/names)*

A Kubernetes systems-generated string to uniquely identify objects.

Every object created over the whole lifetime of a Kubernetes cluster has a distinct UID. It is intended to distinguish between historical occurrences of similar entities.

## Upstream (disambiguation)

*id: `upstream` · tags: community*

May refer to: core Kubernetes or the source repo from which a repo was forked.

* In the **Kubernetes Community**: Conversations often use *upstream* to mean the core Kubernetes codebase, which the general ecosystem, other code, or third-party tools rely upon. For example, [community members](#term-member) may suggest that a feature is moved upstream so that it is in the core codebase instead of in a plugin or third-party tool.
* In **GitHub** or **git**: The convention is to refer to a source repo as *upstream*, whereas the forked repo is considered *downstream*.

## user namespace

*id: `userns` · tags: security · [page de référence](https://man7.org/linux/man-pages/man7/user_namespaces.7.html)*

A kernel feature to emulate root. Used for "rootless containers".

User namespaces are a Linux kernel feature that allows a non-root user to
emulate superuser ("root") privileges,
for example in order to run containers without being a superuser outside the container.

User namespace is effective for mitigating damage of potential container break-out attacks.

In the context of user namespaces, the namespace is a Linux kernel feature, and not a
namespace in the Kubernetes sense
of the term.

<!-- TODO: https://kinvolk.io/blog/2020/12/improving-kubernetes-and-container-security-with-user-namespaces/ -->

## Volume

*id: `volume` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/storage/volumes/)*

A directory containing data, accessible to the containers in a Pod.

A Kubernetes volume lives as long as the Pod that encloses it. Consequently, a volume outlives any containers that run within the Pod, and data in the volume is preserved across container restarts.

See [storage](https://kubernetes.io/docs/concepts/storage/) for more information.

## Volume Plugin

*id: `volumeplugin` · tags: storage*

A Volume Plugin enables integration of storage within a Pod.

A Volume Plugin lets you attach and mount storage volumes for use by a Pod. Volume plugins can be _in tree_ or _out of tree_. _In tree_ plugins are part of the Kubernetes code repository and follow its release cycle. _Out of tree_ plugins are developed independently.

## Watch

*id: `watch` · tags: API verb, fundamental · [page de référence](https://kubernetes.io/docs/reference/using-api/api-concepts/#api-verbs)*

A verb that is used to track changes to an object in Kubernetes as a stream.
It is used for the efficient detection of changes.

A verb that is used to track changes to an object in Kubernetes as a stream. Watches allow
efficient detection of changes; for example, a
controller that needs to know whenever a
ConfigMap has changed can use a watch rather than polling.

See [Efficient Detection of Changes in API Concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/#efficient-detection-of-changes) for more information.

## WG (working group)

*id: `wg` · tags: community · [page de référence](https://github.com/kubernetes/community/blob/main/sig-list.md#master-working-group-list)*

Facilitates the discussion and/or implementation of a short-lived, narrow, or decoupled project for a committee, SIG, or cross-SIG effort.

Working groups are a way of organizing people to accomplish a discrete task.

For more information, see the [kubernetes/community](https://github.com/kubernetes/community) repo and the current list of [SIGs and working groups](https://github.com/kubernetes/community/blob/main/sig-list.md).

## Workload

*id: `workload` · tags: fundamental · [page de référence](https://kubernetes.io/docs/concepts/workloads/)*

A workload is an application running on Kubernetes.

Various core objects that represent different types or parts of a workload
include the DaemonSet, Deployment, Job, ReplicaSet, and StatefulSet objects.

For example, a workload that has a web server and a database might run the
database in one StatefulSet and the web server
in a Deployment.
