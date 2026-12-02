# QOSReserved

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/QOSReserved/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/QOSReserved/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Allows resource reservations at the QoS level preventing pods
at lower QoS levels from bursting into resources requested at higher QoS levels
(memory only for now).
