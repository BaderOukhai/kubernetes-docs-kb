# NodeInclusionPolicyInPodTopologySpread

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/NodeInclusionPolicyInPodTopologySpread/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/NodeInclusionPolicyInPodTopologySpread/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable using `nodeAffinityPolicy` and `nodeTaintsPolicy` in
[Pod topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
when calculating pod topology spread skew.
