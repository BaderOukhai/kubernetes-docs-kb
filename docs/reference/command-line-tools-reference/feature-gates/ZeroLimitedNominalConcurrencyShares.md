# ZeroLimitedNominalConcurrencyShares

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ZeroLimitedNominalConcurrencyShares/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ZeroLimitedNominalConcurrencyShares/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Allow [priority & fairness](https://kubernetes.io/docs/concepts/cluster-administration/flow-control/)
in the API server to use a zero value for the `nominalConcurrencyShares` field of
the `limited` section of a priority level.
