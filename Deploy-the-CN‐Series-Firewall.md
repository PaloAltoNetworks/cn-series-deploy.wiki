The `/cn-series` folder of this repository contains Terraform plan files used to deploy the CN-Series Firewall application to an existing Kubernetes cluster. The plan leverage the Terraform [Helm provider](https://www.terraform.io/docs/providers/helm/index.html) to deploy the `cn-series` Helm chart which may be found [here](https://github.com/PaloAltoNetworks/cn-series-helm).

There are specific requirements regarding cluster node sizing and supported CNIs when deploying the CN-Series Firewall.  There are Terraform plans in this repository for deploying [[GKE|Deploy a GKE cluster]], [[EKS|Deploy an EKS cluster]], and [[AKS|Deploy an AKS cluster]] clusters that meet these requirements.

## Steps
1. Deploy the CN-Series Firewall using Terraform.

    1. Create a `terraform.tfvars` file and add the following variables and their associated values.
        ```bash
        k8s_environment = ""               # Kubernetes environment (gke|eks|aks|openshift|native)
        panorama_ip = ""                   # Panorama IP address
        panorama_auth_key = ""             # Panorama auth key for VM-series registration
        panorama_device_group = ""         # Panorama device group
        panorama_template_stack = ""       # Panorama template stack
        panorama_collector_group = ""      # Panorama log collector group
        k8s_cni_image = ""                 # CNI container image
        k8s_cni_version = ""               # CNI container image version tag
        k8s_mp_init_image = ""             # MP init container image
        k8s_mp_init_version = ""           # MP init container image version tag
        k8s_mp_image = ""                  # MP container image
        k8s_mp_image_version = ""          # MP container image version tag
        k8s_mp_cpu = ""                    # MP container CPU limit
        k8s_dp_image = ""                  # DP container image
        k8s_dp_image_version = ""          # DP container image version tag
        k8s_dp_cpu = ""                    # DP container CPU limit
        ```

    2. Initialize the Terraform providers.
        ```bash
        $ terraform init
        ```

    3. Validate the Terraform plan.
        ```bash
        $ terraform plan
        ```

    4. Apply the Terraform plan.
        ```bash
        $ terraform apply
        ```

    5. Verify the pods have been deployed and are in are **Ready** and **Running**.
        ```bash
        $ kubectl get pods -A
        NAMESPACE     NAME                                 READY   STATUS    RESTARTS   AGE
        ...
        kube-system   pan-cni-6kkxw                        1/1     Running   0          26m
        kube-system   pan-cni-tvx2b                        1/1     Running   0          26m
        kube-system   pan-mgmt-sts-0                       1/1     Running   0          26m
        kube-system   pan-mgmt-sts-1                       1/1     Running   0          26m
        kube-system   pan-ngfw-ds-nrtrn                    1/1     Running   0          26m
        kube-system   pan-ngfw-ds-rcmmj                    1/1     Running   0          26m
        ```

2. Configure the Kubernetes Plugin for Panorama.

    1. Retrieve the `pan-plugin-user` service account credentials from the Kubernetes master.
        ```
        $ MY_TOKEN=`kubectl get serviceaccounts pan-plugin-user -n kube-system -o jsonpath='{.secrets[0].name}'`
        $ kubectl get secret $MY_TOKEN -n kube-system -o json > ~/Downloads/pan-plugin-user.json
        ```

    2. Create a Cluster definition in the Panorama Kubernetes plugin.  Use the Kubernetes master address displayed in the `terraform output` and the JSON credentials file located at `~/Downloads/pan-plugin-user.json`. Define the labels that will be imported from the Kubernetes API.

    3. Create a Notify Group definition in the Panorama Kubernetes plugin.  This will be used to propagate the labels learned from the Kubernetes API to a Panorama Device Group.

    4. Create a Monitoring Definition in the Panorama plugin.  Use the Cluster and Notify Group definitions created in the previous steps.

    5. Commit to Panorama.

    6. Confirm API connectivity and MP container registrations by clicking on the Detailed Status and Cluster MPs within the Monitoring Definition.

3. You are now ready to deploy your microservices application and protect it with the CN-Series Firewall.