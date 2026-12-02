# ServiceIPStaticSubrange

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ServiceIPStaticSubrange/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ServiceIPStaticSubrange/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables a strategy for Services ClusterIP allocations, whereby the
ClusterIP range is subdivided. Dynamic allocated ClusterIP addresses will be allocated preferently
from the upper range allowing users to assign static ClusterIPs from the lower range with a low
risk of collision. See
[Avoiding collisions](https://kubernetes.io/docs/reference/networking/virtual-ips/#avoiding-collisions)
for more details.
