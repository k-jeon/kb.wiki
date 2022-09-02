## Deployment

### Quickstart

First, clone the repository to a local machine (where you have `helm` installed). Then, execute the following commands:

Install helm

```
$ curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
$ chmod 700 get_helm.sh
$ ./get_helm.sh
```

Deploy Triton with settings:

```
helm install neubla-vision ./deploy/k8s-onprem
```

## References

* https://github.com/triton-inference-server/server/tree/main/deploy/k8s-onprem
