# ControllerManagerReleaseLeaderElectionLockOnExit

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ControllerManagerReleaseLeaderElectionLockOnExit/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ControllerManagerReleaseLeaderElectionLockOnExit/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the `kube-controller-manager` to actively release its leader election lock
during leader transitions, rather than waiting for the lock's TTL to expire.
This allows a new leader to be elected more quickly.
