# Use Antrea for NetworkPolicy

> Source: [https://kubernetes.io/docs/tasks/administer-cluster/network-policy-provider/antrea-network-policy/](https://kubernetes.io/docs/tasks/administer-cluster/network-policy-provider/antrea-network-policy/) · Kubernetes v1.37 official docs (kubernetes/website) · type: task

This page shows how to install and use Antrea CNI plugin on Kubernetes.
For background on Project Antrea, read the [Introduction to Antrea](https://antrea.io/docs/).

## Before you begin

You need to have a Kubernetes cluster. Follow the
[kubeadm getting started guide](https://kubernetes.io/docs/reference/setup-tools/kubeadm/) to bootstrap one.

## Deploying Antrea with kubeadm

Follow [Getting Started](https://github.com/vmware-tanzu/antrea/blob/main/docs/getting-started.md) guide to deploy Antrea for kubeadm.

## What's next

Once your cluster is running, you can follow the [Declare Network Policy](https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/) to try out Kubernetes NetworkPolicy.
