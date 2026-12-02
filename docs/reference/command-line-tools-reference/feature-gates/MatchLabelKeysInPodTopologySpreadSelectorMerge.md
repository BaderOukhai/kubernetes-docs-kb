# MatchLabelKeysInPodTopologySpreadSelectorMerge

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/MatchLabelKeysInPodTopologySpreadSelectorMerge/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/MatchLabelKeysInPodTopologySpreadSelectorMerge/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable merging of selectors built from `matchLabelKeys` into `labelSelector` of 
[Pod topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).
This feature gate can be enabled when `matchLabelKeys` feature is enabled with the `MatchLabelKeysInPodTopologySpread` feature flag.
