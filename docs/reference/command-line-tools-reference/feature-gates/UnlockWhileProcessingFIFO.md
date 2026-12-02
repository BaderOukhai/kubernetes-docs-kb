# UnlockWhileProcessingFIFO

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/UnlockWhileProcessingFIFO/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/UnlockWhileProcessingFIFO/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable use of a FIFO queue within client-go that unlocks while processing events. If not enabled, 
the queue instead holds the lock for the entire duration of processing events, which could lead 
to performance issues in high-throughput scenarios. This feature gate can be toggled in the
kube-controller-manager and any client-go based controller.

You can only enable this feature gate if the
[AtomicFIFO](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/#AtomicFIFO) feature gate is also enabled.
