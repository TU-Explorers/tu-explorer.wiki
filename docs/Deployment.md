We deploy our application to the k8s cluster provided by the lecture team. The link to our deployment is:

[https://24ws-ase-pr-qse-08.apps.student.inso-w.at/](https://24ws-ase-pr-qse-08.apps.student.inso-w.at/)

To trigger a new deployment, use the Gitlab Pipeline Screen and manually create a new pipeline on the branch you want to deploy. Choose between "test", "build" and "deploy" depending on what you want to achieve. When pushing changes to master, a new deployment is always created.

# Interactive Terminal
As part of the k8s deployment, we got access to a properly secured (OAuth integration with GitLab) instance of VS Code / Gitpod hosted in the k8s cluster. We can use the built-in terminal to launch arbitrary `kubectl` commands. We can also edit ephemeral files in the editor but these will disappear if the pod crashes. For more info see Section Interactivity [here](https://reset.inso.tuwien.ac.at/repo/pub/instructions/-/wikis/k8s-ADVANCED).

The VS Code instance can be reached at the following URL [here](https://coder-24ws-ase-pr-qse-08.apps.student.inso-w.at/). In order to access it however you must be inside the TU Network. Use the VPN when necessary. 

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