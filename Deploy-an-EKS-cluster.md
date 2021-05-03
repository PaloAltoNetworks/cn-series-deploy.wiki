The `/eks` folder contains a Terraform plan that deploys a Kubernetes cluster in Amazon's Elastic Kubernetes Service (EKS).  The cluster design meets the minimum requirements to support a CN-Series Next-Generation Firewall and will span across multiple availability zones for maximum redundancy and scalability.

![multi az cluster](https://d1.awsstatic.com/partner-network/QuickStart/datasheets/amazon-eks-on-aws-architecture-diagram.7fdf06380021e6dc7c622d298d99e3c1154163bc.png)

### Usage
1. Configure the AWS CLI with your credentials.
```bash
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: ENTER
```

2. Create a `terraform.tfvars` file and add the following variables and their associated values.
```bash
location     = ""                            # The AWS region
ssh_key_name = ""                            # The contents of your SSH public key
```

3. Initialize the Terraform providers.
```bash
$ terraform init
```

4. Validate the Terraform plan.
```bash
$ terraform plan
```

5. Apply the Terraform plan.
```bash
$ terraform apply
```

6. Update the kubeconfig file with the new cluster's information.
```bash
$ aws eks update-kubeconfig --name $(terraform output eks_cluster_name)
```

7. Verify the cluster nodes have been built and are in a **Ready** status.
```bash
$ kubectl get nodes
NAME                                           STATUS   ROLES    AGE   VERSION
ip-192-168-42-180.us-west-2.compute.internal   Ready    <none>   42m   v1.14.9
ip-192-168-67-38.us-west-2.compute.internal    Ready    <none>   42m   v1.14.9
```

8. You are now ready to [[deploy the CN‐Series Firewall | Deploy the CN‐Series Firewall]].
