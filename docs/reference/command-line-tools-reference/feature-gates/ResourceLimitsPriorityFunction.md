# ResourceLimitsPriorityFunction

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ResourceLimitsPriorityFunction/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ResourceLimitsPriorityFunction/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable a scheduler priority function that
assigns a lowest possible score of 1 to a node that satisfies at least one of
the input Pod's cpu and memory limits. The intent is to break ties between
nodes with same scores.
