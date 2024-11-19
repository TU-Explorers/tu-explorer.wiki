This page is used to document the deployment process.

# Secrets
Currently a variety of components consume secrets through environment variables. Currently these are stored as a secret file locally and if there are any changes, they are manually applied using the k8s interactive terminal. 

The secrets are all stored in one yaml file and should have the following format:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: deployment-secrets
type: Opaque
data:
  ENVIRONMENT_VARIABLE_NAME: <base64 encoded secret>
  ENVIRONMENT_VARIABLE_NAME: <base64 encoded secret>
  ...
``` 