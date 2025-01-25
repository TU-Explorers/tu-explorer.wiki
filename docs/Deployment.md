We deploy our application to the k8s cluster provided by the lecture team. The link to our deployment is:

[https://24ws-ase-pr-qse-08.apps.student.inso-w.at/](https://24ws-ase-pr-qse-08.apps.student.inso-w.at/)

## Interactive Terminal
As part of the k8s deployment, we got access to a properly secured (OAuth integration with GitLab) instance of VS Code / Gitpod hosted in the k8s cluster. We can use the built-in terminal to launch arbitrary `kubectl` commands. We can also edit ephemeral files in the editor but these will disappear if the pod crashes. For more info see Section Interactivity [here](https://reset.inso.tuwien.ac.at/repo/pub/instructions/-/wikis/k8s-ADVANCED).

The VS Code instance can be reached at the following URL [here](https://coder-24ws-ase-pr-qse-08.apps.student.inso-w.at/). In order to access it however you must be inside the TU Network. Use the VPN when necessary. 

## Secrets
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

# Trigger new deployment

To trigger a new deployment, use the [Gitlab Pipeline Screen](https://reset.inso-world.com/repo/2024ws-ase-pr-group/24ws-ase-pr-qse-08/-/pipelines/new) and manually create a new pipeline on the branch you want to deploy. Choose between "test", "build" and "deploy" depending on what you want to achieve. When pushing changes to master, a new deployment is always created.

## Import Data

In order to import the data, you have to manually deploy a pod in the k8s cluster. You can do this by navigating to the terminal mentioned in the [Interactive Terminal Section](#interactive-terminal). Create a new file and call it something like `importer.yaml` and copy the contents of the file [deployment/manual-import.yaml](https://reset.inso-world.com/repo/2024ws-ase-pr-group/24ws-ase-pr-qse-08/-/blob/integration/deployment/manual-import.yaml) into it. This should look something like this:
 
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: importer
  namespace: 24ws-ase-pr-qse-08
spec:
  containers:
    - name: importer
      image: registry.reset.inso-w.at/2024ws-ase-pr-group/24ws-ase-pr-qse-08/importer:latest
      args:
        - import
        - -d
        - main
        - -i
      envFrom:
        - configMapRef:
            name: configmap
        - secretRef:
            name: deployment-secrets
      resources:
        requests:
          memory: "128Mi"
          cpu: "100m"
          ephemeral-storage: "100Mi"
        limits:
          memory: "400Mi"
          cpu: "300m"
          ephemeral-storage: "300Mi"
      ports:
        - containerPort: 5000
  restartPolicy: Never
  imagePullSecrets:
    - name: secret-dockercfg
```

Then use the command `kubectl apply -f <your-file.yaml>` to deploy the pod. This will run the import and then terminate.