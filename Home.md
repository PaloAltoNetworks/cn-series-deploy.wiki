### Welcome to the cn-series-deploy documentation wiki!

This repository contains Terraform plans to assist with the deployment of a Kubernetes cluster in GKE, EKS, or AKS that meets the minimum requirements for hosting a CN-Series Firewall.  It provides a CN-Series deployment plan and a sample PHP guestbook application that can be protected.

Let's [[get started|Getting Started]]!

1. First, let's review the [[Requirements|Getting Started#Requirements]]
2. Next, let's deploy our [[GKE|Deploy a GKE cluster]], [[EKS|Deploy an EKS cluster]], or [[AKS|Deploy an AKS cluster]] cluster.
3. Once the cluster is deployed and we have our credentials, we can deploy the [[CN-Series Firewall| Deploy the CN‐Series Firewall]].
4. With the firewall deployed, we are now able to extract the credentials for the plugin service account and [[configure the Kubernetes plugin|Configure the Kubernetes plugin]].
4. Lastly, let's deploy a [[sample application|Deploy a sample application]] to our cluster and use the CN-Series Firewall to protect it.

