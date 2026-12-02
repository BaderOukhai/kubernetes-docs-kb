# NodeSelector

> Source: [https://kubernetes.io/docs/reference/kubernetes-api/definitions/node-selector-v1/](https://kubernetes.io/docs/reference/kubernetes-api/definitions/node-selector-v1/) · Kubernetes v1.37 official docs (kubernetes/website) · type: api_reference

A node selector represents the union of the results of one or more label queries over a set of nodes; that is, it represents the OR of the selectors represented by the node selector terms.

<!--
The file is auto-generated from the Go source code of the component using a generic
[generator](https://github.com/kubernetes-sigs/reference-docs/). To learn how
to generate the reference documentation, please read
[Contributing to the reference documentation](https://kubernetes.io/docs/contribute/generate-ref-docs/).
To update the reference content, please follow the
[Contributing upstream](https://kubernetes.io/docs/contribute/generate-ref-docs/contribute-upstream/)
guide. You can file document formatting bugs against the
[reference-docs](https://github.com/kubernetes-sigs/reference-docs/) project.
-->

`apiVersion: v1`

`import "k8s.io/api/core/v1"`

## NodeSelector {#NodeSelector}

A node selector represents the union of the results of one or more label queries over a set of nodes; that is, it represents the OR of the selectors represented by the node selector terms.

<hr>

<table>
  <thead><tr><th>Field</th><th>Description</th></tr></thead>
  <tbody>
    <tr>
      <td><code>nodeSelectorTerms</code>&nbsp;<strong>*</strong><br/><em><a href="https://kubernetes.io/docs/reference/kubernetes-api/definitions/node-selector-v1/node-selector-term-v1#NodeSelectorTerm">NodeSelectorTerm array</a></em></td>
      <td>Required. A list of node selector terms. The terms are ORed.</td>
    </tr>
  </tbody>
</table>
