# Scheduling Policies

> Source: [https://kubernetes.io/docs/reference/scheduling/policies/](https://kubernetes.io/docs/reference/scheduling/policies/) · Kubernetes v1.37 official docs (kubernetes/website) · type: concept

In Kubernetes versions before v1.23, a scheduling policy can be used to specify the *predicates* and *priorities* process. For example, you can set a scheduling policy by
running `kube-scheduler --policy-config-file <filename>` or `kube-scheduler --policy-configmap <ConfigMap>`.

This scheduling policy is not supported since Kubernetes v1.23. Associated flags `policy-config-file`, `policy-configmap`, `policy-configmap-namespace` and `use-legacy-policy-config` are also not supported. Instead, use the [Scheduler Configuration](https://kubernetes.io/docs/reference/scheduling/config/) to achieve similar behavior.

## What's next

* Learn about [scheduling](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)
* Learn about [kube-scheduler Configuration](https://kubernetes.io/docs/reference/scheduling/config/)
* Read the [kube-scheduler configuration reference (v1)](https://kubernetes.io/docs/reference/config-api/kube-scheduler-config.v1/)
