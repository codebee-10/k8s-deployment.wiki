### unable to fetch the kubeadm-config ConfigMap: failed to get config map: Unauthorized

### solution:

```
kubeadm token list

kubeadm create token

kubeadm token list 
```
chose the valid token join the cluster .
