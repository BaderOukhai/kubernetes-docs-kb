# EtcdRangeStream

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/EtcdRangeStream/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/EtcdRangeStream/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the kube-apiserver to use etcd's `RangeStream` RPC to stream large list
responses from etcd, instead of fetching them in a single `Range` response. This
reduces memory spikes in both etcd and the kube-apiserver when serving large
`LIST` requests.
