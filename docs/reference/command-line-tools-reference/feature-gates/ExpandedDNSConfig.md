# ExpandedDNSConfig

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ExpandedDNSConfig/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ExpandedDNSConfig/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable kubelet and kube-apiserver to allow more DNS
search paths and longer list of DNS search paths. This feature requires container
runtime support(Containerd: v1.5.6 or higher, CRI-O: v1.22 or higher). See
[Expanded DNS Configuration](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#expanded-dns-configuration).
