# LegacyNodeRoleBehavior

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/LegacyNodeRoleBehavior/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/LegacyNodeRoleBehavior/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

When disabled, legacy behavior in service load balancers and
node disruption will ignore the `node-role.kubernetes.io/master` label in favor of the
feature-specific labels provided by `NodeDisruptionExclusion` and `ServiceNodeExclusion`.
