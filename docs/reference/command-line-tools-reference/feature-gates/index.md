# Feature Gates

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/) · Kubernetes v1.37 official docs (kubernetes/website) · type: concept

This page contains an overview of the various feature gates an administrator
can specify on different Kubernetes components.

See [feature stages](#feature-stages) for an explanation of the stages for a feature.

## Overview

Feature gates are a set of key=value pairs that describe Kubernetes features.
You can turn these features on or off using the `--feature-gates` command line flag
on each Kubernetes component.

## How to enable Feature Gates

To enable or disable a feature gate for a particular Kubernetes component, use the 
`--feature-gates` flag.

This flag accepts a comma-separated list of key=value pairs, where each key is a 
feature gate name and each value is either `true` (enable) or `false` (disable).

**Example usage:**

```shell
kube-apiserver --feature-gates=FeatureName1=true,FeatureName2=false
kubelet --feature-gates=GracefulNodeShutdown=true
```

Each Kubernetes component supports only the feature gates relevant to its functions.
Use `<component> -h` to list available feature gates for a specific component.

For detailed instructions on configuring feature gates in your cluster, see
[Configure Feature Gates](https://kubernetes.io/docs/tasks/administer-cluster/configure-feature-gates/).

## Feature gates in Kubernetes v1.37 {#list-of-gates}

The following tables are a summary of the feature gates that you can set on
different Kubernetes components.

- The "Since" column contains the Kubernetes release when a feature is introduced
  or its release stage is changed.
- The "Until" column, if not empty, contains the last Kubernetes release in which
  you can still use a feature gate.
- If a feature is in the Alpha or Beta state, you can find the feature listed
  in the [Alpha/Beta feature gate table](#feature-gates-for-alpha-or-beta-features).
- If a feature is stable you can find all stages for that feature listed in the
  [Graduated/Deprecated feature gate table](#feature-gates-for-graduated-or-deprecated-features).
- The [Graduated/Deprecated feature gate table](#feature-gates-for-graduated-or-deprecated-features)
  also lists deprecated and withdrawn features.

> **Note:**
> For a reference to old feature gates that are removed, please refer to
> [feature gates removed](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates-removed/).

<!-- Want to edit this table? See https://k8s.io/docs/contribute/new-content/new-features/#ready-for-review-feature-gates -->
### Feature gates for Alpha or Beta features

| Feature gate | Stage | Default | Since | Until |
|---|---|---|---|---|
| `APIListChunking` | alpha | False | 1.8 | 1.8 |
| `APIListChunking` | beta | True | 1.9 | 1.28 |
| `APIListChunking` | stable | True | 1.29 | 1.32 |
| `APIPriorityAndFairness` | alpha | False | 1.18 | 1.19 |
| `APIPriorityAndFairness` | beta | True | 1.20 | 1.28 |
| `APIPriorityAndFairness` | stable | True | 1.29 | 1.30 |
| `APIResponseCompression` | alpha | False | 1.7 | 1.15 |
| `APIResponseCompression` | beta | True | 1.16 |  |
| `APISelfSubjectReview` | alpha | False | 1.26 | 1.26 |
| `APISelfSubjectReview` | beta | True | 1.27 | 1.27 |
| `APISelfSubjectReview` | stable | True | 1.28 | 1.29 |
| `APIServerIdentity` | alpha | False | 1.20 | 1.25 |
| `APIServerIdentity` | beta | True | 1.26 |  |
| `APIServerTracing` | alpha | False | 1.22 | 1.26 |
| `APIServerTracing` | beta | True | 1.27 | 1.33 |
| `APIServerTracing` | stable | True | 1.34 |  |
| `APIServerWebhookAuthenticationToken` | alpha | False | 1.37 |  |
| `APIServingWithRoutine` | alpha | False | 1.30 |  |
| `Accelerators` | alpha | False | 1.6 | 1.10 |
| `Accelerators` | deprecated |  | 1.11 | 1.11 |
| `AdmissionWebhookMatchConditions` | alpha | False | 1.27 | 1.27 |
| `AdmissionWebhookMatchConditions` | beta | True | 1.28 | 1.29 |
| `AdmissionWebhookMatchConditions` | stable | True | 1.30 | 1.32 |
| `AdvancedAuditing` | alpha | False | 1.7 | 1.7 |
| `AdvancedAuditing` | beta | True | 1.8 | 1.11 |
| `AdvancedAuditing` | stable | True | 1.12 | 1.27 |
| `AffinityInAnnotations` | alpha | False | 1.6 | 1.7 |
| `AffinityInAnnotations` | deprecated |  | 1.8 | 1.8 |
| `AggregatedDiscoveryEndpoint` | alpha | False | 1.26 | 1.26 |
| `AggregatedDiscoveryEndpoint` | beta | True | 1.27 | 1.29 |
| `AggregatedDiscoveryEndpoint` | stable | True | 1.30 | 1.32 |
| `AllowDNSOnlyNodeCSR` | deprecated | False | 1.31 |  |
| `AllowExtTrafficLocalEndpoints` | beta | False | 1.4 | 1.6 |
| `AllowExtTrafficLocalEndpoints` | stable | True | 1.7 | 1.9 |
| `AllowInsecureBackendProxy` | beta | True | 1.17 | 1.20 |
| `AllowInsecureBackendProxy` | stable | True | 1.21 | 1.25 |
| `AllowInsecureKubeletCertificateSigningRequests` | deprecated | False | 1.31 |  |
| `AllowParsingUserUIDFromCertAuth` | alpha | False | 1.33 | 1.33 |
| `AllowParsingUserUIDFromCertAuth` | beta | True | 1.34 |  |
| `AllowServiceExternalIPs` | deprecated | True | 1.36 |  |
| `AllowServiceLBStatusOnNonLB` | deprecated | False | 1.29 | 1.34 |
| `AllowUnsafeMalformedObjectDeletion` | alpha | False | 1.32 | 1.36 |
| `AllowUnsafeMalformedObjectDeletion` | beta | True | 1.37 |  |
| `AnonymousAuthConfigurableEndpoints` | alpha | False | 1.31 | 1.31 |
| `AnonymousAuthConfigurableEndpoints` | beta | True | 1.32 | 1.33 |
| `AnonymousAuthConfigurableEndpoints` | stable | True | 1.34 |  |
| `AnyVolumeDataSource` | alpha | False | 1.18 | 1.23 |
| `AnyVolumeDataSource` | beta | True | 1.24 | 1.32 |
| `AnyVolumeDataSource` | stable | True | 1.33 |  |
| `AppArmor` | beta | True | 1.4 | 1.30 |
| `AppArmor` | stable | True | 1.31 | 1.32 |
| `AppArmorFields` | beta | True | 1.30 | 1.30 |
| `AppArmorFields` | stable | True | 1.31 | 1.32 |
| `AtomicFIFO` | beta | True | 1.36 |  |
| `AtomicWriteVolumeUserFields` | alpha | False | 1.37 |  |
| `AttachVolumeLimit` | alpha | False | 1.11 | 1.11 |
| `AttachVolumeLimit` | beta | True | 1.12 | 1.16 |
| `AttachVolumeLimit` | stable | True | 1.17 | 1.21 |
| `AuthorizeNodeWithSelectors` | alpha | False | 1.31 | 1.31 |
| `AuthorizeNodeWithSelectors` | beta | True | 1.32 | 1.33 |
| `AuthorizeNodeWithSelectors` | stable | True | 1.34 |  |
| `AuthorizePodWebsocketUpgradeCreatePermission` | beta | True | 1.35 |  |
| `AuthorizeWithSelectors` | alpha | False | 1.31 | 1.31 |
| `AuthorizeWithSelectors` | beta | True | 1.32 | 1.33 |
| `AuthorizeWithSelectors` | stable | True | 1.34 |  |
| `BalanceAttachedNodeVolumes` | alpha | False | 1.11 | 1.21 |
| `BalanceAttachedNodeVolumes` | deprecated | False | 1.22 | 1.22 |
| `BlockVolume` | alpha | False | 1.9 | 1.12 |
| `BlockVolume` | beta | True | 1.13 | 1.17 |
| `BlockVolume` | stable | True | 1.18 | 1.21 |
| `BoundServiceAccountTokenVolume` | alpha | False | 1.13 | 1.20 |
| `BoundServiceAccountTokenVolume` | beta | True | 1.21 | 1.21 |
| `BoundServiceAccountTokenVolume` | stable | True | 1.22 | 1.23 |
| `BtreeWatchCache` | beta | True | 1.32 | 1.32 |
| `BtreeWatchCache` | stable | True | 1.33 |  |
| `CBORServingAndStorage` | alpha | False | 1.32 |  |
| `CPUManager` | alpha | False | 1.8 | 1.9 |
| `CPUManager` | beta | True | 1.10 | 1.25 |
| `CPUManager` | stable | True | 1.26 | 1.32 |
| `CPUManagerPolicyAlphaOptions` | alpha | False | 1.23 |  |
| `CPUManagerPolicyBetaOptions` | beta | True | 1.23 |  |
| `CPUManagerPolicyOptions` | alpha | False | 1.22 | 1.22 |
| `CPUManagerPolicyOptions` | beta | True | 1.23 | 1.32 |
| `CPUManagerPolicyOptions` | stable | True | 1.33 |  |
| `CRDObservedGenerationTracking` | beta | False | 1.35 |  |
| `CRDValidationRatcheting` | alpha | False | 1.28 | 1.29 |
| `CRDValidationRatcheting` | beta | True | 1.30 | 1.32 |
| `CRDValidationRatcheting` | stable | True | 1.33 |  |
| `CRIContainerLogRotation` | alpha | False | 1.10 | 1.10 |
| `CRIContainerLogRotation` | beta | True | 1.11 | 1.20 |
| `CRIContainerLogRotation` | stable | True | 1.21 | 1.22 |
| `CRIListStreaming` | alpha | False | 1.36 |  |
| `CSIBlockVolume` | alpha | False | 1.11 | 1.13 |
| `CSIBlockVolume` | beta | True | 1.14 | 1.17 |
| `CSIBlockVolume` | stable | True | 1.18 | 1.21 |
| `CSIDriverRegistry` | alpha | False | 1.12 | 1.13 |
| `CSIDriverRegistry` | beta | True | 1.14 | 1.17 |
| `CSIDriverRegistry` | stable | True | 1.18 | 1.21 |
| `CSIInlineVolume` | alpha | False | 1.15 | 1.15 |
| `CSIInlineVolume` | beta | True | 1.16 | 1.24 |
| `CSIInlineVolume` | stable | True | 1.25 | 1.26 |
| `CSIMigration` | alpha | False | 1.14 | 1.16 |
| `CSIMigration` | beta | True | 1.17 | 1.24 |
| `CSIMigration` | stable | True | 1.25 | 1.26 |
| `CSIMigrationAWS` | alpha | False | 1.14 | 1.16 |
| `CSIMigrationAWS` | beta | False | 1.17 | 1.22 |
| `CSIMigrationAWS` | beta | True | 1.23 | 1.24 |
| `CSIMigrationAWS` | stable | True | 1.25 | 1.26 |
| `CSIMigrationAWSComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationAWSComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationAzureDisk` | alpha | False | 1.15 | 1.18 |
| `CSIMigrationAzureDisk` | beta | False | 1.19 | 1.22 |
| `CSIMigrationAzureDisk` | beta | True | 1.23 | 1.23 |
| `CSIMigrationAzureDisk` | stable | True | 1.24 | 1.26 |
| `CSIMigrationAzureDiskComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationAzureDiskComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationAzureFile` | alpha | False | 1.15 | 1.20 |
| `CSIMigrationAzureFile` | beta | False | 1.21 | 1.23 |
| `CSIMigrationAzureFile` | beta | True | 1.24 | 1.25 |
| `CSIMigrationAzureFile` | stable | True | 1.26 | 1.29 |
| `CSIMigrationAzureFileComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationAzureFileComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationGCE` | alpha | False | 1.14 | 1.16 |
| `CSIMigrationGCE` | beta | False | 1.17 | 1.22 |
| `CSIMigrationGCE` | beta | True | 1.23 | 1.24 |
| `CSIMigrationGCE` | stable | True | 1.25 | 1.27 |
| `CSIMigrationGCEComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationGCEComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationOpenStack` | alpha | False | 1.14 | 1.17 |
| `CSIMigrationOpenStack` | beta | True | 1.18 | 1.23 |
| `CSIMigrationOpenStack` | stable | True | 1.24 | 1.25 |
| `CSIMigrationOpenStackComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationOpenStackComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationPortworx` | alpha | False | 1.23 | 1.24 |
| `CSIMigrationPortworx` | beta | False | 1.25 | 1.30 |
| `CSIMigrationPortworx` | beta | True | 1.31 | 1.32 |
| `CSIMigrationPortworx` | stable | True | 1.33 | 1.35 |
| `CSIMigrationRBD` | alpha | False | 1.23 | 1.27 |
| `CSIMigrationRBD` | deprecated | False | 1.28 | 1.30 |
| `CSIMigrationvSphere` | alpha | False | 1.18 | 1.18 |
| `CSIMigrationvSphere` | beta | False | 1.19 | 1.24 |
| `CSIMigrationvSphere` | beta | True | 1.25 | 1.25 |
| `CSIMigrationvSphere` | stable | True | 1.26 | 1.28 |
| `CSIMigrationvSphereComplete` | beta | False | 1.19 | 1.21 |
| `CSIMigrationvSphereComplete` | deprecated |  | 1.22 | 1.22 |
| `CSINodeExpandSecret` | alpha | False | 1.25 | 1.26 |
| `CSINodeExpandSecret` | beta | True | 1.27 | 1.28 |
| `CSINodeExpandSecret` | stable | True | 1.29 | 1.30 |
| `CSINodeInfo` | alpha | False | 1.12 | 1.13 |
| `CSINodeInfo` | beta | True | 1.14 | 1.16 |
| `CSINodeInfo` | stable | True | 1.17 | 1.22 |
| `CSIPersistentVolume` | alpha | False | 1.9 | 1.9 |
| `CSIPersistentVolume` | beta | True | 1.10 | 1.12 |
| `CSIPersistentVolume` | stable | True | 1.13 | 1.16 |
| `CSIServiceAccountToken` | alpha | False | 1.20 | 1.20 |
| `CSIServiceAccountToken` | beta | True | 1.21 | 1.21 |
| `CSIServiceAccountToken` | stable | True | 1.22 | 1.24 |
| `CSIServiceAccountTokenSecrets` | beta | True | 1.35 | 1.35 |
| `CSIServiceAccountTokenSecrets` | stable | True | 1.36 |  |
| `CSIStorageCapacity` | alpha | False | 1.19 | 1.20 |
| `CSIStorageCapacity` | beta | True | 1.21 | 1.23 |
| `CSIStorageCapacity` | stable | True | 1.24 | 1.27 |
| `CSIVolumeFSGroupPolicy` | alpha | False | 1.19 | 1.19 |
| `CSIVolumeFSGroupPolicy` | beta | True | 1.20 | 1.22 |
| `CSIVolumeFSGroupPolicy` | stable | True | 1.23 | 1.25 |
| `CSIVolumeHealth` | alpha | False | 1.21 |  |
| `CSRDuration` | beta | True | 1.22 | 1.23 |
| `CSRDuration` | stable | True | 1.24 | 1.25 |
| `ChangeContainerStatusOnKubeletRestart` | deprecated | False | 1.35 |  |
| `ClearingNominatedNodeNameAfterBinding` | alpha | False | 1.34 | 1.34 |
| `ClearingNominatedNodeNameAfterBinding` | beta | True | 1.35 |  |
| `CloudControllerManagerWatchBasedRoutesReconciliation` | alpha | False | 1.35 |  |
| `CloudControllerManagerWebhook` | alpha | False | 1.27 |  |
| `CloudDualStackNodeIPs` | alpha | False | 1.27 | 1.28 |
| `CloudDualStackNodeIPs` | beta | True | 1.29 | 1.29 |
| `CloudDualStackNodeIPs` | stable | True | 1.30 | 1.31 |
| `ClusterTrustBundle` | alpha | False | 1.27 | 1.32 |
| `ClusterTrustBundle` | beta | False | 1.33 | 1.36 |
| `ClusterTrustBundle` | stable | True | 1.37 |  |
| `ClusterTrustBundleProjection` | alpha | False | 1.29 | 1.32 |
| `ClusterTrustBundleProjection` | beta | False | 1.33 | 1.36 |
| `ClusterTrustBundleProjection` | stable | True | 1.37 |  |
| `ComponentFlagz` | alpha | False | 1.32 | 1.35 |
| `ComponentFlagz` | beta | True | 1.36 |  |
| `ComponentSLIs` | alpha | False | 1.26 | 1.26 |
| `ComponentSLIs` | beta | True | 1.27 | 1.31 |
| `ComponentSLIs` | stable | True | 1.32 | 1.34 |
| `ComponentStatusz` | alpha | False | 1.32 | 1.35 |
| `ComponentStatusz` | beta | True | 1.36 |  |
| `CompositePodGroup` | alpha | False | 1.37 |  |
| `ConcurrentWatchObjectDecode` | beta | False | 1.31 | 1.36 |
| `ConcurrentWatchObjectDecode` | beta | True | 1.37 |  |
| `ConfigurableFSGroupPolicy` | alpha | False | 1.18 | 1.19 |
| `ConfigurableFSGroupPolicy` | beta | True | 1.20 | 1.22 |
| `ConfigurableFSGroupPolicy` | stable | True | 1.23 | 1.25 |
| `ConsistentHTTPGetHandlers` | stable | True | 1.25 | 1.30 |
| `ConsistentListFromCache` | alpha | False | 1.28 | 1.30 |
| `ConsistentListFromCache` | beta | True | 1.31 | 1.33 |
| `ConsistentListFromCache` | stable | True | 1.34 |  |
| `ConstrainedImpersonation` | alpha | False | 1.35 | 1.35 |
| `ConstrainedImpersonation` | beta | True | 1.36 |  |
| `ContainerCheckpoint` | alpha | False | 1.25 | 1.29 |
| `ContainerCheckpoint` | beta | True | 1.30 |  |
| `ContainerRestartRules` | alpha | False | 1.34 | 1.34 |
| `ContainerRestartRules` | beta | True | 1.35 |  |
| `ContainerStopSignals` | alpha | False | 1.33 |  |
| `ContextualLogging` | alpha | False | 1.24 |  |
| `ContextualLogging` | beta | True | 1.30 |  |
| `ControllerManagerLeaderMigration` | alpha | False | 1.21 | 1.21 |
| `ControllerManagerLeaderMigration` | beta | True | 1.22 | 1.23 |
| `ControllerManagerLeaderMigration` | stable | True | 1.24 | 1.26 |
| `ControllerManagerReleaseLeaderElectionLockOnExit` | alpha | False | 1.36 |  |
| `CoordinatedLeaderElection` | alpha | False | 1.31 | 1.32 |
| `CoordinatedLeaderElection` | beta | False | 1.33 |  |
| `CronJobControllerV2` | alpha | False | 1.20 | 1.20 |
| `CronJobControllerV2` | beta | True | 1.21 | 1.21 |
| `CronJobControllerV2` | stable | True | 1.22 | 1.23 |
| `CronJobTimeZone` | alpha | False | 1.24 | 1.24 |
| `CronJobTimeZone` | beta | True | 1.25 | 1.26 |
| `CronJobTimeZone` | stable | True | 1.27 | 1.28 |
| `CronJobsScheduledAnnotation` | beta | True | 1.28 | 1.31 |
| `CronJobsScheduledAnnotation` | stable | True | 1.32 |  |
| `CrossNamespaceVolumeDataSource` | alpha | False | 1.26 |  |
| `CustomCPUCFSQuotaPeriod` | alpha | False | 1.12 |  |
| `CustomPodDNS` | alpha | False | 1.9 | 1.9 |
| `CustomPodDNS` | beta | True | 1.10 | 1.13 |
| `CustomPodDNS` | stable | True | 1.14 | 1.16 |
| `CustomResourceDefaulting` | alpha | False | 1.15 | 1.15 |
| `CustomResourceDefaulting` | beta | True | 1.16 | 1.16 |
| `CustomResourceDefaulting` | stable | True | 1.17 | 1.18 |
| `CustomResourceFieldSelectors` | alpha | False | 1.30 | 1.30 |
| `CustomResourceFieldSelectors` | beta | True | 1.31 | 1.31 |
| `CustomResourceFieldSelectors` | stable | True | 1.32 |  |
| `CustomResourcePublishOpenAPI` | alpha | False | 1.14 | 1.14 |
| `CustomResourcePublishOpenAPI` | beta | True | 1.15 | 1.15 |
| `CustomResourcePublishOpenAPI` | stable | True | 1.16 | 1.18 |
| `CustomResourceSubresources` | alpha | False | 1.10 | 1.10 |
| `CustomResourceSubresources` | beta | True | 1.11 | 1.15 |
| `CustomResourceSubresources` | stable | True | 1.16 | 1.18 |
| `CustomResourceValidation` | alpha | False | 1.8 | 1.8 |
| `CustomResourceValidation` | beta | True | 1.9 | 1.15 |
| `CustomResourceValidation` | stable | True | 1.16 | 1.18 |
| `CustomResourceValidationExpressions` | alpha | False | 1.23 | 1.24 |
| `CustomResourceValidationExpressions` | beta | True | 1.25 | 1.28 |
| `CustomResourceValidationExpressions` | stable | True | 1.29 | 1.30 |
| `CustomResourceWebhookConversion` | alpha | False | 1.13 | 1.14 |
| `CustomResourceWebhookConversion` | beta | True | 1.15 | 1.15 |
| `CustomResourceWebhookConversion` | stable | True | 1.16 | 1.18 |
| `DRAAdminAccess` | alpha | False | 1.32 | 1.33 |
| `DRAAdminAccess` | beta | True | 1.34 | 1.35 |
| `DRAAdminAccess` | stable | True | 1.36 |  |
| `DRAConsumableCapacity` | alpha | False | 1.34 | 1.35 |
| `DRAConsumableCapacity` | beta | True | 1.36 |  |
| `DRAControlPlaneController` | alpha | False | 1.26 | 1.31 |
| `DRADerivedAttributes` | alpha | False | 1.37 |  |
| `DRADeviceBindingConditions` | alpha | False | 1.34 | 1.35 |
| `DRADeviceBindingConditions` | beta | True | 1.36 |  |
| `DRADeviceCompatibilityGroups` | alpha | False | 1.37 |  |
| `DRADeviceTaintRules` | alpha | False | 1.35 | 1.35 |
| `DRADeviceTaintRules` | beta | False | 1.36 | 1.37 |
| `DRADeviceTaintRules` | stable | True | 1.37 |  |
| `DRADeviceTaints` | alpha | False | 1.33 | 1.35 |
| `DRADeviceTaints` | beta | True | 1.36 | 1.37 |
| `DRADeviceTaints` | stable | True | 1.37 |  |
| `DRAExtendedResource` | alpha | False | 1.34 | 1.35 |
| `DRAExtendedResource` | beta | True | 1.36 | 1.36 |
| `DRAExtendedResource` | stable | True | 1.37 |  |
| `DRAListTypeAttributes` | alpha | False | 1.36 |  |
| `DRANodeAllocatableResources` | alpha | False | 1.36 |  |
| `DRAOptionalNodeOperations` | alpha | False | 1.37 |  |
| `DRAPartitionableDevices` | alpha | False | 1.33 | 1.35 |
| `DRAPartitionableDevices` | beta | True | 1.36 |  |
| `DRAPartitionableDevicesType` | alpha | False | 1.37 |  |
| `DRAPrioritizedList` | alpha | False | 1.33 | 1.33 |
| `DRAPrioritizedList` | beta | True | 1.34 | 1.35 |
| `DRAPrioritizedList` | stable | True | 1.36 |  |
| `DRAResourceClaimDeviceStatus` | alpha | False | 1.32 | 1.32 |
| `DRAResourceClaimDeviceStatus` | beta | True | 1.33 | 1.36 |
| `DRAResourceClaimDeviceStatus` | stable | True | 1.37 |  |
| `DRAResourceClaimGranularStatusAuthorization` | beta | True | 1.36 |  |
| `DRAResourcePoolStatus` | alpha | False | 1.36 |  |
| `DRASchedulerFilterTimeout` | alpha | False | 1.34 |  |
| `DRAWorkloadResourceClaims` | alpha | False | 1.36 |  |
| `DRAWorkloadResourceClaims` | beta | False | 1.37 |  |
| `DaemonSetUpdateSurge` | alpha | False | 1.21 | 1.21 |
| `DaemonSetUpdateSurge` | beta | True | 1.22 | 1.24 |
| `DaemonSetUpdateSurge` | stable | True | 1.25 | 1.26 |
| `DeclarativeValidation` | beta | True | 1.33 | 1.35 |
| `DeclarativeValidation` | stable | True | 1.36 |  |
| `DeclarativeValidationBeta` | beta | True | 1.36 |  |
| `DeclarativeValidationTakeover` | beta | False | 1.33 | 1.35 |
| `DeclarativeValidationTakeover` | deprecated | False | 1.36 | 1.36 |
| `DeclarativeValidationTakeover` | deprecated | False | 1.37 |  |
| `DefaultHostNetworkHostPortsInPodTemplates` | deprecated | False | 1.28 | 1.30 |
| `DefaultPodSysctls` | alpha | False | 1.37 |  |
| `DefaultPodTopologySpread` | alpha | False | 1.19 | 1.19 |
| `DefaultPodTopologySpread` | beta | True | 1.20 | 1.23 |
| `DefaultPodTopologySpread` | stable | True | 1.24 | 1.25 |
| `DelegateFSGroupToCSIDriver` | alpha | False | 1.22 | 1.22 |
| `DelegateFSGroupToCSIDriver` | beta | True | 1.23 | 1.25 |
| `DelegateFSGroupToCSIDriver` | stable | True | 1.26 | 1.27 |
| `DeploymentReplicaSetTerminatingReplicas` | alpha | False | 1.33 | 1.34 |
| `DeploymentReplicaSetTerminatingReplicas` | beta | True | 1.35 |  |
| `DetectCacheInconsistency` | beta | True | 1.34 |  |
| `DevicePluginCDIDevices` | alpha | False | 1.28 | 1.28 |
| `DevicePluginCDIDevices` | beta | True | 1.29 | 1.30 |
| `DevicePluginCDIDevices` | stable | True | 1.31 | 1.33 |
| `DevicePlugins` | alpha | False | 1.8 | 1.9 |
| `DevicePlugins` | beta | True | 1.10 | 1.25 |
| `DevicePlugins` | stable | True | 1.26 | 1.27 |
| `DisableAcceleratorUsageMetrics` | alpha | False | 1.19 | 1.19 |
| `DisableAcceleratorUsageMetrics` | beta | True | 1.20 | 1.24 |
| `DisableAcceleratorUsageMetrics` | stable | True | 1.25 | 1.27 |
| `DisableAllocatorDualWrite` | alpha | False | 1.31 | 1.32 |
| `DisableAllocatorDualWrite` | beta | False | 1.33 | 1.33 |
| `DisableAllocatorDualWrite` | stable | True | 1.34 |  |
| `DisableCPUQuotaWithExclusiveCPUs` | beta | True | 1.33 |  |
| `DisableCloudProviders` | alpha | False | 1.22 | 1.28 |
| `DisableCloudProviders` | beta | True | 1.29 | 1.30 |
| `DisableCloudProviders` | stable | True | 1.31 | 1.32 |
| `DisableKubeletCloudCredentialProviders` | alpha | False | 1.23 | 1.28 |
| `DisableKubeletCloudCredentialProviders` | beta | True | 1.29 | 1.30 |
| `DisableKubeletCloudCredentialProviders` | stable | True | 1.31 | 1.32 |
| `DisableNodeKubeProxyVersion` | alpha | False | 1.29 | 1.30 |
| `DisableNodeKubeProxyVersion` | beta | True | 1.31.0 | 1.31.0 |
| `DisableNodeKubeProxyVersion` | deprecated | False | 1.31.1 |  |
| `DisableNodeKubeProxyVersion` | deprecated | False | 1.32 | 1.32 |
| `DisableNodeKubeProxyVersion` | deprecated | True | 1.33 | 1.35 |
| `DisableNodeKubeProxyVersion` | deprecated | True | 1.36 |  |
| `DownwardAPIHugePages` | alpha | False | 1.20 | 1.20 |
| `DownwardAPIHugePages` | beta | False | 1.21 | 1.21 |
| `DownwardAPIHugePages` | beta | True | 1.22 | 1.26 |
| `DownwardAPIHugePages` | stable | True | 1.27 | 1.28 |
| `DryRun` | alpha | False | 1.12 | 1.12 |
| `DryRun` | beta | True | 1.13 | 1.18 |
| `DryRun` | stable | True | 1.19 | 1.27 |
| `DynamicAuditing` | alpha | False | 1.13 | 1.18 |
| `DynamicAuditing` | deprecated |  | 1.19 | 1.19 |
| `DynamicKubeletConfig` | alpha | False | 1.4 | 1.10 |
| `DynamicKubeletConfig` | beta | True | 1.11 | 1.21 |
| `DynamicKubeletConfig` | deprecated | False | 1.22 | 1.25 |
| `DynamicProvisioningScheduling` | alpha | False | 1.11 | 1.11 |
| `DynamicProvisioningScheduling` | deprecated |  | 1.12 |  |
| `DynamicResourceAllocation` | alpha | False | 1.30 | 1.31 |
| `DynamicResourceAllocation` | beta | False | 1.32 | 1.33 |
| `DynamicResourceAllocation` | stable | True | 1.34 | 1.34 |
| `DynamicResourceAllocation` | stable | True | 1.35 |  |
| `DynamicVolumeProvisioning` | alpha | True | 1.3 | 1.7 |
| `DynamicVolumeProvisioning` | stable | True | 1.8 | 1.12 |
| `EfficientWatchResumption` | alpha | False | 1.20 | 1.20 |
| `EfficientWatchResumption` | beta | True | 1.21 | 1.23 |
| `EfficientWatchResumption` | stable | True | 1.24 | 1.32 |
| `ElasticIndexedJob` | beta | True | 1.27 | 1.30 |
| `ElasticIndexedJob` | stable | True | 1.31 |  |
| `EmptyDirVolumeMode` | alpha | False | 1.37 |  |
| `EnableAggregatedDiscoveryTimeout` | deprecated | True | 1.16 | 1.17 |
| `EnableEquivalenceClassCache` | alpha | False | 1.8 | 1.12 |
| `EnableEquivalenceClassCache` | deprecated |  | 1.13 | 1.23 |
| `EndpointSlice` | alpha | False | 1.16 | 1.16 |
| `EndpointSlice` | beta | False | 1.17 | 1.17 |
| `EndpointSlice` | beta | True | 1.18 | 1.20 |
| `EndpointSlice` | stable | True | 1.21 | 1.24 |
| `EndpointSliceNodeName` | alpha | False | 1.20 | 1.20 |
| `EndpointSliceNodeName` | stable | True | 1.21 | 1.24 |
| `EndpointSliceProxying` | alpha | False | 1.18 | 1.18 |
| `EndpointSliceProxying` | beta | True | 1.19 | 1.21 |
| `EndpointSliceProxying` | stable | True | 1.22 | 1.24 |
| `EndpointSliceTerminatingCondition` | alpha | False | 1.20 | 1.21 |
| `EndpointSliceTerminatingCondition` | beta | True | 1.22 | 1.25 |
| `EndpointSliceTerminatingCondition` | stable | True | 1.26 | 1.27 |
| `EnvFiles` | alpha | False | 1.34 | 1.34 |
| `EnvFiles` | beta | True | 1.35 |  |
| `EphemeralContainers` | alpha | False | 1.16 | 1.22 |
| `EphemeralContainers` | beta | True | 1.23 | 1.24 |
| `EphemeralContainers` | stable | True | 1.25 | 1.26 |
| `EtcdRangeStream` | beta | True | 1.37 |  |
| `EvenPodsSpread` | alpha | False | 1.16 | 1.17 |
| `EvenPodsSpread` | beta | True | 1.18 | 1.18 |
| `EvenPodsSpread` | stable | True | 1.19 | 1.21 |
| `EventedPLEG` | alpha | False | 1.26 |  |
| `ExcludeAdmissionWebhookVirtualResources` | beta | True | 1.37 |  |
| `ExecProbeTimeout` | stable | True | 1.20 |  |
| `ExpandCSIVolumes` | alpha | False | 1.14 | 1.15 |
| `ExpandCSIVolumes` | beta | True | 1.16 | 1.23 |
| `ExpandCSIVolumes` | stable | True | 1.24 | 1.26 |
| `ExpandInUsePersistentVolumes` | alpha | False | 1.11 | 1.14 |
| `ExpandInUsePersistentVolumes` | beta | True | 1.15 | 1.23 |
| `ExpandInUsePersistentVolumes` | stable | True | 1.24 | 1.26 |
| `ExpandPersistentVolumes` | alpha | False | 1.8 | 1.10 |
| `ExpandPersistentVolumes` | beta | True | 1.11 | 1.23 |
| `ExpandPersistentVolumes` | stable | True | 1.24 | 1.26 |
| `ExpandedDNSConfig` | alpha | False | 1.22 | 1.25 |
| `ExpandedDNSConfig` | beta | True | 1.26 | 1.27 |
| `ExpandedDNSConfig` | stable | True | 1.28 | 1.29 |
| `ExperimentalCriticalPodAnnotation` | alpha | False | 1.5 | 1.12 |
| `ExperimentalCriticalPodAnnotation` | deprecated | False | 1.13 | 1.16 |
| `ExperimentalHostUserNamespaceDefaulting` | beta | False | 1.5 | 1.27 |
| `ExperimentalHostUserNamespaceDefaulting` | deprecated | False | 1.28 | 1.29 |
| `ExternalPolicyForExternalIP` | stable | True | 1.18 | 1.22 |
| `ExternalServiceAccountTokenSigner` | alpha | False | 1.32 | 1.33 |
| `ExternalServiceAccountTokenSigner` | beta | True | 1.34 | 1.35 |
| `ExternalServiceAccountTokenSigner` | stable | True | 1.36 |  |
| `GCERegionalPersistentDisk` | beta | True | 1.10 | 1.12 |
| `GCERegionalPersistentDisk` | stable | True | 1.13 | 1.16 |
| `GRPCContainerProbe` | alpha | False | 1.23 | 1.23 |
| `GRPCContainerProbe` | beta | True | 1.24 | 1.26 |
| `GRPCContainerProbe` | stable | True | 1.27 | 1.28 |
| `GRPCContainerProbeTLS` | alpha | False | 1.37 |  |
| `GangScheduling` | alpha | False | 1.35 | 1.36 |
| `GenericEphemeralVolume` | alpha | False | 1.19 | 1.20 |
| `GenericEphemeralVolume` | beta | True | 1.21 | 1.22 |
| `GenericEphemeralVolume` | stable | True | 1.23 | 1.24 |
| `GenericWorkload` | alpha | False | 1.35 | 1.36 |
| `GenericWorkload` | beta | False | 1.37 |  |
| `GitRepoVolumeDriver` | deprecated | False | 1.33 |  |
| `GracefulNodeShutdown` | alpha | False | 1.20 | 1.20 |
| `GracefulNodeShutdown` | beta | True | 1.21 |  |
| `GracefulNodeShutdownBasedOnPodPriority` | alpha | False | 1.23 | 1.23 |
| `GracefulNodeShutdownBasedOnPodPriority` | beta | True | 1.24 |  |
| `H2CContainerProbe` | alpha | False | 1.37 |  |
| `HPAConfigurableTolerance` | alpha | False | 1.33 | 1.34 |
| `HPAConfigurableTolerance` | beta | False | 1.35 | 1.36 |
| `HPAConfigurableTolerance` | stable | True | 1.37 |  |
| `HPAContainerMetrics` | alpha | False | 1.20 | 1.26 |
| `HPAContainerMetrics` | beta | True | 1.27 | 1.29 |
| `HPAContainerMetrics` | stable | True | 1.30 | 1.31 |
| `HPAScaleToZero` | alpha | False | 1.16 | 1.36 |
| `HPAScaleToZero` | beta | True | 1.37 |  |
| `HonorPVReclaimPolicy` | alpha | False | 1.23 | 1.30 |
| `HonorPVReclaimPolicy` | beta | True | 1.31 | 1.32 |
| `HonorPVReclaimPolicy` | stable | True | 1.33 | 1.35 |
| `HostnameOverride` | alpha | False | 1.34 | 1.34 |
| `HostnameOverride` | beta | True | 1.35 | 1.36 |
| `HostnameOverride` | stable | True | 1.37 |  |
| `HugePageStorageMediumSize` | alpha | False | 1.18 | 1.18 |
| `HugePageStorageMediumSize` | beta | True | 1.19 | 1.21 |
| `HugePageStorageMediumSize` | stable | True | 1.22 | 1.24 |
| `HugePages` | alpha | False | 1.8 | 1.9 |
| `HugePages` | beta | True | 1.10 | 1.13 |
| `HugePages` | stable | True | 1.14 | 1.16 |
| `HugepageAwareEviction` | beta | True | 1.37 |  |
| `HyperVContainer` | alpha | False | 1.10 | 1.19 |
| `HyperVContainer` | deprecated | False | 1.20 | 1.20 |
| `IPTablesOwnershipCleanup` | alpha | False | 1.25 | 1.26 |
| `IPTablesOwnershipCleanup` | beta | True | 1.27 | 1.27 |
| `IPTablesOwnershipCleanup` | stable | True | 1.28 | 1.29 |
| `IPv6DualStack` | alpha | False | 1.15 | 1.20 |
| `IPv6DualStack` | beta | True | 1.21 | 1.22 |
| `IPv6DualStack` | stable | True | 1.23 | 1.24 |
| `IdentifyPodOS` | alpha | False | 1.23 | 1.23 |
| `IdentifyPodOS` | beta | True | 1.24 | 1.24 |
| `IdentifyPodOS` | stable | True | 1.25 | 1.26 |
| `ImageMaximumGCAge` | alpha | False | 1.29 | 1.29 |
| `ImageMaximumGCAge` | beta | True | 1.30 | 1.34 |
| `ImageMaximumGCAge` | stable | True | 1.35 |  |
| `ImageVolume` | alpha | False | 1.31 | 1.32 |
| `ImageVolume` | beta | False | 1.33 | 1.34 |
| `ImageVolume` | beta | True | 1.35 | 1.35 |
| `ImageVolume` | stable | True | 1.36 |  |
| `ImageVolumeWithDigest` | alpha | False | 1.35 |  |
| `ImmutableEphemeralVolumes` | alpha | False | 1.18 | 1.18 |
| `ImmutableEphemeralVolumes` | beta | True | 1.19 | 1.20 |
| `ImmutableEphemeralVolumes` | stable | True | 1.21 | 1.24 |
| `InOrderInformers` | alpha | True | 1.33 | 1.33 |
| `InOrderInformers` | beta | True | 1.34 |  |
| `InPlacePodLevelResourcesVerticalScaling` | alpha | False | 1.35 | 1.35 |
| `InPlacePodLevelResourcesVerticalScaling` | beta | True | 1.36 |  |
| `InPlacePodVerticalScaling` | alpha | False | 1.27 | 1.32 |
| `InPlacePodVerticalScaling` | beta | True | 1.33 | 1.34 |
| `InPlacePodVerticalScaling` | stable | True | 1.35 |  |
| `InPlacePodVerticalScalingAllocatedStatus` | alpha | False | 1.32 | 1.32 |
| `InPlacePodVerticalScalingAllocatedStatus` | deprecated | False | 1.33 |  |
| `InPlacePodVerticalScalingExclusiveCPUs` | alpha | False | 1.32 |  |
| `InPlacePodVerticalScalingExclusiveMemory` | alpha | False | 1.34 |  |
| `InPlacePodVerticalScalingInitContainers` | beta | True | 1.36 | 1.36 |
| `InPlacePodVerticalScalingInitContainers` | stable | True | 1.37 |  |
| `InPlacePodVerticalScalingMemoryBackedVolumes` | alpha | False | 1.37 |  |
| `InPlacePodVerticalScalingSchedulerPreemption` | alpha | False | 1.37 |  |
| `InTreePluginAWSUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginAzureDiskUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginAzureFileUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginGCEUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginOpenStackUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginPortworxUnregister` | alpha | False | 1.23 | 1.35 |
| `InTreePluginRBDUnregister` | alpha | False | 1.23 | 1.27 |
| `InTreePluginRBDUnregister` | deprecated | False | 1.28 | 1.30 |
| `InTreePluginvSphereUnregister` | alpha | False | 1.21 | 1.30 |
| `IndexedJob` | alpha | False | 1.21 | 1.21 |
| `IndexedJob` | beta | True | 1.22 | 1.23 |
| `IndexedJob` | stable | True | 1.24 | 1.25 |
| `InformerResourceVersion` | alpha | False | 1.30 | 1.34 |
| `InformerResourceVersion` | stable | True | 1.35 |  |
| `IngressClassNamespacedParams` | alpha | False | 1.21 | 1.21 |
| `IngressClassNamespacedParams` | beta | True | 1.22 | 1.22 |
| `IngressClassNamespacedParams` | stable | True | 1.23 | 1.24 |
| `Initializers` | alpha | False | 1.7 | 1.13 |
| `Initializers` | deprecated |  | 1.14 | 1.14 |
| `JobBackoffLimitPerIndex` | alpha | False | 1.28 | 1.28 |
| `JobBackoffLimitPerIndex` | beta | True | 1.29 | 1.32 |
| `JobBackoffLimitPerIndex` | stable | True | 1.33 |  |
| `JobManagedBy` | alpha | False | 1.30 | 1.31 |
| `JobManagedBy` | beta | True | 1.32 | 1.34 |
| `JobManagedBy` | stable | True | 1.35 |  |
| `JobMutableNodeSchedulingDirectives` | beta | True | 1.23 | 1.26 |
| `JobMutableNodeSchedulingDirectives` | stable | True | 1.27 | 1.28 |
| `JobPodFailurePolicy` | alpha | False | 1.25 | 1.25 |
| `JobPodFailurePolicy` | beta | True | 1.26 | 1.30 |
| `JobPodFailurePolicy` | stable | True | 1.31 | 1.32 |
| `JobPodReplacementPolicy` | alpha | False | 1.28 | 1.28 |
| `JobPodReplacementPolicy` | beta | True | 1.29 | 1.33 |
| `JobPodReplacementPolicy` | stable | True | 1.34 |  |
| `JobReadyPods` | alpha | False | 1.23 | 1.23 |
| `JobReadyPods` | beta | True | 1.24 | 1.28 |
| `JobReadyPods` | stable | True | 1.29 | 1.30 |
| `JobSuccessPolicy` | alpha | False | 1.30 | 1.30 |
| `JobSuccessPolicy` | beta | True | 1.31 | 1.32 |
| `JobSuccessPolicy` | stable | True | 1.33 |  |
| `JobTrackingWithFinalizers` | alpha | False | 1.22 | 1.22 |
| `JobTrackingWithFinalizers` | beta | False | 1.23 | 1.24 |
| `JobTrackingWithFinalizers` | beta | True | 1.25 | 1.25 |
| `JobTrackingWithFinalizers` | stable | True | 1.26 | 1.28 |
| `KMSv1` | deprecated | True | 1.28 | 1.28 |
| `KMSv1` | deprecated | False | 1.29 |  |
| `KMSv2` | alpha | False | 1.25 | 1.26 |
| `KMSv2` | beta | True | 1.27 | 1.28 |
| `KMSv2` | stable | True | 1.29 | 1.31 |
| `KMSv2KDF` | beta | False | 1.28 | 1.28 |
| `KMSv2KDF` | stable | True | 1.29 | 1.31 |
| `KubeProxyDrainingTerminatingNodes` | alpha | False | 1.28 | 1.30 |
| `KubeProxyDrainingTerminatingNodes` | beta | True | 1.30 | 1.30 |
| `KubeProxyDrainingTerminatingNodes` | stable | True | 1.31 | 1.32 |
| `KubeProxyIPVS` | deprecated | True | 1.37 |  |
| `KubeProxyNFTablesLocalhostNodePorts` | alpha | False | 1.37 |  |
| `KubeletCgroupDriverFromCRI` | alpha | False | 1.28 | 1.30 |
| `KubeletCgroupDriverFromCRI` | beta | True | 1.31 | 1.33 |
| `KubeletCgroupDriverFromCRI` | stable | True | 1.34 |  |
| `KubeletConfigFile` | alpha | False | 1.8 | 1.9 |
| `KubeletConfigFile` | deprecated |  | 1.10 | 1.10 |
| `KubeletCrashLoopBackOffMax` | alpha | False | 1.32 | 1.34 |
| `KubeletCrashLoopBackOffMax` | beta | True | 1.35 |  |
| `KubeletCredentialProviders` | alpha | False | 1.20 | 1.23 |
| `KubeletCredentialProviders` | beta | True | 1.24 | 1.25 |
| `KubeletCredentialProviders` | stable | True | 1.26 | 1.28 |
| `KubeletEnsureSecretPulledImages` | alpha | False | 1.33 | 1.34 |
| `KubeletEnsureSecretPulledImages` | beta | True | 1.35 |  |
| `KubeletFineGrainedAuthz` | alpha | False | 1.32 | 1.32 |
| `KubeletFineGrainedAuthz` | beta | True | 1.33 | 1.35 |
| `KubeletFineGrainedAuthz` | stable | True | 1.36 |  |
| `KubeletInUserNamespace` | alpha | False | 1.22 | 1.36 |
| `KubeletInUserNamespace` | beta | True | 1.37 |  |
| `KubeletPSI` | alpha | False | 1.33 | 1.33 |
| `KubeletPSI` | beta | True | 1.34 | 1.35 |
| `KubeletPSI` | stable | True | 1.36 |  |
| `KubeletPluginsWatcher` | alpha | False | 1.11 | 1.11 |
| `KubeletPluginsWatcher` | beta | True | 1.12 | 1.12 |
| `KubeletPluginsWatcher` | stable | True | 1.13 | 1.16 |
| `KubeletPodResources` | alpha | False | 1.13 | 1.14 |
| `KubeletPodResources` | beta | True | 1.15 | 1.27 |
| `KubeletPodResources` | stable | True | 1.28 | 1.29 |
| `KubeletPodResourcesDynamicResources` | alpha | False | 1.27 | 1.33 |
| `KubeletPodResourcesDynamicResources` | beta | True | 1.34 | 1.35 |
| `KubeletPodResourcesDynamicResources` | stable | True | 1.36 |  |
| `KubeletPodResourcesGet` | alpha | False | 1.27 | 1.33 |
| `KubeletPodResourcesGet` | beta | True | 1.34 | 1.35 |
| `KubeletPodResourcesGet` | stable | True | 1.36 |  |
| `KubeletPodResourcesGetAllocatable` | alpha | False | 1.21 | 1.22 |
| `KubeletPodResourcesGetAllocatable` | beta | True | 1.23 | 1.27 |
| `KubeletPodResourcesGetAllocatable` | stable | True | 1.28 | 1.29 |
| `KubeletSeparateDiskGC` | alpha | False | 1.29 | 1.30 |
| `KubeletSeparateDiskGC` | beta | True | 1.31 |  |
| `KubeletServiceAccountTokenForCredentialProviders` | alpha | False | 1.33 | 1.33 |
| `KubeletServiceAccountTokenForCredentialProviders` | beta | True | 1.34 |  |
| `KubeletTracing` | alpha | False | 1.25 | 1.26 |
| `KubeletTracing` | beta | True | 1.27 | 1.33 |
| `KubeletTracing` | stable | True | 1.34 |  |
| `LegacyNodeRoleBehavior` | alpha | False | 1.16 | 1.18 |
| `LegacyNodeRoleBehavior` | beta | True | 1.19 | 1.20 |
| `LegacyNodeRoleBehavior` | stable | False | 1.21 | 1.22 |
| `LegacyServiceAccountTokenCleanUp` | alpha | False | 1.28 | 1.28 |
| `LegacyServiceAccountTokenCleanUp` | beta | True | 1.29 | 1.29 |
| `LegacyServiceAccountTokenCleanUp` | stable | True | 1.30 | 1.31 |
| `LegacyServiceAccountTokenNoAutoGeneration` | beta | True | 1.24 | 1.25 |
| `LegacyServiceAccountTokenNoAutoGeneration` | stable | True | 1.26 | 1.28 |
| `LegacyServiceAccountTokenTracking` | alpha | False | 1.26 | 1.26 |
| `LegacyServiceAccountTokenTracking` | beta | True | 1.27 | 1.27 |
| `LegacyServiceAccountTokenTracking` | stable | True | 1.28 | 1.29 |
| `ListFromCacheSnapshot` | alpha | False | 1.33 | 1.33 |
| `ListFromCacheSnapshot` | beta | True | 1.34 |  |
| `LoadBalancerIPMode` | alpha | False | 1.29 | 1.30 |
| `LoadBalancerIPMode` | beta | True | 1.30 | 1.31 |
| `LoadBalancerIPMode` | stable | True | 1.32 | 1.34 |
| `LocalStorageCapacityIsolation` | alpha | False | 1.7 | 1.9 |
| `LocalStorageCapacityIsolation` | beta | True | 1.10 | 1.24 |
| `LocalStorageCapacityIsolation` | stable | True | 1.25 | 1.26 |
| `LocalStorageCapacityIsolationFSQuotaMonitoring` | alpha | False | 1.15 | 1.30 |
| `LocalStorageCapacityIsolationFSQuotaMonitoring` | beta | False | 1.31 |  |
| `LogarithmicScaleDown` | alpha | False | 1.21 | 1.21 |
| `LogarithmicScaleDown` | beta | True | 1.22 | 1.30 |
| `LogarithmicScaleDown` | stable | True | 1.31 |  |
| `LoggingAlphaOptions` | alpha | False | 1.24 |  |
| `LoggingBetaOptions` | beta | True | 1.24 |  |
| `ManifestBasedAdmissionControlConfig` | alpha | False | 1.36 | 1.36 |
| `ManifestBasedAdmissionControlConfig` | beta | True | 1.37 |  |
| `MatchLabelKeysInPodAffinity` | alpha | False | 1.29 | 1.30 |
| `MatchLabelKeysInPodAffinity` | beta | True | 1.31 | 1.32 |
| `MatchLabelKeysInPodAffinity` | stable | True | 1.33 |  |
| `MatchLabelKeysInPodTopologySpread` | alpha | False | 1.25 | 1.26 |
| `MatchLabelKeysInPodTopologySpread` | beta | True | 1.27 |  |
| `MatchLabelKeysInPodTopologySpreadSelectorMerge` | beta | True | 1.34 |  |
| `MaxUnavailableStatefulSet` | alpha | False | 1.24 | 1.34 |
| `MaxUnavailableStatefulSet` | beta | True | 1.35.0 | 1.35.3 |
| `MaxUnavailableStatefulSet` | beta | False | 1.35.4 | 1.36 |
| `MaxUnavailableStatefulSet` | beta | True | 1.37 |  |
| `MemoryManager` | alpha | False | 1.21 | 1.21 |
| `MemoryManager` | beta | True | 1.22 | 1.31 |
| `MemoryManager` | stable | True | 1.32 |  |
| `MemoryQoS` | alpha | False | 1.22 | 1.36 |
| `MemoryQoS` | beta | True | 1.37 |  |
| `MinDomainsInPodTopologySpread` | alpha | False | 1.24 | 1.24 |
| `MinDomainsInPodTopologySpread` | beta | False | 1.25 | 1.26 |
| `MinDomainsInPodTopologySpread` | beta | True | 1.27 | 1.29 |
| `MinDomainsInPodTopologySpread` | stable | True | 1.30 | 1.31 |
| `MinimizeIPTablesRestore` | alpha | False | 1.26 | 1.26 |
| `MinimizeIPTablesRestore` | beta | True | 1.27 | 1.27 |
| `MinimizeIPTablesRestore` | stable | True | 1.28 | 1.29 |
| `MixedProtocolLBService` | alpha | False | 1.20 | 1.23 |
| `MixedProtocolLBService` | beta | True | 1.24 | 1.25 |
| `MixedProtocolLBService` | stable | True | 1.26 | 1.27 |
| `MountContainers` | alpha | False | 1.9 | 1.16 |
| `MountContainers` | deprecated | False | 1.17 | 1.17 |
| `MountPropagation` | alpha | False | 1.8 | 1.9 |
| `MountPropagation` | beta | True | 1.10 | 1.11 |
| `MountPropagation` | stable | True | 1.12 | 1.14 |
| `MultiCIDRRangeAllocator` | alpha | False | 1.25 | 1.28 |
| `MultiCIDRServiceAllocator` | alpha | False | 1.27 | 1.30 |
| `MultiCIDRServiceAllocator` | beta | False | 1.31 | 1.32 |
| `MultiCIDRServiceAllocator` | stable | True | 1.33 |  |
| `MutableCSINodeAllocatableCount` | alpha | False | 1.33 | 1.33 |
| `MutableCSINodeAllocatableCount` | beta | False | 1.34 | 1.34 |
| `MutableCSINodeAllocatableCount` | beta | True | 1.35 | 1.35 |
| `MutableCSINodeAllocatableCount` | stable | True | 1.36 |  |
| `MutablePVNodeAffinity` | alpha | False | 1.35 |  |
| `MutablePodResourcesForSuspendedJobs` | alpha | False | 1.35 | 1.35 |
| `MutablePodResourcesForSuspendedJobs` | beta | True | 1.36 |  |
| `MutableSchedulingDirectivesForSuspendedJobs` | alpha | False | 1.35 | 1.35 |
| `MutableSchedulingDirectivesForSuspendedJobs` | beta | True | 1.36 |  |
| `MutatingAdmissionPolicy` | alpha | False | 1.30 | 1.33 |
| `MutatingAdmissionPolicy` | beta | False | 1.34 | 1.35 |
| `MutatingAdmissionPolicy` | stable | True | 1.36 |  |
| `NFTablesProxyMode` | alpha | False | 1.29 | 1.30 |
| `NFTablesProxyMode` | beta | True | 1.31 | 1.32 |
| `NFTablesProxyMode` | stable | True | 1.33 |  |
| `NamespaceDefaultLabelName` | beta | True | 1.21 | 1.21 |
| `NamespaceDefaultLabelName` | stable | True | 1.22 | 1.23 |
| `NativeHistograms` | alpha | False | 1.36 | 1.36 |
| `NativeHistograms` | beta | True | 1.37 |  |
| `NetworkPolicyEndPort` | alpha | False | 1.21 | 1.21 |
| `NetworkPolicyEndPort` | beta | True | 1.22 | 1.24 |
| `NetworkPolicyEndPort` | stable | True | 1.25 | 1.26 |
| `NetworkPolicyStatus` | alpha | False | 1.24 | 1.27 |
| `NewVolumeManagerReconstruction` | alpha | False | 1.25 | 1.26 |
| `NewVolumeManagerReconstruction` | beta | True | 1.27 | 1.29 |
| `NewVolumeManagerReconstruction` | stable | True | 1.30 | 1.31 |
| `NodeDeclaredFeatures` | alpha | False | 1.35 | 1.35 |
| `NodeDeclaredFeatures` | beta | True | 1.36 | 1.36 |
| `NodeDeclaredFeatures` | stable | True | 1.37 |  |
| `NodeDisruptionExclusion` | alpha | False | 1.16 | 1.18 |
| `NodeDisruptionExclusion` | beta | True | 1.19 | 1.20 |
| `NodeDisruptionExclusion` | stable | True | 1.21 | 1.22 |
| `NodeInclusionPolicyInPodTopologySpread` | alpha | False | 1.25 | 1.25 |
| `NodeInclusionPolicyInPodTopologySpread` | beta | True | 1.26 | 1.32 |
| `NodeInclusionPolicyInPodTopologySpread` | stable | True | 1.33 |  |
| `NodeLease` | alpha | False | 1.12 | 1.13 |
| `NodeLease` | beta | True | 1.14 | 1.16 |
| `NodeLease` | stable | True | 1.17 | 1.23 |
| `NodeLifecycleConditions` | alpha | False | 1.37 |  |
| `NodeLogQuery` | alpha | False | 1.27 | 1.29 |
| `NodeLogQuery` | beta | False | 1.30 | 1.35 |
| `NodeLogQuery` | stable | True | 1.36 |  |
| `NodeOutOfServiceVolumeDetach` | alpha | False | 1.24 | 1.25 |
| `NodeOutOfServiceVolumeDetach` | beta | True | 1.26 | 1.27 |
| `NodeOutOfServiceVolumeDetach` | stable | True | 1.28 | 1.31 |
| `NodeSwap` | alpha | False | 1.22 | 1.27 |
| `NodeSwap` | beta | False | 1.28 | 1.29 |
| `NodeSwap` | beta | True | 1.30 | 1.33 |
| `NodeSwap` | stable | True | 1.34 |  |
| `NominatedNodeNameForExpectation` | alpha | False | 1.34 | 1.34 |
| `NominatedNodeNameForExpectation` | beta | True | 1.35 |  |
| `NonPreemptingPriority` | alpha | False | 1.15 | 1.18 |
| `NonPreemptingPriority` | beta | True | 1.19 | 1.23 |
| `NonPreemptingPriority` | stable | True | 1.24 | 1.25 |
| `OpenAPIEnums` | alpha | False | 1.23 | 1.23 |
| `OpenAPIEnums` | beta | True | 1.24 |  |
| `OpenAPIV3` | alpha | False | 1.23 | 1.23 |
| `OpenAPIV3` | beta | True | 1.24 | 1.26 |
| `OpenAPIV3` | stable | True | 1.27 | 1.28 |
| `OpportunisticBatching` | beta | True | 1.35 |  |
| `OrderedNamespaceDeletion` | beta | False | 1.30 | 1.32 |
| `OrderedNamespaceDeletion` | beta | True | 1.33 | 1.33 |
| `OrderedNamespaceDeletion` | stable | True | 1.34 |  |
| `PDBUnhealthyPodEvictionPolicy` | alpha | False | 1.26 | 1.26 |
| `PDBUnhealthyPodEvictionPolicy` | beta | True | 1.27 | 1.30 |
| `PDBUnhealthyPodEvictionPolicy` | stable | True | 1.31 | 1.32 |
| `PVCProtection` | alpha | False | 1.9 | 1.9 |
| `PVCProtection` | deprecated |  | 1.10 | 1.10 |
| `PersistentLocalVolumes` | alpha | False | 1.7 | 1.9 |
| `PersistentLocalVolumes` | beta | True | 1.10 | 1.13 |
| `PersistentLocalVolumes` | stable | True | 1.14 | 1.16 |
| `PersistentVolumeClaimUnusedSinceTime` | alpha | False | 1.36 | 1.36 |
| `PersistentVolumeClaimUnusedSinceTime` | beta | True | 1.37 |  |
| `PersistentVolumeLastPhaseTransitionTime` | alpha | False | 1.28 | 1.28 |
| `PersistentVolumeLastPhaseTransitionTime` | beta | True | 1.29 | 1.30 |
| `PersistentVolumeLastPhaseTransitionTime` | stable | True | 1.31 | 1.32 |
| `PodAffinityNamespaceSelector` | alpha | False | 1.21 | 1.21 |
| `PodAffinityNamespaceSelector` | beta | True | 1.22 | 1.23 |
| `PodAffinityNamespaceSelector` | stable | True | 1.24 | 1.25 |
| `PodAndContainerStatsFromCRI` | alpha | False | 1.23 | 1.36 |
| `PodAndContainerStatsFromCRI` | beta | False | 1.37 |  |
| `PodCertificateRequest` | alpha | False | 1.34 | 1.34 |
| `PodCertificateRequest` | beta | False | 1.35 | 1.36 |
| `PodCertificateRequest` | stable | True | 1.37 |  |
| `PodDeletionCost` | alpha | False | 1.21 | 1.21 |
| `PodDeletionCost` | beta | True | 1.22 |  |
| `PodDisruptionBudget` | alpha | False | 1.3 | 1.4 |
| `PodDisruptionBudget` | beta | True | 1.5 | 1.20 |
| `PodDisruptionBudget` | stable | True | 1.21 | 1.25 |
| `PodDisruptionConditions` | alpha | False | 1.25 | 1.25 |
| `PodDisruptionConditions` | beta | True | 1.26 | 1.30 |
| `PodDisruptionConditions` | stable | True | 1.31 | 1.33 |
| `PodGroupPreemptionPolicy` | alpha | False | 1.37 |  |
| `PodHasNetworkCondition` | alpha | False | 1.25 | 1.27 |
| `PodHostIPs` | alpha | False | 1.28 | 1.28 |
| `PodHostIPs` | beta | True | 1.29 | 1.30 |
| `PodHostIPs` | stable | True | 1.30 | 1.31 |
| `PodIndexLabel` | beta | True | 1.28 | 1.31 |
| `PodIndexLabel` | stable | True | 1.32 |  |
| `PodLevelResourceManagers` | alpha | False | 1.36 | 1.36 |
| `PodLevelResourceManagers` | beta | False | 1.37 |  |
| `PodLevelResources` | alpha | False | 1.32 | 1.33 |
| `PodLevelResources` | beta | True | 1.34 |  |
| `PodLifecycleSleepAction` | alpha | False | 1.29 | 1.29 |
| `PodLifecycleSleepAction` | beta | True | 1.30 | 1.33 |
| `PodLifecycleSleepAction` | stable | True | 1.34 |  |
| `PodLifecycleSleepActionAllowZero` | alpha | False | 1.32 | 1.32 |
| `PodLifecycleSleepActionAllowZero` | beta | True | 1.33 | 1.33 |
| `PodLifecycleSleepActionAllowZero` | stable | True | 1.34 |  |
| `PodLogsQuerySplitStreams` | alpha | False | 1.32 |  |
| `PodObservedGenerationTracking` | alpha | False | 1.33 | 1.33 |
| `PodObservedGenerationTracking` | beta | True | 1.34 | 1.34 |
| `PodObservedGenerationTracking` | stable | True | 1.35 |  |
| `PodOverhead` | alpha | False | 1.16 | 1.17 |
| `PodOverhead` | beta | True | 1.18 | 1.23 |
| `PodOverhead` | stable | True | 1.24 | 1.25 |
| `PodPriority` | alpha | False | 1.8 | 1.10 |
| `PodPriority` | beta | True | 1.11 | 1.13 |
| `PodPriority` | stable | True | 1.14 | 1.18 |
| `PodReadinessGates` | alpha | False | 1.11 | 1.11 |
| `PodReadinessGates` | beta | True | 1.12 | 1.13 |
| `PodReadinessGates` | stable | True | 1.14 | 1.16 |
| `PodReadyToStartContainersCondition` | alpha | False | 1.28 | 1.28 |
| `PodReadyToStartContainersCondition` | beta | True | 1.29 | 1.36 |
| `PodReadyToStartContainersCondition` | stable | True | 1.37 |  |
| `PodSchedulingReadiness` | alpha | False | 1.26 | 1.26 |
| `PodSchedulingReadiness` | beta | True | 1.27 | 1.29 |
| `PodSchedulingReadiness` | stable | True | 1.30 |  |
| `PodSecurity` | alpha | False | 1.22 | 1.22 |
| `PodSecurity` | beta | True | 1.23 | 1.24 |
| `PodSecurity` | stable | True | 1.25 | 1.27 |
| `PodShareProcessNamespace` | alpha | False | 1.10 | 1.11 |
| `PodShareProcessNamespace` | beta | True | 1.12 | 1.16 |
| `PodShareProcessNamespace` | stable | True | 1.17 | 1.19 |
| `PodTopologyLabelsAdmission` | alpha | False | 1.33 | 1.34 |
| `PodTopologyLabelsAdmission` | beta | True | 1.35 |  |
| `PodsAPI` | alpha | False | 1.36 | 1.36 |
| `PodsAPI` | beta | True | 1.37 |  |
| `PortForwardWebsockets` | alpha | False | 1.30 | 1.30 |
| `PortForwardWebsockets` | beta | True | 1.31 |  |
| `PreferNominatedNode` | alpha | False | 1.21 | 1.21 |
| `PreferNominatedNode` | beta | True | 1.22 | 1.23 |
| `PreferNominatedNode` | stable | True | 1.24 | 1.25 |
| `PreferSameTrafficDistribution` | alpha | False | 1.33 | 1.33 |
| `PreferSameTrafficDistribution` | beta | True | 1.34 | 1.34 |
| `PreferSameTrafficDistribution` | stable | True | 1.35 |  |
| `PreventStaticPodAPIReferences` | beta | True | 1.34 |  |
| `ProbeTerminationGracePeriod` | alpha | False | 1.21 | 1.21 |
| `ProbeTerminationGracePeriod` | beta | False | 1.22 | 1.24 |
| `ProbeTerminationGracePeriod` | beta | True | 1.25 | 1.27 |
| `ProbeTerminationGracePeriod` | stable | True | 1.28 | 1.28 |
| `ProcMountType` | alpha | False | 1.12 | 1.30 |
| `ProcMountType` | beta | False | 1.31 | 1.32 |
| `ProcMountType` | beta | True | 1.33 | 1.35 |
| `ProcMountType` | stable | True | 1.36 |  |
| `ProxyTerminatingEndpoints` | alpha | False | 1.22 | 1.25 |
| `ProxyTerminatingEndpoints` | beta | True | 1.26 | 1.27 |
| `ProxyTerminatingEndpoints` | stable | True | 1.28 | 1.29 |
| `QOSReserved` | alpha | False | 1.11 |  |
| `ReadOnlyAPIDataVolumes` | beta | True | 1.8 | 1.9 |
| `ReadOnlyAPIDataVolumes` | stable |  | 1.10 | 1.10 |
| `ReadWriteOncePod` | alpha | False | 1.22 | 1.26 |
| `ReadWriteOncePod` | beta | True | 1.27 | 1.28 |
| `ReadWriteOncePod` | stable | True | 1.29 | 1.30 |
| `RecoverVolumeExpansionFailure` | alpha | False | 1.23 | 1.31 |
| `RecoverVolumeExpansionFailure` | beta | True | 1.32 | 1.33 |
| `RecoverVolumeExpansionFailure` | stable | True | 1.34 |  |
| `RecursiveReadOnlyMounts` | alpha | False | 1.30 | 1.30 |
| `RecursiveReadOnlyMounts` | beta | True | 1.31 | 1.32 |
| `RecursiveReadOnlyMounts` | stable | True | 1.33 |  |
| `ReduceDefaultCrashLoopBackOffDecay` | alpha | False | 1.33 |  |
| `RelaxedDNSSearchValidation` | alpha | False | 1.32 | 1.32 |
| `RelaxedDNSSearchValidation` | beta | True | 1.33 | 1.33 |
| `RelaxedDNSSearchValidation` | stable | True | 1.34 | 1.36 |
| `RelaxedEnvironmentVariableValidation` | alpha | False | 1.30 | 1.31 |
| `RelaxedEnvironmentVariableValidation` | beta | True | 1.32 | 1.33 |
| `RelaxedEnvironmentVariableValidation` | stable | True | 1.34 |  |
| `RelaxedServiceNameValidation` | alpha | False | 1.34 | 1.35 |
| `RelaxedServiceNameValidation` | beta | True | 1.36 | 1.36 |
| `RelaxedServiceNameValidation` | stable | True | 1.37 |  |
| `ReloadKubeletServerCertificateFile` | beta | True | 1.31 |  |
| `RemainingItemCount` | alpha | False | 1.15 | 1.15 |
| `RemainingItemCount` | beta | True | 1.16 | 1.28 |
| `RemainingItemCount` | stable | True | 1.29 | 1.32 |
| `RemoteRequestHeaderUID` | alpha | False | 1.32 |  |
| `RemoveSelfLink` | alpha | False | 1.16 | 1.19 |
| `RemoveSelfLink` | beta | True | 1.20 | 1.23 |
| `RemoveSelfLink` | stable | True | 1.24 | 1.29 |
| `RequestManagement` | alpha | False | 1.15 | 1.16 |
| `RequestManagement` | deprecated |  | 1.17 | 1.17 |
| `ResilientWatchCacheInitialization` | beta | True | 1.31 | 1.33 |
| `ResilientWatchCacheInitialization` | stable | True | 1.34 |  |
| `ResourceHealthStatus` | alpha | False | 1.31 | 1.35 |
| `ResourceHealthStatus` | beta | True | 1.36 |  |
| `ResourceLimitsPriorityFunction` | alpha | False | 1.9 | 1.18 |
| `ResourceLimitsPriorityFunction` | deprecated |  | 1.19 | 1.19 |
| `ResourceQuotaScopeSelectors` | alpha | False | 1.11 | 1.11 |
| `ResourceQuotaScopeSelectors` | beta | True | 1.12 | 1.16 |
| `ResourceQuotaScopeSelectors` | stable | True | 1.17 | 1.18 |
| `RestartAllContainersOnContainerExits` | alpha | False | 1.35 | 1.35 |
| `RestartAllContainersOnContainerExits` | beta | True | 1.36 |  |
| `RetroactiveDefaultStorageClass` | alpha | False | 1.25 | 1.25 |
| `RetroactiveDefaultStorageClass` | beta | True | 1.26 | 1.27 |
| `RetroactiveDefaultStorageClass` | stable | True | 1.28 | 1.28 |
| `RetryGenerateName` | alpha | False | 1.30 | 1.30 |
| `RetryGenerateName` | beta | True | 1.31 | 1.31 |
| `RetryGenerateName` | stable | True | 1.32 |  |
| `RootCAConfigMap` | alpha | False | 1.13 | 1.19 |
| `RootCAConfigMap` | beta | True | 1.20 | 1.20 |
| `RootCAConfigMap` | stable | True | 1.21 | 1.22 |
| `RotateKubeletClientCertificate` | beta | True | 1.8 | 1.18 |
| `RotateKubeletClientCertificate` | stable | True | 1.19 | 1.21 |
| `RotateKubeletServerCertificate` | alpha | False | 1.7 | 1.11 |
| `RotateKubeletServerCertificate` | beta | True | 1.12 |  |
| `RunAsGroup` | beta | True | 1.14 | 1.20 |
| `RunAsGroup` | stable | True | 1.21 | 1.22 |
| `RuntimeClass` | alpha | False | 1.12 | 1.13 |
| `RuntimeClass` | beta | True | 1.14 | 1.19 |
| `RuntimeClass` | stable | True | 1.20 | 1.24 |
| `RuntimeClassInImageCriApi` | alpha | False | 1.29 |  |
| `SCTPSupport` | alpha | False | 1.12 | 1.18 |
| `SCTPSupport` | beta | True | 1.19 | 1.19 |
| `SCTPSupport` | stable | True | 1.20 | 1.22 |
| `SELinuxChangePolicy` | alpha | False | 1.32 | 1.32 |
| `SELinuxChangePolicy` | beta | True | 1.33 | 1.35 |
| `SELinuxChangePolicy` | stable | True | 1.36 |  |
| `SELinuxMount` | alpha | False | 1.30 | 1.32 |
| `SELinuxMount` | beta | False | 1.33 | 1.36 |
| `SELinuxMount` | stable | True | 1.37 |  |
| `SELinuxMountReadWriteOncePod` | alpha | False | 1.25 | 1.26 |
| `SELinuxMountReadWriteOncePod` | beta | False | 1.27 | 1.27 |
| `SELinuxMountReadWriteOncePod` | beta | True | 1.28 | 1.35 |
| `SELinuxMountReadWriteOncePod` | stable | True | 1.36 |  |
| `ScheduleDaemonSetPods` | alpha | False | 1.11 | 1.11 |
| `ScheduleDaemonSetPods` | beta | True | 1.12 | 1.16 |
| `ScheduleDaemonSetPods` | stable | True | 1.17 | 1.18 |
| `SchedulerAsyncAPICalls` | beta | True | 1.34 |  |
| `SchedulerAsyncPreemption` | alpha | False | 1.32 | 1.32 |
| `SchedulerAsyncPreemption` | beta | True | 1.33 |  |
| `SchedulerPopFromBackoffQ` | beta | True | 1.33 |  |
| `SchedulerQueueingHints` | beta | True | 1.28 | 1.28 |
| `SchedulerQueueingHints` | beta | False | 1.29 | 1.31 |
| `SchedulerQueueingHints` | beta | True | 1.32 | 1.33 |
| `SchedulerQueueingHints` | stable | True | 1.34 |  |
| `SeccompDefault` | alpha | False | 1.22 | 1.24 |
| `SeccompDefault` | beta | True | 1.25 | 1.26 |
| `SeccompDefault` | stable | True | 1.27 | 1.28 |
| `SecurityContextDeny` | alpha | False | 1.27 | 1.29 |
| `SelectorIndex` | alpha | False | 1.18 | 1.18 |
| `SelectorIndex` | beta | True | 1.19 | 1.19 |
| `SelectorIndex` | stable | True | 1.20 | 1.25 |
| `SeparateCacheWatchRPC` | beta | True | 1.28 | 1.32 |
| `SeparateCacheWatchRPC` | deprecated | False | 1.33 |  |
| `SeparateTaintEvictionController` | beta | True | 1.29 | 1.33 |
| `SeparateTaintEvictionController` | stable | True | 1.34 |  |
| `ServerSideApply` | alpha | False | 1.14 | 1.15 |
| `ServerSideApply` | beta | True | 1.16 | 1.21 |
| `ServerSideApply` | stable | True | 1.22 | 1.31 |
| `ServerSideFieldValidation` | alpha | False | 1.23 | 1.24 |
| `ServerSideFieldValidation` | beta | True | 1.25 | 1.26 |
| `ServerSideFieldValidation` | stable | True | 1.27 | 1.31 |
| `ServiceAccountIssuerDiscovery` | alpha | False | 1.18 | 1.19 |
| `ServiceAccountIssuerDiscovery` | beta | True | 1.20 | 1.20 |
| `ServiceAccountIssuerDiscovery` | stable | True | 1.21 | 1.23 |
| `ServiceAccountNodeAudienceRestriction` | beta | False | 1.32 | 1.32 |
| `ServiceAccountNodeAudienceRestriction` | beta | True | 1.33 |  |
| `ServiceAccountTokenJTI` | alpha | False | 1.29 | 1.29 |
| `ServiceAccountTokenJTI` | beta | True | 1.30 | 1.31 |
| `ServiceAccountTokenJTI` | stable | True | 1.32 |  |
| `ServiceAccountTokenNodeBinding` | alpha | False | 1.29 | 1.30 |
| `ServiceAccountTokenNodeBinding` | beta | True | 1.31 | 1.32 |
| `ServiceAccountTokenNodeBinding` | stable | True | 1.33 |  |
| `ServiceAccountTokenNodeBindingValidation` | alpha | False | 1.29 | 1.29 |
| `ServiceAccountTokenNodeBindingValidation` | beta | True | 1.30 | 1.31 |
| `ServiceAccountTokenNodeBindingValidation` | stable | True | 1.32 |  |
| `ServiceAccountTokenPodNodeInfo` | alpha | False | 1.29 | 1.29 |
| `ServiceAccountTokenPodNodeInfo` | beta | True | 1.30 | 1.31 |
| `ServiceAccountTokenPodNodeInfo` | stable | True | 1.32 |  |
| `ServiceAppProtocol` | alpha | False | 1.18 | 1.18 |
| `ServiceAppProtocol` | beta | True | 1.19 | 1.19 |
| `ServiceAppProtocol` | stable | True | 1.20 | 1.22 |
| `ServiceIPStaticSubrange` | alpha | False | 1.24 | 1.24 |
| `ServiceIPStaticSubrange` | beta | True | 1.25 | 1.25 |
| `ServiceIPStaticSubrange` | stable | True | 1.26 | 1.27 |
| `ServiceInternalTrafficPolicy` | alpha | False | 1.21 | 1.21 |
| `ServiceInternalTrafficPolicy` | beta | True | 1.22 | 1.25 |
| `ServiceInternalTrafficPolicy` | stable | True | 1.26 | 1.27 |
| `ServiceLBNodePortControl` | alpha | False | 1.20 | 1.21 |
| `ServiceLBNodePortControl` | beta | True | 1.22 | 1.23 |
| `ServiceLBNodePortControl` | stable | True | 1.24 | 1.25 |
| `ServiceLoadBalancerClass` | alpha | False | 1.21 | 1.21 |
| `ServiceLoadBalancerClass` | beta | True | 1.22 | 1.23 |
| `ServiceLoadBalancerClass` | stable | True | 1.24 | 1.25 |
| `ServiceLoadBalancerFinalizer` | alpha | False | 1.15 | 1.15 |
| `ServiceLoadBalancerFinalizer` | beta | True | 1.16 | 1.16 |
| `ServiceLoadBalancerFinalizer` | stable | True | 1.17 | 1.20 |
| `ServiceNodeExclusion` | alpha | False | 1.8 | 1.18 |
| `ServiceNodeExclusion` | beta | True | 1.19 | 1.20 |
| `ServiceNodeExclusion` | stable | True | 1.21 | 1.22 |
| `ServiceNodePortStaticSubrange` | alpha | False | 1.27 | 1.27 |
| `ServiceNodePortStaticSubrange` | beta | True | 1.28 | 1.28 |
| `ServiceNodePortStaticSubrange` | stable | True | 1.29 | 1.30 |
| `ServiceTopology` | alpha | False | 1.17 | 1.19 |
| `ServiceTopology` | deprecated | False | 1.20 | 1.22 |
| `ServiceTrafficDistribution` | alpha | False | 1.30 | 1.30 |
| `ServiceTrafficDistribution` | beta | True | 1.31 | 1.32 |
| `ServiceTrafficDistribution` | stable | True | 1.33 |  |
| `SetHostnameAsFQDN` | alpha | False | 1.19 | 1.19 |
| `SetHostnameAsFQDN` | beta | True | 1.20 | 1.21 |
| `SetHostnameAsFQDN` | stable | True | 1.22 | 1.24 |
| `ShardedListAndWatch` | alpha | False | 1.36 |  |
| `SidecarContainers` | alpha | False | 1.28 | 1.28 |
| `SidecarContainers` | beta | True | 1.29 | 1.32 |
| `SidecarContainers` | stable | True | 1.33 |  |
| `SizeBasedListCostEstimate` | beta | True | 1.34 |  |
| `SizeMemoryBackedVolumes` | alpha | False | 1.20 | 1.21 |
| `SizeMemoryBackedVolumes` | beta | True | 1.22 | 1.31 |
| `SizeMemoryBackedVolumes` | stable | True | 1.32 | 1.34 |
| `SkipReadOnlyValidationGCE` | alpha | False | 1.28 | 1.28 |
| `SkipReadOnlyValidationGCE` | deprecated | True | 1.29 | 1.30 |
| `StableLoadBalancerNodeSet` | beta | True | 1.27 | 1.29 |
| `StableLoadBalancerNodeSet` | stable | True | 1.30 | 1.31 |
| `StaleControllerConsistencyDaemonSet` | beta | True | 1.36 |  |
| `StaleControllerConsistencyJob` | beta | True | 1.36 |  |
| `StaleControllerConsistencyReplicaSet` | beta | True | 1.36 |  |
| `StaleControllerConsistencyStatefulSet` | beta | True | 1.36 |  |
| `StartupProbe` | alpha | False | 1.16 | 1.17 |
| `StartupProbe` | beta | True | 1.18 | 1.19 |
| `StartupProbe` | stable | True | 1.20 | 1.23 |
| `StatefulSetAutoDeletePVC` | alpha | False | 1.23 | 1.26 |
| `StatefulSetAutoDeletePVC` | beta | True | 1.27 | 1.31 |
| `StatefulSetAutoDeletePVC` | stable | True | 1.32 |  |
| `StatefulSetMinReadySeconds` | alpha | False | 1.22 | 1.22 |
| `StatefulSetMinReadySeconds` | beta | True | 1.23 | 1.24 |
| `StatefulSetMinReadySeconds` | stable | True | 1.25 | 1.26 |
| `StatefulSetRecreateStrategy` | alpha | False | 1.37 |  |
| `StatefulSetStartOrdinal` | alpha | False | 1.26 | 1.26 |
| `StatefulSetStartOrdinal` | beta | True | 1.27 | 1.30 |
| `StatefulSetStartOrdinal` | stable | True | 1.31 |  |
| `StorageCapacityScoring` | alpha | False | 1.33 | 1.36 |
| `StorageCapacityScoring` | beta | True | 1.37 |  |
| `StorageNamespaceIndex` | beta | True | 1.30 | 1.32 |
| `StorageNamespaceIndex` | deprecated | True | 1.33 |  |
| `StorageObjectInUseProtection` | beta | True | 1.10 | 1.10 |
| `StorageObjectInUseProtection` | stable | True | 1.11 | 1.24 |
| `StorageVersionAPI` | alpha | False | 1.20 |  |
| `StorageVersionHash` | alpha | False | 1.14 | 1.14 |
| `StorageVersionHash` | beta | True | 1.15 |  |
| `StorageVersionMigrator` | alpha | False | 1.30 | 1.34 |
| `StorageVersionMigrator` | beta | False | 1.35 |  |
| `StreamingCollectionEncodingToJSON` | beta | True | 1.33 | 1.33 |
| `StreamingCollectionEncodingToJSON` | stable | True | 1.34 |  |
| `StreamingCollectionEncodingToProtobuf` | alpha | True | 1.33 | 1.33 |
| `StreamingCollectionEncodingToProtobuf` | stable | True | 1.34 |  |
| `StreamingProxyRedirects` | beta | False | 1.5 | 1.5 |
| `StreamingProxyRedirects` | beta | True | 1.6 | 1.17 |
| `StreamingProxyRedirects` | deprecated | True | 1.18 | 1.21 |
| `StreamingProxyRedirects` | deprecated | False | 1.22 | 1.24 |
| `StrictCostEnforcementForVAP` | beta | False | 1.30 | 1.31 |
| `StrictCostEnforcementForVAP` | stable | True | 1.32 |  |
| `StrictCostEnforcementForWebhooks` | beta | False | 1.31 | 1.31 |
| `StrictCostEnforcementForWebhooks` | stable | True | 1.32 |  |
| `StrictIPCIDRValidation` | alpha | False | 1.33 | 1.35 |
| `StrictIPCIDRValidation` | beta | True | 1.36 |  |
| `StructuredAuthenticationConfiguration` | alpha | False | 1.29 | 1.29 |
| `StructuredAuthenticationConfiguration` | beta | True | 1.30 | 1.33 |
| `StructuredAuthenticationConfiguration` | stable | True | 1.34 |  |
| `StructuredAuthenticationConfigurationEgressSelector` | beta | True | 1.34 |  |
| `StructuredAuthenticationConfigurationJWKSMetrics` | beta | True | 1.35 |  |
| `StructuredAuthorizationConfiguration` | alpha | False | 1.29 | 1.29 |
| `StructuredAuthorizationConfiguration` | beta | True | 1.30 | 1.31 |
| `StructuredAuthorizationConfiguration` | stable | True | 1.32 |  |
| `SupplementalGroupsPolicy` | alpha | False | 1.31 | 1.32 |
| `SupplementalGroupsPolicy` | beta | True | 1.33 |  |
| `SupportIPVSProxyMode` | alpha | False | 1.8 | 1.8 |
| `SupportIPVSProxyMode` | beta | False | 1.9 | 1.9 |
| `SupportIPVSProxyMode` | beta | True | 1.10 | 1.10 |
| `SupportIPVSProxyMode` | stable | True | 1.11 | 1.20 |
| `SupportNodePidsLimit` | alpha | False | 1.14 | 1.14 |
| `SupportNodePidsLimit` | beta | True | 1.15 | 1.19 |
| `SupportNodePidsLimit` | stable | True | 1.20 | 1.23 |
| `SupportPodPidsLimit` | alpha | False | 1.10 | 1.13 |
| `SupportPodPidsLimit` | beta | True | 1.14 | 1.19 |
| `SupportPodPidsLimit` | stable | True | 1.20 | 1.23 |
| `SuspendJob` | alpha | False | 1.21 | 1.21 |
| `SuspendJob` | beta | True | 1.22 | 1.23 |
| `SuspendJob` | stable | True | 1.24 | 1.25 |
| `Sysctls` | beta | True | 1.11 | 1.20 |
| `Sysctls` | stable | True | 1.21 | 1.22 |
| `SystemdWatchdog` | beta | True | 1.32 |  |
| `TTLAfterFinished` | alpha | False | 1.12 | 1.20 |
| `TTLAfterFinished` | beta | True | 1.21 | 1.22 |
| `TTLAfterFinished` | stable | True | 1.23 | 1.24 |
| `TaintBasedEvictions` | alpha | False | 1.6 | 1.12 |
| `TaintBasedEvictions` | beta | True | 1.13 | 1.17 |
| `TaintBasedEvictions` | stable | True | 1.18 | 1.20 |
| `TaintNodesByCondition` | alpha | False | 1.8 | 1.11 |
| `TaintNodesByCondition` | beta | True | 1.12 | 1.16 |
| `TaintNodesByCondition` | stable | True | 1.17 | 1.18 |
| `TaintTolerationComparisonOperators` | alpha | False | 1.35 |  |
| `TokenRequest` | alpha | False | 1.10 | 1.11 |
| `TokenRequest` | beta | True | 1.12 | 1.19 |
| `TokenRequest` | stable | True | 1.20 | 1.21 |
| `TokenRequestProjection` | alpha | False | 1.11 | 1.11 |
| `TokenRequestProjection` | beta | True | 1.12 | 1.19 |
| `TokenRequestProjection` | stable | True | 1.20 | 1.21 |
| `TokenRequestServiceAccountUIDValidation` | beta | True | 1.34 |  |
| `TopologyAwareHints` | alpha | False | 1.21 | 1.22 |
| `TopologyAwareHints` | beta | False | 1.23 | 1.23 |
| `TopologyAwareHints` | beta | True | 1.24 | 1.32 |
| `TopologyAwareHints` | stable | True | 1.33 | 1.35 |
| `TopologyAwareWorkloadScheduling` | alpha | False | 1.36 |  |
| `TopologyManager` | alpha | False | 1.16 | 1.17 |
| `TopologyManager` | beta | True | 1.18 | 1.26 |
| `TopologyManager` | stable | True | 1.27 | 1.28 |
| `TopologyManagerPolicyAlphaOptions` | alpha | False | 1.26 |  |
| `TopologyManagerPolicyBetaOptions` | beta | False | 1.26 | 1.27 |
| `TopologyManagerPolicyBetaOptions` | beta | True | 1.28 |  |
| `TopologyManagerPolicyOptions` | alpha | False | 1.26 | 1.27 |
| `TopologyManagerPolicyOptions` | beta | True | 1.28 | 1.31 |
| `TopologyManagerPolicyOptions` | stable | True | 1.32 |  |
| `TranslateStreamCloseWebsocketRequests` | alpha | False | 1.29 | 1.29 |
| `TranslateStreamCloseWebsocketRequests` | beta | True | 1.30 |  |
| `UnauthenticatedHTTP2DOSMitigation` | beta | False | 1.28 | 1.28 |
| `UnauthenticatedHTTP2DOSMitigation` | beta | True | 1.29 |  |
| `UnknownVersionInteroperabilityProxy` | alpha | False | 1.28 | 1.35 |
| `UnknownVersionInteroperabilityProxy` | beta | True | 1.36 |  |
| `UnlockWhileProcessingFIFO` | beta | True | 1.36 |  |
| `UserNamespacesHostNetworkSupport` | alpha | False | 1.35 |  |
| `UserNamespacesPodSecurityStandards` | alpha | False | 1.29 | 1.34 |
| `UserNamespacesStatelessPodsSupport` | alpha | False | 1.25 | 1.27 |
| `UserNamespacesSupport` | alpha | False | 1.28 | 1.29 |
| `UserNamespacesSupport` | beta | False | 1.30 | 1.32 |
| `UserNamespacesSupport` | beta | True | 1.33 | 1.35 |
| `UserNamespacesSupport` | stable | True | 1.36 |  |
| `ValidateProxyRedirects` | alpha | False | 1.12 | 1.13 |
| `ValidateProxyRedirects` | beta | True | 1.14 | 1.21 |
| `ValidateProxyRedirects` | deprecated | True | 1.22 | 1.24 |
| `ValidatingAdmissionPolicy` | alpha | False | 1.26 | 1.27 |
| `ValidatingAdmissionPolicy` | beta | False | 1.28 | 1.29 |
| `ValidatingAdmissionPolicy` | stable | True | 1.30 | 1.31 |
| `VolumeAttributesClass` | alpha | False | 1.29 | 1.30 |
| `VolumeAttributesClass` | beta | False | 1.31 | 1.33 |
| `VolumeAttributesClass` | stable | True | 1.34 | 1.35 |
| `VolumeAttributesClass` | stable | True | 1.36 |  |
| `VolumeBindMountOptions` | alpha | False | 1.37 |  |
| `VolumeCapacityPriority` | alpha | False | 1.21 | 1.32 |
| `VolumeLimitScaling` | alpha | False | 1.35 | 1.36 |
| `VolumeLimitScaling` | beta | True | 1.37 |  |
| `VolumePVCDataSource` | alpha | False | 1.15 | 1.15 |
| `VolumePVCDataSource` | beta | True | 1.16 | 1.17 |
| `VolumePVCDataSource` | stable | True | 1.18 | 1.21 |
| `VolumeScheduling` | alpha | False | 1.9 | 1.9 |
| `VolumeScheduling` | beta | True | 1.10 | 1.12 |
| `VolumeScheduling` | stable | True | 1.13 | 1.16 |
| `VolumeSnapshotDataSource` | alpha | False | 1.12 | 1.16 |
| `VolumeSnapshotDataSource` | beta | True | 1.17 | 1.19 |
| `VolumeSnapshotDataSource` | stable | True | 1.20 | 1.22 |
| `VolumeSubpath` | stable | True | 1.10 | 1.24 |
| `VolumeSubpathEnvExpansion` | alpha | False | 1.14 | 1.14 |
| `VolumeSubpathEnvExpansion` | beta | True | 1.15 | 1.16 |
| `VolumeSubpathEnvExpansion` | stable | True | 1.17 | 1.24 |
| `WarningHeaders` | beta | True | 1.19 | 1.21 |
| `WarningHeaders` | stable | True | 1.22 | 1.24 |
| `WatchBookmark` | alpha | False | 1.15 | 1.15 |
| `WatchBookmark` | beta | True | 1.16 | 1.16 |
| `WatchBookmark` | stable | True | 1.17 | 1.32 |
| `WatchCacheInitializationPostStartHook` | beta | False | 1.31 | 1.35 |
| `WatchCacheInitializationPostStartHook` | beta | True | 1.36 | 1.36 |
| `WatchCacheInitializationPostStartHook` | stable | True | 1.37 |  |
| `WatchFromStorageWithoutResourceVersion` | beta | False | 1.30 | 1.32 |
| `WatchFromStorageWithoutResourceVersion` | deprecated | False | 1.33 |  |
| `WatchList` | alpha | False | 1.27 | 1.31 |
| `WatchList` | beta | True | 1.32 | 1.32 |
| `WatchList` | beta | False | 1.33 | 1.33 |
| `WatchList` | beta | True | 1.34 |  |
| `WatchListClient` | beta | False | 1.30 | 1.34 |
| `WatchListClient` | beta | True | 1.35 |  |
| `WatchListCompression` | beta | True | 1.37 |  |
| `WinDSR` | alpha | False | 1.14 | 1.32 |
| `WinDSR` | beta | True | 1.33 | 1.33 |
| `WinDSR` | stable | True | 1.34 |  |
| `WinOverlay` | alpha | False | 1.14 | 1.19 |
| `WinOverlay` | beta | True | 1.20 | 1.33 |
| `WinOverlay` | stable | True | 1.34 |  |
| `WindowsCPUAndMemoryAffinity` | alpha | False | 1.32 |  |
| `WindowsEndpointSliceProxying` | alpha | False | 1.19 | 1.20 |
| `WindowsEndpointSliceProxying` | beta | True | 1.21 | 1.21 |
| `WindowsEndpointSliceProxying` | stable | True | 1.22 | 1.24 |
| `WindowsGMSA` | alpha | False | 1.14 | 1.15 |
| `WindowsGMSA` | beta | True | 1.16 | 1.17 |
| `WindowsGMSA` | stable | True | 1.18 | 1.18 |
| `WindowsGracefulNodeShutdown` | alpha | False | 1.32 | 1.33 |
| `WindowsGracefulNodeShutdown` | beta | True | 1.34 |  |
| `WindowsHostNetwork` | alpha | True | 1.26 | 1.32 |
| `WindowsHostNetwork` | deprecated | False | 1.33 |  |
| `WindowsHostProcessContainers` | alpha | False | 1.22 | 1.22 |
| `WindowsHostProcessContainers` | beta | True | 1.23 | 1.25 |
| `WindowsHostProcessContainers` | stable | True | 1.26 | 1.27 |
| `WindowsRunAsUserName` | alpha | False | 1.16 | 1.16 |
| `WindowsRunAsUserName` | beta | True | 1.17 | 1.17 |
| `WindowsRunAsUserName` | stable | True | 1.18 | 1.20 |
| `WorkloadAwarePreemption` | alpha | False | 1.36 | 1.36 |
| `WorkloadWithJob` | alpha | False | 1.36 |  |
| `ZeroLimitedNominalConcurrencyShares` | beta | False | 1.29 | 1.29 |
| `ZeroLimitedNominalConcurrencyShares` | stable | True | 1.30 | 1.31 |
| `ExtendWebSocketsToKubelet` | beta | True | 1.36 |  |

<!-- Want to edit this table? See https://k8s.io/docs/contribute/new-content/new-features/#ready-for-review-feature-gates -->
### Feature gates for graduated or deprecated features

| Feature gate | Stage | Default | Since | Until |
|---|---|---|---|---|
| `APIListChunking` | alpha | False | 1.8 | 1.8 |
| `APIListChunking` | beta | True | 1.9 | 1.28 |
| `APIListChunking` | stable | True | 1.29 | 1.32 |
| `APIPriorityAndFairness` | alpha | False | 1.18 | 1.19 |
| `APIPriorityAndFairness` | beta | True | 1.20 | 1.28 |
| `APIPriorityAndFairness` | stable | True | 1.29 | 1.30 |
| `APIResponseCompression` | alpha | False | 1.7 | 1.15 |
| `APIResponseCompression` | beta | True | 1.16 |  |
| `APISelfSubjectReview` | alpha | False | 1.26 | 1.26 |
| `APISelfSubjectReview` | beta | True | 1.27 | 1.27 |
| `APISelfSubjectReview` | stable | True | 1.28 | 1.29 |
| `APIServerIdentity` | alpha | False | 1.20 | 1.25 |
| `APIServerIdentity` | beta | True | 1.26 |  |
| `APIServerTracing` | alpha | False | 1.22 | 1.26 |
| `APIServerTracing` | beta | True | 1.27 | 1.33 |
| `APIServerTracing` | stable | True | 1.34 |  |
| `APIServerWebhookAuthenticationToken` | alpha | False | 1.37 |  |
| `APIServingWithRoutine` | alpha | False | 1.30 |  |
| `Accelerators` | alpha | False | 1.6 | 1.10 |
| `Accelerators` | deprecated |  | 1.11 | 1.11 |
| `AdmissionWebhookMatchConditions` | alpha | False | 1.27 | 1.27 |
| `AdmissionWebhookMatchConditions` | beta | True | 1.28 | 1.29 |
| `AdmissionWebhookMatchConditions` | stable | True | 1.30 | 1.32 |
| `AdvancedAuditing` | alpha | False | 1.7 | 1.7 |
| `AdvancedAuditing` | beta | True | 1.8 | 1.11 |
| `AdvancedAuditing` | stable | True | 1.12 | 1.27 |
| `AffinityInAnnotations` | alpha | False | 1.6 | 1.7 |
| `AffinityInAnnotations` | deprecated |  | 1.8 | 1.8 |
| `AggregatedDiscoveryEndpoint` | alpha | False | 1.26 | 1.26 |
| `AggregatedDiscoveryEndpoint` | beta | True | 1.27 | 1.29 |
| `AggregatedDiscoveryEndpoint` | stable | True | 1.30 | 1.32 |
| `AllowDNSOnlyNodeCSR` | deprecated | False | 1.31 |  |
| `AllowExtTrafficLocalEndpoints` | beta | False | 1.4 | 1.6 |
| `AllowExtTrafficLocalEndpoints` | stable | True | 1.7 | 1.9 |
| `AllowInsecureBackendProxy` | beta | True | 1.17 | 1.20 |
| `AllowInsecureBackendProxy` | stable | True | 1.21 | 1.25 |
| `AllowInsecureKubeletCertificateSigningRequests` | deprecated | False | 1.31 |  |
| `AllowParsingUserUIDFromCertAuth` | alpha | False | 1.33 | 1.33 |
| `AllowParsingUserUIDFromCertAuth` | beta | True | 1.34 |  |
| `AllowServiceExternalIPs` | deprecated | True | 1.36 |  |
| `AllowServiceLBStatusOnNonLB` | deprecated | False | 1.29 | 1.34 |
| `AllowUnsafeMalformedObjectDeletion` | alpha | False | 1.32 | 1.36 |
| `AllowUnsafeMalformedObjectDeletion` | beta | True | 1.37 |  |
| `AnonymousAuthConfigurableEndpoints` | alpha | False | 1.31 | 1.31 |
| `AnonymousAuthConfigurableEndpoints` | beta | True | 1.32 | 1.33 |
| `AnonymousAuthConfigurableEndpoints` | stable | True | 1.34 |  |
| `AnyVolumeDataSource` | alpha | False | 1.18 | 1.23 |
| `AnyVolumeDataSource` | beta | True | 1.24 | 1.32 |
| `AnyVolumeDataSource` | stable | True | 1.33 |  |
| `AppArmor` | beta | True | 1.4 | 1.30 |
| `AppArmor` | stable | True | 1.31 | 1.32 |
| `AppArmorFields` | beta | True | 1.30 | 1.30 |
| `AppArmorFields` | stable | True | 1.31 | 1.32 |
| `AtomicFIFO` | beta | True | 1.36 |  |
| `AtomicWriteVolumeUserFields` | alpha | False | 1.37 |  |
| `AttachVolumeLimit` | alpha | False | 1.11 | 1.11 |
| `AttachVolumeLimit` | beta | True | 1.12 | 1.16 |
| `AttachVolumeLimit` | stable | True | 1.17 | 1.21 |
| `AuthorizeNodeWithSelectors` | alpha | False | 1.31 | 1.31 |
| `AuthorizeNodeWithSelectors` | beta | True | 1.32 | 1.33 |
| `AuthorizeNodeWithSelectors` | stable | True | 1.34 |  |
| `AuthorizePodWebsocketUpgradeCreatePermission` | beta | True | 1.35 |  |
| `AuthorizeWithSelectors` | alpha | False | 1.31 | 1.31 |
| `AuthorizeWithSelectors` | beta | True | 1.32 | 1.33 |
| `AuthorizeWithSelectors` | stable | True | 1.34 |  |
| `BalanceAttachedNodeVolumes` | alpha | False | 1.11 | 1.21 |
| `BalanceAttachedNodeVolumes` | deprecated | False | 1.22 | 1.22 |
| `BlockVolume` | alpha | False | 1.9 | 1.12 |
| `BlockVolume` | beta | True | 1.13 | 1.17 |
| `BlockVolume` | stable | True | 1.18 | 1.21 |
| `BoundServiceAccountTokenVolume` | alpha | False | 1.13 | 1.20 |
| `BoundServiceAccountTokenVolume` | beta | True | 1.21 | 1.21 |
| `BoundServiceAccountTokenVolume` | stable | True | 1.22 | 1.23 |
| `BtreeWatchCache` | beta | True | 1.32 | 1.32 |
| `BtreeWatchCache` | stable | True | 1.33 |  |
| `CBORServingAndStorage` | alpha | False | 1.32 |  |
| `CPUManager` | alpha | False | 1.8 | 1.9 |
| `CPUManager` | beta | True | 1.10 | 1.25 |
| `CPUManager` | stable | True | 1.26 | 1.32 |
| `CPUManagerPolicyAlphaOptions` | alpha | False | 1.23 |  |
| `CPUManagerPolicyBetaOptions` | beta | True | 1.23 |  |
| `CPUManagerPolicyOptions` | alpha | False | 1.22 | 1.22 |
| `CPUManagerPolicyOptions` | beta | True | 1.23 | 1.32 |
| `CPUManagerPolicyOptions` | stable | True | 1.33 |  |
| `CRDObservedGenerationTracking` | beta | False | 1.35 |  |
| `CRDValidationRatcheting` | alpha | False | 1.28 | 1.29 |
| `CRDValidationRatcheting` | beta | True | 1.30 | 1.32 |
| `CRDValidationRatcheting` | stable | True | 1.33 |  |
| `CRIContainerLogRotation` | alpha | False | 1.10 | 1.10 |
| `CRIContainerLogRotation` | beta | True | 1.11 | 1.20 |
| `CRIContainerLogRotation` | stable | True | 1.21 | 1.22 |
| `CRIListStreaming` | alpha | False | 1.36 |  |
| `CSIBlockVolume` | alpha | False | 1.11 | 1.13 |
| `CSIBlockVolume` | beta | True | 1.14 | 1.17 |
| `CSIBlockVolume` | stable | True | 1.18 | 1.21 |
| `CSIDriverRegistry` | alpha | False | 1.12 | 1.13 |
| `CSIDriverRegistry` | beta | True | 1.14 | 1.17 |
| `CSIDriverRegistry` | stable | True | 1.18 | 1.21 |
| `CSIInlineVolume` | alpha | False | 1.15 | 1.15 |
| `CSIInlineVolume` | beta | True | 1.16 | 1.24 |
| `CSIInlineVolume` | stable | True | 1.25 | 1.26 |
| `CSIMigration` | alpha | False | 1.14 | 1.16 |
| `CSIMigration` | beta | True | 1.17 | 1.24 |
| `CSIMigration` | stable | True | 1.25 | 1.26 |
| `CSIMigrationAWS` | alpha | False | 1.14 | 1.16 |
| `CSIMigrationAWS` | beta | False | 1.17 | 1.22 |
| `CSIMigrationAWS` | beta | True | 1.23 | 1.24 |
| `CSIMigrationAWS` | stable | True | 1.25 | 1.26 |
| `CSIMigrationAWSComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationAWSComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationAzureDisk` | alpha | False | 1.15 | 1.18 |
| `CSIMigrationAzureDisk` | beta | False | 1.19 | 1.22 |
| `CSIMigrationAzureDisk` | beta | True | 1.23 | 1.23 |
| `CSIMigrationAzureDisk` | stable | True | 1.24 | 1.26 |
| `CSIMigrationAzureDiskComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationAzureDiskComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationAzureFile` | alpha | False | 1.15 | 1.20 |
| `CSIMigrationAzureFile` | beta | False | 1.21 | 1.23 |
| `CSIMigrationAzureFile` | beta | True | 1.24 | 1.25 |
| `CSIMigrationAzureFile` | stable | True | 1.26 | 1.29 |
| `CSIMigrationAzureFileComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationAzureFileComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationGCE` | alpha | False | 1.14 | 1.16 |
| `CSIMigrationGCE` | beta | False | 1.17 | 1.22 |
| `CSIMigrationGCE` | beta | True | 1.23 | 1.24 |
| `CSIMigrationGCE` | stable | True | 1.25 | 1.27 |
| `CSIMigrationGCEComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationGCEComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationOpenStack` | alpha | False | 1.14 | 1.17 |
| `CSIMigrationOpenStack` | beta | True | 1.18 | 1.23 |
| `CSIMigrationOpenStack` | stable | True | 1.24 | 1.25 |
| `CSIMigrationOpenStackComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationOpenStackComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationPortworx` | alpha | False | 1.23 | 1.24 |
| `CSIMigrationPortworx` | beta | False | 1.25 | 1.30 |
| `CSIMigrationPortworx` | beta | True | 1.31 | 1.32 |
| `CSIMigrationPortworx` | stable | True | 1.33 | 1.35 |
| `CSIMigrationRBD` | alpha | False | 1.23 | 1.27 |
| `CSIMigrationRBD` | deprecated | False | 1.28 | 1.30 |
| `CSIMigrationvSphere` | alpha | False | 1.18 | 1.18 |
| `CSIMigrationvSphere` | beta | False | 1.19 | 1.24 |
| `CSIMigrationvSphere` | beta | True | 1.25 | 1.25 |
| `CSIMigrationvSphere` | stable | True | 1.26 | 1.28 |
| `CSIMigrationvSphereComplete` | beta | False | 1.19 | 1.21 |
| `CSIMigrationvSphereComplete` | deprecated |  | 1.22 | 1.22 |
| `CSINodeExpandSecret` | alpha | False | 1.25 | 1.26 |
| `CSINodeExpandSecret` | beta | True | 1.27 | 1.28 |
| `CSINodeExpandSecret` | stable | True | 1.29 | 1.30 |
| `CSINodeInfo` | alpha | False | 1.12 | 1.13 |
| `CSINodeInfo` | beta | True | 1.14 | 1.16 |
| `CSINodeInfo` | stable | True | 1.17 | 1.22 |
| `CSIPersistentVolume` | alpha | False | 1.9 | 1.9 |
| `CSIPersistentVolume` | beta | True | 1.10 | 1.12 |
| `CSIPersistentVolume` | stable | True | 1.13 | 1.16 |
| `CSIServiceAccountToken` | alpha | False | 1.20 | 1.20 |
| `CSIServiceAccountToken` | beta | True | 1.21 | 1.21 |
| `CSIServiceAccountToken` | stable | True | 1.22 | 1.24 |
| `CSIServiceAccountTokenSecrets` | beta | True | 1.35 | 1.35 |
| `CSIServiceAccountTokenSecrets` | stable | True | 1.36 |  |
| `CSIStorageCapacity` | alpha | False | 1.19 | 1.20 |
| `CSIStorageCapacity` | beta | True | 1.21 | 1.23 |
| `CSIStorageCapacity` | stable | True | 1.24 | 1.27 |
| `CSIVolumeFSGroupPolicy` | alpha | False | 1.19 | 1.19 |
| `CSIVolumeFSGroupPolicy` | beta | True | 1.20 | 1.22 |
| `CSIVolumeFSGroupPolicy` | stable | True | 1.23 | 1.25 |
| `CSIVolumeHealth` | alpha | False | 1.21 |  |
| `CSRDuration` | beta | True | 1.22 | 1.23 |
| `CSRDuration` | stable | True | 1.24 | 1.25 |
| `ChangeContainerStatusOnKubeletRestart` | deprecated | False | 1.35 |  |
| `ClearingNominatedNodeNameAfterBinding` | alpha | False | 1.34 | 1.34 |
| `ClearingNominatedNodeNameAfterBinding` | beta | True | 1.35 |  |
| `CloudControllerManagerWatchBasedRoutesReconciliation` | alpha | False | 1.35 |  |
| `CloudControllerManagerWebhook` | alpha | False | 1.27 |  |
| `CloudDualStackNodeIPs` | alpha | False | 1.27 | 1.28 |
| `CloudDualStackNodeIPs` | beta | True | 1.29 | 1.29 |
| `CloudDualStackNodeIPs` | stable | True | 1.30 | 1.31 |
| `ClusterTrustBundle` | alpha | False | 1.27 | 1.32 |
| `ClusterTrustBundle` | beta | False | 1.33 | 1.36 |
| `ClusterTrustBundle` | stable | True | 1.37 |  |
| `ClusterTrustBundleProjection` | alpha | False | 1.29 | 1.32 |
| `ClusterTrustBundleProjection` | beta | False | 1.33 | 1.36 |
| `ClusterTrustBundleProjection` | stable | True | 1.37 |  |
| `ComponentFlagz` | alpha | False | 1.32 | 1.35 |
| `ComponentFlagz` | beta | True | 1.36 |  |
| `ComponentSLIs` | alpha | False | 1.26 | 1.26 |
| `ComponentSLIs` | beta | True | 1.27 | 1.31 |
| `ComponentSLIs` | stable | True | 1.32 | 1.34 |
| `ComponentStatusz` | alpha | False | 1.32 | 1.35 |
| `ComponentStatusz` | beta | True | 1.36 |  |
| `CompositePodGroup` | alpha | False | 1.37 |  |
| `ConcurrentWatchObjectDecode` | beta | False | 1.31 | 1.36 |
| `ConcurrentWatchObjectDecode` | beta | True | 1.37 |  |
| `ConfigurableFSGroupPolicy` | alpha | False | 1.18 | 1.19 |
| `ConfigurableFSGroupPolicy` | beta | True | 1.20 | 1.22 |
| `ConfigurableFSGroupPolicy` | stable | True | 1.23 | 1.25 |
| `ConsistentHTTPGetHandlers` | stable | True | 1.25 | 1.30 |
| `ConsistentListFromCache` | alpha | False | 1.28 | 1.30 |
| `ConsistentListFromCache` | beta | True | 1.31 | 1.33 |
| `ConsistentListFromCache` | stable | True | 1.34 |  |
| `ConstrainedImpersonation` | alpha | False | 1.35 | 1.35 |
| `ConstrainedImpersonation` | beta | True | 1.36 |  |
| `ContainerCheckpoint` | alpha | False | 1.25 | 1.29 |
| `ContainerCheckpoint` | beta | True | 1.30 |  |
| `ContainerRestartRules` | alpha | False | 1.34 | 1.34 |
| `ContainerRestartRules` | beta | True | 1.35 |  |
| `ContainerStopSignals` | alpha | False | 1.33 |  |
| `ContextualLogging` | alpha | False | 1.24 |  |
| `ContextualLogging` | beta | True | 1.30 |  |
| `ControllerManagerLeaderMigration` | alpha | False | 1.21 | 1.21 |
| `ControllerManagerLeaderMigration` | beta | True | 1.22 | 1.23 |
| `ControllerManagerLeaderMigration` | stable | True | 1.24 | 1.26 |
| `ControllerManagerReleaseLeaderElectionLockOnExit` | alpha | False | 1.36 |  |
| `CoordinatedLeaderElection` | alpha | False | 1.31 | 1.32 |
| `CoordinatedLeaderElection` | beta | False | 1.33 |  |
| `CronJobControllerV2` | alpha | False | 1.20 | 1.20 |
| `CronJobControllerV2` | beta | True | 1.21 | 1.21 |
| `CronJobControllerV2` | stable | True | 1.22 | 1.23 |
| `CronJobTimeZone` | alpha | False | 1.24 | 1.24 |
| `CronJobTimeZone` | beta | True | 1.25 | 1.26 |
| `CronJobTimeZone` | stable | True | 1.27 | 1.28 |
| `CronJobsScheduledAnnotation` | beta | True | 1.28 | 1.31 |
| `CronJobsScheduledAnnotation` | stable | True | 1.32 |  |
| `CrossNamespaceVolumeDataSource` | alpha | False | 1.26 |  |
| `CustomCPUCFSQuotaPeriod` | alpha | False | 1.12 |  |
| `CustomPodDNS` | alpha | False | 1.9 | 1.9 |
| `CustomPodDNS` | beta | True | 1.10 | 1.13 |
| `CustomPodDNS` | stable | True | 1.14 | 1.16 |
| `CustomResourceDefaulting` | alpha | False | 1.15 | 1.15 |
| `CustomResourceDefaulting` | beta | True | 1.16 | 1.16 |
| `CustomResourceDefaulting` | stable | True | 1.17 | 1.18 |
| `CustomResourceFieldSelectors` | alpha | False | 1.30 | 1.30 |
| `CustomResourceFieldSelectors` | beta | True | 1.31 | 1.31 |
| `CustomResourceFieldSelectors` | stable | True | 1.32 |  |
| `CustomResourcePublishOpenAPI` | alpha | False | 1.14 | 1.14 |
| `CustomResourcePublishOpenAPI` | beta | True | 1.15 | 1.15 |
| `CustomResourcePublishOpenAPI` | stable | True | 1.16 | 1.18 |
| `CustomResourceSubresources` | alpha | False | 1.10 | 1.10 |
| `CustomResourceSubresources` | beta | True | 1.11 | 1.15 |
| `CustomResourceSubresources` | stable | True | 1.16 | 1.18 |
| `CustomResourceValidation` | alpha | False | 1.8 | 1.8 |
| `CustomResourceValidation` | beta | True | 1.9 | 1.15 |
| `CustomResourceValidation` | stable | True | 1.16 | 1.18 |
| `CustomResourceValidationExpressions` | alpha | False | 1.23 | 1.24 |
| `CustomResourceValidationExpressions` | beta | True | 1.25 | 1.28 |
| `CustomResourceValidationExpressions` | stable | True | 1.29 | 1.30 |
| `CustomResourceWebhookConversion` | alpha | False | 1.13 | 1.14 |
| `CustomResourceWebhookConversion` | beta | True | 1.15 | 1.15 |
| `CustomResourceWebhookConversion` | stable | True | 1.16 | 1.18 |
| `DRAAdminAccess` | alpha | False | 1.32 | 1.33 |
| `DRAAdminAccess` | beta | True | 1.34 | 1.35 |
| `DRAAdminAccess` | stable | True | 1.36 |  |
| `DRAConsumableCapacity` | alpha | False | 1.34 | 1.35 |
| `DRAConsumableCapacity` | beta | True | 1.36 |  |
| `DRAControlPlaneController` | alpha | False | 1.26 | 1.31 |
| `DRADerivedAttributes` | alpha | False | 1.37 |  |
| `DRADeviceBindingConditions` | alpha | False | 1.34 | 1.35 |
| `DRADeviceBindingConditions` | beta | True | 1.36 |  |
| `DRADeviceCompatibilityGroups` | alpha | False | 1.37 |  |
| `DRADeviceTaintRules` | alpha | False | 1.35 | 1.35 |
| `DRADeviceTaintRules` | beta | False | 1.36 | 1.37 |
| `DRADeviceTaintRules` | stable | True | 1.37 |  |
| `DRADeviceTaints` | alpha | False | 1.33 | 1.35 |
| `DRADeviceTaints` | beta | True | 1.36 | 1.37 |
| `DRADeviceTaints` | stable | True | 1.37 |  |
| `DRAExtendedResource` | alpha | False | 1.34 | 1.35 |
| `DRAExtendedResource` | beta | True | 1.36 | 1.36 |
| `DRAExtendedResource` | stable | True | 1.37 |  |
| `DRAListTypeAttributes` | alpha | False | 1.36 |  |
| `DRANodeAllocatableResources` | alpha | False | 1.36 |  |
| `DRAOptionalNodeOperations` | alpha | False | 1.37 |  |
| `DRAPartitionableDevices` | alpha | False | 1.33 | 1.35 |
| `DRAPartitionableDevices` | beta | True | 1.36 |  |
| `DRAPartitionableDevicesType` | alpha | False | 1.37 |  |
| `DRAPrioritizedList` | alpha | False | 1.33 | 1.33 |
| `DRAPrioritizedList` | beta | True | 1.34 | 1.35 |
| `DRAPrioritizedList` | stable | True | 1.36 |  |
| `DRAResourceClaimDeviceStatus` | alpha | False | 1.32 | 1.32 |
| `DRAResourceClaimDeviceStatus` | beta | True | 1.33 | 1.36 |
| `DRAResourceClaimDeviceStatus` | stable | True | 1.37 |  |
| `DRAResourceClaimGranularStatusAuthorization` | beta | True | 1.36 |  |
| `DRAResourcePoolStatus` | alpha | False | 1.36 |  |
| `DRASchedulerFilterTimeout` | alpha | False | 1.34 |  |
| `DRAWorkloadResourceClaims` | alpha | False | 1.36 |  |
| `DRAWorkloadResourceClaims` | beta | False | 1.37 |  |
| `DaemonSetUpdateSurge` | alpha | False | 1.21 | 1.21 |
| `DaemonSetUpdateSurge` | beta | True | 1.22 | 1.24 |
| `DaemonSetUpdateSurge` | stable | True | 1.25 | 1.26 |
| `DeclarativeValidation` | beta | True | 1.33 | 1.35 |
| `DeclarativeValidation` | stable | True | 1.36 |  |
| `DeclarativeValidationBeta` | beta | True | 1.36 |  |
| `DeclarativeValidationTakeover` | beta | False | 1.33 | 1.35 |
| `DeclarativeValidationTakeover` | deprecated | False | 1.36 | 1.36 |
| `DeclarativeValidationTakeover` | deprecated | False | 1.37 |  |
| `DefaultHostNetworkHostPortsInPodTemplates` | deprecated | False | 1.28 | 1.30 |
| `DefaultPodSysctls` | alpha | False | 1.37 |  |
| `DefaultPodTopologySpread` | alpha | False | 1.19 | 1.19 |
| `DefaultPodTopologySpread` | beta | True | 1.20 | 1.23 |
| `DefaultPodTopologySpread` | stable | True | 1.24 | 1.25 |
| `DelegateFSGroupToCSIDriver` | alpha | False | 1.22 | 1.22 |
| `DelegateFSGroupToCSIDriver` | beta | True | 1.23 | 1.25 |
| `DelegateFSGroupToCSIDriver` | stable | True | 1.26 | 1.27 |
| `DeploymentReplicaSetTerminatingReplicas` | alpha | False | 1.33 | 1.34 |
| `DeploymentReplicaSetTerminatingReplicas` | beta | True | 1.35 |  |
| `DetectCacheInconsistency` | beta | True | 1.34 |  |
| `DevicePluginCDIDevices` | alpha | False | 1.28 | 1.28 |
| `DevicePluginCDIDevices` | beta | True | 1.29 | 1.30 |
| `DevicePluginCDIDevices` | stable | True | 1.31 | 1.33 |
| `DevicePlugins` | alpha | False | 1.8 | 1.9 |
| `DevicePlugins` | beta | True | 1.10 | 1.25 |
| `DevicePlugins` | stable | True | 1.26 | 1.27 |
| `DisableAcceleratorUsageMetrics` | alpha | False | 1.19 | 1.19 |
| `DisableAcceleratorUsageMetrics` | beta | True | 1.20 | 1.24 |
| `DisableAcceleratorUsageMetrics` | stable | True | 1.25 | 1.27 |
| `DisableAllocatorDualWrite` | alpha | False | 1.31 | 1.32 |
| `DisableAllocatorDualWrite` | beta | False | 1.33 | 1.33 |
| `DisableAllocatorDualWrite` | stable | True | 1.34 |  |
| `DisableCPUQuotaWithExclusiveCPUs` | beta | True | 1.33 |  |
| `DisableCloudProviders` | alpha | False | 1.22 | 1.28 |
| `DisableCloudProviders` | beta | True | 1.29 | 1.30 |
| `DisableCloudProviders` | stable | True | 1.31 | 1.32 |
| `DisableKubeletCloudCredentialProviders` | alpha | False | 1.23 | 1.28 |
| `DisableKubeletCloudCredentialProviders` | beta | True | 1.29 | 1.30 |
| `DisableKubeletCloudCredentialProviders` | stable | True | 1.31 | 1.32 |
| `DisableNodeKubeProxyVersion` | alpha | False | 1.29 | 1.30 |
| `DisableNodeKubeProxyVersion` | beta | True | 1.31.0 | 1.31.0 |
| `DisableNodeKubeProxyVersion` | deprecated | False | 1.31.1 |  |
| `DisableNodeKubeProxyVersion` | deprecated | False | 1.32 | 1.32 |
| `DisableNodeKubeProxyVersion` | deprecated | True | 1.33 | 1.35 |
| `DisableNodeKubeProxyVersion` | deprecated | True | 1.36 |  |
| `DownwardAPIHugePages` | alpha | False | 1.20 | 1.20 |
| `DownwardAPIHugePages` | beta | False | 1.21 | 1.21 |
| `DownwardAPIHugePages` | beta | True | 1.22 | 1.26 |
| `DownwardAPIHugePages` | stable | True | 1.27 | 1.28 |
| `DryRun` | alpha | False | 1.12 | 1.12 |
| `DryRun` | beta | True | 1.13 | 1.18 |
| `DryRun` | stable | True | 1.19 | 1.27 |
| `DynamicAuditing` | alpha | False | 1.13 | 1.18 |
| `DynamicAuditing` | deprecated |  | 1.19 | 1.19 |
| `DynamicKubeletConfig` | alpha | False | 1.4 | 1.10 |
| `DynamicKubeletConfig` | beta | True | 1.11 | 1.21 |
| `DynamicKubeletConfig` | deprecated | False | 1.22 | 1.25 |
| `DynamicProvisioningScheduling` | alpha | False | 1.11 | 1.11 |
| `DynamicProvisioningScheduling` | deprecated |  | 1.12 |  |
| `DynamicResourceAllocation` | alpha | False | 1.30 | 1.31 |
| `DynamicResourceAllocation` | beta | False | 1.32 | 1.33 |
| `DynamicResourceAllocation` | stable | True | 1.34 | 1.34 |
| `DynamicResourceAllocation` | stable | True | 1.35 |  |
| `DynamicVolumeProvisioning` | alpha | True | 1.3 | 1.7 |
| `DynamicVolumeProvisioning` | stable | True | 1.8 | 1.12 |
| `EfficientWatchResumption` | alpha | False | 1.20 | 1.20 |
| `EfficientWatchResumption` | beta | True | 1.21 | 1.23 |
| `EfficientWatchResumption` | stable | True | 1.24 | 1.32 |
| `ElasticIndexedJob` | beta | True | 1.27 | 1.30 |
| `ElasticIndexedJob` | stable | True | 1.31 |  |
| `EmptyDirVolumeMode` | alpha | False | 1.37 |  |
| `EnableAggregatedDiscoveryTimeout` | deprecated | True | 1.16 | 1.17 |
| `EnableEquivalenceClassCache` | alpha | False | 1.8 | 1.12 |
| `EnableEquivalenceClassCache` | deprecated |  | 1.13 | 1.23 |
| `EndpointSlice` | alpha | False | 1.16 | 1.16 |
| `EndpointSlice` | beta | False | 1.17 | 1.17 |
| `EndpointSlice` | beta | True | 1.18 | 1.20 |
| `EndpointSlice` | stable | True | 1.21 | 1.24 |
| `EndpointSliceNodeName` | alpha | False | 1.20 | 1.20 |
| `EndpointSliceNodeName` | stable | True | 1.21 | 1.24 |
| `EndpointSliceProxying` | alpha | False | 1.18 | 1.18 |
| `EndpointSliceProxying` | beta | True | 1.19 | 1.21 |
| `EndpointSliceProxying` | stable | True | 1.22 | 1.24 |
| `EndpointSliceTerminatingCondition` | alpha | False | 1.20 | 1.21 |
| `EndpointSliceTerminatingCondition` | beta | True | 1.22 | 1.25 |
| `EndpointSliceTerminatingCondition` | stable | True | 1.26 | 1.27 |
| `EnvFiles` | alpha | False | 1.34 | 1.34 |
| `EnvFiles` | beta | True | 1.35 |  |
| `EphemeralContainers` | alpha | False | 1.16 | 1.22 |
| `EphemeralContainers` | beta | True | 1.23 | 1.24 |
| `EphemeralContainers` | stable | True | 1.25 | 1.26 |
| `EtcdRangeStream` | beta | True | 1.37 |  |
| `EvenPodsSpread` | alpha | False | 1.16 | 1.17 |
| `EvenPodsSpread` | beta | True | 1.18 | 1.18 |
| `EvenPodsSpread` | stable | True | 1.19 | 1.21 |
| `EventedPLEG` | alpha | False | 1.26 |  |
| `ExcludeAdmissionWebhookVirtualResources` | beta | True | 1.37 |  |
| `ExecProbeTimeout` | stable | True | 1.20 |  |
| `ExpandCSIVolumes` | alpha | False | 1.14 | 1.15 |
| `ExpandCSIVolumes` | beta | True | 1.16 | 1.23 |
| `ExpandCSIVolumes` | stable | True | 1.24 | 1.26 |
| `ExpandInUsePersistentVolumes` | alpha | False | 1.11 | 1.14 |
| `ExpandInUsePersistentVolumes` | beta | True | 1.15 | 1.23 |
| `ExpandInUsePersistentVolumes` | stable | True | 1.24 | 1.26 |
| `ExpandPersistentVolumes` | alpha | False | 1.8 | 1.10 |
| `ExpandPersistentVolumes` | beta | True | 1.11 | 1.23 |
| `ExpandPersistentVolumes` | stable | True | 1.24 | 1.26 |
| `ExpandedDNSConfig` | alpha | False | 1.22 | 1.25 |
| `ExpandedDNSConfig` | beta | True | 1.26 | 1.27 |
| `ExpandedDNSConfig` | stable | True | 1.28 | 1.29 |
| `ExperimentalCriticalPodAnnotation` | alpha | False | 1.5 | 1.12 |
| `ExperimentalCriticalPodAnnotation` | deprecated | False | 1.13 | 1.16 |
| `ExperimentalHostUserNamespaceDefaulting` | beta | False | 1.5 | 1.27 |
| `ExperimentalHostUserNamespaceDefaulting` | deprecated | False | 1.28 | 1.29 |
| `ExternalPolicyForExternalIP` | stable | True | 1.18 | 1.22 |
| `ExternalServiceAccountTokenSigner` | alpha | False | 1.32 | 1.33 |
| `ExternalServiceAccountTokenSigner` | beta | True | 1.34 | 1.35 |
| `ExternalServiceAccountTokenSigner` | stable | True | 1.36 |  |
| `GCERegionalPersistentDisk` | beta | True | 1.10 | 1.12 |
| `GCERegionalPersistentDisk` | stable | True | 1.13 | 1.16 |
| `GRPCContainerProbe` | alpha | False | 1.23 | 1.23 |
| `GRPCContainerProbe` | beta | True | 1.24 | 1.26 |
| `GRPCContainerProbe` | stable | True | 1.27 | 1.28 |
| `GRPCContainerProbeTLS` | alpha | False | 1.37 |  |
| `GangScheduling` | alpha | False | 1.35 | 1.36 |
| `GenericEphemeralVolume` | alpha | False | 1.19 | 1.20 |
| `GenericEphemeralVolume` | beta | True | 1.21 | 1.22 |
| `GenericEphemeralVolume` | stable | True | 1.23 | 1.24 |
| `GenericWorkload` | alpha | False | 1.35 | 1.36 |
| `GenericWorkload` | beta | False | 1.37 |  |
| `GitRepoVolumeDriver` | deprecated | False | 1.33 |  |
| `GracefulNodeShutdown` | alpha | False | 1.20 | 1.20 |
| `GracefulNodeShutdown` | beta | True | 1.21 |  |
| `GracefulNodeShutdownBasedOnPodPriority` | alpha | False | 1.23 | 1.23 |
| `GracefulNodeShutdownBasedOnPodPriority` | beta | True | 1.24 |  |
| `H2CContainerProbe` | alpha | False | 1.37 |  |
| `HPAConfigurableTolerance` | alpha | False | 1.33 | 1.34 |
| `HPAConfigurableTolerance` | beta | False | 1.35 | 1.36 |
| `HPAConfigurableTolerance` | stable | True | 1.37 |  |
| `HPAContainerMetrics` | alpha | False | 1.20 | 1.26 |
| `HPAContainerMetrics` | beta | True | 1.27 | 1.29 |
| `HPAContainerMetrics` | stable | True | 1.30 | 1.31 |
| `HPAScaleToZero` | alpha | False | 1.16 | 1.36 |
| `HPAScaleToZero` | beta | True | 1.37 |  |
| `HonorPVReclaimPolicy` | alpha | False | 1.23 | 1.30 |
| `HonorPVReclaimPolicy` | beta | True | 1.31 | 1.32 |
| `HonorPVReclaimPolicy` | stable | True | 1.33 | 1.35 |
| `HostnameOverride` | alpha | False | 1.34 | 1.34 |
| `HostnameOverride` | beta | True | 1.35 | 1.36 |
| `HostnameOverride` | stable | True | 1.37 |  |
| `HugePageStorageMediumSize` | alpha | False | 1.18 | 1.18 |
| `HugePageStorageMediumSize` | beta | True | 1.19 | 1.21 |
| `HugePageStorageMediumSize` | stable | True | 1.22 | 1.24 |
| `HugePages` | alpha | False | 1.8 | 1.9 |
| `HugePages` | beta | True | 1.10 | 1.13 |
| `HugePages` | stable | True | 1.14 | 1.16 |
| `HugepageAwareEviction` | beta | True | 1.37 |  |
| `HyperVContainer` | alpha | False | 1.10 | 1.19 |
| `HyperVContainer` | deprecated | False | 1.20 | 1.20 |
| `IPTablesOwnershipCleanup` | alpha | False | 1.25 | 1.26 |
| `IPTablesOwnershipCleanup` | beta | True | 1.27 | 1.27 |
| `IPTablesOwnershipCleanup` | stable | True | 1.28 | 1.29 |
| `IPv6DualStack` | alpha | False | 1.15 | 1.20 |
| `IPv6DualStack` | beta | True | 1.21 | 1.22 |
| `IPv6DualStack` | stable | True | 1.23 | 1.24 |
| `IdentifyPodOS` | alpha | False | 1.23 | 1.23 |
| `IdentifyPodOS` | beta | True | 1.24 | 1.24 |
| `IdentifyPodOS` | stable | True | 1.25 | 1.26 |
| `ImageMaximumGCAge` | alpha | False | 1.29 | 1.29 |
| `ImageMaximumGCAge` | beta | True | 1.30 | 1.34 |
| `ImageMaximumGCAge` | stable | True | 1.35 |  |
| `ImageVolume` | alpha | False | 1.31 | 1.32 |
| `ImageVolume` | beta | False | 1.33 | 1.34 |
| `ImageVolume` | beta | True | 1.35 | 1.35 |
| `ImageVolume` | stable | True | 1.36 |  |
| `ImageVolumeWithDigest` | alpha | False | 1.35 |  |
| `ImmutableEphemeralVolumes` | alpha | False | 1.18 | 1.18 |
| `ImmutableEphemeralVolumes` | beta | True | 1.19 | 1.20 |
| `ImmutableEphemeralVolumes` | stable | True | 1.21 | 1.24 |
| `InOrderInformers` | alpha | True | 1.33 | 1.33 |
| `InOrderInformers` | beta | True | 1.34 |  |
| `InPlacePodLevelResourcesVerticalScaling` | alpha | False | 1.35 | 1.35 |
| `InPlacePodLevelResourcesVerticalScaling` | beta | True | 1.36 |  |
| `InPlacePodVerticalScaling` | alpha | False | 1.27 | 1.32 |
| `InPlacePodVerticalScaling` | beta | True | 1.33 | 1.34 |
| `InPlacePodVerticalScaling` | stable | True | 1.35 |  |
| `InPlacePodVerticalScalingAllocatedStatus` | alpha | False | 1.32 | 1.32 |
| `InPlacePodVerticalScalingAllocatedStatus` | deprecated | False | 1.33 |  |
| `InPlacePodVerticalScalingExclusiveCPUs` | alpha | False | 1.32 |  |
| `InPlacePodVerticalScalingExclusiveMemory` | alpha | False | 1.34 |  |
| `InPlacePodVerticalScalingInitContainers` | beta | True | 1.36 | 1.36 |
| `InPlacePodVerticalScalingInitContainers` | stable | True | 1.37 |  |
| `InPlacePodVerticalScalingMemoryBackedVolumes` | alpha | False | 1.37 |  |
| `InPlacePodVerticalScalingSchedulerPreemption` | alpha | False | 1.37 |  |
| `InTreePluginAWSUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginAzureDiskUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginAzureFileUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginGCEUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginOpenStackUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginPortworxUnregister` | alpha | False | 1.23 | 1.35 |
| `InTreePluginRBDUnregister` | alpha | False | 1.23 | 1.27 |
| `InTreePluginRBDUnregister` | deprecated | False | 1.28 | 1.30 |
| `InTreePluginvSphereUnregister` | alpha | False | 1.21 | 1.30 |
| `IndexedJob` | alpha | False | 1.21 | 1.21 |
| `IndexedJob` | beta | True | 1.22 | 1.23 |
| `IndexedJob` | stable | True | 1.24 | 1.25 |
| `InformerResourceVersion` | alpha | False | 1.30 | 1.34 |
| `InformerResourceVersion` | stable | True | 1.35 |  |
| `IngressClassNamespacedParams` | alpha | False | 1.21 | 1.21 |
| `IngressClassNamespacedParams` | beta | True | 1.22 | 1.22 |
| `IngressClassNamespacedParams` | stable | True | 1.23 | 1.24 |
| `Initializers` | alpha | False | 1.7 | 1.13 |
| `Initializers` | deprecated |  | 1.14 | 1.14 |
| `JobBackoffLimitPerIndex` | alpha | False | 1.28 | 1.28 |
| `JobBackoffLimitPerIndex` | beta | True | 1.29 | 1.32 |
| `JobBackoffLimitPerIndex` | stable | True | 1.33 |  |
| `JobManagedBy` | alpha | False | 1.30 | 1.31 |
| `JobManagedBy` | beta | True | 1.32 | 1.34 |
| `JobManagedBy` | stable | True | 1.35 |  |
| `JobMutableNodeSchedulingDirectives` | beta | True | 1.23 | 1.26 |
| `JobMutableNodeSchedulingDirectives` | stable | True | 1.27 | 1.28 |
| `JobPodFailurePolicy` | alpha | False | 1.25 | 1.25 |
| `JobPodFailurePolicy` | beta | True | 1.26 | 1.30 |
| `JobPodFailurePolicy` | stable | True | 1.31 | 1.32 |
| `JobPodReplacementPolicy` | alpha | False | 1.28 | 1.28 |
| `JobPodReplacementPolicy` | beta | True | 1.29 | 1.33 |
| `JobPodReplacementPolicy` | stable | True | 1.34 |  |
| `JobReadyPods` | alpha | False | 1.23 | 1.23 |
| `JobReadyPods` | beta | True | 1.24 | 1.28 |
| `JobReadyPods` | stable | True | 1.29 | 1.30 |
| `JobSuccessPolicy` | alpha | False | 1.30 | 1.30 |
| `JobSuccessPolicy` | beta | True | 1.31 | 1.32 |
| `JobSuccessPolicy` | stable | True | 1.33 |  |
| `JobTrackingWithFinalizers` | alpha | False | 1.22 | 1.22 |
| `JobTrackingWithFinalizers` | beta | False | 1.23 | 1.24 |
| `JobTrackingWithFinalizers` | beta | True | 1.25 | 1.25 |
| `JobTrackingWithFinalizers` | stable | True | 1.26 | 1.28 |
| `KMSv1` | deprecated | True | 1.28 | 1.28 |
| `KMSv1` | deprecated | False | 1.29 |  |
| `KMSv2` | alpha | False | 1.25 | 1.26 |
| `KMSv2` | beta | True | 1.27 | 1.28 |
| `KMSv2` | stable | True | 1.29 | 1.31 |
| `KMSv2KDF` | beta | False | 1.28 | 1.28 |
| `KMSv2KDF` | stable | True | 1.29 | 1.31 |
| `KubeProxyDrainingTerminatingNodes` | alpha | False | 1.28 | 1.30 |
| `KubeProxyDrainingTerminatingNodes` | beta | True | 1.30 | 1.30 |
| `KubeProxyDrainingTerminatingNodes` | stable | True | 1.31 | 1.32 |
| `KubeProxyIPVS` | deprecated | True | 1.37 |  |
| `KubeProxyNFTablesLocalhostNodePorts` | alpha | False | 1.37 |  |
| `KubeletCgroupDriverFromCRI` | alpha | False | 1.28 | 1.30 |
| `KubeletCgroupDriverFromCRI` | beta | True | 1.31 | 1.33 |
| `KubeletCgroupDriverFromCRI` | stable | True | 1.34 |  |
| `KubeletConfigFile` | alpha | False | 1.8 | 1.9 |
| `KubeletConfigFile` | deprecated |  | 1.10 | 1.10 |
| `KubeletCrashLoopBackOffMax` | alpha | False | 1.32 | 1.34 |
| `KubeletCrashLoopBackOffMax` | beta | True | 1.35 |  |
| `KubeletCredentialProviders` | alpha | False | 1.20 | 1.23 |
| `KubeletCredentialProviders` | beta | True | 1.24 | 1.25 |
| `KubeletCredentialProviders` | stable | True | 1.26 | 1.28 |
| `KubeletEnsureSecretPulledImages` | alpha | False | 1.33 | 1.34 |
| `KubeletEnsureSecretPulledImages` | beta | True | 1.35 |  |
| `KubeletFineGrainedAuthz` | alpha | False | 1.32 | 1.32 |
| `KubeletFineGrainedAuthz` | beta | True | 1.33 | 1.35 |
| `KubeletFineGrainedAuthz` | stable | True | 1.36 |  |
| `KubeletInUserNamespace` | alpha | False | 1.22 | 1.36 |
| `KubeletInUserNamespace` | beta | True | 1.37 |  |
| `KubeletPSI` | alpha | False | 1.33 | 1.33 |
| `KubeletPSI` | beta | True | 1.34 | 1.35 |
| `KubeletPSI` | stable | True | 1.36 |  |
| `KubeletPluginsWatcher` | alpha | False | 1.11 | 1.11 |
| `KubeletPluginsWatcher` | beta | True | 1.12 | 1.12 |
| `KubeletPluginsWatcher` | stable | True | 1.13 | 1.16 |
| `KubeletPodResources` | alpha | False | 1.13 | 1.14 |
| `KubeletPodResources` | beta | True | 1.15 | 1.27 |
| `KubeletPodResources` | stable | True | 1.28 | 1.29 |
| `KubeletPodResourcesDynamicResources` | alpha | False | 1.27 | 1.33 |
| `KubeletPodResourcesDynamicResources` | beta | True | 1.34 | 1.35 |
| `KubeletPodResourcesDynamicResources` | stable | True | 1.36 |  |
| `KubeletPodResourcesGet` | alpha | False | 1.27 | 1.33 |
| `KubeletPodResourcesGet` | beta | True | 1.34 | 1.35 |
| `KubeletPodResourcesGet` | stable | True | 1.36 |  |
| `KubeletPodResourcesGetAllocatable` | alpha | False | 1.21 | 1.22 |
| `KubeletPodResourcesGetAllocatable` | beta | True | 1.23 | 1.27 |
| `KubeletPodResourcesGetAllocatable` | stable | True | 1.28 | 1.29 |
| `KubeletSeparateDiskGC` | alpha | False | 1.29 | 1.30 |
| `KubeletSeparateDiskGC` | beta | True | 1.31 |  |
| `KubeletServiceAccountTokenForCredentialProviders` | alpha | False | 1.33 | 1.33 |
| `KubeletServiceAccountTokenForCredentialProviders` | beta | True | 1.34 |  |
| `KubeletTracing` | alpha | False | 1.25 | 1.26 |
| `KubeletTracing` | beta | True | 1.27 | 1.33 |
| `KubeletTracing` | stable | True | 1.34 |  |
| `LegacyNodeRoleBehavior` | alpha | False | 1.16 | 1.18 |
| `LegacyNodeRoleBehavior` | beta | True | 1.19 | 1.20 |
| `LegacyNodeRoleBehavior` | stable | False | 1.21 | 1.22 |
| `LegacyServiceAccountTokenCleanUp` | alpha | False | 1.28 | 1.28 |
| `LegacyServiceAccountTokenCleanUp` | beta | True | 1.29 | 1.29 |
| `LegacyServiceAccountTokenCleanUp` | stable | True | 1.30 | 1.31 |
| `LegacyServiceAccountTokenNoAutoGeneration` | beta | True | 1.24 | 1.25 |
| `LegacyServiceAccountTokenNoAutoGeneration` | stable | True | 1.26 | 1.28 |
| `LegacyServiceAccountTokenTracking` | alpha | False | 1.26 | 1.26 |
| `LegacyServiceAccountTokenTracking` | beta | True | 1.27 | 1.27 |
| `LegacyServiceAccountTokenTracking` | stable | True | 1.28 | 1.29 |
| `ListFromCacheSnapshot` | alpha | False | 1.33 | 1.33 |
| `ListFromCacheSnapshot` | beta | True | 1.34 |  |
| `LoadBalancerIPMode` | alpha | False | 1.29 | 1.30 |
| `LoadBalancerIPMode` | beta | True | 1.30 | 1.31 |
| `LoadBalancerIPMode` | stable | True | 1.32 | 1.34 |
| `LocalStorageCapacityIsolation` | alpha | False | 1.7 | 1.9 |
| `LocalStorageCapacityIsolation` | beta | True | 1.10 | 1.24 |
| `LocalStorageCapacityIsolation` | stable | True | 1.25 | 1.26 |
| `LocalStorageCapacityIsolationFSQuotaMonitoring` | alpha | False | 1.15 | 1.30 |
| `LocalStorageCapacityIsolationFSQuotaMonitoring` | beta | False | 1.31 |  |
| `LogarithmicScaleDown` | alpha | False | 1.21 | 1.21 |
| `LogarithmicScaleDown` | beta | True | 1.22 | 1.30 |
| `LogarithmicScaleDown` | stable | True | 1.31 |  |
| `LoggingAlphaOptions` | alpha | False | 1.24 |  |
| `LoggingBetaOptions` | beta | True | 1.24 |  |
| `ManifestBasedAdmissionControlConfig` | alpha | False | 1.36 | 1.36 |
| `ManifestBasedAdmissionControlConfig` | beta | True | 1.37 |  |
| `MatchLabelKeysInPodAffinity` | alpha | False | 1.29 | 1.30 |
| `MatchLabelKeysInPodAffinity` | beta | True | 1.31 | 1.32 |
| `MatchLabelKeysInPodAffinity` | stable | True | 1.33 |  |
| `MatchLabelKeysInPodTopologySpread` | alpha | False | 1.25 | 1.26 |
| `MatchLabelKeysInPodTopologySpread` | beta | True | 1.27 |  |
| `MatchLabelKeysInPodTopologySpreadSelectorMerge` | beta | True | 1.34 |  |
| `MaxUnavailableStatefulSet` | alpha | False | 1.24 | 1.34 |
| `MaxUnavailableStatefulSet` | beta | True | 1.35.0 | 1.35.3 |
| `MaxUnavailableStatefulSet` | beta | False | 1.35.4 | 1.36 |
| `MaxUnavailableStatefulSet` | beta | True | 1.37 |  |
| `MemoryManager` | alpha | False | 1.21 | 1.21 |
| `MemoryManager` | beta | True | 1.22 | 1.31 |
| `MemoryManager` | stable | True | 1.32 |  |
| `MemoryQoS` | alpha | False | 1.22 | 1.36 |
| `MemoryQoS` | beta | True | 1.37 |  |
| `MinDomainsInPodTopologySpread` | alpha | False | 1.24 | 1.24 |
| `MinDomainsInPodTopologySpread` | beta | False | 1.25 | 1.26 |
| `MinDomainsInPodTopologySpread` | beta | True | 1.27 | 1.29 |
| `MinDomainsInPodTopologySpread` | stable | True | 1.30 | 1.31 |
| `MinimizeIPTablesRestore` | alpha | False | 1.26 | 1.26 |
| `MinimizeIPTablesRestore` | beta | True | 1.27 | 1.27 |
| `MinimizeIPTablesRestore` | stable | True | 1.28 | 1.29 |
| `MixedProtocolLBService` | alpha | False | 1.20 | 1.23 |
| `MixedProtocolLBService` | beta | True | 1.24 | 1.25 |
| `MixedProtocolLBService` | stable | True | 1.26 | 1.27 |
| `MountContainers` | alpha | False | 1.9 | 1.16 |
| `MountContainers` | deprecated | False | 1.17 | 1.17 |
| `MountPropagation` | alpha | False | 1.8 | 1.9 |
| `MountPropagation` | beta | True | 1.10 | 1.11 |
| `MountPropagation` | stable | True | 1.12 | 1.14 |
| `MultiCIDRRangeAllocator` | alpha | False | 1.25 | 1.28 |
| `MultiCIDRServiceAllocator` | alpha | False | 1.27 | 1.30 |
| `MultiCIDRServiceAllocator` | beta | False | 1.31 | 1.32 |
| `MultiCIDRServiceAllocator` | stable | True | 1.33 |  |
| `MutableCSINodeAllocatableCount` | alpha | False | 1.33 | 1.33 |
| `MutableCSINodeAllocatableCount` | beta | False | 1.34 | 1.34 |
| `MutableCSINodeAllocatableCount` | beta | True | 1.35 | 1.35 |
| `MutableCSINodeAllocatableCount` | stable | True | 1.36 |  |
| `MutablePVNodeAffinity` | alpha | False | 1.35 |  |
| `MutablePodResourcesForSuspendedJobs` | alpha | False | 1.35 | 1.35 |
| `MutablePodResourcesForSuspendedJobs` | beta | True | 1.36 |  |
| `MutableSchedulingDirectivesForSuspendedJobs` | alpha | False | 1.35 | 1.35 |
| `MutableSchedulingDirectivesForSuspendedJobs` | beta | True | 1.36 |  |
| `MutatingAdmissionPolicy` | alpha | False | 1.30 | 1.33 |
| `MutatingAdmissionPolicy` | beta | False | 1.34 | 1.35 |
| `MutatingAdmissionPolicy` | stable | True | 1.36 |  |
| `NFTablesProxyMode` | alpha | False | 1.29 | 1.30 |
| `NFTablesProxyMode` | beta | True | 1.31 | 1.32 |
| `NFTablesProxyMode` | stable | True | 1.33 |  |
| `NamespaceDefaultLabelName` | beta | True | 1.21 | 1.21 |
| `NamespaceDefaultLabelName` | stable | True | 1.22 | 1.23 |
| `NativeHistograms` | alpha | False | 1.36 | 1.36 |
| `NativeHistograms` | beta | True | 1.37 |  |
| `NetworkPolicyEndPort` | alpha | False | 1.21 | 1.21 |
| `NetworkPolicyEndPort` | beta | True | 1.22 | 1.24 |
| `NetworkPolicyEndPort` | stable | True | 1.25 | 1.26 |
| `NetworkPolicyStatus` | alpha | False | 1.24 | 1.27 |
| `NewVolumeManagerReconstruction` | alpha | False | 1.25 | 1.26 |
| `NewVolumeManagerReconstruction` | beta | True | 1.27 | 1.29 |
| `NewVolumeManagerReconstruction` | stable | True | 1.30 | 1.31 |
| `NodeDeclaredFeatures` | alpha | False | 1.35 | 1.35 |
| `NodeDeclaredFeatures` | beta | True | 1.36 | 1.36 |
| `NodeDeclaredFeatures` | stable | True | 1.37 |  |
| `NodeDisruptionExclusion` | alpha | False | 1.16 | 1.18 |
| `NodeDisruptionExclusion` | beta | True | 1.19 | 1.20 |
| `NodeDisruptionExclusion` | stable | True | 1.21 | 1.22 |
| `NodeInclusionPolicyInPodTopologySpread` | alpha | False | 1.25 | 1.25 |
| `NodeInclusionPolicyInPodTopologySpread` | beta | True | 1.26 | 1.32 |
| `NodeInclusionPolicyInPodTopologySpread` | stable | True | 1.33 |  |
| `NodeLease` | alpha | False | 1.12 | 1.13 |
| `NodeLease` | beta | True | 1.14 | 1.16 |
| `NodeLease` | stable | True | 1.17 | 1.23 |
| `NodeLifecycleConditions` | alpha | False | 1.37 |  |
| `NodeLogQuery` | alpha | False | 1.27 | 1.29 |
| `NodeLogQuery` | beta | False | 1.30 | 1.35 |
| `NodeLogQuery` | stable | True | 1.36 |  |
| `NodeOutOfServiceVolumeDetach` | alpha | False | 1.24 | 1.25 |
| `NodeOutOfServiceVolumeDetach` | beta | True | 1.26 | 1.27 |
| `NodeOutOfServiceVolumeDetach` | stable | True | 1.28 | 1.31 |
| `NodeSwap` | alpha | False | 1.22 | 1.27 |
| `NodeSwap` | beta | False | 1.28 | 1.29 |
| `NodeSwap` | beta | True | 1.30 | 1.33 |
| `NodeSwap` | stable | True | 1.34 |  |
| `NominatedNodeNameForExpectation` | alpha | False | 1.34 | 1.34 |
| `NominatedNodeNameForExpectation` | beta | True | 1.35 |  |
| `NonPreemptingPriority` | alpha | False | 1.15 | 1.18 |
| `NonPreemptingPriority` | beta | True | 1.19 | 1.23 |
| `NonPreemptingPriority` | stable | True | 1.24 | 1.25 |
| `OpenAPIEnums` | alpha | False | 1.23 | 1.23 |
| `OpenAPIEnums` | beta | True | 1.24 |  |
| `OpenAPIV3` | alpha | False | 1.23 | 1.23 |
| `OpenAPIV3` | beta | True | 1.24 | 1.26 |
| `OpenAPIV3` | stable | True | 1.27 | 1.28 |
| `OpportunisticBatching` | beta | True | 1.35 |  |
| `OrderedNamespaceDeletion` | beta | False | 1.30 | 1.32 |
| `OrderedNamespaceDeletion` | beta | True | 1.33 | 1.33 |
| `OrderedNamespaceDeletion` | stable | True | 1.34 |  |
| `PDBUnhealthyPodEvictionPolicy` | alpha | False | 1.26 | 1.26 |
| `PDBUnhealthyPodEvictionPolicy` | beta | True | 1.27 | 1.30 |
| `PDBUnhealthyPodEvictionPolicy` | stable | True | 1.31 | 1.32 |
| `PVCProtection` | alpha | False | 1.9 | 1.9 |
| `PVCProtection` | deprecated |  | 1.10 | 1.10 |
| `PersistentLocalVolumes` | alpha | False | 1.7 | 1.9 |
| `PersistentLocalVolumes` | beta | True | 1.10 | 1.13 |
| `PersistentLocalVolumes` | stable | True | 1.14 | 1.16 |
| `PersistentVolumeClaimUnusedSinceTime` | alpha | False | 1.36 | 1.36 |
| `PersistentVolumeClaimUnusedSinceTime` | beta | True | 1.37 |  |
| `PersistentVolumeLastPhaseTransitionTime` | alpha | False | 1.28 | 1.28 |
| `PersistentVolumeLastPhaseTransitionTime` | beta | True | 1.29 | 1.30 |
| `PersistentVolumeLastPhaseTransitionTime` | stable | True | 1.31 | 1.32 |
| `PodAffinityNamespaceSelector` | alpha | False | 1.21 | 1.21 |
| `PodAffinityNamespaceSelector` | beta | True | 1.22 | 1.23 |
| `PodAffinityNamespaceSelector` | stable | True | 1.24 | 1.25 |
| `PodAndContainerStatsFromCRI` | alpha | False | 1.23 | 1.36 |
| `PodAndContainerStatsFromCRI` | beta | False | 1.37 |  |
| `PodCertificateRequest` | alpha | False | 1.34 | 1.34 |
| `PodCertificateRequest` | beta | False | 1.35 | 1.36 |
| `PodCertificateRequest` | stable | True | 1.37 |  |
| `PodDeletionCost` | alpha | False | 1.21 | 1.21 |
| `PodDeletionCost` | beta | True | 1.22 |  |
| `PodDisruptionBudget` | alpha | False | 1.3 | 1.4 |
| `PodDisruptionBudget` | beta | True | 1.5 | 1.20 |
| `PodDisruptionBudget` | stable | True | 1.21 | 1.25 |
| `PodDisruptionConditions` | alpha | False | 1.25 | 1.25 |
| `PodDisruptionConditions` | beta | True | 1.26 | 1.30 |
| `PodDisruptionConditions` | stable | True | 1.31 | 1.33 |
| `PodGroupPreemptionPolicy` | alpha | False | 1.37 |  |
| `PodHasNetworkCondition` | alpha | False | 1.25 | 1.27 |
| `PodHostIPs` | alpha | False | 1.28 | 1.28 |
| `PodHostIPs` | beta | True | 1.29 | 1.30 |
| `PodHostIPs` | stable | True | 1.30 | 1.31 |
| `PodIndexLabel` | beta | True | 1.28 | 1.31 |
| `PodIndexLabel` | stable | True | 1.32 |  |
| `PodLevelResourceManagers` | alpha | False | 1.36 | 1.36 |
| `PodLevelResourceManagers` | beta | False | 1.37 |  |
| `PodLevelResources` | alpha | False | 1.32 | 1.33 |
| `PodLevelResources` | beta | True | 1.34 |  |
| `PodLifecycleSleepAction` | alpha | False | 1.29 | 1.29 |
| `PodLifecycleSleepAction` | beta | True | 1.30 | 1.33 |
| `PodLifecycleSleepAction` | stable | True | 1.34 |  |
| `PodLifecycleSleepActionAllowZero` | alpha | False | 1.32 | 1.32 |
| `PodLifecycleSleepActionAllowZero` | beta | True | 1.33 | 1.33 |
| `PodLifecycleSleepActionAllowZero` | stable | True | 1.34 |  |
| `PodLogsQuerySplitStreams` | alpha | False | 1.32 |  |
| `PodObservedGenerationTracking` | alpha | False | 1.33 | 1.33 |
| `PodObservedGenerationTracking` | beta | True | 1.34 | 1.34 |
| `PodObservedGenerationTracking` | stable | True | 1.35 |  |
| `PodOverhead` | alpha | False | 1.16 | 1.17 |
| `PodOverhead` | beta | True | 1.18 | 1.23 |
| `PodOverhead` | stable | True | 1.24 | 1.25 |
| `PodPriority` | alpha | False | 1.8 | 1.10 |
| `PodPriority` | beta | True | 1.11 | 1.13 |
| `PodPriority` | stable | True | 1.14 | 1.18 |
| `PodReadinessGates` | alpha | False | 1.11 | 1.11 |
| `PodReadinessGates` | beta | True | 1.12 | 1.13 |
| `PodReadinessGates` | stable | True | 1.14 | 1.16 |
| `PodReadyToStartContainersCondition` | alpha | False | 1.28 | 1.28 |
| `PodReadyToStartContainersCondition` | beta | True | 1.29 | 1.36 |
| `PodReadyToStartContainersCondition` | stable | True | 1.37 |  |
| `PodSchedulingReadiness` | alpha | False | 1.26 | 1.26 |
| `PodSchedulingReadiness` | beta | True | 1.27 | 1.29 |
| `PodSchedulingReadiness` | stable | True | 1.30 |  |
| `PodSecurity` | alpha | False | 1.22 | 1.22 |
| `PodSecurity` | beta | True | 1.23 | 1.24 |
| `PodSecurity` | stable | True | 1.25 | 1.27 |
| `PodShareProcessNamespace` | alpha | False | 1.10 | 1.11 |
| `PodShareProcessNamespace` | beta | True | 1.12 | 1.16 |
| `PodShareProcessNamespace` | stable | True | 1.17 | 1.19 |
| `PodTopologyLabelsAdmission` | alpha | False | 1.33 | 1.34 |
| `PodTopologyLabelsAdmission` | beta | True | 1.35 |  |
| `PodsAPI` | alpha | False | 1.36 | 1.36 |
| `PodsAPI` | beta | True | 1.37 |  |
| `PortForwardWebsockets` | alpha | False | 1.30 | 1.30 |
| `PortForwardWebsockets` | beta | True | 1.31 |  |
| `PreferNominatedNode` | alpha | False | 1.21 | 1.21 |
| `PreferNominatedNode` | beta | True | 1.22 | 1.23 |
| `PreferNominatedNode` | stable | True | 1.24 | 1.25 |
| `PreferSameTrafficDistribution` | alpha | False | 1.33 | 1.33 |
| `PreferSameTrafficDistribution` | beta | True | 1.34 | 1.34 |
| `PreferSameTrafficDistribution` | stable | True | 1.35 |  |
| `PreventStaticPodAPIReferences` | beta | True | 1.34 |  |
| `ProbeTerminationGracePeriod` | alpha | False | 1.21 | 1.21 |
| `ProbeTerminationGracePeriod` | beta | False | 1.22 | 1.24 |
| `ProbeTerminationGracePeriod` | beta | True | 1.25 | 1.27 |
| `ProbeTerminationGracePeriod` | stable | True | 1.28 | 1.28 |
| `ProcMountType` | alpha | False | 1.12 | 1.30 |
| `ProcMountType` | beta | False | 1.31 | 1.32 |
| `ProcMountType` | beta | True | 1.33 | 1.35 |
| `ProcMountType` | stable | True | 1.36 |  |
| `ProxyTerminatingEndpoints` | alpha | False | 1.22 | 1.25 |
| `ProxyTerminatingEndpoints` | beta | True | 1.26 | 1.27 |
| `ProxyTerminatingEndpoints` | stable | True | 1.28 | 1.29 |
| `QOSReserved` | alpha | False | 1.11 |  |
| `ReadOnlyAPIDataVolumes` | beta | True | 1.8 | 1.9 |
| `ReadOnlyAPIDataVolumes` | stable |  | 1.10 | 1.10 |
| `ReadWriteOncePod` | alpha | False | 1.22 | 1.26 |
| `ReadWriteOncePod` | beta | True | 1.27 | 1.28 |
| `ReadWriteOncePod` | stable | True | 1.29 | 1.30 |
| `RecoverVolumeExpansionFailure` | alpha | False | 1.23 | 1.31 |
| `RecoverVolumeExpansionFailure` | beta | True | 1.32 | 1.33 |
| `RecoverVolumeExpansionFailure` | stable | True | 1.34 |  |
| `RecursiveReadOnlyMounts` | alpha | False | 1.30 | 1.30 |
| `RecursiveReadOnlyMounts` | beta | True | 1.31 | 1.32 |
| `RecursiveReadOnlyMounts` | stable | True | 1.33 |  |
| `ReduceDefaultCrashLoopBackOffDecay` | alpha | False | 1.33 |  |
| `RelaxedDNSSearchValidation` | alpha | False | 1.32 | 1.32 |
| `RelaxedDNSSearchValidation` | beta | True | 1.33 | 1.33 |
| `RelaxedDNSSearchValidation` | stable | True | 1.34 | 1.36 |
| `RelaxedEnvironmentVariableValidation` | alpha | False | 1.30 | 1.31 |
| `RelaxedEnvironmentVariableValidation` | beta | True | 1.32 | 1.33 |
| `RelaxedEnvironmentVariableValidation` | stable | True | 1.34 |  |
| `RelaxedServiceNameValidation` | alpha | False | 1.34 | 1.35 |
| `RelaxedServiceNameValidation` | beta | True | 1.36 | 1.36 |
| `RelaxedServiceNameValidation` | stable | True | 1.37 |  |
| `ReloadKubeletServerCertificateFile` | beta | True | 1.31 |  |
| `RemainingItemCount` | alpha | False | 1.15 | 1.15 |
| `RemainingItemCount` | beta | True | 1.16 | 1.28 |
| `RemainingItemCount` | stable | True | 1.29 | 1.32 |
| `RemoteRequestHeaderUID` | alpha | False | 1.32 |  |
| `RemoveSelfLink` | alpha | False | 1.16 | 1.19 |
| `RemoveSelfLink` | beta | True | 1.20 | 1.23 |
| `RemoveSelfLink` | stable | True | 1.24 | 1.29 |
| `RequestManagement` | alpha | False | 1.15 | 1.16 |
| `RequestManagement` | deprecated |  | 1.17 | 1.17 |
| `ResilientWatchCacheInitialization` | beta | True | 1.31 | 1.33 |
| `ResilientWatchCacheInitialization` | stable | True | 1.34 |  |
| `ResourceHealthStatus` | alpha | False | 1.31 | 1.35 |
| `ResourceHealthStatus` | beta | True | 1.36 |  |
| `ResourceLimitsPriorityFunction` | alpha | False | 1.9 | 1.18 |
| `ResourceLimitsPriorityFunction` | deprecated |  | 1.19 | 1.19 |
| `ResourceQuotaScopeSelectors` | alpha | False | 1.11 | 1.11 |
| `ResourceQuotaScopeSelectors` | beta | True | 1.12 | 1.16 |
| `ResourceQuotaScopeSelectors` | stable | True | 1.17 | 1.18 |
| `RestartAllContainersOnContainerExits` | alpha | False | 1.35 | 1.35 |
| `RestartAllContainersOnContainerExits` | beta | True | 1.36 |  |
| `RetroactiveDefaultStorageClass` | alpha | False | 1.25 | 1.25 |
| `RetroactiveDefaultStorageClass` | beta | True | 1.26 | 1.27 |
| `RetroactiveDefaultStorageClass` | stable | True | 1.28 | 1.28 |
| `RetryGenerateName` | alpha | False | 1.30 | 1.30 |
| `RetryGenerateName` | beta | True | 1.31 | 1.31 |
| `RetryGenerateName` | stable | True | 1.32 |  |
| `RootCAConfigMap` | alpha | False | 1.13 | 1.19 |
| `RootCAConfigMap` | beta | True | 1.20 | 1.20 |
| `RootCAConfigMap` | stable | True | 1.21 | 1.22 |
| `RotateKubeletClientCertificate` | beta | True | 1.8 | 1.18 |
| `RotateKubeletClientCertificate` | stable | True | 1.19 | 1.21 |
| `RotateKubeletServerCertificate` | alpha | False | 1.7 | 1.11 |
| `RotateKubeletServerCertificate` | beta | True | 1.12 |  |
| `RunAsGroup` | beta | True | 1.14 | 1.20 |
| `RunAsGroup` | stable | True | 1.21 | 1.22 |
| `RuntimeClass` | alpha | False | 1.12 | 1.13 |
| `RuntimeClass` | beta | True | 1.14 | 1.19 |
| `RuntimeClass` | stable | True | 1.20 | 1.24 |
| `RuntimeClassInImageCriApi` | alpha | False | 1.29 |  |
| `SCTPSupport` | alpha | False | 1.12 | 1.18 |
| `SCTPSupport` | beta | True | 1.19 | 1.19 |
| `SCTPSupport` | stable | True | 1.20 | 1.22 |
| `SELinuxChangePolicy` | alpha | False | 1.32 | 1.32 |
| `SELinuxChangePolicy` | beta | True | 1.33 | 1.35 |
| `SELinuxChangePolicy` | stable | True | 1.36 |  |
| `SELinuxMount` | alpha | False | 1.30 | 1.32 |
| `SELinuxMount` | beta | False | 1.33 | 1.36 |
| `SELinuxMount` | stable | True | 1.37 |  |
| `SELinuxMountReadWriteOncePod` | alpha | False | 1.25 | 1.26 |
| `SELinuxMountReadWriteOncePod` | beta | False | 1.27 | 1.27 |
| `SELinuxMountReadWriteOncePod` | beta | True | 1.28 | 1.35 |
| `SELinuxMountReadWriteOncePod` | stable | True | 1.36 |  |
| `ScheduleDaemonSetPods` | alpha | False | 1.11 | 1.11 |
| `ScheduleDaemonSetPods` | beta | True | 1.12 | 1.16 |
| `ScheduleDaemonSetPods` | stable | True | 1.17 | 1.18 |
| `SchedulerAsyncAPICalls` | beta | True | 1.34 |  |
| `SchedulerAsyncPreemption` | alpha | False | 1.32 | 1.32 |
| `SchedulerAsyncPreemption` | beta | True | 1.33 |  |
| `SchedulerPopFromBackoffQ` | beta | True | 1.33 |  |
| `SchedulerQueueingHints` | beta | True | 1.28 | 1.28 |
| `SchedulerQueueingHints` | beta | False | 1.29 | 1.31 |
| `SchedulerQueueingHints` | beta | True | 1.32 | 1.33 |
| `SchedulerQueueingHints` | stable | True | 1.34 |  |
| `SeccompDefault` | alpha | False | 1.22 | 1.24 |
| `SeccompDefault` | beta | True | 1.25 | 1.26 |
| `SeccompDefault` | stable | True | 1.27 | 1.28 |
| `SecurityContextDeny` | alpha | False | 1.27 | 1.29 |
| `SelectorIndex` | alpha | False | 1.18 | 1.18 |
| `SelectorIndex` | beta | True | 1.19 | 1.19 |
| `SelectorIndex` | stable | True | 1.20 | 1.25 |
| `SeparateCacheWatchRPC` | beta | True | 1.28 | 1.32 |
| `SeparateCacheWatchRPC` | deprecated | False | 1.33 |  |
| `SeparateTaintEvictionController` | beta | True | 1.29 | 1.33 |
| `SeparateTaintEvictionController` | stable | True | 1.34 |  |
| `ServerSideApply` | alpha | False | 1.14 | 1.15 |
| `ServerSideApply` | beta | True | 1.16 | 1.21 |
| `ServerSideApply` | stable | True | 1.22 | 1.31 |
| `ServerSideFieldValidation` | alpha | False | 1.23 | 1.24 |
| `ServerSideFieldValidation` | beta | True | 1.25 | 1.26 |
| `ServerSideFieldValidation` | stable | True | 1.27 | 1.31 |
| `ServiceAccountIssuerDiscovery` | alpha | False | 1.18 | 1.19 |
| `ServiceAccountIssuerDiscovery` | beta | True | 1.20 | 1.20 |
| `ServiceAccountIssuerDiscovery` | stable | True | 1.21 | 1.23 |
| `ServiceAccountNodeAudienceRestriction` | beta | False | 1.32 | 1.32 |
| `ServiceAccountNodeAudienceRestriction` | beta | True | 1.33 |  |
| `ServiceAccountTokenJTI` | alpha | False | 1.29 | 1.29 |
| `ServiceAccountTokenJTI` | beta | True | 1.30 | 1.31 |
| `ServiceAccountTokenJTI` | stable | True | 1.32 |  |
| `ServiceAccountTokenNodeBinding` | alpha | False | 1.29 | 1.30 |
| `ServiceAccountTokenNodeBinding` | beta | True | 1.31 | 1.32 |
| `ServiceAccountTokenNodeBinding` | stable | True | 1.33 |  |
| `ServiceAccountTokenNodeBindingValidation` | alpha | False | 1.29 | 1.29 |
| `ServiceAccountTokenNodeBindingValidation` | beta | True | 1.30 | 1.31 |
| `ServiceAccountTokenNodeBindingValidation` | stable | True | 1.32 |  |
| `ServiceAccountTokenPodNodeInfo` | alpha | False | 1.29 | 1.29 |
| `ServiceAccountTokenPodNodeInfo` | beta | True | 1.30 | 1.31 |
| `ServiceAccountTokenPodNodeInfo` | stable | True | 1.32 |  |
| `ServiceAppProtocol` | alpha | False | 1.18 | 1.18 |
| `ServiceAppProtocol` | beta | True | 1.19 | 1.19 |
| `ServiceAppProtocol` | stable | True | 1.20 | 1.22 |
| `ServiceIPStaticSubrange` | alpha | False | 1.24 | 1.24 |
| `ServiceIPStaticSubrange` | beta | True | 1.25 | 1.25 |
| `ServiceIPStaticSubrange` | stable | True | 1.26 | 1.27 |
| `ServiceInternalTrafficPolicy` | alpha | False | 1.21 | 1.21 |
| `ServiceInternalTrafficPolicy` | beta | True | 1.22 | 1.25 |
| `ServiceInternalTrafficPolicy` | stable | True | 1.26 | 1.27 |
| `ServiceLBNodePortControl` | alpha | False | 1.20 | 1.21 |
| `ServiceLBNodePortControl` | beta | True | 1.22 | 1.23 |
| `ServiceLBNodePortControl` | stable | True | 1.24 | 1.25 |
| `ServiceLoadBalancerClass` | alpha | False | 1.21 | 1.21 |
| `ServiceLoadBalancerClass` | beta | True | 1.22 | 1.23 |
| `ServiceLoadBalancerClass` | stable | True | 1.24 | 1.25 |
| `ServiceLoadBalancerFinalizer` | alpha | False | 1.15 | 1.15 |
| `ServiceLoadBalancerFinalizer` | beta | True | 1.16 | 1.16 |
| `ServiceLoadBalancerFinalizer` | stable | True | 1.17 | 1.20 |
| `ServiceNodeExclusion` | alpha | False | 1.8 | 1.18 |
| `ServiceNodeExclusion` | beta | True | 1.19 | 1.20 |
| `ServiceNodeExclusion` | stable | True | 1.21 | 1.22 |
| `ServiceNodePortStaticSubrange` | alpha | False | 1.27 | 1.27 |
| `ServiceNodePortStaticSubrange` | beta | True | 1.28 | 1.28 |
| `ServiceNodePortStaticSubrange` | stable | True | 1.29 | 1.30 |
| `ServiceTopology` | alpha | False | 1.17 | 1.19 |
| `ServiceTopology` | deprecated | False | 1.20 | 1.22 |
| `ServiceTrafficDistribution` | alpha | False | 1.30 | 1.30 |
| `ServiceTrafficDistribution` | beta | True | 1.31 | 1.32 |
| `ServiceTrafficDistribution` | stable | True | 1.33 |  |
| `SetHostnameAsFQDN` | alpha | False | 1.19 | 1.19 |
| `SetHostnameAsFQDN` | beta | True | 1.20 | 1.21 |
| `SetHostnameAsFQDN` | stable | True | 1.22 | 1.24 |
| `ShardedListAndWatch` | alpha | False | 1.36 |  |
| `SidecarContainers` | alpha | False | 1.28 | 1.28 |
| `SidecarContainers` | beta | True | 1.29 | 1.32 |
| `SidecarContainers` | stable | True | 1.33 |  |
| `SizeBasedListCostEstimate` | beta | True | 1.34 |  |
| `SizeMemoryBackedVolumes` | alpha | False | 1.20 | 1.21 |
| `SizeMemoryBackedVolumes` | beta | True | 1.22 | 1.31 |
| `SizeMemoryBackedVolumes` | stable | True | 1.32 | 1.34 |
| `SkipReadOnlyValidationGCE` | alpha | False | 1.28 | 1.28 |
| `SkipReadOnlyValidationGCE` | deprecated | True | 1.29 | 1.30 |
| `StableLoadBalancerNodeSet` | beta | True | 1.27 | 1.29 |
| `StableLoadBalancerNodeSet` | stable | True | 1.30 | 1.31 |
| `StaleControllerConsistencyDaemonSet` | beta | True | 1.36 |  |
| `StaleControllerConsistencyJob` | beta | True | 1.36 |  |
| `StaleControllerConsistencyReplicaSet` | beta | True | 1.36 |  |
| `StaleControllerConsistencyStatefulSet` | beta | True | 1.36 |  |
| `StartupProbe` | alpha | False | 1.16 | 1.17 |
| `StartupProbe` | beta | True | 1.18 | 1.19 |
| `StartupProbe` | stable | True | 1.20 | 1.23 |
| `StatefulSetAutoDeletePVC` | alpha | False | 1.23 | 1.26 |
| `StatefulSetAutoDeletePVC` | beta | True | 1.27 | 1.31 |
| `StatefulSetAutoDeletePVC` | stable | True | 1.32 |  |
| `StatefulSetMinReadySeconds` | alpha | False | 1.22 | 1.22 |
| `StatefulSetMinReadySeconds` | beta | True | 1.23 | 1.24 |
| `StatefulSetMinReadySeconds` | stable | True | 1.25 | 1.26 |
| `StatefulSetRecreateStrategy` | alpha | False | 1.37 |  |
| `StatefulSetStartOrdinal` | alpha | False | 1.26 | 1.26 |
| `StatefulSetStartOrdinal` | beta | True | 1.27 | 1.30 |
| `StatefulSetStartOrdinal` | stable | True | 1.31 |  |
| `StorageCapacityScoring` | alpha | False | 1.33 | 1.36 |
| `StorageCapacityScoring` | beta | True | 1.37 |  |
| `StorageNamespaceIndex` | beta | True | 1.30 | 1.32 |
| `StorageNamespaceIndex` | deprecated | True | 1.33 |  |
| `StorageObjectInUseProtection` | beta | True | 1.10 | 1.10 |
| `StorageObjectInUseProtection` | stable | True | 1.11 | 1.24 |
| `StorageVersionAPI` | alpha | False | 1.20 |  |
| `StorageVersionHash` | alpha | False | 1.14 | 1.14 |
| `StorageVersionHash` | beta | True | 1.15 |  |
| `StorageVersionMigrator` | alpha | False | 1.30 | 1.34 |
| `StorageVersionMigrator` | beta | False | 1.35 |  |
| `StreamingCollectionEncodingToJSON` | beta | True | 1.33 | 1.33 |
| `StreamingCollectionEncodingToJSON` | stable | True | 1.34 |  |
| `StreamingCollectionEncodingToProtobuf` | alpha | True | 1.33 | 1.33 |
| `StreamingCollectionEncodingToProtobuf` | stable | True | 1.34 |  |
| `StreamingProxyRedirects` | beta | False | 1.5 | 1.5 |
| `StreamingProxyRedirects` | beta | True | 1.6 | 1.17 |
| `StreamingProxyRedirects` | deprecated | True | 1.18 | 1.21 |
| `StreamingProxyRedirects` | deprecated | False | 1.22 | 1.24 |
| `StrictCostEnforcementForVAP` | beta | False | 1.30 | 1.31 |
| `StrictCostEnforcementForVAP` | stable | True | 1.32 |  |
| `StrictCostEnforcementForWebhooks` | beta | False | 1.31 | 1.31 |
| `StrictCostEnforcementForWebhooks` | stable | True | 1.32 |  |
| `StrictIPCIDRValidation` | alpha | False | 1.33 | 1.35 |
| `StrictIPCIDRValidation` | beta | True | 1.36 |  |
| `StructuredAuthenticationConfiguration` | alpha | False | 1.29 | 1.29 |
| `StructuredAuthenticationConfiguration` | beta | True | 1.30 | 1.33 |
| `StructuredAuthenticationConfiguration` | stable | True | 1.34 |  |
| `StructuredAuthenticationConfigurationEgressSelector` | beta | True | 1.34 |  |
| `StructuredAuthenticationConfigurationJWKSMetrics` | beta | True | 1.35 |  |
| `StructuredAuthorizationConfiguration` | alpha | False | 1.29 | 1.29 |
| `StructuredAuthorizationConfiguration` | beta | True | 1.30 | 1.31 |
| `StructuredAuthorizationConfiguration` | stable | True | 1.32 |  |
| `SupplementalGroupsPolicy` | alpha | False | 1.31 | 1.32 |
| `SupplementalGroupsPolicy` | beta | True | 1.33 |  |
| `SupportIPVSProxyMode` | alpha | False | 1.8 | 1.8 |
| `SupportIPVSProxyMode` | beta | False | 1.9 | 1.9 |
| `SupportIPVSProxyMode` | beta | True | 1.10 | 1.10 |
| `SupportIPVSProxyMode` | stable | True | 1.11 | 1.20 |
| `SupportNodePidsLimit` | alpha | False | 1.14 | 1.14 |
| `SupportNodePidsLimit` | beta | True | 1.15 | 1.19 |
| `SupportNodePidsLimit` | stable | True | 1.20 | 1.23 |
| `SupportPodPidsLimit` | alpha | False | 1.10 | 1.13 |
| `SupportPodPidsLimit` | beta | True | 1.14 | 1.19 |
| `SupportPodPidsLimit` | stable | True | 1.20 | 1.23 |
| `SuspendJob` | alpha | False | 1.21 | 1.21 |
| `SuspendJob` | beta | True | 1.22 | 1.23 |
| `SuspendJob` | stable | True | 1.24 | 1.25 |
| `Sysctls` | beta | True | 1.11 | 1.20 |
| `Sysctls` | stable | True | 1.21 | 1.22 |
| `SystemdWatchdog` | beta | True | 1.32 |  |
| `TTLAfterFinished` | alpha | False | 1.12 | 1.20 |
| `TTLAfterFinished` | beta | True | 1.21 | 1.22 |
| `TTLAfterFinished` | stable | True | 1.23 | 1.24 |
| `TaintBasedEvictions` | alpha | False | 1.6 | 1.12 |
| `TaintBasedEvictions` | beta | True | 1.13 | 1.17 |
| `TaintBasedEvictions` | stable | True | 1.18 | 1.20 |
| `TaintNodesByCondition` | alpha | False | 1.8 | 1.11 |
| `TaintNodesByCondition` | beta | True | 1.12 | 1.16 |
| `TaintNodesByCondition` | stable | True | 1.17 | 1.18 |
| `TaintTolerationComparisonOperators` | alpha | False | 1.35 |  |
| `TokenRequest` | alpha | False | 1.10 | 1.11 |
| `TokenRequest` | beta | True | 1.12 | 1.19 |
| `TokenRequest` | stable | True | 1.20 | 1.21 |
| `TokenRequestProjection` | alpha | False | 1.11 | 1.11 |
| `TokenRequestProjection` | beta | True | 1.12 | 1.19 |
| `TokenRequestProjection` | stable | True | 1.20 | 1.21 |
| `TokenRequestServiceAccountUIDValidation` | beta | True | 1.34 |  |
| `TopologyAwareHints` | alpha | False | 1.21 | 1.22 |
| `TopologyAwareHints` | beta | False | 1.23 | 1.23 |
| `TopologyAwareHints` | beta | True | 1.24 | 1.32 |
| `TopologyAwareHints` | stable | True | 1.33 | 1.35 |
| `TopologyAwareWorkloadScheduling` | alpha | False | 1.36 |  |
| `TopologyManager` | alpha | False | 1.16 | 1.17 |
| `TopologyManager` | beta | True | 1.18 | 1.26 |
| `TopologyManager` | stable | True | 1.27 | 1.28 |
| `TopologyManagerPolicyAlphaOptions` | alpha | False | 1.26 |  |
| `TopologyManagerPolicyBetaOptions` | beta | False | 1.26 | 1.27 |
| `TopologyManagerPolicyBetaOptions` | beta | True | 1.28 |  |
| `TopologyManagerPolicyOptions` | alpha | False | 1.26 | 1.27 |
| `TopologyManagerPolicyOptions` | beta | True | 1.28 | 1.31 |
| `TopologyManagerPolicyOptions` | stable | True | 1.32 |  |
| `TranslateStreamCloseWebsocketRequests` | alpha | False | 1.29 | 1.29 |
| `TranslateStreamCloseWebsocketRequests` | beta | True | 1.30 |  |
| `UnauthenticatedHTTP2DOSMitigation` | beta | False | 1.28 | 1.28 |
| `UnauthenticatedHTTP2DOSMitigation` | beta | True | 1.29 |  |
| `UnknownVersionInteroperabilityProxy` | alpha | False | 1.28 | 1.35 |
| `UnknownVersionInteroperabilityProxy` | beta | True | 1.36 |  |
| `UnlockWhileProcessingFIFO` | beta | True | 1.36 |  |
| `UserNamespacesHostNetworkSupport` | alpha | False | 1.35 |  |
| `UserNamespacesPodSecurityStandards` | alpha | False | 1.29 | 1.34 |
| `UserNamespacesStatelessPodsSupport` | alpha | False | 1.25 | 1.27 |
| `UserNamespacesSupport` | alpha | False | 1.28 | 1.29 |
| `UserNamespacesSupport` | beta | False | 1.30 | 1.32 |
| `UserNamespacesSupport` | beta | True | 1.33 | 1.35 |
| `UserNamespacesSupport` | stable | True | 1.36 |  |
| `ValidateProxyRedirects` | alpha | False | 1.12 | 1.13 |
| `ValidateProxyRedirects` | beta | True | 1.14 | 1.21 |
| `ValidateProxyRedirects` | deprecated | True | 1.22 | 1.24 |
| `ValidatingAdmissionPolicy` | alpha | False | 1.26 | 1.27 |
| `ValidatingAdmissionPolicy` | beta | False | 1.28 | 1.29 |
| `ValidatingAdmissionPolicy` | stable | True | 1.30 | 1.31 |
| `VolumeAttributesClass` | alpha | False | 1.29 | 1.30 |
| `VolumeAttributesClass` | beta | False | 1.31 | 1.33 |
| `VolumeAttributesClass` | stable | True | 1.34 | 1.35 |
| `VolumeAttributesClass` | stable | True | 1.36 |  |
| `VolumeBindMountOptions` | alpha | False | 1.37 |  |
| `VolumeCapacityPriority` | alpha | False | 1.21 | 1.32 |
| `VolumeLimitScaling` | alpha | False | 1.35 | 1.36 |
| `VolumeLimitScaling` | beta | True | 1.37 |  |
| `VolumePVCDataSource` | alpha | False | 1.15 | 1.15 |
| `VolumePVCDataSource` | beta | True | 1.16 | 1.17 |
| `VolumePVCDataSource` | stable | True | 1.18 | 1.21 |
| `VolumeScheduling` | alpha | False | 1.9 | 1.9 |
| `VolumeScheduling` | beta | True | 1.10 | 1.12 |
| `VolumeScheduling` | stable | True | 1.13 | 1.16 |
| `VolumeSnapshotDataSource` | alpha | False | 1.12 | 1.16 |
| `VolumeSnapshotDataSource` | beta | True | 1.17 | 1.19 |
| `VolumeSnapshotDataSource` | stable | True | 1.20 | 1.22 |
| `VolumeSubpath` | stable | True | 1.10 | 1.24 |
| `VolumeSubpathEnvExpansion` | alpha | False | 1.14 | 1.14 |
| `VolumeSubpathEnvExpansion` | beta | True | 1.15 | 1.16 |
| `VolumeSubpathEnvExpansion` | stable | True | 1.17 | 1.24 |
| `WarningHeaders` | beta | True | 1.19 | 1.21 |
| `WarningHeaders` | stable | True | 1.22 | 1.24 |
| `WatchBookmark` | alpha | False | 1.15 | 1.15 |
| `WatchBookmark` | beta | True | 1.16 | 1.16 |
| `WatchBookmark` | stable | True | 1.17 | 1.32 |
| `WatchCacheInitializationPostStartHook` | beta | False | 1.31 | 1.35 |
| `WatchCacheInitializationPostStartHook` | beta | True | 1.36 | 1.36 |
| `WatchCacheInitializationPostStartHook` | stable | True | 1.37 |  |
| `WatchFromStorageWithoutResourceVersion` | beta | False | 1.30 | 1.32 |
| `WatchFromStorageWithoutResourceVersion` | deprecated | False | 1.33 |  |
| `WatchList` | alpha | False | 1.27 | 1.31 |
| `WatchList` | beta | True | 1.32 | 1.32 |
| `WatchList` | beta | False | 1.33 | 1.33 |
| `WatchList` | beta | True | 1.34 |  |
| `WatchListClient` | beta | False | 1.30 | 1.34 |
| `WatchListClient` | beta | True | 1.35 |  |
| `WatchListCompression` | beta | True | 1.37 |  |
| `WinDSR` | alpha | False | 1.14 | 1.32 |
| `WinDSR` | beta | True | 1.33 | 1.33 |
| `WinDSR` | stable | True | 1.34 |  |
| `WinOverlay` | alpha | False | 1.14 | 1.19 |
| `WinOverlay` | beta | True | 1.20 | 1.33 |
| `WinOverlay` | stable | True | 1.34 |  |
| `WindowsCPUAndMemoryAffinity` | alpha | False | 1.32 |  |
| `WindowsEndpointSliceProxying` | alpha | False | 1.19 | 1.20 |
| `WindowsEndpointSliceProxying` | beta | True | 1.21 | 1.21 |
| `WindowsEndpointSliceProxying` | stable | True | 1.22 | 1.24 |
| `WindowsGMSA` | alpha | False | 1.14 | 1.15 |
| `WindowsGMSA` | beta | True | 1.16 | 1.17 |
| `WindowsGMSA` | stable | True | 1.18 | 1.18 |
| `WindowsGracefulNodeShutdown` | alpha | False | 1.32 | 1.33 |
| `WindowsGracefulNodeShutdown` | beta | True | 1.34 |  |
| `WindowsHostNetwork` | alpha | True | 1.26 | 1.32 |
| `WindowsHostNetwork` | deprecated | False | 1.33 |  |
| `WindowsHostProcessContainers` | alpha | False | 1.22 | 1.22 |
| `WindowsHostProcessContainers` | beta | True | 1.23 | 1.25 |
| `WindowsHostProcessContainers` | stable | True | 1.26 | 1.27 |
| `WindowsRunAsUserName` | alpha | False | 1.16 | 1.16 |
| `WindowsRunAsUserName` | beta | True | 1.17 | 1.17 |
| `WindowsRunAsUserName` | stable | True | 1.18 | 1.20 |
| `WorkloadAwarePreemption` | alpha | False | 1.36 | 1.36 |
| `WorkloadWithJob` | alpha | False | 1.36 |  |
| `ZeroLimitedNominalConcurrencyShares` | beta | False | 1.29 | 1.29 |
| `ZeroLimitedNominalConcurrencyShares` | stable | True | 1.30 | 1.31 |
| `ExtendWebSocketsToKubelet` | beta | True | 1.36 |  |

## Using a feature

### Feature stages

A feature can be in *Alpha*, *Beta* or *GA* stage.
An *Alpha* feature means:

* Disabled by default.
* Might be buggy. Enabling the feature may expose bugs.
* Support for feature may be dropped at any time without notice.
* The API may change in incompatible ways in a later software release without notice.
* Recommended for use only in short-lived testing clusters, due to increased
  risk of bugs and lack of long-term support.

A *Beta* feature means:

* Usually enabled by default. Beta API groups are
  [disabled by default](https://github.com/kubernetes/enhancements/tree/master/keps/sig-architecture/3136-beta-apis-off-by-default).
* The feature is well tested. Enabling the feature is considered safe.
* Support for the overall feature will not be dropped, though details may change.
* The schema and/or semantics of objects may change in incompatible ways in a
  subsequent beta or stable release. When this happens, we will provide instructions
  for migrating to the next version. This may require deleting, editing, and
  re-creating API objects. The editing process may require some thought.
  This may require downtime for applications that rely on the feature.
* Recommended for only non-business-critical uses because of potential for
  incompatible changes in subsequent releases. If you have multiple clusters
  that can be upgraded independently, you may be able to relax this restriction.

> **Note:**
> Please do try *Beta* features and give feedback on them!
> After they exit beta, it may not be practical for us to make more changes.

A *General Availability* (GA) feature is also referred to as a *stable* feature. It means:

* The feature is always enabled; you cannot disable it.
* The corresponding feature gate is no longer needed.
* Stable versions of features will appear in released software for many subsequent versions.

## List of feature gates {#feature-gates}

Each feature gate is designed for enabling/disabling a specific feature.

<!-- Want to edit this list? See https://k8s.io/docs/contribute/new-content/new-features/#ready-for-review-feature-gates -->

| Feature gate | Stage | Default | Since | Until |
|---|---|---|---|---|
| `APIListChunking` | alpha | False | 1.8 | 1.8 |
| `APIListChunking` | beta | True | 1.9 | 1.28 |
| `APIListChunking` | stable | True | 1.29 | 1.32 |
| `APIPriorityAndFairness` | alpha | False | 1.18 | 1.19 |
| `APIPriorityAndFairness` | beta | True | 1.20 | 1.28 |
| `APIPriorityAndFairness` | stable | True | 1.29 | 1.30 |
| `APIResponseCompression` | alpha | False | 1.7 | 1.15 |
| `APIResponseCompression` | beta | True | 1.16 |  |
| `APISelfSubjectReview` | alpha | False | 1.26 | 1.26 |
| `APISelfSubjectReview` | beta | True | 1.27 | 1.27 |
| `APISelfSubjectReview` | stable | True | 1.28 | 1.29 |
| `APIServerIdentity` | alpha | False | 1.20 | 1.25 |
| `APIServerIdentity` | beta | True | 1.26 |  |
| `APIServerTracing` | alpha | False | 1.22 | 1.26 |
| `APIServerTracing` | beta | True | 1.27 | 1.33 |
| `APIServerTracing` | stable | True | 1.34 |  |
| `APIServerWebhookAuthenticationToken` | alpha | False | 1.37 |  |
| `APIServingWithRoutine` | alpha | False | 1.30 |  |
| `Accelerators` | alpha | False | 1.6 | 1.10 |
| `Accelerators` | deprecated |  | 1.11 | 1.11 |
| `AdmissionWebhookMatchConditions` | alpha | False | 1.27 | 1.27 |
| `AdmissionWebhookMatchConditions` | beta | True | 1.28 | 1.29 |
| `AdmissionWebhookMatchConditions` | stable | True | 1.30 | 1.32 |
| `AdvancedAuditing` | alpha | False | 1.7 | 1.7 |
| `AdvancedAuditing` | beta | True | 1.8 | 1.11 |
| `AdvancedAuditing` | stable | True | 1.12 | 1.27 |
| `AffinityInAnnotations` | alpha | False | 1.6 | 1.7 |
| `AffinityInAnnotations` | deprecated |  | 1.8 | 1.8 |
| `AggregatedDiscoveryEndpoint` | alpha | False | 1.26 | 1.26 |
| `AggregatedDiscoveryEndpoint` | beta | True | 1.27 | 1.29 |
| `AggregatedDiscoveryEndpoint` | stable | True | 1.30 | 1.32 |
| `AllowDNSOnlyNodeCSR` | deprecated | False | 1.31 |  |
| `AllowExtTrafficLocalEndpoints` | beta | False | 1.4 | 1.6 |
| `AllowExtTrafficLocalEndpoints` | stable | True | 1.7 | 1.9 |
| `AllowInsecureBackendProxy` | beta | True | 1.17 | 1.20 |
| `AllowInsecureBackendProxy` | stable | True | 1.21 | 1.25 |
| `AllowInsecureKubeletCertificateSigningRequests` | deprecated | False | 1.31 |  |
| `AllowParsingUserUIDFromCertAuth` | alpha | False | 1.33 | 1.33 |
| `AllowParsingUserUIDFromCertAuth` | beta | True | 1.34 |  |
| `AllowServiceExternalIPs` | deprecated | True | 1.36 |  |
| `AllowServiceLBStatusOnNonLB` | deprecated | False | 1.29 | 1.34 |
| `AllowUnsafeMalformedObjectDeletion` | alpha | False | 1.32 | 1.36 |
| `AllowUnsafeMalformedObjectDeletion` | beta | True | 1.37 |  |
| `AnonymousAuthConfigurableEndpoints` | alpha | False | 1.31 | 1.31 |
| `AnonymousAuthConfigurableEndpoints` | beta | True | 1.32 | 1.33 |
| `AnonymousAuthConfigurableEndpoints` | stable | True | 1.34 |  |
| `AnyVolumeDataSource` | alpha | False | 1.18 | 1.23 |
| `AnyVolumeDataSource` | beta | True | 1.24 | 1.32 |
| `AnyVolumeDataSource` | stable | True | 1.33 |  |
| `AppArmor` | beta | True | 1.4 | 1.30 |
| `AppArmor` | stable | True | 1.31 | 1.32 |
| `AppArmorFields` | beta | True | 1.30 | 1.30 |
| `AppArmorFields` | stable | True | 1.31 | 1.32 |
| `AtomicFIFO` | beta | True | 1.36 |  |
| `AtomicWriteVolumeUserFields` | alpha | False | 1.37 |  |
| `AttachVolumeLimit` | alpha | False | 1.11 | 1.11 |
| `AttachVolumeLimit` | beta | True | 1.12 | 1.16 |
| `AttachVolumeLimit` | stable | True | 1.17 | 1.21 |
| `AuthorizeNodeWithSelectors` | alpha | False | 1.31 | 1.31 |
| `AuthorizeNodeWithSelectors` | beta | True | 1.32 | 1.33 |
| `AuthorizeNodeWithSelectors` | stable | True | 1.34 |  |
| `AuthorizePodWebsocketUpgradeCreatePermission` | beta | True | 1.35 |  |
| `AuthorizeWithSelectors` | alpha | False | 1.31 | 1.31 |
| `AuthorizeWithSelectors` | beta | True | 1.32 | 1.33 |
| `AuthorizeWithSelectors` | stable | True | 1.34 |  |
| `BalanceAttachedNodeVolumes` | alpha | False | 1.11 | 1.21 |
| `BalanceAttachedNodeVolumes` | deprecated | False | 1.22 | 1.22 |
| `BlockVolume` | alpha | False | 1.9 | 1.12 |
| `BlockVolume` | beta | True | 1.13 | 1.17 |
| `BlockVolume` | stable | True | 1.18 | 1.21 |
| `BoundServiceAccountTokenVolume` | alpha | False | 1.13 | 1.20 |
| `BoundServiceAccountTokenVolume` | beta | True | 1.21 | 1.21 |
| `BoundServiceAccountTokenVolume` | stable | True | 1.22 | 1.23 |
| `BtreeWatchCache` | beta | True | 1.32 | 1.32 |
| `BtreeWatchCache` | stable | True | 1.33 |  |
| `CBORServingAndStorage` | alpha | False | 1.32 |  |
| `CPUManager` | alpha | False | 1.8 | 1.9 |
| `CPUManager` | beta | True | 1.10 | 1.25 |
| `CPUManager` | stable | True | 1.26 | 1.32 |
| `CPUManagerPolicyAlphaOptions` | alpha | False | 1.23 |  |
| `CPUManagerPolicyBetaOptions` | beta | True | 1.23 |  |
| `CPUManagerPolicyOptions` | alpha | False | 1.22 | 1.22 |
| `CPUManagerPolicyOptions` | beta | True | 1.23 | 1.32 |
| `CPUManagerPolicyOptions` | stable | True | 1.33 |  |
| `CRDObservedGenerationTracking` | beta | False | 1.35 |  |
| `CRDValidationRatcheting` | alpha | False | 1.28 | 1.29 |
| `CRDValidationRatcheting` | beta | True | 1.30 | 1.32 |
| `CRDValidationRatcheting` | stable | True | 1.33 |  |
| `CRIContainerLogRotation` | alpha | False | 1.10 | 1.10 |
| `CRIContainerLogRotation` | beta | True | 1.11 | 1.20 |
| `CRIContainerLogRotation` | stable | True | 1.21 | 1.22 |
| `CRIListStreaming` | alpha | False | 1.36 |  |
| `CSIBlockVolume` | alpha | False | 1.11 | 1.13 |
| `CSIBlockVolume` | beta | True | 1.14 | 1.17 |
| `CSIBlockVolume` | stable | True | 1.18 | 1.21 |
| `CSIDriverRegistry` | alpha | False | 1.12 | 1.13 |
| `CSIDriverRegistry` | beta | True | 1.14 | 1.17 |
| `CSIDriverRegistry` | stable | True | 1.18 | 1.21 |
| `CSIInlineVolume` | alpha | False | 1.15 | 1.15 |
| `CSIInlineVolume` | beta | True | 1.16 | 1.24 |
| `CSIInlineVolume` | stable | True | 1.25 | 1.26 |
| `CSIMigration` | alpha | False | 1.14 | 1.16 |
| `CSIMigration` | beta | True | 1.17 | 1.24 |
| `CSIMigration` | stable | True | 1.25 | 1.26 |
| `CSIMigrationAWS` | alpha | False | 1.14 | 1.16 |
| `CSIMigrationAWS` | beta | False | 1.17 | 1.22 |
| `CSIMigrationAWS` | beta | True | 1.23 | 1.24 |
| `CSIMigrationAWS` | stable | True | 1.25 | 1.26 |
| `CSIMigrationAWSComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationAWSComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationAzureDisk` | alpha | False | 1.15 | 1.18 |
| `CSIMigrationAzureDisk` | beta | False | 1.19 | 1.22 |
| `CSIMigrationAzureDisk` | beta | True | 1.23 | 1.23 |
| `CSIMigrationAzureDisk` | stable | True | 1.24 | 1.26 |
| `CSIMigrationAzureDiskComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationAzureDiskComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationAzureFile` | alpha | False | 1.15 | 1.20 |
| `CSIMigrationAzureFile` | beta | False | 1.21 | 1.23 |
| `CSIMigrationAzureFile` | beta | True | 1.24 | 1.25 |
| `CSIMigrationAzureFile` | stable | True | 1.26 | 1.29 |
| `CSIMigrationAzureFileComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationAzureFileComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationGCE` | alpha | False | 1.14 | 1.16 |
| `CSIMigrationGCE` | beta | False | 1.17 | 1.22 |
| `CSIMigrationGCE` | beta | True | 1.23 | 1.24 |
| `CSIMigrationGCE` | stable | True | 1.25 | 1.27 |
| `CSIMigrationGCEComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationGCEComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationOpenStack` | alpha | False | 1.14 | 1.17 |
| `CSIMigrationOpenStack` | beta | True | 1.18 | 1.23 |
| `CSIMigrationOpenStack` | stable | True | 1.24 | 1.25 |
| `CSIMigrationOpenStackComplete` | alpha | False | 1.17 | 1.20 |
| `CSIMigrationOpenStackComplete` | deprecated |  | 1.21 | 1.21 |
| `CSIMigrationPortworx` | alpha | False | 1.23 | 1.24 |
| `CSIMigrationPortworx` | beta | False | 1.25 | 1.30 |
| `CSIMigrationPortworx` | beta | True | 1.31 | 1.32 |
| `CSIMigrationPortworx` | stable | True | 1.33 | 1.35 |
| `CSIMigrationRBD` | alpha | False | 1.23 | 1.27 |
| `CSIMigrationRBD` | deprecated | False | 1.28 | 1.30 |
| `CSIMigrationvSphere` | alpha | False | 1.18 | 1.18 |
| `CSIMigrationvSphere` | beta | False | 1.19 | 1.24 |
| `CSIMigrationvSphere` | beta | True | 1.25 | 1.25 |
| `CSIMigrationvSphere` | stable | True | 1.26 | 1.28 |
| `CSIMigrationvSphereComplete` | beta | False | 1.19 | 1.21 |
| `CSIMigrationvSphereComplete` | deprecated |  | 1.22 | 1.22 |
| `CSINodeExpandSecret` | alpha | False | 1.25 | 1.26 |
| `CSINodeExpandSecret` | beta | True | 1.27 | 1.28 |
| `CSINodeExpandSecret` | stable | True | 1.29 | 1.30 |
| `CSINodeInfo` | alpha | False | 1.12 | 1.13 |
| `CSINodeInfo` | beta | True | 1.14 | 1.16 |
| `CSINodeInfo` | stable | True | 1.17 | 1.22 |
| `CSIPersistentVolume` | alpha | False | 1.9 | 1.9 |
| `CSIPersistentVolume` | beta | True | 1.10 | 1.12 |
| `CSIPersistentVolume` | stable | True | 1.13 | 1.16 |
| `CSIServiceAccountToken` | alpha | False | 1.20 | 1.20 |
| `CSIServiceAccountToken` | beta | True | 1.21 | 1.21 |
| `CSIServiceAccountToken` | stable | True | 1.22 | 1.24 |
| `CSIServiceAccountTokenSecrets` | beta | True | 1.35 | 1.35 |
| `CSIServiceAccountTokenSecrets` | stable | True | 1.36 |  |
| `CSIStorageCapacity` | alpha | False | 1.19 | 1.20 |
| `CSIStorageCapacity` | beta | True | 1.21 | 1.23 |
| `CSIStorageCapacity` | stable | True | 1.24 | 1.27 |
| `CSIVolumeFSGroupPolicy` | alpha | False | 1.19 | 1.19 |
| `CSIVolumeFSGroupPolicy` | beta | True | 1.20 | 1.22 |
| `CSIVolumeFSGroupPolicy` | stable | True | 1.23 | 1.25 |
| `CSIVolumeHealth` | alpha | False | 1.21 |  |
| `CSRDuration` | beta | True | 1.22 | 1.23 |
| `CSRDuration` | stable | True | 1.24 | 1.25 |
| `ChangeContainerStatusOnKubeletRestart` | deprecated | False | 1.35 |  |
| `ClearingNominatedNodeNameAfterBinding` | alpha | False | 1.34 | 1.34 |
| `ClearingNominatedNodeNameAfterBinding` | beta | True | 1.35 |  |
| `CloudControllerManagerWatchBasedRoutesReconciliation` | alpha | False | 1.35 |  |
| `CloudControllerManagerWebhook` | alpha | False | 1.27 |  |
| `CloudDualStackNodeIPs` | alpha | False | 1.27 | 1.28 |
| `CloudDualStackNodeIPs` | beta | True | 1.29 | 1.29 |
| `CloudDualStackNodeIPs` | stable | True | 1.30 | 1.31 |
| `ClusterTrustBundle` | alpha | False | 1.27 | 1.32 |
| `ClusterTrustBundle` | beta | False | 1.33 | 1.36 |
| `ClusterTrustBundle` | stable | True | 1.37 |  |
| `ClusterTrustBundleProjection` | alpha | False | 1.29 | 1.32 |
| `ClusterTrustBundleProjection` | beta | False | 1.33 | 1.36 |
| `ClusterTrustBundleProjection` | stable | True | 1.37 |  |
| `ComponentFlagz` | alpha | False | 1.32 | 1.35 |
| `ComponentFlagz` | beta | True | 1.36 |  |
| `ComponentSLIs` | alpha | False | 1.26 | 1.26 |
| `ComponentSLIs` | beta | True | 1.27 | 1.31 |
| `ComponentSLIs` | stable | True | 1.32 | 1.34 |
| `ComponentStatusz` | alpha | False | 1.32 | 1.35 |
| `ComponentStatusz` | beta | True | 1.36 |  |
| `CompositePodGroup` | alpha | False | 1.37 |  |
| `ConcurrentWatchObjectDecode` | beta | False | 1.31 | 1.36 |
| `ConcurrentWatchObjectDecode` | beta | True | 1.37 |  |
| `ConfigurableFSGroupPolicy` | alpha | False | 1.18 | 1.19 |
| `ConfigurableFSGroupPolicy` | beta | True | 1.20 | 1.22 |
| `ConfigurableFSGroupPolicy` | stable | True | 1.23 | 1.25 |
| `ConsistentHTTPGetHandlers` | stable | True | 1.25 | 1.30 |
| `ConsistentListFromCache` | alpha | False | 1.28 | 1.30 |
| `ConsistentListFromCache` | beta | True | 1.31 | 1.33 |
| `ConsistentListFromCache` | stable | True | 1.34 |  |
| `ConstrainedImpersonation` | alpha | False | 1.35 | 1.35 |
| `ConstrainedImpersonation` | beta | True | 1.36 |  |
| `ContainerCheckpoint` | alpha | False | 1.25 | 1.29 |
| `ContainerCheckpoint` | beta | True | 1.30 |  |
| `ContainerRestartRules` | alpha | False | 1.34 | 1.34 |
| `ContainerRestartRules` | beta | True | 1.35 |  |
| `ContainerStopSignals` | alpha | False | 1.33 |  |
| `ContextualLogging` | alpha | False | 1.24 |  |
| `ContextualLogging` | beta | True | 1.30 |  |
| `ControllerManagerLeaderMigration` | alpha | False | 1.21 | 1.21 |
| `ControllerManagerLeaderMigration` | beta | True | 1.22 | 1.23 |
| `ControllerManagerLeaderMigration` | stable | True | 1.24 | 1.26 |
| `ControllerManagerReleaseLeaderElectionLockOnExit` | alpha | False | 1.36 |  |
| `CoordinatedLeaderElection` | alpha | False | 1.31 | 1.32 |
| `CoordinatedLeaderElection` | beta | False | 1.33 |  |
| `CronJobControllerV2` | alpha | False | 1.20 | 1.20 |
| `CronJobControllerV2` | beta | True | 1.21 | 1.21 |
| `CronJobControllerV2` | stable | True | 1.22 | 1.23 |
| `CronJobTimeZone` | alpha | False | 1.24 | 1.24 |
| `CronJobTimeZone` | beta | True | 1.25 | 1.26 |
| `CronJobTimeZone` | stable | True | 1.27 | 1.28 |
| `CronJobsScheduledAnnotation` | beta | True | 1.28 | 1.31 |
| `CronJobsScheduledAnnotation` | stable | True | 1.32 |  |
| `CrossNamespaceVolumeDataSource` | alpha | False | 1.26 |  |
| `CustomCPUCFSQuotaPeriod` | alpha | False | 1.12 |  |
| `CustomPodDNS` | alpha | False | 1.9 | 1.9 |
| `CustomPodDNS` | beta | True | 1.10 | 1.13 |
| `CustomPodDNS` | stable | True | 1.14 | 1.16 |
| `CustomResourceDefaulting` | alpha | False | 1.15 | 1.15 |
| `CustomResourceDefaulting` | beta | True | 1.16 | 1.16 |
| `CustomResourceDefaulting` | stable | True | 1.17 | 1.18 |
| `CustomResourceFieldSelectors` | alpha | False | 1.30 | 1.30 |
| `CustomResourceFieldSelectors` | beta | True | 1.31 | 1.31 |
| `CustomResourceFieldSelectors` | stable | True | 1.32 |  |
| `CustomResourcePublishOpenAPI` | alpha | False | 1.14 | 1.14 |
| `CustomResourcePublishOpenAPI` | beta | True | 1.15 | 1.15 |
| `CustomResourcePublishOpenAPI` | stable | True | 1.16 | 1.18 |
| `CustomResourceSubresources` | alpha | False | 1.10 | 1.10 |
| `CustomResourceSubresources` | beta | True | 1.11 | 1.15 |
| `CustomResourceSubresources` | stable | True | 1.16 | 1.18 |
| `CustomResourceValidation` | alpha | False | 1.8 | 1.8 |
| `CustomResourceValidation` | beta | True | 1.9 | 1.15 |
| `CustomResourceValidation` | stable | True | 1.16 | 1.18 |
| `CustomResourceValidationExpressions` | alpha | False | 1.23 | 1.24 |
| `CustomResourceValidationExpressions` | beta | True | 1.25 | 1.28 |
| `CustomResourceValidationExpressions` | stable | True | 1.29 | 1.30 |
| `CustomResourceWebhookConversion` | alpha | False | 1.13 | 1.14 |
| `CustomResourceWebhookConversion` | beta | True | 1.15 | 1.15 |
| `CustomResourceWebhookConversion` | stable | True | 1.16 | 1.18 |
| `DRAAdminAccess` | alpha | False | 1.32 | 1.33 |
| `DRAAdminAccess` | beta | True | 1.34 | 1.35 |
| `DRAAdminAccess` | stable | True | 1.36 |  |
| `DRAConsumableCapacity` | alpha | False | 1.34 | 1.35 |
| `DRAConsumableCapacity` | beta | True | 1.36 |  |
| `DRAControlPlaneController` | alpha | False | 1.26 | 1.31 |
| `DRADerivedAttributes` | alpha | False | 1.37 |  |
| `DRADeviceBindingConditions` | alpha | False | 1.34 | 1.35 |
| `DRADeviceBindingConditions` | beta | True | 1.36 |  |
| `DRADeviceCompatibilityGroups` | alpha | False | 1.37 |  |
| `DRADeviceTaintRules` | alpha | False | 1.35 | 1.35 |
| `DRADeviceTaintRules` | beta | False | 1.36 | 1.37 |
| `DRADeviceTaintRules` | stable | True | 1.37 |  |
| `DRADeviceTaints` | alpha | False | 1.33 | 1.35 |
| `DRADeviceTaints` | beta | True | 1.36 | 1.37 |
| `DRADeviceTaints` | stable | True | 1.37 |  |
| `DRAExtendedResource` | alpha | False | 1.34 | 1.35 |
| `DRAExtendedResource` | beta | True | 1.36 | 1.36 |
| `DRAExtendedResource` | stable | True | 1.37 |  |
| `DRAListTypeAttributes` | alpha | False | 1.36 |  |
| `DRANodeAllocatableResources` | alpha | False | 1.36 |  |
| `DRAOptionalNodeOperations` | alpha | False | 1.37 |  |
| `DRAPartitionableDevices` | alpha | False | 1.33 | 1.35 |
| `DRAPartitionableDevices` | beta | True | 1.36 |  |
| `DRAPartitionableDevicesType` | alpha | False | 1.37 |  |
| `DRAPrioritizedList` | alpha | False | 1.33 | 1.33 |
| `DRAPrioritizedList` | beta | True | 1.34 | 1.35 |
| `DRAPrioritizedList` | stable | True | 1.36 |  |
| `DRAResourceClaimDeviceStatus` | alpha | False | 1.32 | 1.32 |
| `DRAResourceClaimDeviceStatus` | beta | True | 1.33 | 1.36 |
| `DRAResourceClaimDeviceStatus` | stable | True | 1.37 |  |
| `DRAResourceClaimGranularStatusAuthorization` | beta | True | 1.36 |  |
| `DRAResourcePoolStatus` | alpha | False | 1.36 |  |
| `DRASchedulerFilterTimeout` | alpha | False | 1.34 |  |
| `DRAWorkloadResourceClaims` | alpha | False | 1.36 |  |
| `DRAWorkloadResourceClaims` | beta | False | 1.37 |  |
| `DaemonSetUpdateSurge` | alpha | False | 1.21 | 1.21 |
| `DaemonSetUpdateSurge` | beta | True | 1.22 | 1.24 |
| `DaemonSetUpdateSurge` | stable | True | 1.25 | 1.26 |
| `DeclarativeValidation` | beta | True | 1.33 | 1.35 |
| `DeclarativeValidation` | stable | True | 1.36 |  |
| `DeclarativeValidationBeta` | beta | True | 1.36 |  |
| `DeclarativeValidationTakeover` | beta | False | 1.33 | 1.35 |
| `DeclarativeValidationTakeover` | deprecated | False | 1.36 | 1.36 |
| `DeclarativeValidationTakeover` | deprecated | False | 1.37 |  |
| `DefaultHostNetworkHostPortsInPodTemplates` | deprecated | False | 1.28 | 1.30 |
| `DefaultPodSysctls` | alpha | False | 1.37 |  |
| `DefaultPodTopologySpread` | alpha | False | 1.19 | 1.19 |
| `DefaultPodTopologySpread` | beta | True | 1.20 | 1.23 |
| `DefaultPodTopologySpread` | stable | True | 1.24 | 1.25 |
| `DelegateFSGroupToCSIDriver` | alpha | False | 1.22 | 1.22 |
| `DelegateFSGroupToCSIDriver` | beta | True | 1.23 | 1.25 |
| `DelegateFSGroupToCSIDriver` | stable | True | 1.26 | 1.27 |
| `DeploymentReplicaSetTerminatingReplicas` | alpha | False | 1.33 | 1.34 |
| `DeploymentReplicaSetTerminatingReplicas` | beta | True | 1.35 |  |
| `DetectCacheInconsistency` | beta | True | 1.34 |  |
| `DevicePluginCDIDevices` | alpha | False | 1.28 | 1.28 |
| `DevicePluginCDIDevices` | beta | True | 1.29 | 1.30 |
| `DevicePluginCDIDevices` | stable | True | 1.31 | 1.33 |
| `DevicePlugins` | alpha | False | 1.8 | 1.9 |
| `DevicePlugins` | beta | True | 1.10 | 1.25 |
| `DevicePlugins` | stable | True | 1.26 | 1.27 |
| `DisableAcceleratorUsageMetrics` | alpha | False | 1.19 | 1.19 |
| `DisableAcceleratorUsageMetrics` | beta | True | 1.20 | 1.24 |
| `DisableAcceleratorUsageMetrics` | stable | True | 1.25 | 1.27 |
| `DisableAllocatorDualWrite` | alpha | False | 1.31 | 1.32 |
| `DisableAllocatorDualWrite` | beta | False | 1.33 | 1.33 |
| `DisableAllocatorDualWrite` | stable | True | 1.34 |  |
| `DisableCPUQuotaWithExclusiveCPUs` | beta | True | 1.33 |  |
| `DisableCloudProviders` | alpha | False | 1.22 | 1.28 |
| `DisableCloudProviders` | beta | True | 1.29 | 1.30 |
| `DisableCloudProviders` | stable | True | 1.31 | 1.32 |
| `DisableKubeletCloudCredentialProviders` | alpha | False | 1.23 | 1.28 |
| `DisableKubeletCloudCredentialProviders` | beta | True | 1.29 | 1.30 |
| `DisableKubeletCloudCredentialProviders` | stable | True | 1.31 | 1.32 |
| `DisableNodeKubeProxyVersion` | alpha | False | 1.29 | 1.30 |
| `DisableNodeKubeProxyVersion` | beta | True | 1.31.0 | 1.31.0 |
| `DisableNodeKubeProxyVersion` | deprecated | False | 1.31.1 |  |
| `DisableNodeKubeProxyVersion` | deprecated | False | 1.32 | 1.32 |
| `DisableNodeKubeProxyVersion` | deprecated | True | 1.33 | 1.35 |
| `DisableNodeKubeProxyVersion` | deprecated | True | 1.36 |  |
| `DownwardAPIHugePages` | alpha | False | 1.20 | 1.20 |
| `DownwardAPIHugePages` | beta | False | 1.21 | 1.21 |
| `DownwardAPIHugePages` | beta | True | 1.22 | 1.26 |
| `DownwardAPIHugePages` | stable | True | 1.27 | 1.28 |
| `DryRun` | alpha | False | 1.12 | 1.12 |
| `DryRun` | beta | True | 1.13 | 1.18 |
| `DryRun` | stable | True | 1.19 | 1.27 |
| `DynamicAuditing` | alpha | False | 1.13 | 1.18 |
| `DynamicAuditing` | deprecated |  | 1.19 | 1.19 |
| `DynamicKubeletConfig` | alpha | False | 1.4 | 1.10 |
| `DynamicKubeletConfig` | beta | True | 1.11 | 1.21 |
| `DynamicKubeletConfig` | deprecated | False | 1.22 | 1.25 |
| `DynamicProvisioningScheduling` | alpha | False | 1.11 | 1.11 |
| `DynamicProvisioningScheduling` | deprecated |  | 1.12 |  |
| `DynamicResourceAllocation` | alpha | False | 1.30 | 1.31 |
| `DynamicResourceAllocation` | beta | False | 1.32 | 1.33 |
| `DynamicResourceAllocation` | stable | True | 1.34 | 1.34 |
| `DynamicResourceAllocation` | stable | True | 1.35 |  |
| `DynamicVolumeProvisioning` | alpha | True | 1.3 | 1.7 |
| `DynamicVolumeProvisioning` | stable | True | 1.8 | 1.12 |
| `EfficientWatchResumption` | alpha | False | 1.20 | 1.20 |
| `EfficientWatchResumption` | beta | True | 1.21 | 1.23 |
| `EfficientWatchResumption` | stable | True | 1.24 | 1.32 |
| `ElasticIndexedJob` | beta | True | 1.27 | 1.30 |
| `ElasticIndexedJob` | stable | True | 1.31 |  |
| `EmptyDirVolumeMode` | alpha | False | 1.37 |  |
| `EnableAggregatedDiscoveryTimeout` | deprecated | True | 1.16 | 1.17 |
| `EnableEquivalenceClassCache` | alpha | False | 1.8 | 1.12 |
| `EnableEquivalenceClassCache` | deprecated |  | 1.13 | 1.23 |
| `EndpointSlice` | alpha | False | 1.16 | 1.16 |
| `EndpointSlice` | beta | False | 1.17 | 1.17 |
| `EndpointSlice` | beta | True | 1.18 | 1.20 |
| `EndpointSlice` | stable | True | 1.21 | 1.24 |
| `EndpointSliceNodeName` | alpha | False | 1.20 | 1.20 |
| `EndpointSliceNodeName` | stable | True | 1.21 | 1.24 |
| `EndpointSliceProxying` | alpha | False | 1.18 | 1.18 |
| `EndpointSliceProxying` | beta | True | 1.19 | 1.21 |
| `EndpointSliceProxying` | stable | True | 1.22 | 1.24 |
| `EndpointSliceTerminatingCondition` | alpha | False | 1.20 | 1.21 |
| `EndpointSliceTerminatingCondition` | beta | True | 1.22 | 1.25 |
| `EndpointSliceTerminatingCondition` | stable | True | 1.26 | 1.27 |
| `EnvFiles` | alpha | False | 1.34 | 1.34 |
| `EnvFiles` | beta | True | 1.35 |  |
| `EphemeralContainers` | alpha | False | 1.16 | 1.22 |
| `EphemeralContainers` | beta | True | 1.23 | 1.24 |
| `EphemeralContainers` | stable | True | 1.25 | 1.26 |
| `EtcdRangeStream` | beta | True | 1.37 |  |
| `EvenPodsSpread` | alpha | False | 1.16 | 1.17 |
| `EvenPodsSpread` | beta | True | 1.18 | 1.18 |
| `EvenPodsSpread` | stable | True | 1.19 | 1.21 |
| `EventedPLEG` | alpha | False | 1.26 |  |
| `ExcludeAdmissionWebhookVirtualResources` | beta | True | 1.37 |  |
| `ExecProbeTimeout` | stable | True | 1.20 |  |
| `ExpandCSIVolumes` | alpha | False | 1.14 | 1.15 |
| `ExpandCSIVolumes` | beta | True | 1.16 | 1.23 |
| `ExpandCSIVolumes` | stable | True | 1.24 | 1.26 |
| `ExpandInUsePersistentVolumes` | alpha | False | 1.11 | 1.14 |
| `ExpandInUsePersistentVolumes` | beta | True | 1.15 | 1.23 |
| `ExpandInUsePersistentVolumes` | stable | True | 1.24 | 1.26 |
| `ExpandPersistentVolumes` | alpha | False | 1.8 | 1.10 |
| `ExpandPersistentVolumes` | beta | True | 1.11 | 1.23 |
| `ExpandPersistentVolumes` | stable | True | 1.24 | 1.26 |
| `ExpandedDNSConfig` | alpha | False | 1.22 | 1.25 |
| `ExpandedDNSConfig` | beta | True | 1.26 | 1.27 |
| `ExpandedDNSConfig` | stable | True | 1.28 | 1.29 |
| `ExperimentalCriticalPodAnnotation` | alpha | False | 1.5 | 1.12 |
| `ExperimentalCriticalPodAnnotation` | deprecated | False | 1.13 | 1.16 |
| `ExperimentalHostUserNamespaceDefaulting` | beta | False | 1.5 | 1.27 |
| `ExperimentalHostUserNamespaceDefaulting` | deprecated | False | 1.28 | 1.29 |
| `ExternalPolicyForExternalIP` | stable | True | 1.18 | 1.22 |
| `ExternalServiceAccountTokenSigner` | alpha | False | 1.32 | 1.33 |
| `ExternalServiceAccountTokenSigner` | beta | True | 1.34 | 1.35 |
| `ExternalServiceAccountTokenSigner` | stable | True | 1.36 |  |
| `GCERegionalPersistentDisk` | beta | True | 1.10 | 1.12 |
| `GCERegionalPersistentDisk` | stable | True | 1.13 | 1.16 |
| `GRPCContainerProbe` | alpha | False | 1.23 | 1.23 |
| `GRPCContainerProbe` | beta | True | 1.24 | 1.26 |
| `GRPCContainerProbe` | stable | True | 1.27 | 1.28 |
| `GRPCContainerProbeTLS` | alpha | False | 1.37 |  |
| `GangScheduling` | alpha | False | 1.35 | 1.36 |
| `GenericEphemeralVolume` | alpha | False | 1.19 | 1.20 |
| `GenericEphemeralVolume` | beta | True | 1.21 | 1.22 |
| `GenericEphemeralVolume` | stable | True | 1.23 | 1.24 |
| `GenericWorkload` | alpha | False | 1.35 | 1.36 |
| `GenericWorkload` | beta | False | 1.37 |  |
| `GitRepoVolumeDriver` | deprecated | False | 1.33 |  |
| `GracefulNodeShutdown` | alpha | False | 1.20 | 1.20 |
| `GracefulNodeShutdown` | beta | True | 1.21 |  |
| `GracefulNodeShutdownBasedOnPodPriority` | alpha | False | 1.23 | 1.23 |
| `GracefulNodeShutdownBasedOnPodPriority` | beta | True | 1.24 |  |
| `H2CContainerProbe` | alpha | False | 1.37 |  |
| `HPAConfigurableTolerance` | alpha | False | 1.33 | 1.34 |
| `HPAConfigurableTolerance` | beta | False | 1.35 | 1.36 |
| `HPAConfigurableTolerance` | stable | True | 1.37 |  |
| `HPAContainerMetrics` | alpha | False | 1.20 | 1.26 |
| `HPAContainerMetrics` | beta | True | 1.27 | 1.29 |
| `HPAContainerMetrics` | stable | True | 1.30 | 1.31 |
| `HPAScaleToZero` | alpha | False | 1.16 | 1.36 |
| `HPAScaleToZero` | beta | True | 1.37 |  |
| `HonorPVReclaimPolicy` | alpha | False | 1.23 | 1.30 |
| `HonorPVReclaimPolicy` | beta | True | 1.31 | 1.32 |
| `HonorPVReclaimPolicy` | stable | True | 1.33 | 1.35 |
| `HostnameOverride` | alpha | False | 1.34 | 1.34 |
| `HostnameOverride` | beta | True | 1.35 | 1.36 |
| `HostnameOverride` | stable | True | 1.37 |  |
| `HugePageStorageMediumSize` | alpha | False | 1.18 | 1.18 |
| `HugePageStorageMediumSize` | beta | True | 1.19 | 1.21 |
| `HugePageStorageMediumSize` | stable | True | 1.22 | 1.24 |
| `HugePages` | alpha | False | 1.8 | 1.9 |
| `HugePages` | beta | True | 1.10 | 1.13 |
| `HugePages` | stable | True | 1.14 | 1.16 |
| `HugepageAwareEviction` | beta | True | 1.37 |  |
| `HyperVContainer` | alpha | False | 1.10 | 1.19 |
| `HyperVContainer` | deprecated | False | 1.20 | 1.20 |
| `IPTablesOwnershipCleanup` | alpha | False | 1.25 | 1.26 |
| `IPTablesOwnershipCleanup` | beta | True | 1.27 | 1.27 |
| `IPTablesOwnershipCleanup` | stable | True | 1.28 | 1.29 |
| `IPv6DualStack` | alpha | False | 1.15 | 1.20 |
| `IPv6DualStack` | beta | True | 1.21 | 1.22 |
| `IPv6DualStack` | stable | True | 1.23 | 1.24 |
| `IdentifyPodOS` | alpha | False | 1.23 | 1.23 |
| `IdentifyPodOS` | beta | True | 1.24 | 1.24 |
| `IdentifyPodOS` | stable | True | 1.25 | 1.26 |
| `ImageMaximumGCAge` | alpha | False | 1.29 | 1.29 |
| `ImageMaximumGCAge` | beta | True | 1.30 | 1.34 |
| `ImageMaximumGCAge` | stable | True | 1.35 |  |
| `ImageVolume` | alpha | False | 1.31 | 1.32 |
| `ImageVolume` | beta | False | 1.33 | 1.34 |
| `ImageVolume` | beta | True | 1.35 | 1.35 |
| `ImageVolume` | stable | True | 1.36 |  |
| `ImageVolumeWithDigest` | alpha | False | 1.35 |  |
| `ImmutableEphemeralVolumes` | alpha | False | 1.18 | 1.18 |
| `ImmutableEphemeralVolumes` | beta | True | 1.19 | 1.20 |
| `ImmutableEphemeralVolumes` | stable | True | 1.21 | 1.24 |
| `InOrderInformers` | alpha | True | 1.33 | 1.33 |
| `InOrderInformers` | beta | True | 1.34 |  |
| `InPlacePodLevelResourcesVerticalScaling` | alpha | False | 1.35 | 1.35 |
| `InPlacePodLevelResourcesVerticalScaling` | beta | True | 1.36 |  |
| `InPlacePodVerticalScaling` | alpha | False | 1.27 | 1.32 |
| `InPlacePodVerticalScaling` | beta | True | 1.33 | 1.34 |
| `InPlacePodVerticalScaling` | stable | True | 1.35 |  |
| `InPlacePodVerticalScalingAllocatedStatus` | alpha | False | 1.32 | 1.32 |
| `InPlacePodVerticalScalingAllocatedStatus` | deprecated | False | 1.33 |  |
| `InPlacePodVerticalScalingExclusiveCPUs` | alpha | False | 1.32 |  |
| `InPlacePodVerticalScalingExclusiveMemory` | alpha | False | 1.34 |  |
| `InPlacePodVerticalScalingInitContainers` | beta | True | 1.36 | 1.36 |
| `InPlacePodVerticalScalingInitContainers` | stable | True | 1.37 |  |
| `InPlacePodVerticalScalingMemoryBackedVolumes` | alpha | False | 1.37 |  |
| `InPlacePodVerticalScalingSchedulerPreemption` | alpha | False | 1.37 |  |
| `InTreePluginAWSUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginAzureDiskUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginAzureFileUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginGCEUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginOpenStackUnregister` | alpha | False | 1.21 | 1.30 |
| `InTreePluginPortworxUnregister` | alpha | False | 1.23 | 1.35 |
| `InTreePluginRBDUnregister` | alpha | False | 1.23 | 1.27 |
| `InTreePluginRBDUnregister` | deprecated | False | 1.28 | 1.30 |
| `InTreePluginvSphereUnregister` | alpha | False | 1.21 | 1.30 |
| `IndexedJob` | alpha | False | 1.21 | 1.21 |
| `IndexedJob` | beta | True | 1.22 | 1.23 |
| `IndexedJob` | stable | True | 1.24 | 1.25 |
| `InformerResourceVersion` | alpha | False | 1.30 | 1.34 |
| `InformerResourceVersion` | stable | True | 1.35 |  |
| `IngressClassNamespacedParams` | alpha | False | 1.21 | 1.21 |
| `IngressClassNamespacedParams` | beta | True | 1.22 | 1.22 |
| `IngressClassNamespacedParams` | stable | True | 1.23 | 1.24 |
| `Initializers` | alpha | False | 1.7 | 1.13 |
| `Initializers` | deprecated |  | 1.14 | 1.14 |
| `JobBackoffLimitPerIndex` | alpha | False | 1.28 | 1.28 |
| `JobBackoffLimitPerIndex` | beta | True | 1.29 | 1.32 |
| `JobBackoffLimitPerIndex` | stable | True | 1.33 |  |
| `JobManagedBy` | alpha | False | 1.30 | 1.31 |
| `JobManagedBy` | beta | True | 1.32 | 1.34 |
| `JobManagedBy` | stable | True | 1.35 |  |
| `JobMutableNodeSchedulingDirectives` | beta | True | 1.23 | 1.26 |
| `JobMutableNodeSchedulingDirectives` | stable | True | 1.27 | 1.28 |
| `JobPodFailurePolicy` | alpha | False | 1.25 | 1.25 |
| `JobPodFailurePolicy` | beta | True | 1.26 | 1.30 |
| `JobPodFailurePolicy` | stable | True | 1.31 | 1.32 |
| `JobPodReplacementPolicy` | alpha | False | 1.28 | 1.28 |
| `JobPodReplacementPolicy` | beta | True | 1.29 | 1.33 |
| `JobPodReplacementPolicy` | stable | True | 1.34 |  |
| `JobReadyPods` | alpha | False | 1.23 | 1.23 |
| `JobReadyPods` | beta | True | 1.24 | 1.28 |
| `JobReadyPods` | stable | True | 1.29 | 1.30 |
| `JobSuccessPolicy` | alpha | False | 1.30 | 1.30 |
| `JobSuccessPolicy` | beta | True | 1.31 | 1.32 |
| `JobSuccessPolicy` | stable | True | 1.33 |  |
| `JobTrackingWithFinalizers` | alpha | False | 1.22 | 1.22 |
| `JobTrackingWithFinalizers` | beta | False | 1.23 | 1.24 |
| `JobTrackingWithFinalizers` | beta | True | 1.25 | 1.25 |
| `JobTrackingWithFinalizers` | stable | True | 1.26 | 1.28 |
| `KMSv1` | deprecated | True | 1.28 | 1.28 |
| `KMSv1` | deprecated | False | 1.29 |  |
| `KMSv2` | alpha | False | 1.25 | 1.26 |
| `KMSv2` | beta | True | 1.27 | 1.28 |
| `KMSv2` | stable | True | 1.29 | 1.31 |
| `KMSv2KDF` | beta | False | 1.28 | 1.28 |
| `KMSv2KDF` | stable | True | 1.29 | 1.31 |
| `KubeProxyDrainingTerminatingNodes` | alpha | False | 1.28 | 1.30 |
| `KubeProxyDrainingTerminatingNodes` | beta | True | 1.30 | 1.30 |
| `KubeProxyDrainingTerminatingNodes` | stable | True | 1.31 | 1.32 |
| `KubeProxyIPVS` | deprecated | True | 1.37 |  |
| `KubeProxyNFTablesLocalhostNodePorts` | alpha | False | 1.37 |  |
| `KubeletCgroupDriverFromCRI` | alpha | False | 1.28 | 1.30 |
| `KubeletCgroupDriverFromCRI` | beta | True | 1.31 | 1.33 |
| `KubeletCgroupDriverFromCRI` | stable | True | 1.34 |  |
| `KubeletConfigFile` | alpha | False | 1.8 | 1.9 |
| `KubeletConfigFile` | deprecated |  | 1.10 | 1.10 |
| `KubeletCrashLoopBackOffMax` | alpha | False | 1.32 | 1.34 |
| `KubeletCrashLoopBackOffMax` | beta | True | 1.35 |  |
| `KubeletCredentialProviders` | alpha | False | 1.20 | 1.23 |
| `KubeletCredentialProviders` | beta | True | 1.24 | 1.25 |
| `KubeletCredentialProviders` | stable | True | 1.26 | 1.28 |
| `KubeletEnsureSecretPulledImages` | alpha | False | 1.33 | 1.34 |
| `KubeletEnsureSecretPulledImages` | beta | True | 1.35 |  |
| `KubeletFineGrainedAuthz` | alpha | False | 1.32 | 1.32 |
| `KubeletFineGrainedAuthz` | beta | True | 1.33 | 1.35 |
| `KubeletFineGrainedAuthz` | stable | True | 1.36 |  |
| `KubeletInUserNamespace` | alpha | False | 1.22 | 1.36 |
| `KubeletInUserNamespace` | beta | True | 1.37 |  |
| `KubeletPSI` | alpha | False | 1.33 | 1.33 |
| `KubeletPSI` | beta | True | 1.34 | 1.35 |
| `KubeletPSI` | stable | True | 1.36 |  |
| `KubeletPluginsWatcher` | alpha | False | 1.11 | 1.11 |
| `KubeletPluginsWatcher` | beta | True | 1.12 | 1.12 |
| `KubeletPluginsWatcher` | stable | True | 1.13 | 1.16 |
| `KubeletPodResources` | alpha | False | 1.13 | 1.14 |
| `KubeletPodResources` | beta | True | 1.15 | 1.27 |
| `KubeletPodResources` | stable | True | 1.28 | 1.29 |
| `KubeletPodResourcesDynamicResources` | alpha | False | 1.27 | 1.33 |
| `KubeletPodResourcesDynamicResources` | beta | True | 1.34 | 1.35 |
| `KubeletPodResourcesDynamicResources` | stable | True | 1.36 |  |
| `KubeletPodResourcesGet` | alpha | False | 1.27 | 1.33 |
| `KubeletPodResourcesGet` | beta | True | 1.34 | 1.35 |
| `KubeletPodResourcesGet` | stable | True | 1.36 |  |
| `KubeletPodResourcesGetAllocatable` | alpha | False | 1.21 | 1.22 |
| `KubeletPodResourcesGetAllocatable` | beta | True | 1.23 | 1.27 |
| `KubeletPodResourcesGetAllocatable` | stable | True | 1.28 | 1.29 |
| `KubeletSeparateDiskGC` | alpha | False | 1.29 | 1.30 |
| `KubeletSeparateDiskGC` | beta | True | 1.31 |  |
| `KubeletServiceAccountTokenForCredentialProviders` | alpha | False | 1.33 | 1.33 |
| `KubeletServiceAccountTokenForCredentialProviders` | beta | True | 1.34 |  |
| `KubeletTracing` | alpha | False | 1.25 | 1.26 |
| `KubeletTracing` | beta | True | 1.27 | 1.33 |
| `KubeletTracing` | stable | True | 1.34 |  |
| `LegacyNodeRoleBehavior` | alpha | False | 1.16 | 1.18 |
| `LegacyNodeRoleBehavior` | beta | True | 1.19 | 1.20 |
| `LegacyNodeRoleBehavior` | stable | False | 1.21 | 1.22 |
| `LegacyServiceAccountTokenCleanUp` | alpha | False | 1.28 | 1.28 |
| `LegacyServiceAccountTokenCleanUp` | beta | True | 1.29 | 1.29 |
| `LegacyServiceAccountTokenCleanUp` | stable | True | 1.30 | 1.31 |
| `LegacyServiceAccountTokenNoAutoGeneration` | beta | True | 1.24 | 1.25 |
| `LegacyServiceAccountTokenNoAutoGeneration` | stable | True | 1.26 | 1.28 |
| `LegacyServiceAccountTokenTracking` | alpha | False | 1.26 | 1.26 |
| `LegacyServiceAccountTokenTracking` | beta | True | 1.27 | 1.27 |
| `LegacyServiceAccountTokenTracking` | stable | True | 1.28 | 1.29 |
| `ListFromCacheSnapshot` | alpha | False | 1.33 | 1.33 |
| `ListFromCacheSnapshot` | beta | True | 1.34 |  |
| `LoadBalancerIPMode` | alpha | False | 1.29 | 1.30 |
| `LoadBalancerIPMode` | beta | True | 1.30 | 1.31 |
| `LoadBalancerIPMode` | stable | True | 1.32 | 1.34 |
| `LocalStorageCapacityIsolation` | alpha | False | 1.7 | 1.9 |
| `LocalStorageCapacityIsolation` | beta | True | 1.10 | 1.24 |
| `LocalStorageCapacityIsolation` | stable | True | 1.25 | 1.26 |
| `LocalStorageCapacityIsolationFSQuotaMonitoring` | alpha | False | 1.15 | 1.30 |
| `LocalStorageCapacityIsolationFSQuotaMonitoring` | beta | False | 1.31 |  |
| `LogarithmicScaleDown` | alpha | False | 1.21 | 1.21 |
| `LogarithmicScaleDown` | beta | True | 1.22 | 1.30 |
| `LogarithmicScaleDown` | stable | True | 1.31 |  |
| `LoggingAlphaOptions` | alpha | False | 1.24 |  |
| `LoggingBetaOptions` | beta | True | 1.24 |  |
| `ManifestBasedAdmissionControlConfig` | alpha | False | 1.36 | 1.36 |
| `ManifestBasedAdmissionControlConfig` | beta | True | 1.37 |  |
| `MatchLabelKeysInPodAffinity` | alpha | False | 1.29 | 1.30 |
| `MatchLabelKeysInPodAffinity` | beta | True | 1.31 | 1.32 |
| `MatchLabelKeysInPodAffinity` | stable | True | 1.33 |  |
| `MatchLabelKeysInPodTopologySpread` | alpha | False | 1.25 | 1.26 |
| `MatchLabelKeysInPodTopologySpread` | beta | True | 1.27 |  |
| `MatchLabelKeysInPodTopologySpreadSelectorMerge` | beta | True | 1.34 |  |
| `MaxUnavailableStatefulSet` | alpha | False | 1.24 | 1.34 |
| `MaxUnavailableStatefulSet` | beta | True | 1.35.0 | 1.35.3 |
| `MaxUnavailableStatefulSet` | beta | False | 1.35.4 | 1.36 |
| `MaxUnavailableStatefulSet` | beta | True | 1.37 |  |
| `MemoryManager` | alpha | False | 1.21 | 1.21 |
| `MemoryManager` | beta | True | 1.22 | 1.31 |
| `MemoryManager` | stable | True | 1.32 |  |
| `MemoryQoS` | alpha | False | 1.22 | 1.36 |
| `MemoryQoS` | beta | True | 1.37 |  |
| `MinDomainsInPodTopologySpread` | alpha | False | 1.24 | 1.24 |
| `MinDomainsInPodTopologySpread` | beta | False | 1.25 | 1.26 |
| `MinDomainsInPodTopologySpread` | beta | True | 1.27 | 1.29 |
| `MinDomainsInPodTopologySpread` | stable | True | 1.30 | 1.31 |
| `MinimizeIPTablesRestore` | alpha | False | 1.26 | 1.26 |
| `MinimizeIPTablesRestore` | beta | True | 1.27 | 1.27 |
| `MinimizeIPTablesRestore` | stable | True | 1.28 | 1.29 |
| `MixedProtocolLBService` | alpha | False | 1.20 | 1.23 |
| `MixedProtocolLBService` | beta | True | 1.24 | 1.25 |
| `MixedProtocolLBService` | stable | True | 1.26 | 1.27 |
| `MountContainers` | alpha | False | 1.9 | 1.16 |
| `MountContainers` | deprecated | False | 1.17 | 1.17 |
| `MountPropagation` | alpha | False | 1.8 | 1.9 |
| `MountPropagation` | beta | True | 1.10 | 1.11 |
| `MountPropagation` | stable | True | 1.12 | 1.14 |
| `MultiCIDRRangeAllocator` | alpha | False | 1.25 | 1.28 |
| `MultiCIDRServiceAllocator` | alpha | False | 1.27 | 1.30 |
| `MultiCIDRServiceAllocator` | beta | False | 1.31 | 1.32 |
| `MultiCIDRServiceAllocator` | stable | True | 1.33 |  |
| `MutableCSINodeAllocatableCount` | alpha | False | 1.33 | 1.33 |
| `MutableCSINodeAllocatableCount` | beta | False | 1.34 | 1.34 |
| `MutableCSINodeAllocatableCount` | beta | True | 1.35 | 1.35 |
| `MutableCSINodeAllocatableCount` | stable | True | 1.36 |  |
| `MutablePVNodeAffinity` | alpha | False | 1.35 |  |
| `MutablePodResourcesForSuspendedJobs` | alpha | False | 1.35 | 1.35 |
| `MutablePodResourcesForSuspendedJobs` | beta | True | 1.36 |  |
| `MutableSchedulingDirectivesForSuspendedJobs` | alpha | False | 1.35 | 1.35 |
| `MutableSchedulingDirectivesForSuspendedJobs` | beta | True | 1.36 |  |
| `MutatingAdmissionPolicy` | alpha | False | 1.30 | 1.33 |
| `MutatingAdmissionPolicy` | beta | False | 1.34 | 1.35 |
| `MutatingAdmissionPolicy` | stable | True | 1.36 |  |
| `NFTablesProxyMode` | alpha | False | 1.29 | 1.30 |
| `NFTablesProxyMode` | beta | True | 1.31 | 1.32 |
| `NFTablesProxyMode` | stable | True | 1.33 |  |
| `NamespaceDefaultLabelName` | beta | True | 1.21 | 1.21 |
| `NamespaceDefaultLabelName` | stable | True | 1.22 | 1.23 |
| `NativeHistograms` | alpha | False | 1.36 | 1.36 |
| `NativeHistograms` | beta | True | 1.37 |  |
| `NetworkPolicyEndPort` | alpha | False | 1.21 | 1.21 |
| `NetworkPolicyEndPort` | beta | True | 1.22 | 1.24 |
| `NetworkPolicyEndPort` | stable | True | 1.25 | 1.26 |
| `NetworkPolicyStatus` | alpha | False | 1.24 | 1.27 |
| `NewVolumeManagerReconstruction` | alpha | False | 1.25 | 1.26 |
| `NewVolumeManagerReconstruction` | beta | True | 1.27 | 1.29 |
| `NewVolumeManagerReconstruction` | stable | True | 1.30 | 1.31 |
| `NodeDeclaredFeatures` | alpha | False | 1.35 | 1.35 |
| `NodeDeclaredFeatures` | beta | True | 1.36 | 1.36 |
| `NodeDeclaredFeatures` | stable | True | 1.37 |  |
| `NodeDisruptionExclusion` | alpha | False | 1.16 | 1.18 |
| `NodeDisruptionExclusion` | beta | True | 1.19 | 1.20 |
| `NodeDisruptionExclusion` | stable | True | 1.21 | 1.22 |
| `NodeInclusionPolicyInPodTopologySpread` | alpha | False | 1.25 | 1.25 |
| `NodeInclusionPolicyInPodTopologySpread` | beta | True | 1.26 | 1.32 |
| `NodeInclusionPolicyInPodTopologySpread` | stable | True | 1.33 |  |
| `NodeLease` | alpha | False | 1.12 | 1.13 |
| `NodeLease` | beta | True | 1.14 | 1.16 |
| `NodeLease` | stable | True | 1.17 | 1.23 |
| `NodeLifecycleConditions` | alpha | False | 1.37 |  |
| `NodeLogQuery` | alpha | False | 1.27 | 1.29 |
| `NodeLogQuery` | beta | False | 1.30 | 1.35 |
| `NodeLogQuery` | stable | True | 1.36 |  |
| `NodeOutOfServiceVolumeDetach` | alpha | False | 1.24 | 1.25 |
| `NodeOutOfServiceVolumeDetach` | beta | True | 1.26 | 1.27 |
| `NodeOutOfServiceVolumeDetach` | stable | True | 1.28 | 1.31 |
| `NodeSwap` | alpha | False | 1.22 | 1.27 |
| `NodeSwap` | beta | False | 1.28 | 1.29 |
| `NodeSwap` | beta | True | 1.30 | 1.33 |
| `NodeSwap` | stable | True | 1.34 |  |
| `NominatedNodeNameForExpectation` | alpha | False | 1.34 | 1.34 |
| `NominatedNodeNameForExpectation` | beta | True | 1.35 |  |
| `NonPreemptingPriority` | alpha | False | 1.15 | 1.18 |
| `NonPreemptingPriority` | beta | True | 1.19 | 1.23 |
| `NonPreemptingPriority` | stable | True | 1.24 | 1.25 |
| `OpenAPIEnums` | alpha | False | 1.23 | 1.23 |
| `OpenAPIEnums` | beta | True | 1.24 |  |
| `OpenAPIV3` | alpha | False | 1.23 | 1.23 |
| `OpenAPIV3` | beta | True | 1.24 | 1.26 |
| `OpenAPIV3` | stable | True | 1.27 | 1.28 |
| `OpportunisticBatching` | beta | True | 1.35 |  |
| `OrderedNamespaceDeletion` | beta | False | 1.30 | 1.32 |
| `OrderedNamespaceDeletion` | beta | True | 1.33 | 1.33 |
| `OrderedNamespaceDeletion` | stable | True | 1.34 |  |
| `PDBUnhealthyPodEvictionPolicy` | alpha | False | 1.26 | 1.26 |
| `PDBUnhealthyPodEvictionPolicy` | beta | True | 1.27 | 1.30 |
| `PDBUnhealthyPodEvictionPolicy` | stable | True | 1.31 | 1.32 |
| `PVCProtection` | alpha | False | 1.9 | 1.9 |
| `PVCProtection` | deprecated |  | 1.10 | 1.10 |
| `PersistentLocalVolumes` | alpha | False | 1.7 | 1.9 |
| `PersistentLocalVolumes` | beta | True | 1.10 | 1.13 |
| `PersistentLocalVolumes` | stable | True | 1.14 | 1.16 |
| `PersistentVolumeClaimUnusedSinceTime` | alpha | False | 1.36 | 1.36 |
| `PersistentVolumeClaimUnusedSinceTime` | beta | True | 1.37 |  |
| `PersistentVolumeLastPhaseTransitionTime` | alpha | False | 1.28 | 1.28 |
| `PersistentVolumeLastPhaseTransitionTime` | beta | True | 1.29 | 1.30 |
| `PersistentVolumeLastPhaseTransitionTime` | stable | True | 1.31 | 1.32 |
| `PodAffinityNamespaceSelector` | alpha | False | 1.21 | 1.21 |
| `PodAffinityNamespaceSelector` | beta | True | 1.22 | 1.23 |
| `PodAffinityNamespaceSelector` | stable | True | 1.24 | 1.25 |
| `PodAndContainerStatsFromCRI` | alpha | False | 1.23 | 1.36 |
| `PodAndContainerStatsFromCRI` | beta | False | 1.37 |  |
| `PodCertificateRequest` | alpha | False | 1.34 | 1.34 |
| `PodCertificateRequest` | beta | False | 1.35 | 1.36 |
| `PodCertificateRequest` | stable | True | 1.37 |  |
| `PodDeletionCost` | alpha | False | 1.21 | 1.21 |
| `PodDeletionCost` | beta | True | 1.22 |  |
| `PodDisruptionBudget` | alpha | False | 1.3 | 1.4 |
| `PodDisruptionBudget` | beta | True | 1.5 | 1.20 |
| `PodDisruptionBudget` | stable | True | 1.21 | 1.25 |
| `PodDisruptionConditions` | alpha | False | 1.25 | 1.25 |
| `PodDisruptionConditions` | beta | True | 1.26 | 1.30 |
| `PodDisruptionConditions` | stable | True | 1.31 | 1.33 |
| `PodGroupPreemptionPolicy` | alpha | False | 1.37 |  |
| `PodHasNetworkCondition` | alpha | False | 1.25 | 1.27 |
| `PodHostIPs` | alpha | False | 1.28 | 1.28 |
| `PodHostIPs` | beta | True | 1.29 | 1.30 |
| `PodHostIPs` | stable | True | 1.30 | 1.31 |
| `PodIndexLabel` | beta | True | 1.28 | 1.31 |
| `PodIndexLabel` | stable | True | 1.32 |  |
| `PodLevelResourceManagers` | alpha | False | 1.36 | 1.36 |
| `PodLevelResourceManagers` | beta | False | 1.37 |  |
| `PodLevelResources` | alpha | False | 1.32 | 1.33 |
| `PodLevelResources` | beta | True | 1.34 |  |
| `PodLifecycleSleepAction` | alpha | False | 1.29 | 1.29 |
| `PodLifecycleSleepAction` | beta | True | 1.30 | 1.33 |
| `PodLifecycleSleepAction` | stable | True | 1.34 |  |
| `PodLifecycleSleepActionAllowZero` | alpha | False | 1.32 | 1.32 |
| `PodLifecycleSleepActionAllowZero` | beta | True | 1.33 | 1.33 |
| `PodLifecycleSleepActionAllowZero` | stable | True | 1.34 |  |
| `PodLogsQuerySplitStreams` | alpha | False | 1.32 |  |
| `PodObservedGenerationTracking` | alpha | False | 1.33 | 1.33 |
| `PodObservedGenerationTracking` | beta | True | 1.34 | 1.34 |
| `PodObservedGenerationTracking` | stable | True | 1.35 |  |
| `PodOverhead` | alpha | False | 1.16 | 1.17 |
| `PodOverhead` | beta | True | 1.18 | 1.23 |
| `PodOverhead` | stable | True | 1.24 | 1.25 |
| `PodPriority` | alpha | False | 1.8 | 1.10 |
| `PodPriority` | beta | True | 1.11 | 1.13 |
| `PodPriority` | stable | True | 1.14 | 1.18 |
| `PodReadinessGates` | alpha | False | 1.11 | 1.11 |
| `PodReadinessGates` | beta | True | 1.12 | 1.13 |
| `PodReadinessGates` | stable | True | 1.14 | 1.16 |
| `PodReadyToStartContainersCondition` | alpha | False | 1.28 | 1.28 |
| `PodReadyToStartContainersCondition` | beta | True | 1.29 | 1.36 |
| `PodReadyToStartContainersCondition` | stable | True | 1.37 |  |
| `PodSchedulingReadiness` | alpha | False | 1.26 | 1.26 |
| `PodSchedulingReadiness` | beta | True | 1.27 | 1.29 |
| `PodSchedulingReadiness` | stable | True | 1.30 |  |
| `PodSecurity` | alpha | False | 1.22 | 1.22 |
| `PodSecurity` | beta | True | 1.23 | 1.24 |
| `PodSecurity` | stable | True | 1.25 | 1.27 |
| `PodShareProcessNamespace` | alpha | False | 1.10 | 1.11 |
| `PodShareProcessNamespace` | beta | True | 1.12 | 1.16 |
| `PodShareProcessNamespace` | stable | True | 1.17 | 1.19 |
| `PodTopologyLabelsAdmission` | alpha | False | 1.33 | 1.34 |
| `PodTopologyLabelsAdmission` | beta | True | 1.35 |  |
| `PodsAPI` | alpha | False | 1.36 | 1.36 |
| `PodsAPI` | beta | True | 1.37 |  |
| `PortForwardWebsockets` | alpha | False | 1.30 | 1.30 |
| `PortForwardWebsockets` | beta | True | 1.31 |  |
| `PreferNominatedNode` | alpha | False | 1.21 | 1.21 |
| `PreferNominatedNode` | beta | True | 1.22 | 1.23 |
| `PreferNominatedNode` | stable | True | 1.24 | 1.25 |
| `PreferSameTrafficDistribution` | alpha | False | 1.33 | 1.33 |
| `PreferSameTrafficDistribution` | beta | True | 1.34 | 1.34 |
| `PreferSameTrafficDistribution` | stable | True | 1.35 |  |
| `PreventStaticPodAPIReferences` | beta | True | 1.34 |  |
| `ProbeTerminationGracePeriod` | alpha | False | 1.21 | 1.21 |
| `ProbeTerminationGracePeriod` | beta | False | 1.22 | 1.24 |
| `ProbeTerminationGracePeriod` | beta | True | 1.25 | 1.27 |
| `ProbeTerminationGracePeriod` | stable | True | 1.28 | 1.28 |
| `ProcMountType` | alpha | False | 1.12 | 1.30 |
| `ProcMountType` | beta | False | 1.31 | 1.32 |
| `ProcMountType` | beta | True | 1.33 | 1.35 |
| `ProcMountType` | stable | True | 1.36 |  |
| `ProxyTerminatingEndpoints` | alpha | False | 1.22 | 1.25 |
| `ProxyTerminatingEndpoints` | beta | True | 1.26 | 1.27 |
| `ProxyTerminatingEndpoints` | stable | True | 1.28 | 1.29 |
| `QOSReserved` | alpha | False | 1.11 |  |
| `ReadOnlyAPIDataVolumes` | beta | True | 1.8 | 1.9 |
| `ReadOnlyAPIDataVolumes` | stable |  | 1.10 | 1.10 |
| `ReadWriteOncePod` | alpha | False | 1.22 | 1.26 |
| `ReadWriteOncePod` | beta | True | 1.27 | 1.28 |
| `ReadWriteOncePod` | stable | True | 1.29 | 1.30 |
| `RecoverVolumeExpansionFailure` | alpha | False | 1.23 | 1.31 |
| `RecoverVolumeExpansionFailure` | beta | True | 1.32 | 1.33 |
| `RecoverVolumeExpansionFailure` | stable | True | 1.34 |  |
| `RecursiveReadOnlyMounts` | alpha | False | 1.30 | 1.30 |
| `RecursiveReadOnlyMounts` | beta | True | 1.31 | 1.32 |
| `RecursiveReadOnlyMounts` | stable | True | 1.33 |  |
| `ReduceDefaultCrashLoopBackOffDecay` | alpha | False | 1.33 |  |
| `RelaxedDNSSearchValidation` | alpha | False | 1.32 | 1.32 |
| `RelaxedDNSSearchValidation` | beta | True | 1.33 | 1.33 |
| `RelaxedDNSSearchValidation` | stable | True | 1.34 | 1.36 |
| `RelaxedEnvironmentVariableValidation` | alpha | False | 1.30 | 1.31 |
| `RelaxedEnvironmentVariableValidation` | beta | True | 1.32 | 1.33 |
| `RelaxedEnvironmentVariableValidation` | stable | True | 1.34 |  |
| `RelaxedServiceNameValidation` | alpha | False | 1.34 | 1.35 |
| `RelaxedServiceNameValidation` | beta | True | 1.36 | 1.36 |
| `RelaxedServiceNameValidation` | stable | True | 1.37 |  |
| `ReloadKubeletServerCertificateFile` | beta | True | 1.31 |  |
| `RemainingItemCount` | alpha | False | 1.15 | 1.15 |
| `RemainingItemCount` | beta | True | 1.16 | 1.28 |
| `RemainingItemCount` | stable | True | 1.29 | 1.32 |
| `RemoteRequestHeaderUID` | alpha | False | 1.32 |  |
| `RemoveSelfLink` | alpha | False | 1.16 | 1.19 |
| `RemoveSelfLink` | beta | True | 1.20 | 1.23 |
| `RemoveSelfLink` | stable | True | 1.24 | 1.29 |
| `RequestManagement` | alpha | False | 1.15 | 1.16 |
| `RequestManagement` | deprecated |  | 1.17 | 1.17 |
| `ResilientWatchCacheInitialization` | beta | True | 1.31 | 1.33 |
| `ResilientWatchCacheInitialization` | stable | True | 1.34 |  |
| `ResourceHealthStatus` | alpha | False | 1.31 | 1.35 |
| `ResourceHealthStatus` | beta | True | 1.36 |  |
| `ResourceLimitsPriorityFunction` | alpha | False | 1.9 | 1.18 |
| `ResourceLimitsPriorityFunction` | deprecated |  | 1.19 | 1.19 |
| `ResourceQuotaScopeSelectors` | alpha | False | 1.11 | 1.11 |
| `ResourceQuotaScopeSelectors` | beta | True | 1.12 | 1.16 |
| `ResourceQuotaScopeSelectors` | stable | True | 1.17 | 1.18 |
| `RestartAllContainersOnContainerExits` | alpha | False | 1.35 | 1.35 |
| `RestartAllContainersOnContainerExits` | beta | True | 1.36 |  |
| `RetroactiveDefaultStorageClass` | alpha | False | 1.25 | 1.25 |
| `RetroactiveDefaultStorageClass` | beta | True | 1.26 | 1.27 |
| `RetroactiveDefaultStorageClass` | stable | True | 1.28 | 1.28 |
| `RetryGenerateName` | alpha | False | 1.30 | 1.30 |
| `RetryGenerateName` | beta | True | 1.31 | 1.31 |
| `RetryGenerateName` | stable | True | 1.32 |  |
| `RootCAConfigMap` | alpha | False | 1.13 | 1.19 |
| `RootCAConfigMap` | beta | True | 1.20 | 1.20 |
| `RootCAConfigMap` | stable | True | 1.21 | 1.22 |
| `RotateKubeletClientCertificate` | beta | True | 1.8 | 1.18 |
| `RotateKubeletClientCertificate` | stable | True | 1.19 | 1.21 |
| `RotateKubeletServerCertificate` | alpha | False | 1.7 | 1.11 |
| `RotateKubeletServerCertificate` | beta | True | 1.12 |  |
| `RunAsGroup` | beta | True | 1.14 | 1.20 |
| `RunAsGroup` | stable | True | 1.21 | 1.22 |
| `RuntimeClass` | alpha | False | 1.12 | 1.13 |
| `RuntimeClass` | beta | True | 1.14 | 1.19 |
| `RuntimeClass` | stable | True | 1.20 | 1.24 |
| `RuntimeClassInImageCriApi` | alpha | False | 1.29 |  |
| `SCTPSupport` | alpha | False | 1.12 | 1.18 |
| `SCTPSupport` | beta | True | 1.19 | 1.19 |
| `SCTPSupport` | stable | True | 1.20 | 1.22 |
| `SELinuxChangePolicy` | alpha | False | 1.32 | 1.32 |
| `SELinuxChangePolicy` | beta | True | 1.33 | 1.35 |
| `SELinuxChangePolicy` | stable | True | 1.36 |  |
| `SELinuxMount` | alpha | False | 1.30 | 1.32 |
| `SELinuxMount` | beta | False | 1.33 | 1.36 |
| `SELinuxMount` | stable | True | 1.37 |  |
| `SELinuxMountReadWriteOncePod` | alpha | False | 1.25 | 1.26 |
| `SELinuxMountReadWriteOncePod` | beta | False | 1.27 | 1.27 |
| `SELinuxMountReadWriteOncePod` | beta | True | 1.28 | 1.35 |
| `SELinuxMountReadWriteOncePod` | stable | True | 1.36 |  |
| `ScheduleDaemonSetPods` | alpha | False | 1.11 | 1.11 |
| `ScheduleDaemonSetPods` | beta | True | 1.12 | 1.16 |
| `ScheduleDaemonSetPods` | stable | True | 1.17 | 1.18 |
| `SchedulerAsyncAPICalls` | beta | True | 1.34 |  |
| `SchedulerAsyncPreemption` | alpha | False | 1.32 | 1.32 |
| `SchedulerAsyncPreemption` | beta | True | 1.33 |  |
| `SchedulerPopFromBackoffQ` | beta | True | 1.33 |  |
| `SchedulerQueueingHints` | beta | True | 1.28 | 1.28 |
| `SchedulerQueueingHints` | beta | False | 1.29 | 1.31 |
| `SchedulerQueueingHints` | beta | True | 1.32 | 1.33 |
| `SchedulerQueueingHints` | stable | True | 1.34 |  |
| `SeccompDefault` | alpha | False | 1.22 | 1.24 |
| `SeccompDefault` | beta | True | 1.25 | 1.26 |
| `SeccompDefault` | stable | True | 1.27 | 1.28 |
| `SecurityContextDeny` | alpha | False | 1.27 | 1.29 |
| `SelectorIndex` | alpha | False | 1.18 | 1.18 |
| `SelectorIndex` | beta | True | 1.19 | 1.19 |
| `SelectorIndex` | stable | True | 1.20 | 1.25 |
| `SeparateCacheWatchRPC` | beta | True | 1.28 | 1.32 |
| `SeparateCacheWatchRPC` | deprecated | False | 1.33 |  |
| `SeparateTaintEvictionController` | beta | True | 1.29 | 1.33 |
| `SeparateTaintEvictionController` | stable | True | 1.34 |  |
| `ServerSideApply` | alpha | False | 1.14 | 1.15 |
| `ServerSideApply` | beta | True | 1.16 | 1.21 |
| `ServerSideApply` | stable | True | 1.22 | 1.31 |
| `ServerSideFieldValidation` | alpha | False | 1.23 | 1.24 |
| `ServerSideFieldValidation` | beta | True | 1.25 | 1.26 |
| `ServerSideFieldValidation` | stable | True | 1.27 | 1.31 |
| `ServiceAccountIssuerDiscovery` | alpha | False | 1.18 | 1.19 |
| `ServiceAccountIssuerDiscovery` | beta | True | 1.20 | 1.20 |
| `ServiceAccountIssuerDiscovery` | stable | True | 1.21 | 1.23 |
| `ServiceAccountNodeAudienceRestriction` | beta | False | 1.32 | 1.32 |
| `ServiceAccountNodeAudienceRestriction` | beta | True | 1.33 |  |
| `ServiceAccountTokenJTI` | alpha | False | 1.29 | 1.29 |
| `ServiceAccountTokenJTI` | beta | True | 1.30 | 1.31 |
| `ServiceAccountTokenJTI` | stable | True | 1.32 |  |
| `ServiceAccountTokenNodeBinding` | alpha | False | 1.29 | 1.30 |
| `ServiceAccountTokenNodeBinding` | beta | True | 1.31 | 1.32 |
| `ServiceAccountTokenNodeBinding` | stable | True | 1.33 |  |
| `ServiceAccountTokenNodeBindingValidation` | alpha | False | 1.29 | 1.29 |
| `ServiceAccountTokenNodeBindingValidation` | beta | True | 1.30 | 1.31 |
| `ServiceAccountTokenNodeBindingValidation` | stable | True | 1.32 |  |
| `ServiceAccountTokenPodNodeInfo` | alpha | False | 1.29 | 1.29 |
| `ServiceAccountTokenPodNodeInfo` | beta | True | 1.30 | 1.31 |
| `ServiceAccountTokenPodNodeInfo` | stable | True | 1.32 |  |
| `ServiceAppProtocol` | alpha | False | 1.18 | 1.18 |
| `ServiceAppProtocol` | beta | True | 1.19 | 1.19 |
| `ServiceAppProtocol` | stable | True | 1.20 | 1.22 |
| `ServiceIPStaticSubrange` | alpha | False | 1.24 | 1.24 |
| `ServiceIPStaticSubrange` | beta | True | 1.25 | 1.25 |
| `ServiceIPStaticSubrange` | stable | True | 1.26 | 1.27 |
| `ServiceInternalTrafficPolicy` | alpha | False | 1.21 | 1.21 |
| `ServiceInternalTrafficPolicy` | beta | True | 1.22 | 1.25 |
| `ServiceInternalTrafficPolicy` | stable | True | 1.26 | 1.27 |
| `ServiceLBNodePortControl` | alpha | False | 1.20 | 1.21 |
| `ServiceLBNodePortControl` | beta | True | 1.22 | 1.23 |
| `ServiceLBNodePortControl` | stable | True | 1.24 | 1.25 |
| `ServiceLoadBalancerClass` | alpha | False | 1.21 | 1.21 |
| `ServiceLoadBalancerClass` | beta | True | 1.22 | 1.23 |
| `ServiceLoadBalancerClass` | stable | True | 1.24 | 1.25 |
| `ServiceLoadBalancerFinalizer` | alpha | False | 1.15 | 1.15 |
| `ServiceLoadBalancerFinalizer` | beta | True | 1.16 | 1.16 |
| `ServiceLoadBalancerFinalizer` | stable | True | 1.17 | 1.20 |
| `ServiceNodeExclusion` | alpha | False | 1.8 | 1.18 |
| `ServiceNodeExclusion` | beta | True | 1.19 | 1.20 |
| `ServiceNodeExclusion` | stable | True | 1.21 | 1.22 |
| `ServiceNodePortStaticSubrange` | alpha | False | 1.27 | 1.27 |
| `ServiceNodePortStaticSubrange` | beta | True | 1.28 | 1.28 |
| `ServiceNodePortStaticSubrange` | stable | True | 1.29 | 1.30 |
| `ServiceTopology` | alpha | False | 1.17 | 1.19 |
| `ServiceTopology` | deprecated | False | 1.20 | 1.22 |
| `ServiceTrafficDistribution` | alpha | False | 1.30 | 1.30 |
| `ServiceTrafficDistribution` | beta | True | 1.31 | 1.32 |
| `ServiceTrafficDistribution` | stable | True | 1.33 |  |
| `SetHostnameAsFQDN` | alpha | False | 1.19 | 1.19 |
| `SetHostnameAsFQDN` | beta | True | 1.20 | 1.21 |
| `SetHostnameAsFQDN` | stable | True | 1.22 | 1.24 |
| `ShardedListAndWatch` | alpha | False | 1.36 |  |
| `SidecarContainers` | alpha | False | 1.28 | 1.28 |
| `SidecarContainers` | beta | True | 1.29 | 1.32 |
| `SidecarContainers` | stable | True | 1.33 |  |
| `SizeBasedListCostEstimate` | beta | True | 1.34 |  |
| `SizeMemoryBackedVolumes` | alpha | False | 1.20 | 1.21 |
| `SizeMemoryBackedVolumes` | beta | True | 1.22 | 1.31 |
| `SizeMemoryBackedVolumes` | stable | True | 1.32 | 1.34 |
| `SkipReadOnlyValidationGCE` | alpha | False | 1.28 | 1.28 |
| `SkipReadOnlyValidationGCE` | deprecated | True | 1.29 | 1.30 |
| `StableLoadBalancerNodeSet` | beta | True | 1.27 | 1.29 |
| `StableLoadBalancerNodeSet` | stable | True | 1.30 | 1.31 |
| `StaleControllerConsistencyDaemonSet` | beta | True | 1.36 |  |
| `StaleControllerConsistencyJob` | beta | True | 1.36 |  |
| `StaleControllerConsistencyReplicaSet` | beta | True | 1.36 |  |
| `StaleControllerConsistencyStatefulSet` | beta | True | 1.36 |  |
| `StartupProbe` | alpha | False | 1.16 | 1.17 |
| `StartupProbe` | beta | True | 1.18 | 1.19 |
| `StartupProbe` | stable | True | 1.20 | 1.23 |
| `StatefulSetAutoDeletePVC` | alpha | False | 1.23 | 1.26 |
| `StatefulSetAutoDeletePVC` | beta | True | 1.27 | 1.31 |
| `StatefulSetAutoDeletePVC` | stable | True | 1.32 |  |
| `StatefulSetMinReadySeconds` | alpha | False | 1.22 | 1.22 |
| `StatefulSetMinReadySeconds` | beta | True | 1.23 | 1.24 |
| `StatefulSetMinReadySeconds` | stable | True | 1.25 | 1.26 |
| `StatefulSetRecreateStrategy` | alpha | False | 1.37 |  |
| `StatefulSetStartOrdinal` | alpha | False | 1.26 | 1.26 |
| `StatefulSetStartOrdinal` | beta | True | 1.27 | 1.30 |
| `StatefulSetStartOrdinal` | stable | True | 1.31 |  |
| `StorageCapacityScoring` | alpha | False | 1.33 | 1.36 |
| `StorageCapacityScoring` | beta | True | 1.37 |  |
| `StorageNamespaceIndex` | beta | True | 1.30 | 1.32 |
| `StorageNamespaceIndex` | deprecated | True | 1.33 |  |
| `StorageObjectInUseProtection` | beta | True | 1.10 | 1.10 |
| `StorageObjectInUseProtection` | stable | True | 1.11 | 1.24 |
| `StorageVersionAPI` | alpha | False | 1.20 |  |
| `StorageVersionHash` | alpha | False | 1.14 | 1.14 |
| `StorageVersionHash` | beta | True | 1.15 |  |
| `StorageVersionMigrator` | alpha | False | 1.30 | 1.34 |
| `StorageVersionMigrator` | beta | False | 1.35 |  |
| `StreamingCollectionEncodingToJSON` | beta | True | 1.33 | 1.33 |
| `StreamingCollectionEncodingToJSON` | stable | True | 1.34 |  |
| `StreamingCollectionEncodingToProtobuf` | alpha | True | 1.33 | 1.33 |
| `StreamingCollectionEncodingToProtobuf` | stable | True | 1.34 |  |
| `StreamingProxyRedirects` | beta | False | 1.5 | 1.5 |
| `StreamingProxyRedirects` | beta | True | 1.6 | 1.17 |
| `StreamingProxyRedirects` | deprecated | True | 1.18 | 1.21 |
| `StreamingProxyRedirects` | deprecated | False | 1.22 | 1.24 |
| `StrictCostEnforcementForVAP` | beta | False | 1.30 | 1.31 |
| `StrictCostEnforcementForVAP` | stable | True | 1.32 |  |
| `StrictCostEnforcementForWebhooks` | beta | False | 1.31 | 1.31 |
| `StrictCostEnforcementForWebhooks` | stable | True | 1.32 |  |
| `StrictIPCIDRValidation` | alpha | False | 1.33 | 1.35 |
| `StrictIPCIDRValidation` | beta | True | 1.36 |  |
| `StructuredAuthenticationConfiguration` | alpha | False | 1.29 | 1.29 |
| `StructuredAuthenticationConfiguration` | beta | True | 1.30 | 1.33 |
| `StructuredAuthenticationConfiguration` | stable | True | 1.34 |  |
| `StructuredAuthenticationConfigurationEgressSelector` | beta | True | 1.34 |  |
| `StructuredAuthenticationConfigurationJWKSMetrics` | beta | True | 1.35 |  |
| `StructuredAuthorizationConfiguration` | alpha | False | 1.29 | 1.29 |
| `StructuredAuthorizationConfiguration` | beta | True | 1.30 | 1.31 |
| `StructuredAuthorizationConfiguration` | stable | True | 1.32 |  |
| `SupplementalGroupsPolicy` | alpha | False | 1.31 | 1.32 |
| `SupplementalGroupsPolicy` | beta | True | 1.33 |  |
| `SupportIPVSProxyMode` | alpha | False | 1.8 | 1.8 |
| `SupportIPVSProxyMode` | beta | False | 1.9 | 1.9 |
| `SupportIPVSProxyMode` | beta | True | 1.10 | 1.10 |
| `SupportIPVSProxyMode` | stable | True | 1.11 | 1.20 |
| `SupportNodePidsLimit` | alpha | False | 1.14 | 1.14 |
| `SupportNodePidsLimit` | beta | True | 1.15 | 1.19 |
| `SupportNodePidsLimit` | stable | True | 1.20 | 1.23 |
| `SupportPodPidsLimit` | alpha | False | 1.10 | 1.13 |
| `SupportPodPidsLimit` | beta | True | 1.14 | 1.19 |
| `SupportPodPidsLimit` | stable | True | 1.20 | 1.23 |
| `SuspendJob` | alpha | False | 1.21 | 1.21 |
| `SuspendJob` | beta | True | 1.22 | 1.23 |
| `SuspendJob` | stable | True | 1.24 | 1.25 |
| `Sysctls` | beta | True | 1.11 | 1.20 |
| `Sysctls` | stable | True | 1.21 | 1.22 |
| `SystemdWatchdog` | beta | True | 1.32 |  |
| `TTLAfterFinished` | alpha | False | 1.12 | 1.20 |
| `TTLAfterFinished` | beta | True | 1.21 | 1.22 |
| `TTLAfterFinished` | stable | True | 1.23 | 1.24 |
| `TaintBasedEvictions` | alpha | False | 1.6 | 1.12 |
| `TaintBasedEvictions` | beta | True | 1.13 | 1.17 |
| `TaintBasedEvictions` | stable | True | 1.18 | 1.20 |
| `TaintNodesByCondition` | alpha | False | 1.8 | 1.11 |
| `TaintNodesByCondition` | beta | True | 1.12 | 1.16 |
| `TaintNodesByCondition` | stable | True | 1.17 | 1.18 |
| `TaintTolerationComparisonOperators` | alpha | False | 1.35 |  |
| `TokenRequest` | alpha | False | 1.10 | 1.11 |
| `TokenRequest` | beta | True | 1.12 | 1.19 |
| `TokenRequest` | stable | True | 1.20 | 1.21 |
| `TokenRequestProjection` | alpha | False | 1.11 | 1.11 |
| `TokenRequestProjection` | beta | True | 1.12 | 1.19 |
| `TokenRequestProjection` | stable | True | 1.20 | 1.21 |
| `TokenRequestServiceAccountUIDValidation` | beta | True | 1.34 |  |
| `TopologyAwareHints` | alpha | False | 1.21 | 1.22 |
| `TopologyAwareHints` | beta | False | 1.23 | 1.23 |
| `TopologyAwareHints` | beta | True | 1.24 | 1.32 |
| `TopologyAwareHints` | stable | True | 1.33 | 1.35 |
| `TopologyAwareWorkloadScheduling` | alpha | False | 1.36 |  |
| `TopologyManager` | alpha | False | 1.16 | 1.17 |
| `TopologyManager` | beta | True | 1.18 | 1.26 |
| `TopologyManager` | stable | True | 1.27 | 1.28 |
| `TopologyManagerPolicyAlphaOptions` | alpha | False | 1.26 |  |
| `TopologyManagerPolicyBetaOptions` | beta | False | 1.26 | 1.27 |
| `TopologyManagerPolicyBetaOptions` | beta | True | 1.28 |  |
| `TopologyManagerPolicyOptions` | alpha | False | 1.26 | 1.27 |
| `TopologyManagerPolicyOptions` | beta | True | 1.28 | 1.31 |
| `TopologyManagerPolicyOptions` | stable | True | 1.32 |  |
| `TranslateStreamCloseWebsocketRequests` | alpha | False | 1.29 | 1.29 |
| `TranslateStreamCloseWebsocketRequests` | beta | True | 1.30 |  |
| `UnauthenticatedHTTP2DOSMitigation` | beta | False | 1.28 | 1.28 |
| `UnauthenticatedHTTP2DOSMitigation` | beta | True | 1.29 |  |
| `UnknownVersionInteroperabilityProxy` | alpha | False | 1.28 | 1.35 |
| `UnknownVersionInteroperabilityProxy` | beta | True | 1.36 |  |
| `UnlockWhileProcessingFIFO` | beta | True | 1.36 |  |
| `UserNamespacesHostNetworkSupport` | alpha | False | 1.35 |  |
| `UserNamespacesPodSecurityStandards` | alpha | False | 1.29 | 1.34 |
| `UserNamespacesStatelessPodsSupport` | alpha | False | 1.25 | 1.27 |
| `UserNamespacesSupport` | alpha | False | 1.28 | 1.29 |
| `UserNamespacesSupport` | beta | False | 1.30 | 1.32 |
| `UserNamespacesSupport` | beta | True | 1.33 | 1.35 |
| `UserNamespacesSupport` | stable | True | 1.36 |  |
| `ValidateProxyRedirects` | alpha | False | 1.12 | 1.13 |
| `ValidateProxyRedirects` | beta | True | 1.14 | 1.21 |
| `ValidateProxyRedirects` | deprecated | True | 1.22 | 1.24 |
| `ValidatingAdmissionPolicy` | alpha | False | 1.26 | 1.27 |
| `ValidatingAdmissionPolicy` | beta | False | 1.28 | 1.29 |
| `ValidatingAdmissionPolicy` | stable | True | 1.30 | 1.31 |
| `VolumeAttributesClass` | alpha | False | 1.29 | 1.30 |
| `VolumeAttributesClass` | beta | False | 1.31 | 1.33 |
| `VolumeAttributesClass` | stable | True | 1.34 | 1.35 |
| `VolumeAttributesClass` | stable | True | 1.36 |  |
| `VolumeBindMountOptions` | alpha | False | 1.37 |  |
| `VolumeCapacityPriority` | alpha | False | 1.21 | 1.32 |
| `VolumeLimitScaling` | alpha | False | 1.35 | 1.36 |
| `VolumeLimitScaling` | beta | True | 1.37 |  |
| `VolumePVCDataSource` | alpha | False | 1.15 | 1.15 |
| `VolumePVCDataSource` | beta | True | 1.16 | 1.17 |
| `VolumePVCDataSource` | stable | True | 1.18 | 1.21 |
| `VolumeScheduling` | alpha | False | 1.9 | 1.9 |
| `VolumeScheduling` | beta | True | 1.10 | 1.12 |
| `VolumeScheduling` | stable | True | 1.13 | 1.16 |
| `VolumeSnapshotDataSource` | alpha | False | 1.12 | 1.16 |
| `VolumeSnapshotDataSource` | beta | True | 1.17 | 1.19 |
| `VolumeSnapshotDataSource` | stable | True | 1.20 | 1.22 |
| `VolumeSubpath` | stable | True | 1.10 | 1.24 |
| `VolumeSubpathEnvExpansion` | alpha | False | 1.14 | 1.14 |
| `VolumeSubpathEnvExpansion` | beta | True | 1.15 | 1.16 |
| `VolumeSubpathEnvExpansion` | stable | True | 1.17 | 1.24 |
| `WarningHeaders` | beta | True | 1.19 | 1.21 |
| `WarningHeaders` | stable | True | 1.22 | 1.24 |
| `WatchBookmark` | alpha | False | 1.15 | 1.15 |
| `WatchBookmark` | beta | True | 1.16 | 1.16 |
| `WatchBookmark` | stable | True | 1.17 | 1.32 |
| `WatchCacheInitializationPostStartHook` | beta | False | 1.31 | 1.35 |
| `WatchCacheInitializationPostStartHook` | beta | True | 1.36 | 1.36 |
| `WatchCacheInitializationPostStartHook` | stable | True | 1.37 |  |
| `WatchFromStorageWithoutResourceVersion` | beta | False | 1.30 | 1.32 |
| `WatchFromStorageWithoutResourceVersion` | deprecated | False | 1.33 |  |
| `WatchList` | alpha | False | 1.27 | 1.31 |
| `WatchList` | beta | True | 1.32 | 1.32 |
| `WatchList` | beta | False | 1.33 | 1.33 |
| `WatchList` | beta | True | 1.34 |  |
| `WatchListClient` | beta | False | 1.30 | 1.34 |
| `WatchListClient` | beta | True | 1.35 |  |
| `WatchListCompression` | beta | True | 1.37 |  |
| `WinDSR` | alpha | False | 1.14 | 1.32 |
| `WinDSR` | beta | True | 1.33 | 1.33 |
| `WinDSR` | stable | True | 1.34 |  |
| `WinOverlay` | alpha | False | 1.14 | 1.19 |
| `WinOverlay` | beta | True | 1.20 | 1.33 |
| `WinOverlay` | stable | True | 1.34 |  |
| `WindowsCPUAndMemoryAffinity` | alpha | False | 1.32 |  |
| `WindowsEndpointSliceProxying` | alpha | False | 1.19 | 1.20 |
| `WindowsEndpointSliceProxying` | beta | True | 1.21 | 1.21 |
| `WindowsEndpointSliceProxying` | stable | True | 1.22 | 1.24 |
| `WindowsGMSA` | alpha | False | 1.14 | 1.15 |
| `WindowsGMSA` | beta | True | 1.16 | 1.17 |
| `WindowsGMSA` | stable | True | 1.18 | 1.18 |
| `WindowsGracefulNodeShutdown` | alpha | False | 1.32 | 1.33 |
| `WindowsGracefulNodeShutdown` | beta | True | 1.34 |  |
| `WindowsHostNetwork` | alpha | True | 1.26 | 1.32 |
| `WindowsHostNetwork` | deprecated | False | 1.33 |  |
| `WindowsHostProcessContainers` | alpha | False | 1.22 | 1.22 |
| `WindowsHostProcessContainers` | beta | True | 1.23 | 1.25 |
| `WindowsHostProcessContainers` | stable | True | 1.26 | 1.27 |
| `WindowsRunAsUserName` | alpha | False | 1.16 | 1.16 |
| `WindowsRunAsUserName` | beta | True | 1.17 | 1.17 |
| `WindowsRunAsUserName` | stable | True | 1.18 | 1.20 |
| `WorkloadAwarePreemption` | alpha | False | 1.36 | 1.36 |
| `WorkloadWithJob` | alpha | False | 1.36 |  |
| `ZeroLimitedNominalConcurrencyShares` | beta | False | 1.29 | 1.29 |
| `ZeroLimitedNominalConcurrencyShares` | stable | True | 1.30 | 1.31 |
| `ExtendWebSocketsToKubelet` | beta | True | 1.36 |  |

## What's next

* The [deprecation policy](https://kubernetes.io/docs/reference/using-api/deprecation-policy/) for Kubernetes explains
  the project's approach to removing features and components.
* Since Kubernetes 1.24, new beta APIs are not enabled by default.  When enabling a beta
  feature, you will also need to enable any associated API resources.
  For example, to enable a particular resource like
  `storage.k8s.io/v1beta1/csistoragecapacities`, set `--runtime-config=storage.k8s.io/v1beta1/csistoragecapacities`.
  See [API Versioning](https://kubernetes.io/docs/reference/using-api/#api-versioning) for more details on the command line flags.
* See [Configure Feature Gates](https://kubernetes.io/docs/tasks/administer-cluster/configure-feature-gates/)
  for step-by-step guidance on enabling feature gates.
