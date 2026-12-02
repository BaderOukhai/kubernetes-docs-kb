# storage/storageclass/storageclass-azure-file.yaml

> Source: [https://kubernetes.io/examples/storage/storageclass/storageclass-azure-file.yaml](https://kubernetes.io/examples/storage/storageclass/storageclass-azure-file.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: azurefile
provisioner: kubernetes.io/azure-file
parameters:
  skuName: Standard_LRS
  location: eastus
  storageAccount: azure_storage_account_name # example value
```
