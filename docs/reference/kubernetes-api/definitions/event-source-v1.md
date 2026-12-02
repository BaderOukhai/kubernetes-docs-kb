# EventSource

> Source: [https://kubernetes.io/docs/reference/kubernetes-api/definitions/event-source-v1/](https://kubernetes.io/docs/reference/kubernetes-api/definitions/event-source-v1/) · Kubernetes v1.37 official docs (kubernetes/website) · type: api_reference

EventSource contains information for an event.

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

## EventSource {#EventSource}

EventSource contains information for an event.

<hr>

<table>
  <thead><tr><th>Field</th><th>Description</th></tr></thead>
  <tbody>
    <tr>
      <td><code>component</code><br/><em>string</em></td>
      <td>Component from which the event is generated.</td>
    </tr>
    <tr>
      <td><code>host</code><br/><em>string</em></td>
      <td>Node name on which the event is generated.</td>
    </tr>
  </tbody>
</table>
