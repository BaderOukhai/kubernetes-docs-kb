# ControllerManagerLeaderMigration

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ControllerManagerLeaderMigration/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ControllerManagerLeaderMigration/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables Leader Migration for
[kube-controller-manager](https://kubernetes.io/docs/tasks/administer-cluster/controller-manager-leader-migration/#initial-leader-migration-configuration) and
[cloud-controller-manager](https://kubernetes.io/docs/tasks/administer-cluster/controller-manager-leader-migration/#deploy-cloud-controller-manager)
which allows a cluster operator to live migrate
controllers from the kube-controller-manager into an external controller-manager
(e.g. the cloud-controller-manager) in an HA cluster without downtime.
