Steps
---

1. Configure Panorama and the Kubernetes Plugin for Panorama.

    1. Retrieve the `pan-plugin-user` service account credential from the Kubernetes master.
        ```
        $ MY_TOKEN=`kubectl get serviceaccounts pan-plugin-user -n kube-system -o jsonpath='{.secrets[0].name}'`
        $ kubectl get secret $MY_TOKEN -n kube-system -o json > ~/Downloads/pan-plugin-user.json
        ```

    2. Create a cluster monitoring definition in the Panorama Kubernetes plugin.  Use the 
