# SchedulerAsyncAPICalls

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SchedulerAsyncAPICalls/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SchedulerAsyncAPICalls/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Change the kube-scheduler to make the entire scheduling cycle free of blocking requests to the Kubernetes API server.
Instead, interact with the Kubernetes API using asynchronous code.
