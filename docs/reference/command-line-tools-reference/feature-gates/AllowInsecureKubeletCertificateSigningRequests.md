# AllowInsecureKubeletCertificateSigningRequests

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/AllowInsecureKubeletCertificateSigningRequests/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/AllowInsecureKubeletCertificateSigningRequests/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Disable node admission validation of
[CertificateSigningRequests](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/#certificate-signing-requests)
for kubelet signers. Unless you disable this feature gate, Kubernetes enforces that new
kubelet certificates have a `commonName` matching `system:node:$nodeName`.
