# EmptyDirVolumeMode

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/EmptyDirVolumeMode/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/EmptyDirVolumeMode/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables setting Unix permission bits on `emptyDir` volume directories using the
`mode` field in `emptyDir` volume sources. When enabled, users can specify a value
between `0000` and `01777` (octal) to control the directory permissions at creation
time. If `mode` is not specified, the default `0777` behavior is preserved.
