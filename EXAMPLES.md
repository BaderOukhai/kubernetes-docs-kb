# Fichiers d'exemple (YAML, etc.)

> Les 429 fichiers de content/en/examples de kubernetes/website. Chacun est une page `examples/<chemin>.md`. Ils sont aussi recopiés directement dans les pages de doc qui les utilisent. Généré, ne pas modifier à la main.


## (racine)

- `examples/README.md.md`
- `examples/examples.go.md`

## access

- `examples/access/deployment-replicas-policy.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`
- `examples/access/endpoints-aggregated.yaml.md` — utilisé par `docs/reference/access-authn-authz/rbac.md`
- `examples/access/image-matches-namespace-environment.policy.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`
- `examples/access/simple-clusterrole.yaml.md` — utilisé par `docs/reference/access-authn-authz/rbac.md`
- `examples/access/simple-clusterrolebinding.yaml.md` — utilisé par `docs/reference/access-authn-authz/rbac.md`
- `examples/access/simple-role.yaml.md` — utilisé par `docs/reference/access-authn-authz/rbac.md`
- `examples/access/simple-rolebinding-with-clusterrole.yaml.md` — utilisé par `docs/reference/access-authn-authz/rbac.md`
- `examples/access/simple-rolebinding-with-role.yaml.md` — utilisé par `docs/reference/access-authn-authz/rbac.md`
- `examples/access/validating-admission-policy-audit-annotation.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`
- `examples/access/validating-admission-policy-match-conditions.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`

## access/certificate-signing-request

- `examples/access/certificate-signing-request/clusterrole-approve.yaml.md` — utilisé par `docs/reference/access-authn-authz/certificate-signing-requests.md`
- `examples/access/certificate-signing-request/clusterrole-create.yaml.md` — utilisé par `docs/reference/access-authn-authz/certificate-signing-requests.md`
- `examples/access/certificate-signing-request/clusterrole-sign.yaml.md` — utilisé par `docs/reference/access-authn-authz/certificate-signing-requests.md`

## access/extensible-admission-controllers

- `examples/access/extensible-admission-controllers/webhook-auth-attest-clusterrole.yaml.md` — utilisé par `docs/reference/access-authn-authz/extensible-admission-controllers.md`

## access/manifest-admission-control

- `examples/access/manifest-admission-control/admission-configuration.yaml.md` — utilisé par `docs/reference/access-authn-authz/manifest-admission-control.md`
- `examples/access/manifest-admission-control/default-pod-security-baseline.yaml.md` — utilisé par `docs/tutorials/cluster-management/admission-policies.md`
- `examples/access/manifest-admission-control/default-pod-security-configurable.yaml.md` — utilisé par `docs/tutorials/cluster-management/admission-policies.md`
- `examples/access/manifest-admission-control/deny-privileged-policy.yaml.md` — utilisé par `docs/reference/access-authn-authz/manifest-admission-control.md`
- `examples/access/manifest-admission-control/list-format-policy.yaml.md` — utilisé par `docs/reference/access-authn-authz/manifest-admission-control.md`
- `examples/access/manifest-admission-control/protect-admission-resources.yaml.md` — utilisé par `docs/reference/access-authn-authz/manifest-admission-control.md`
- `examples/access/manifest-admission-control/validating-webhook.yaml.md` — utilisé par `docs/reference/access-authn-authz/manifest-admission-control.md`
- `examples/access/manifest-admission-control/vap-min-replicas.yaml.md` — utilisé par `docs/tutorials/cluster-management/admission-policies.md`

## admin

- `examples/admin/namespace-dev.json.md`
- `examples/admin/namespace-dev.yaml.md` — utilisé par `docs/tutorials/cluster-management/namespaces-walkthrough.md`
- `examples/admin/namespace-prod.json.md`
- `examples/admin/namespace-prod.yaml.md` — utilisé par `docs/tutorials/cluster-management/namespaces-walkthrough.md`
- `examples/admin/snowflake-deployment.yaml.md` — utilisé par `docs/tutorials/cluster-management/namespaces-walkthrough.md`

## admin/cloud

- `examples/admin/cloud/ccm-example.yaml.md` — utilisé par `docs/tasks/administer-cluster/running-cloud-controller.md`

## admin/dns

- `examples/admin/dns/busybox.yaml.md`
- `examples/admin/dns/dns-horizontal-autoscaler.yaml.md` — utilisé par `docs/tasks/administer-cluster/dns-horizontal-autoscaling.md`
- `examples/admin/dns/dnsutils.yaml.md` — utilisé par `docs/tasks/administer-cluster/dns-debugging-resolution.md`

## admin/konnectivity

- `examples/admin/konnectivity/egress-selector-configuration.yaml.md` — utilisé par `docs/tasks/extend-kubernetes/setup-konnectivity.md`
- `examples/admin/konnectivity/konnectivity-agent.yaml.md` — utilisé par `docs/tasks/extend-kubernetes/setup-konnectivity.md`
- `examples/admin/konnectivity/konnectivity-rbac.yaml.md` — utilisé par `docs/tasks/extend-kubernetes/setup-konnectivity.md`
- `examples/admin/konnectivity/konnectivity-server.yaml.md` — utilisé par `docs/tasks/extend-kubernetes/setup-konnectivity.md`

## admin/logging

- `examples/admin/logging/fluentd-sidecar-config.yaml.md` — utilisé par `docs/concepts/cluster-administration/logging.md`
- `examples/admin/logging/two-files-counter-pod-agent-sidecar.yaml.md` — utilisé par `docs/concepts/cluster-administration/logging.md`
- `examples/admin/logging/two-files-counter-pod-streaming-sidecar.yaml.md` — utilisé par `docs/concepts/cluster-administration/logging.md`
- `examples/admin/logging/two-files-counter-pod.yaml.md` — utilisé par `docs/concepts/cluster-administration/logging.md`

## admin/resource

- `examples/admin/resource/cpu-constraints-pod-2.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/cpu-constraint-namespace.md`
- `examples/admin/resource/cpu-constraints-pod-3.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/cpu-constraint-namespace.md`
- `examples/admin/resource/cpu-constraints-pod-4.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/cpu-constraint-namespace.md`
- `examples/admin/resource/cpu-constraints-pod.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/cpu-constraint-namespace.md`
- `examples/admin/resource/cpu-constraints.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/cpu-constraint-namespace.md`
- `examples/admin/resource/cpu-defaults-pod-2.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/cpu-default-namespace.md`
- `examples/admin/resource/cpu-defaults-pod-3.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/cpu-default-namespace.md`
- `examples/admin/resource/cpu-defaults-pod.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/cpu-default-namespace.md`
- `examples/admin/resource/cpu-defaults.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/cpu-default-namespace.md`
- `examples/admin/resource/limit-mem-cpu-container.yaml.md`
- `examples/admin/resource/limit-mem-cpu-pod.yaml.md`
- `examples/admin/resource/limit-memory-ratio-pod.yaml.md`
- `examples/admin/resource/limit-range-pod-1.yaml.md`
- `examples/admin/resource/limit-range-pod-2.yaml.md`
- `examples/admin/resource/limit-range-pod-3.yaml.md`
- `examples/admin/resource/memory-available-cgroupv2.sh.md` — utilisé par `docs/concepts/scheduling-eviction/node-pressure-eviction.md`
- `examples/admin/resource/memory-available.sh.md` — utilisé par `docs/concepts/scheduling-eviction/node-pressure-eviction.md`
- `examples/admin/resource/memory-constraints-pod-2.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/memory-constraint-namespace.md`
- `examples/admin/resource/memory-constraints-pod-3.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/memory-constraint-namespace.md`
- `examples/admin/resource/memory-constraints-pod-4.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/memory-constraint-namespace.md`
- `examples/admin/resource/memory-constraints-pod.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/memory-constraint-namespace.md`
- `examples/admin/resource/memory-constraints.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/memory-constraint-namespace.md`
- `examples/admin/resource/memory-defaults-pod-2.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/memory-default-namespace.md`
- `examples/admin/resource/memory-defaults-pod-3.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/memory-default-namespace.md`
- `examples/admin/resource/memory-defaults-pod.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/memory-default-namespace.md`
- `examples/admin/resource/memory-defaults.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/memory-default-namespace.md`
- `examples/admin/resource/pvc-limit-greater.yaml.md`
- `examples/admin/resource/pvc-limit-lower.yaml.md`
- `examples/admin/resource/quota-mem-cpu-pod-2.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/quota-memory-cpu-namespace.md`
- `examples/admin/resource/quota-mem-cpu-pod.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/quota-memory-cpu-namespace.md`
- `examples/admin/resource/quota-mem-cpu.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/quota-memory-cpu-namespace.md`
- `examples/admin/resource/quota-objects-pvc-2.yaml.md` — utilisé par `docs/tasks/administer-cluster/quota-api-object.md`
- `examples/admin/resource/quota-objects-pvc.yaml.md` — utilisé par `docs/tasks/administer-cluster/quota-api-object.md`
- `examples/admin/resource/quota-objects.yaml.md` — utilisé par `docs/tasks/administer-cluster/quota-api-object.md`
- `examples/admin/resource/quota-pod-deployment.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/quota-pod-namespace.md`
- `examples/admin/resource/quota-pod.yaml.md` — utilisé par `docs/tasks/administer-cluster/manage-resources/quota-pod-namespace.md`
- `examples/admin/resource/storagelimits.yaml.md`

## admin/sched

- `examples/admin/sched/clusterrole.yaml.md` — utilisé par `docs/tasks/extend-kubernetes/configure-multiple-schedulers.md`
- `examples/admin/sched/my-scheduler.yaml.md` — utilisé par `docs/tasks/extend-kubernetes/configure-multiple-schedulers.md`
- `examples/admin/sched/pod1.yaml.md` — utilisé par `docs/tasks/extend-kubernetes/configure-multiple-schedulers.md`
- `examples/admin/sched/pod2.yaml.md` — utilisé par `docs/tasks/extend-kubernetes/configure-multiple-schedulers.md`
- `examples/admin/sched/pod3.yaml.md` — utilisé par `docs/tasks/extend-kubernetes/configure-multiple-schedulers.md`

## application

- `examples/application/basic-daemonset.yaml.md` — utilisé par `docs/tasks/manage-daemon/create-daemon-set.md`
- `examples/application/deployment-patch.yaml.md` — utilisé par `docs/tasks/manage-kubernetes-objects/update-api-object-kubectl-patch.md`
- `examples/application/deployment-retainkeys.yaml.md` — utilisé par `docs/tasks/manage-kubernetes-objects/update-api-object-kubectl-patch.md`
- `examples/application/deployment-scale.yaml.md` — utilisé par `docs/contribute/style/hugo-shortcodes/index.md`, `docs/tasks/run-application/run-stateless-application-deployment.md`
- `examples/application/deployment-sidecar.yaml.md` — utilisé par `docs/concepts/workloads/pods/sidecar-containers.md`
- `examples/application/deployment-update.yaml.md` — utilisé par `docs/tasks/run-application/run-stateless-application-deployment.md`
- `examples/application/deployment.yaml.md` — utilisé par `docs/concepts/overview/working-with-objects/_index.md`, `docs/tasks/manage-kubernetes-objects/update-api-object-kubectl-patch.md`, `docs/tasks/run-application/run-stateless-application-deployment.md`
- `examples/application/nginx-app.yaml.md`
- `examples/application/nginx-with-request.yaml.md` — utilisé par `docs/tasks/debug/debug-application/debug-running-pod.md`
- `examples/application/php-apache.yaml.md` — utilisé par `docs/tasks/run-application/horizontal-pod-autoscale-walkthrough.md`
- `examples/application/shell-demo.yaml.md` — utilisé par `docs/tasks/debug/debug-application/get-shell-running-container.md`
- `examples/application/simple_deployment.yaml.md` — utilisé par `docs/tasks/manage-kubernetes-objects/declarative-config.md`
- `examples/application/update_deployment.yaml.md` — utilisé par `docs/tasks/manage-kubernetes-objects/declarative-config.md`

## application/canary

- `examples/application/canary/app-service.yaml.md` — utilisé par `docs/tutorials/stateless-application/canary-deployment.md`
- `examples/application/canary/app-v1-deployment.yaml.md` — utilisé par `docs/tutorials/stateless-application/canary-deployment.md`
- `examples/application/canary/app-v2-deployment.yaml.md` — utilisé par `docs/tutorials/stateless-application/canary-deployment.md`

## application/cassandra

- `examples/application/cassandra/cassandra-service.yaml.md` — utilisé par `docs/tutorials/stateful-application/cassandra.md`
- `examples/application/cassandra/cassandra-statefulset.yaml.md` — utilisé par `docs/tutorials/stateful-application/cassandra.md`

## application/guestbook

- `examples/application/guestbook/frontend-deployment.yaml.md` — utilisé par `docs/tutorials/stateless-application/guestbook.md`
- `examples/application/guestbook/frontend-service.yaml.md` — utilisé par `docs/tutorials/stateless-application/guestbook.md`
- `examples/application/guestbook/redis-follower-deployment.yaml.md` — utilisé par `docs/tutorials/stateless-application/guestbook.md`
- `examples/application/guestbook/redis-follower-service.yaml.md` — utilisé par `docs/tutorials/stateless-application/guestbook.md`
- `examples/application/guestbook/redis-leader-deployment.yaml.md` — utilisé par `docs/tutorials/stateless-application/guestbook.md`
- `examples/application/guestbook/redis-leader-service.yaml.md` — utilisé par `docs/tutorials/stateless-application/guestbook.md`

## application/hpa

- `examples/application/hpa/php-apache.yaml.md` — utilisé par `docs/tasks/run-application/horizontal-pod-autoscale-walkthrough.md`

## application/job

- `examples/application/job/cronjob.yaml.md` — utilisé par `docs/concepts/workloads/controllers/cron-jobs.md`, `docs/tasks/job/automated-tasks-with-cron-jobs.md`
- `examples/application/job/indexed-job-vol.yaml.md` — utilisé par `docs/tasks/job/indexed-parallel-processing-static.md`
- `examples/application/job/indexed-job.yaml.md` — utilisé par `docs/tasks/job/indexed-parallel-processing-static.md`
- `examples/application/job/job-sidecar.yaml.md` — utilisé par `docs/concepts/workloads/pods/sidecar-containers.md`
- `examples/application/job/job-tmpl.yaml.md` — utilisé par `docs/tasks/job/parallel-processing-expansion.md`

## application/job/rabbitmq

- `examples/application/job/rabbitmq/Dockerfile.md` — utilisé par `docs/tasks/job/coarse-parallel-processing-work-queue.md`
- `examples/application/job/rabbitmq/job.yaml.md` — utilisé par `docs/tasks/job/coarse-parallel-processing-work-queue.md`
- `examples/application/job/rabbitmq/rabbitmq-service.yaml.md` — utilisé par `docs/tasks/job/coarse-parallel-processing-work-queue.md`
- `examples/application/job/rabbitmq/rabbitmq-statefulset.yaml.md` — utilisé par `docs/tasks/job/coarse-parallel-processing-work-queue.md`
- `examples/application/job/rabbitmq/worker.py.md` — utilisé par `docs/tasks/job/coarse-parallel-processing-work-queue.md`

## application/job/redis

- `examples/application/job/redis/Dockerfile.md` — utilisé par `docs/tasks/job/fine-parallel-processing-work-queue.md`
- `examples/application/job/redis/job.yaml.md` — utilisé par `docs/tasks/job/fine-parallel-processing-work-queue.md`
- `examples/application/job/redis/redis-pod.yaml.md` — utilisé par `docs/tasks/job/fine-parallel-processing-work-queue.md`
- `examples/application/job/redis/redis-service.yaml.md` — utilisé par `docs/tasks/job/fine-parallel-processing-work-queue.md`
- `examples/application/job/redis/rediswq.py.md` — utilisé par `docs/tasks/job/fine-parallel-processing-work-queue.md`
- `examples/application/job/redis/worker.py.md` — utilisé par `docs/tasks/job/fine-parallel-processing-work-queue.md`

## application/mongodb

- `examples/application/mongodb/mongo-deployment.yaml.md`
- `examples/application/mongodb/mongo-service.yaml.md`

## application/mysql

- `examples/application/mysql/mysql-configmap.yaml.md` — utilisé par `docs/tasks/run-application/run-replicated-stateful-application.md`
- `examples/application/mysql/mysql-deployment.yaml.md` — utilisé par `docs/tasks/run-application/run-single-instance-stateful-application.md`
- `examples/application/mysql/mysql-pv.yaml.md` — utilisé par `docs/tasks/run-application/run-single-instance-stateful-application.md`
- `examples/application/mysql/mysql-services.yaml.md` — utilisé par `docs/tasks/run-application/run-replicated-stateful-application.md`
- `examples/application/mysql/mysql-statefulset.yaml.md` — utilisé par `docs/tasks/run-application/run-replicated-stateful-application.md`

## application/nginx

- `examples/application/nginx/nginx-deployment.yaml.md`
- `examples/application/nginx/nginx-svc.yaml.md`

## application/ssa

- `examples/application/ssa/nginx-deployment-no-replicas.yaml.md` — utilisé par `docs/reference/using-api/server-side-apply.md`
- `examples/application/ssa/nginx-deployment.yaml.md` — utilisé par `docs/reference/using-api/server-side-apply.md`

## application/web

- `examples/application/web/web-parallel.yaml.md` — utilisé par `docs/tutorials/stateful-application/basic-stateful-set.md`
- `examples/application/web/web.yaml.md` — utilisé par `docs/tutorials/stateful-application/basic-stateful-set.md`

## application/wordpress

- `examples/application/wordpress/mysql-deployment.yaml.md` — utilisé par `docs/tutorials/stateful-application/mysql-wordpress-persistent-volume.md`
- `examples/application/wordpress/wordpress-deployment.yaml.md` — utilisé par `docs/tutorials/stateful-application/mysql-wordpress-persistent-volume.md`

## application/zookeeper

- `examples/application/zookeeper/zookeeper.yaml.md` — utilisé par `docs/tutorials/stateful-application/zookeeper.md`

## audit

- `examples/audit/audit-policy.yaml.md` — utilisé par `docs/tasks/debug/debug-cluster/audit.md`

## concepts/policy/limit-range

- `examples/concepts/policy/limit-range/example-conflict-with-limitrange-cpu.yaml.md` — utilisé par `docs/concepts/policy/limit-range.md`
- `examples/concepts/policy/limit-range/example-no-conflict-with-limitrange-cpu.yaml.md` — utilisé par `docs/concepts/policy/limit-range.md`
- `examples/concepts/policy/limit-range/problematic-limit-range.yaml.md` — utilisé par `docs/concepts/policy/limit-range.md`

## configmap

- `examples/configmap/configmap-multikeys.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-pod-configmap.md`
- `examples/configmap/configmaps.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-pod-configmap.md`
- `examples/configmap/configure-pod.yaml.md` — utilisé par `docs/concepts/configuration/configmap.md`
- `examples/configmap/env-configmap.yaml.md` — utilisé par `docs/concepts/configuration/configmap.md`
- `examples/configmap/game-env-file.properties.md` — utilisé par `docs/tasks/configure-pod-container/configure-pod-configmap.md`
- `examples/configmap/game.properties.md` — utilisé par `docs/tasks/configure-pod-container/configure-pod-configmap.md`
- `examples/configmap/immutable-configmap.yaml.md` — utilisé par `docs/tutorials/configuration/updating-configuration-via-a-configmap.md`
- `examples/configmap/new-immutable-configmap.yaml.md` — utilisé par `docs/tutorials/configuration/updating-configuration-via-a-configmap.md`
- `examples/configmap/ui-env-file.properties.md` — utilisé par `docs/tasks/configure-pod-container/configure-pod-configmap.md`
- `examples/configmap/ui.properties.md` — utilisé par `docs/tasks/configure-pod-container/configure-pod-configmap.md`

## controllers

- `examples/controllers/daemonset-label-selector.yaml.md` — utilisé par `docs/tasks/manage-daemon/pods-some-nodes.md`
- `examples/controllers/daemonset.yaml.md` — utilisé par `docs/concepts/workloads/controllers/daemonset.md`
- `examples/controllers/fluentd-daemonset-update.yaml.md` — utilisé par `docs/tasks/manage-daemon/update-daemon-set.md`
- `examples/controllers/fluentd-daemonset.yaml.md` — utilisé par `docs/tasks/manage-daemon/update-daemon-set.md`
- `examples/controllers/frontend.yaml.md` — utilisé par `docs/concepts/workloads/controllers/replicaset.md`
- `examples/controllers/hpa-rs.yaml.md` — utilisé par `docs/concepts/workloads/controllers/replicaset.md`
- `examples/controllers/job-backoff-limit-per-index-example.yaml.md`
- `examples/controllers/job-backoff-limit-per-index-failindex.yaml.md`
- `examples/controllers/job-pod-failure-policy-config-issue.yaml.md`
- `examples/controllers/job-pod-failure-policy-example.yaml.md`
- `examples/controllers/job-pod-failure-policy-failjob.yaml.md`
- `examples/controllers/job-pod-failure-policy-ignore.yaml.md`
- `examples/controllers/job-success-policy.yaml.md`
- `examples/controllers/job.yaml.md` — utilisé par `docs/concepts/workloads/controllers/job.md`
- `examples/controllers/nginx-deployment.yaml.md` — utilisé par `docs/concepts/workloads/controllers/deployment.md`
- `examples/controllers/replicaset.yaml.md`
- `examples/controllers/replication-nginx-1.14.2.yaml.md`
- `examples/controllers/replication-nginx-1.16.1.yaml.md`
- `examples/controllers/replication.yaml.md` — utilisé par `docs/concepts/workloads/controllers/replicationcontroller.md`
- `examples/controllers/statefulset.yaml.md` — utilisé par `docs/concepts/workloads/controllers/statefulset.md`

## customresourcedefinition

- `examples/customresourcedefinition/shirt-resource-definition.yaml.md` — utilisé par `docs/concepts/extend-kubernetes/api-extension/custom-resources.md`, `docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions.md`
- `examples/customresourcedefinition/shirt-resources.yaml.md` — utilisé par `docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions.md`

## debug

- `examples/debug/counter-pod-err.yaml.md` — utilisé par `docs/concepts/cluster-administration/logging.md`
- `examples/debug/counter-pod.yaml.md` — utilisé par `docs/concepts/cluster-administration/logging.md`
- `examples/debug/event-exporter.yaml.md`
- `examples/debug/fluentd-gcp-configmap.yaml.md`
- `examples/debug/fluentd-gcp-ds.yaml.md`
- `examples/debug/node-problem-detector-configmap.yaml.md` — utilisé par `docs/tasks/debug/debug-cluster/monitor-node-health.md`
- `examples/debug/node-problem-detector.yaml.md` — utilisé par `docs/tasks/debug/debug-cluster/monitor-node-health.md`
- `examples/debug/termination.yaml.md` — utilisé par `docs/tasks/debug/debug-application/determine-reason-pod-failure.md`

## deployments

- `examples/deployments/deployment-with-capacity-reservation.yaml.md` — utilisé par `docs/tasks/administer-cluster/node-overprovisioning.md`
- `examples/deployments/deployment-with-configmap-and-sidecar-container.yaml.md` — utilisé par `docs/tutorials/configuration/updating-configuration-via-a-configmap.md`
- `examples/deployments/deployment-with-configmap-as-envvar.yaml.md` — utilisé par `docs/tutorials/configuration/updating-configuration-via-a-configmap.md`
- `examples/deployments/deployment-with-configmap-as-volume.yaml.md` — utilisé par `docs/tutorials/configuration/updating-configuration-via-a-configmap.md`
- `examples/deployments/deployment-with-configmap-two-containers.yaml.md` — utilisé par `docs/tutorials/configuration/updating-configuration-via-a-configmap.md`
- `examples/deployments/deployment-with-immutable-configmap-as-volume.yaml.md` — utilisé par `docs/tutorials/configuration/updating-configuration-via-a-configmap.md`

## dra

- `examples/dra/deviceclass.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-resources/set-up-dra-cluster.md`
- `examples/dra/dra-device-metadata-pod.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-resources/access-dra-device-metadata.md`
- `examples/dra/dra-device-metadata-template-pod.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-resources/access-dra-device-metadata.md`
- `examples/dra/dra-example-job.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-resources/allocate-devices-dra.md`
- `examples/dra/resourceclaim.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-resources/allocate-devices-dra.md`
- `examples/dra/resourceclaimtemplate.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-resources/allocate-devices-dra.md`

## dra/driver-install

- `examples/dra/driver-install/clusterrole.yaml.md` — utilisé par `docs/tutorials/cluster-management/install-use-dra.md`
- `examples/dra/driver-install/clusterrolebinding.yaml.md` — utilisé par `docs/tutorials/cluster-management/install-use-dra.md`
- `examples/dra/driver-install/daemonset.yaml.md` — utilisé par `docs/tutorials/cluster-management/install-use-dra.md`
- `examples/dra/driver-install/deviceclass.yaml.md` — utilisé par `docs/tutorials/cluster-management/install-use-dra.md`
- `examples/dra/driver-install/priorityclass.yaml.md` — utilisé par `docs/tutorials/cluster-management/install-use-dra.md`
- `examples/dra/driver-install/serviceaccount.yaml.md` — utilisé par `docs/tutorials/cluster-management/install-use-dra.md`

## dra/driver-install/example

- `examples/dra/driver-install/example/pod.yaml.md` — utilisé par `docs/tutorials/cluster-management/install-use-dra.md`
- `examples/dra/driver-install/example/resourceclaim.yaml.md` — utilisé par `docs/tutorials/cluster-management/install-use-dra.md`

## mutatingadmissionpolicy

- `examples/mutatingadmissionpolicy/applyconfiguration-example.yaml.md` — utilisé par `docs/reference/access-authn-authz/mutating-admission-policy.md`
- `examples/mutatingadmissionpolicy/json-patch-example.yaml.md` — utilisé par `docs/reference/access-authn-authz/mutating-admission-policy.md`

## pods

- `examples/pods/bind-mount-options.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-bind-mount-options.md`
- `examples/pods/commands.yaml.md` — utilisé par `docs/tasks/inject-data-application/define-command-argument-container.md`
- `examples/pods/emptydir-volume-mode.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-emptydir-volume-mode.md`
- `examples/pods/image-volumes-subpath.yaml.md` — utilisé par `docs/tasks/configure-pod-container/image-volumes.md`
- `examples/pods/image-volumes.yaml.md` — utilisé par `docs/reference/storage/volume-types.md`, `docs/tasks/configure-pod-container/image-volumes.md`
- `examples/pods/init-containers.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-pod-initialization.md`
- `examples/pods/lifecycle-events.yaml.md` — utilisé par `docs/tasks/configure-pod-container/attach-handler-lifecycle-event.md`
- `examples/pods/pod-configmap-env-var-valueFrom.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-pod-configmap.md`
- `examples/pods/pod-configmap-envFrom.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-pod-configmap.md`
- `examples/pods/pod-configmap-volume-specific-key.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-pod-configmap.md`
- `examples/pods/pod-configmap-volume.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-pod-configmap.md`
- `examples/pods/pod-multiple-configmap-env-variable.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-pod-configmap.md`
- `examples/pods/pod-nginx-preferred-affinity.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-pods-nodes-using-node-affinity.md`
- `examples/pods/pod-nginx-required-affinity.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-pods-nodes-using-node-affinity.md`
- `examples/pods/pod-nginx-specific-node.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-pods-nodes.md`
- `examples/pods/pod-nginx.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-pods-nodes.md`
- `examples/pods/pod-projected-svc-token.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-service-account.md`
- `examples/pods/pod-rs.yaml.md` — utilisé par `docs/concepts/workloads/controllers/replicaset.md`
- `examples/pods/pod-single-configmap-env-variable.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-pod-configmap.md`
- `examples/pods/pod-with-affinity-preferred-weight.yaml.md` — utilisé par `docs/concepts/scheduling-eviction/assign-pod-node.md`
- `examples/pods/pod-with-node-affinity.yaml.md` — utilisé par `docs/concepts/scheduling-eviction/assign-pod-node.md`
- `examples/pods/pod-with-numeric-toleration.yaml.md` — utilisé par `docs/concepts/scheduling-eviction/taint-and-toleration.md`
- `examples/pods/pod-with-pod-affinity.yaml.md` — utilisé par `docs/concepts/scheduling-eviction/assign-pod-node.md`
- `examples/pods/pod-with-scheduling-gates.yaml.md` — utilisé par `docs/concepts/scheduling-eviction/pod-scheduling-readiness.md`
- `examples/pods/pod-with-toleration.yaml.md` — utilisé par `docs/concepts/scheduling-eviction/taint-and-toleration.md`
- `examples/pods/pod-without-scheduling-gates.yaml.md` — utilisé par `docs/concepts/scheduling-eviction/pod-scheduling-readiness.md`
- `examples/pods/private-reg-pod.yaml.md` — utilisé par `docs/tasks/configure-pod-container/pull-image-private-registry.md`
- `examples/pods/share-process-namespace.yaml.md` — utilisé par `docs/tasks/configure-pod-container/share-process-namespace.md`
- `examples/pods/simple-pod.yaml.md` — utilisé par `docs/concepts/workloads/pods/_index.md`
- `examples/pods/two-container-pod.yaml.md` — utilisé par `docs/tasks/access-application-cluster/communicate-containers-same-pod-shared-volume.md`
- `examples/pods/user-namespaces-stateless.yaml.md` — utilisé par `docs/tasks/configure-pod-container/user-namespaces.md`

## pods/config

- `examples/pods/config/example-redis-config.yaml.md` — utilisé par `docs/tutorials/configuration/configure-redis-using-configmap.md`
- `examples/pods/config/redis-config.md`
- `examples/pods/config/redis-pod.yaml.md` — utilisé par `docs/tutorials/configuration/configure-redis-using-configmap.md`

## pods/inject

- `examples/pods/inject/dapi-envars-container.yaml.md` — utilisé par `docs/tasks/inject-data-application/environment-variable-expose-pod-information.md`
- `examples/pods/inject/dapi-envars-pod.yaml.md` — utilisé par `docs/tasks/inject-data-application/environment-variable-expose-pod-information.md`
- `examples/pods/inject/dapi-volume-resources.yaml.md` — utilisé par `docs/tasks/inject-data-application/downward-api-volume-expose-pod-information.md`
- `examples/pods/inject/dapi-volume.yaml.md` — utilisé par `docs/tasks/inject-data-application/downward-api-volume-expose-pod-information.md`
- `examples/pods/inject/dependent-envars.yaml.md` — utilisé par `docs/tasks/inject-data-application/define-interdependent-environment-variables.md`
- `examples/pods/inject/envars-file-container.yaml.md` — utilisé par `docs/tasks/inject-data-application/define-environment-variable-via-file.md`
- `examples/pods/inject/envars.yaml.md` — utilisé par `docs/tasks/inject-data-application/define-environment-variable-container.md`
- `examples/pods/inject/pod-multiple-secret-env-variable.yaml.md` — utilisé par `docs/tasks/inject-data-application/distribute-credentials-secure.md`
- `examples/pods/inject/pod-secret-envFrom.yaml.md` — utilisé par `docs/tasks/inject-data-application/distribute-credentials-secure.md`
- `examples/pods/inject/pod-single-secret-env-variable.yaml.md` — utilisé par `docs/tasks/inject-data-application/distribute-credentials-secure.md`
- `examples/pods/inject/secret-envars-pod.yaml.md`
- `examples/pods/inject/secret-pod.yaml.md` — utilisé par `docs/tasks/inject-data-application/distribute-credentials-secure.md`
- `examples/pods/inject/secret.yaml.md` — utilisé par `docs/tasks/inject-data-application/distribute-credentials-secure.md`

## pods/probe

- `examples/pods/probe/exec-liveness.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md`
- `examples/pods/probe/grpc-liveness.yaml.md` — utilisé par `docs/concepts/workloads/pods/probes.md`, `docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md`
- `examples/pods/probe/grpc-tls-liveness.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md`
- `examples/pods/probe/h2c-liveness.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md`
- `examples/pods/probe/http-liveness.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md`
- `examples/pods/probe/pod-with-http-healthcheck.yaml.md`
- `examples/pods/probe/pod-with-tcp-socket-healthcheck.yaml.md`
- `examples/pods/probe/tcp-liveness-readiness.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes.md`

## pods/qos

- `examples/pods/qos/qos-pod-2.yaml.md` — utilisé par `docs/tasks/configure-pod-container/quality-service-pod.md`
- `examples/pods/qos/qos-pod-3.yaml.md` — utilisé par `docs/tasks/configure-pod-container/quality-service-pod.md`
- `examples/pods/qos/qos-pod-4.yaml.md` — utilisé par `docs/tasks/configure-pod-container/quality-service-pod.md`
- `examples/pods/qos/qos-pod-5.yaml.md`
- `examples/pods/qos/qos-pod.yaml.md` — utilisé par `docs/tasks/configure-pod-container/quality-service-pod.md`

## pods/resource

- `examples/pods/resource/cpu-request-limit-2.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-cpu-resource.md`
- `examples/pods/resource/cpu-request-limit.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-cpu-resource.md`
- `examples/pods/resource/extended-resource-pod-2.yaml.md` — utilisé par `docs/tasks/configure-pod-container/extended-resource.md`
- `examples/pods/resource/extended-resource-pod.yaml.md` — utilisé par `docs/tasks/configure-pod-container/extended-resource.md`
- `examples/pods/resource/memory-request-limit-2.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-memory-resource.md`
- `examples/pods/resource/memory-request-limit-3.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-memory-resource.md`
- `examples/pods/resource/memory-request-limit.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-memory-resource.md`
- `examples/pods/resource/pod-level-cpu-request-limit.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-pod-level-resources.md`
- `examples/pods/resource/pod-level-memory-request-limit.yaml.md` — utilisé par `docs/tasks/configure-pod-container/assign-pod-level-resources.md`
- `examples/pods/resource/pod-level-resize.yaml.md` — utilisé par `docs/tasks/configure-pod-container/resize-pod-resources.md`
- `examples/pods/resource/pod-level-resource-managers-container-scope-mixed.yaml.md` — utilisé par `docs/concepts/resource-management/pod-level-resource-managers.md`, `docs/tutorials/cluster-management/use-pod-level-resource-managers.md`
- `examples/pods/resource/pod-level-resource-managers-empty-shared-pool.yaml.md` — utilisé par `docs/concepts/resource-management/pod-level-resource-managers.md`, `docs/tutorials/cluster-management/use-pod-level-resource-managers.md`
- `examples/pods/resource/pod-level-resource-managers-pod-scope-mixed.yaml.md` — utilisé par `docs/concepts/resource-management/pod-level-resource-managers.md`, `docs/tutorials/cluster-management/use-pod-level-resource-managers.md`
- `examples/pods/resource/pod-level-resources.yaml.md` — utilisé par `docs/concepts/configuration/manage-resources-containers.md`, `docs/tasks/configure-pod-container/assign-pod-level-resources.md`
- `examples/pods/resource/pod-resize.yaml.md` — utilisé par `docs/tasks/configure-pod-container/resize-container-resources.md`

## pods/restart-policy

- `examples/pods/restart-policy/restart-all-containers.yaml.md` — utilisé par `docs/concepts/workloads/pods/pod-lifecycle.md`

## pods/security

- `examples/pods/security/hello-apparmor.yaml.md` — utilisé par `docs/tutorials/security/apparmor.md`
- `examples/pods/security/security-context-2.yaml.md` — utilisé par `docs/tasks/configure-pod-container/security-context.md`
- `examples/pods/security/security-context-3.yaml.md` — utilisé par `docs/tasks/configure-pod-container/security-context.md`
- `examples/pods/security/security-context-4.yaml.md` — utilisé par `docs/tasks/configure-pod-container/security-context.md`
- `examples/pods/security/security-context-5.yaml.md` — utilisé par `docs/tasks/configure-pod-container/security-context.md`
- `examples/pods/security/security-context-6.yaml.md` — utilisé par `docs/tasks/configure-pod-container/security-context.md`
- `examples/pods/security/security-context.yaml.md` — utilisé par `docs/tasks/configure-pod-container/security-context.md`

## pods/security/seccomp

- `examples/pods/security/seccomp/fields.yaml.md` — utilisé par `docs/reference/node/seccomp.md`
- `examples/pods/security/seccomp/kind.yaml.md` — utilisé par `docs/tutorials/security/seccomp.md`

## pods/security/seccomp/alpha

- `examples/pods/security/seccomp/alpha/audit-pod.yaml.md`
- `examples/pods/security/seccomp/alpha/default-pod.yaml.md`
- `examples/pods/security/seccomp/alpha/fine-pod.yaml.md`
- `examples/pods/security/seccomp/alpha/violation-pod.yaml.md`

## pods/security/seccomp/ga

- `examples/pods/security/seccomp/ga/audit-pod.yaml.md` — utilisé par `docs/tutorials/security/seccomp.md`
- `examples/pods/security/seccomp/ga/default-pod.yaml.md` — utilisé par `docs/tutorials/security/seccomp.md`
- `examples/pods/security/seccomp/ga/fine-pod.yaml.md` — utilisé par `docs/tutorials/security/seccomp.md`
- `examples/pods/security/seccomp/ga/violation-pod.yaml.md` — utilisé par `docs/tutorials/security/seccomp.md`

## pods/security/seccomp/profiles

- `examples/pods/security/seccomp/profiles/audit.json.md` — utilisé par `docs/tutorials/security/seccomp.md`
- `examples/pods/security/seccomp/profiles/fine-grained.json.md` — utilisé par `docs/tutorials/security/seccomp.md`
- `examples/pods/security/seccomp/profiles/violation.json.md` — utilisé par `docs/tutorials/security/seccomp.md`

## pods/storage

- `examples/pods/storage/nginx.conf.md` — utilisé par `docs/tutorials/configuration/configure-persistent-volume-storage.md`
- `examples/pods/storage/projected-clustertrustbundle.yaml.md` — utilisé par `docs/concepts/storage/projected-volumes.md`
- `examples/pods/storage/projected-podcertificate.yaml.md` — utilisé par `docs/concepts/storage/projected-volumes.md`
- `examples/pods/storage/projected-secret-downwardapi-configmap.yaml.md` — utilisé par `docs/concepts/storage/projected-volumes.md`
- `examples/pods/storage/projected-secrets-nondefault-permission-mode.yaml.md` — utilisé par `docs/concepts/storage/projected-volumes.md`
- `examples/pods/storage/projected-service-account-token.yaml.md` — utilisé par `docs/concepts/storage/projected-volumes.md`
- `examples/pods/storage/projected.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-projected-volume-storage.md`
- `examples/pods/storage/pv-claim.yaml.md` — utilisé par `docs/tutorials/configuration/configure-persistent-volume-storage.md`
- `examples/pods/storage/pv-duplicate.yaml.md` — utilisé par `docs/tutorials/configuration/configure-persistent-volume-storage.md`
- `examples/pods/storage/pv-pod.yaml.md` — utilisé par `docs/tutorials/configuration/configure-persistent-volume-storage.md`
- `examples/pods/storage/pv-volume.yaml.md` — utilisé par `docs/tutorials/configuration/configure-persistent-volume-storage.md`
- `examples/pods/storage/redis.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-volume-storage.md`

## pods/topology-spread-constraints

- `examples/pods/topology-spread-constraints/one-constraint-with-nodeaffinity.yaml.md` — utilisé par `docs/concepts/scheduling-eviction/topology-spread-constraints.md`
- `examples/pods/topology-spread-constraints/one-constraint.yaml.md` — utilisé par `docs/concepts/scheduling-eviction/topology-spread-constraints.md`
- `examples/pods/topology-spread-constraints/two-constraints.yaml.md` — utilisé par `docs/concepts/scheduling-eviction/topology-spread-constraints.md`

## policy

- `examples/policy/baseline-psp.yaml.md`
- `examples/policy/example-psp.yaml.md`
- `examples/policy/gold-vac-pvc.yaml.md`
- `examples/policy/high-priority-pod.yaml.md` — utilisé par `docs/concepts/policy/resource-quotas.md`
- `examples/policy/priority-class-resourcequota.yaml.md` — utilisé par `docs/concepts/policy/resource-quotas.md`
- `examples/policy/privileged-psp.yaml.md`
- `examples/policy/quota-vac.yaml.md`
- `examples/policy/quota.yaml.md` — utilisé par `docs/concepts/policy/resource-quotas.md`
- `examples/policy/restricted-psp.yaml.md`
- `examples/policy/service-cluster-cidr-address-range.yaml.md`
- `examples/policy/zookeeper-pod-disruption-budget-maxunavailable.yaml.md` — utilisé par `docs/tasks/run-application/configure-pdb.md`
- `examples/policy/zookeeper-pod-disruption-budget-minavailable.yaml.md` — utilisé par `docs/tasks/run-application/configure-pdb.md`

## priority-and-fairness

- `examples/priority-and-fairness/health-for-strangers.yaml.md` — utilisé par `docs/concepts/cluster-administration/flow-control.md`
- `examples/priority-and-fairness/list-events-default-service-account.yaml.md` — utilisé par `docs/concepts/cluster-administration/flow-control.md`

## priorityclass

- `examples/priorityclass/low-priority-class.yaml.md` — utilisé par `docs/tasks/administer-cluster/node-overprovisioning.md`

## secret

- `examples/secret/basicauth-secret.yaml.md` — utilisé par `docs/concepts/configuration/secret.md`
- `examples/secret/bootstrap-token-secret-base64.yaml.md` — utilisé par `docs/concepts/configuration/secret.md`
- `examples/secret/bootstrap-token-secret-literal.yaml.md` — utilisé par `docs/concepts/configuration/secret.md`
- `examples/secret/dockercfg-secret.yaml.md` — utilisé par `docs/concepts/configuration/secret.md`
- `examples/secret/dotfile-secret.yaml.md` — utilisé par `docs/concepts/configuration/secret.md`
- `examples/secret/optional-secret.yaml.md` — utilisé par `docs/concepts/configuration/secret.md`
- `examples/secret/serviceaccount-token-secret.yaml.md` — utilisé par `docs/concepts/configuration/secret.md`
- `examples/secret/ssh-auth-secret.yaml.md` — utilisé par `docs/concepts/configuration/secret.md`
- `examples/secret/tls-auth-secret.yaml.md` — utilisé par `docs/concepts/configuration/secret.md`

## secret/serviceaccount

- `examples/secret/serviceaccount/mysecretname.yaml.md` — utilisé par `docs/reference/access-authn-authz/service-accounts-admin.md`

## security

- `examples/security/example-baseline-pod.yaml.md` — utilisé par `docs/tutorials/security/cluster-level-pss.md`
- `examples/security/kind-with-cluster-level-baseline-pod-security.sh.md` — utilisé par `docs/tutorials/security/cluster-level-pss.md`
- `examples/security/kind-with-namespace-level-baseline-pod-security.sh.md` — utilisé par `docs/tutorials/security/ns-level-pss.md`
- `examples/security/podsecurity-baseline.yaml.md`
- `examples/security/podsecurity-privileged.yaml.md`
- `examples/security/podsecurity-restricted.yaml.md`

## service

- `examples/service/explore-graceful-termination-nginx.yaml.md` — utilisé par `docs/tutorials/services/pods-and-endpoint-termination-flow.md`
- `examples/service/load-balancer-example.yaml.md` — utilisé par `docs/tutorials/stateless-application/expose-external-ip-address.md`
- `examples/service/nginx-service.yaml.md`
- `examples/service/pod-with-graceful-termination.yaml.md` — utilisé par `docs/tutorials/services/pods-and-endpoint-termination-flow.md`
- `examples/service/simple-service.yaml.md` — utilisé par `docs/concepts/services-networking/service.md`

## service/access

- `examples/service/access/Dockerfile.md` — utilisé par `docs/tasks/access-application-cluster/connecting-frontend-backend.md`
- `examples/service/access/backend-deployment.yaml.md` — utilisé par `docs/tasks/access-application-cluster/connecting-frontend-backend.md`
- `examples/service/access/backend-service.yaml.md` — utilisé par `docs/tasks/access-application-cluster/connecting-frontend-backend.md`
- `examples/service/access/frontend-deployment.yaml.md` — utilisé par `docs/tasks/access-application-cluster/connecting-frontend-backend.md`
- `examples/service/access/frontend-nginx.conf.md` — utilisé par `docs/tasks/access-application-cluster/connecting-frontend-backend.md`
- `examples/service/access/frontend-service.yaml.md` — utilisé par `docs/tasks/access-application-cluster/connecting-frontend-backend.md`
- `examples/service/access/hello-application.yaml.md` — utilisé par `docs/tasks/access-application-cluster/service-access-application-cluster.md`

## service/networking

- `examples/service/networking/curlpod.yaml.md` — utilisé par `docs/tutorials/services/connect-applications-service.md`
- `examples/service/networking/custom-dns.yaml.md` — utilisé par `docs/concepts/services-networking/dns-pod-service.md`
- `examples/service/networking/default-ingressclass.yaml.md` — utilisé par `docs/concepts/services-networking/ingress.md`
- `examples/service/networking/dual-stack-default-svc.yaml.md` — utilisé par `docs/concepts/services-networking/dual-stack.md`, `docs/tasks/network/validate-dual-stack.md`
- `examples/service/networking/dual-stack-ipfamilies-ipv6.yaml.md` — utilisé par `docs/tasks/network/validate-dual-stack.md`
- `examples/service/networking/dual-stack-ipv6-svc.yaml.md`
- `examples/service/networking/dual-stack-prefer-ipv6-lb-svc.yaml.md` — utilisé par `docs/tasks/network/validate-dual-stack.md`
- `examples/service/networking/dual-stack-preferred-ipfamilies-svc.yaml.md` — utilisé par `docs/concepts/services-networking/dual-stack.md`
- `examples/service/networking/dual-stack-preferred-svc.yaml.md` — utilisé par `docs/concepts/services-networking/dual-stack.md`, `docs/tasks/network/validate-dual-stack.md`
- `examples/service/networking/example-ingress.yaml.md`
- `examples/service/networking/external-lb.yaml.md` — utilisé par `docs/concepts/services-networking/ingress.md`
- `examples/service/networking/hostaliases-pod.yaml.md` — utilisé par `docs/tasks/network/customize-hosts-file-for-pods.md`
- `examples/service/networking/ingress-resource-backend.yaml.md` — utilisé par `docs/concepts/services-networking/ingress.md`
- `examples/service/networking/ingress-wildcard-host.yaml.md` — utilisé par `docs/concepts/services-networking/ingress.md`
- `examples/service/networking/minimal-ingress.yaml.md` — utilisé par `docs/concepts/services-networking/ingress.md`
- `examples/service/networking/name-virtual-host-ingress-no-third-host.yaml.md` — utilisé par `docs/concepts/services-networking/ingress.md`
- `examples/service/networking/name-virtual-host-ingress.yaml.md` — utilisé par `docs/concepts/services-networking/ingress.md`
- `examples/service/networking/namespaced-params.yaml.md`
- `examples/service/networking/network-policy-allow-all-egress.yaml.md` — utilisé par `docs/concepts/services-networking/network-policies.md`
- `examples/service/networking/network-policy-allow-all-ingress.yaml.md` — utilisé par `docs/concepts/services-networking/network-policies.md`
- `examples/service/networking/network-policy-default-deny-all.yaml.md` — utilisé par `docs/concepts/services-networking/network-policies.md`
- `examples/service/networking/network-policy-default-deny-egress.yaml.md` — utilisé par `docs/concepts/services-networking/network-policies.md`
- `examples/service/networking/network-policy-default-deny-ingress.yaml.md` — utilisé par `docs/concepts/services-networking/network-policies.md`
- `examples/service/networking/networkpolicy-multiport-egress.yaml.md` — utilisé par `docs/concepts/services-networking/network-policies.md`
- `examples/service/networking/networkpolicy.yaml.md` — utilisé par `docs/concepts/services-networking/network-policies.md`
- `examples/service/networking/nginx-policy.yaml.md` — utilisé par `docs/tasks/administer-cluster/declare-network-policy.md`
- `examples/service/networking/nginx-secure-app.yaml.md` — utilisé par `docs/tutorials/services/connect-applications-service.md`
- `examples/service/networking/nginx-svc.yaml.md` — utilisé par `docs/tutorials/services/connect-applications-service.md`
- `examples/service/networking/run-my-nginx.yaml.md` — utilisé par `docs/tutorials/services/connect-applications-service.md`
- `examples/service/networking/simple-fanout-example.yaml.md` — utilisé par `docs/concepts/services-networking/ingress.md`
- `examples/service/networking/test-ingress.yaml.md` — utilisé par `docs/concepts/services-networking/ingress.md`
- `examples/service/networking/tls-example-ingress.yaml.md` — utilisé par `docs/concepts/services-networking/ingress.md`
- `examples/service/networking/vap-servicecidr-default.yaml.md` — utilisé par `docs/tasks/network/extend-service-ip-ranges.md`
- `examples/service/networking/vap-servicecidr-deny.yaml.md` — utilisé par `docs/tasks/network/extend-service-ip-ranges.md`

## storage

- `examples/storage/rro.yaml.md` — utilisé par `docs/concepts/storage/volumes.md`
- `examples/storage/storageclass-low-latency.yaml.md` — utilisé par `docs/concepts/storage/storage-classes.md`

## storage/storageclass

- `examples/storage/storageclass/pod-volume-binding.yaml.md` — utilisé par `docs/concepts/storage/storage-classes.md`
- `examples/storage/storageclass/storageclass-aws-ebs.yaml.md` — utilisé par `docs/concepts/storage/storage-classes.md`
- `examples/storage/storageclass/storageclass-aws-efs.yaml.md` — utilisé par `docs/concepts/storage/storage-classes.md`
- `examples/storage/storageclass/storageclass-azure-file.yaml.md` — utilisé par `docs/concepts/storage/storage-classes.md`
- `examples/storage/storageclass/storageclass-ceph-rbd.yaml.md` — utilisé par `docs/concepts/storage/storage-classes.md`
- `examples/storage/storageclass/storageclass-local.yaml.md` — utilisé par `docs/concepts/storage/storage-classes.md`
- `examples/storage/storageclass/storageclass-nfs.yaml.md` — utilisé par `docs/concepts/storage/storage-classes.md`
- `examples/storage/storageclass/storageclass-portworx-volume.yaml.md` — utilisé par `docs/concepts/storage/storage-classes.md`
- `examples/storage/storageclass/storageclass-topology.yaml.md` — utilisé par `docs/concepts/storage/storage-classes.md`

## tls

- `examples/tls/myuser.yaml.md` — utilisé par `docs/tasks/tls/certificate-issue-client-csr.md`
- `examples/tls/role.yaml.md` — utilisé par `docs/tasks/tls/certificate-issue-client-csr.md`
- `examples/tls/rolebinding.yaml.md` — utilisé par `docs/tasks/tls/certificate-issue-client-csr.md`
- `examples/tls/server-signing-config.json.md` — utilisé par `docs/tasks/tls/managing-tls-in-a-cluster.md`

## validatingadmissionpolicy

- `examples/validatingadmissionpolicy/basic-example-binding.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`
- `examples/validatingadmissionpolicy/basic-example-policy.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`
- `examples/validatingadmissionpolicy/binding-with-param-prod.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`
- `examples/validatingadmissionpolicy/binding-with-param.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`
- `examples/validatingadmissionpolicy/failure-policy-ignore.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`
- `examples/validatingadmissionpolicy/policy-with-param.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`
- `examples/validatingadmissionpolicy/replicalimit-param-prod.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`
- `examples/validatingadmissionpolicy/replicalimit-param.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`
- `examples/validatingadmissionpolicy/typechecking-multiple-match.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`
- `examples/validatingadmissionpolicy/typechecking.yaml.md` — utilisé par `docs/reference/access-authn-authz/validating-admission-policy.md`

## windows

- `examples/windows/configmap-pod.yaml.md`
- `examples/windows/daemonset.yaml.md`
- `examples/windows/deploy-hyperv.yaml.md`
- `examples/windows/deploy-resource.yaml.md`
- `examples/windows/emptydir-pod.yaml.md`
- `examples/windows/hostpath-volume-pod.yaml.md`
- `examples/windows/run-as-username-container.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-runasusername.md`
- `examples/windows/run-as-username-pod.yaml.md` — utilisé par `docs/tasks/configure-pod-container/configure-runasusername.md`
- `examples/windows/secret-pod.yaml.md`
- `examples/windows/simple-pod.yaml.md`
