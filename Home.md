# Htsget-rs Helm Chart local development environment

Here are instructions for setting up a local development environment for the htsget-rs Helm chart.

## Local k8s environment

Any tool will do but here we will adopt [k3d](https://k3d.io/v5.6.3/) for the development environment because it very light on resources and it is used by the repository's integration tests.
To install k3d run:
```sh
curl -s -L https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | sudo bash
```

### Setting up the environment and starting the k3d cluster on Ubuntu

1. Start k3d as follows:

```sh
k3d cluster create sda --image=rancher/k3s:"v1.29.3"-k3s1 --volume "$PWD"/.github/integration/test-data:/htsget
```
where you can choose the k8s version as you wish on the above. 
To use ingress features we will modify the `/etc/hosts` file with the domains we'd like to connect to. It takes a while for the ingress controller of k3d to become ready but when it does:

```sh
clusterIP=$(kubectl -n kube-system get svc traefik -o jsonpath='{..ingress[0].ip}')
```

and

```sh
echo -e  "$clusterIP htsget.local\n$clusterIP data-server.local\n$clusterIP minio-example.local\n" | sudo tee -a /etc/hosts
```

should add the default values for the domains of the ticket server, data server and s3 storage backend to the `/etc/hosts` file as found in the `values.yaml` file.

When you are done with testing, you can cleanup `/etc/hosts` manually and destroy the cluster with:

```sh
k3d cluster delete sda
```

### Dependencies

To test all features of htsget-rs you will need to run the following command to install the necessary cli tools and k8s resources:

```sh
bash .github/integration/scripts/dependencies.sh
```

This will install the latest version of `crypt4gh` and `mc` cli tools and deploy cert-manager and minio in the cluster along with the necessary resources for the tests.

### Installing the htsget-rs helm chart

Run `helm install htsget charts/htsget-rs` to install the  `htsget-rs` chart.

You can use the `kubectl get pods` command to see the kubernetes pods come online. After that, you can verify the deployment with `curl -s http://htsget.local/reads/service-info`.

Remove the chart with `helm uninstall htsget`.

### Testing other deployment configurations:

To check that the chart deploys correctly in different configuration modes, you can run the following commands:

```sh
.github/integration/scripts/deploy_charts.sh <enable_TLS> <configuration_mode>
```

For example, to test the data server functionality, you can use the following command to deploy htsget-rs:

```sh
bash .github/integration/scripts/deploy_charts.sh false dataserver
```

You can then run the following command to test the data server functionality:

```sh
curl http://htsget.local/reads/bam/htsnexus_test_NA12878
```

to get the ticket and then:

```sh
curl http://data-server.local/bam/htsnexus_test_NA12878.bam -o htsnexus_test_NA12878.bam
```

to download the data.

See https://github.com/umccr/htsget-rs/tree/main/htsget-config for more information on different configurations.
