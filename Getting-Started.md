In order to get started, you will need to clone this repository and ensure that the Panorama and client software requirements have been addressed.

```
$ git clone https://github.com/PaloAltoNetworks/cn-series-deploy.git
$ cd cn-series-deploy
```

### Requirements

The following are required to deploy the Terraform plans found in this repository:

* Panorama
  * [Panorama](https://www.paloaltonetworks.com/network-security/panorama) 10.0.0 or newer
  * Kubernetes plugin for Panorama version 1.0.0 or newer
  * Panorama must be [accessible](https://docs.paloaltonetworks.com/pan-os/9-1/pan-os-admin/firewall-administration/reference-port-number-usage/ports-used-for-panorama.html) from the Kubernetes cluster
* Terraform
  * [Terraform](https://www.terraform.io/downloads.html) 0.13.0 or newer
* Cloud CLI
  * [Google Cloud SDK](https://cloud.google.com/sdk)
  * [AWS Command Line Interface](https://aws.amazon.com/cli/)
  * [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)

Once these requirements have been satisfied, you can proceed to deploy a [[GKE|Deploy a GKE cluster]], [[EKS|Deploy an EKS cluster]], or [[AKS|Deploy an AKS cluster]] cluster.