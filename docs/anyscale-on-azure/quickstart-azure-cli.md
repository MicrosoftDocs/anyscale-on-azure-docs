---
title: "Quickstart: Deploy Anyscale on Azure"
description: Deploy your first Anyscale cloud on Azure Kubernetes Service (AKS) by using the Azure CLI and the Azure portal. Create an AKS cluster, register it as an Anyscale cloud, and choose the bundled Traefik ingress controller or your own controller.
author: kaysieyu
ms.author: kaysieyu
ms.reviewer: mbender
ms.date: 11/17/2026
ms.service: azure-kubernetes-service
ms.topic: quickstart
ms.custom: references_regions
---

# Quickstart: Deploy Anyscale on Azure

This quickstart walks you through deploying Anyscale on an existing Azure Kubernetes Service (AKS) cluster. The portal can install a bundled Traefik ingress controller for you, or you can use your own controller, such as Envoy Gateway. By the end, you have a registered Anyscale cloud and are ready to run Ray workloads.

> [!TIP]
> To provision a complete environment with Terraform instead of following the manual steps in this quickstart, use a validated Anyscale on Azure Terraform example. A single `terraform apply` creates the AKS cluster, installs the gateway, and registers the cluster as an Anyscale cloud:
>
> - [Anyscale on AKS reference deployment](https://github.com/anyscale/terraform-kubernetes-anyscale-foundation-modules/tree/main/examples/azure/anyscale-on-azure): The recommended flow for most AKS users. It stands up a new AKS cluster by using only generally available Azure features and keeps preview features as opt-in flags.
> - [Anyscale on AKS Automatic](https://github.com/anyscale/terraform-kubernetes-anyscale-foundation-modules/tree/main/examples/azure/anyscale-on-azure-aks-automatic): The same deployment re-cut onto AKS Automatic, which manages node pools, ingress, and GPU drivers for you.

## Prerequisites and required tools

Before you begin, make sure you have:

- An Azure subscription with the Owner or Administrator role.
- Permission to create service principals from external Microsoft Entra tenants.
- Install the following tools locally. Use the latest version of each.
  - [Azure CLI](/cli/azure/install-azure-cli)
  - [kubectl](https://kubernetes.io/docs/tasks/tools/). Your version must be within one minor version of your AKS cluster. See the [Kubernetes version skew policy](https://kubernetes.io/releases/version-skew-policy/#kubectl).
  - [Helm](https://helm.sh/docs/intro/install/)
  - [Anyscale CLI](https://docs.anyscale.com/reference/quickstart-cli): `pip install anyscale`

## Configure your Azure subscription

Creating the service principal requires permission to create service principals from external Microsoft Entra tenants. Review the prerequisite above before you proceed.

### Create the Anyscale service principal

To establish trust with the Anyscale control plane, run the following command:

```azurecli
az ad sp create --id 086bc555-6989-4362-ba30-fded273e432b
```

### Register required resource providers

Check which providers are already registered:

```azurecli
# List registered providers
az provider list --query "[?registrationState=='Registered']" --output table
```

Register any of the following that aren't listed:

```azurecli
# Register required providers
for provider in Microsoft.Storage Microsoft.ManagedIdentity Microsoft.Authorization \
  Microsoft.Resources Microsoft.Network Microsoft.ContainerService \
  Microsoft.ContainerRegistry Microsoft.KubernetesConfiguration; do
  az provider register --namespace "$provider"
done
```

The portal flow creates an Azure Container Registry during cloud creation and installs the Anyscale operator as an AKS cluster extension. On a subscription that never used a container registry or cluster extensions, cloud creation fails if `Microsoft.ContainerRegistry` and `Microsoft.KubernetesConfiguration` aren't registered. A missing `Microsoft.KubernetesConfiguration` registration surfaces as an operator-extension `ResourceNotFound` error.

### Register the Anyscale resource provider

Register the `Anyscale.Platform` resource provider:

```azurecli
# Register the Anyscale resource provider
az provider register --namespace Anyscale.Platform
```

## Create Azure resources

You can also use existing resources if you have them. For example, if you already have an AKS cluster with OIDC issuer and workload identity enabled, you can skip to [Create an Anyscale cloud resource](#create-an-anyscale-cloud-resource).

### Create or select a resource group

You can use an existing resource group or create a new one in one of the [supported regions](supported-regions.md):

```azurecli
# Create a resource group
az group create \
  --name <resource-group> \
  --location <location>
```

### Create the AKS cluster

Before you create the cluster, confirm you have sufficient quota for the VM SKU you plan to use in your chosen region. Ray workloads require at least 4 vCPUs per worker node. `Standard_D4s_v5` or equivalent is a good starting point. Check your current quota:

```azurecli
# Check vCPU quota for the desired region and VM family
az vm list-usage --location <location> --query "[?contains(name.value, 'standardDSv5Family')]" -o table
```

If you need a quota increase, request one in the [Azure portal](https://portal.azure.com/#view/Microsoft_Azure_Capacity/QuotaMenuBlade).

Create the cluster with OIDC issuer and workload identity enabled:

```azurecli
az aks create \
  --resource-group <resource-group> \
  --name <aks-cluster-name> \
  --location <location> \
  --node-count 3 \
  --node-vm-size Standard_D4s_v5 \
  --enable-oidc-issuer \
  --enable-workload-identity \
  --generate-ssh-keys
```

After Azure creates the cluster, save the resource group name and cluster name. You'll need them later.

### Node pools and workload placement

By default, Ray head nodes and worker nodes share the default node pool. For production workloads, create dedicated AKS node pools for Ray workloads and use Kubernetes taints and tolerations to steer Ray pods to those nodes.

Apply a `NoSchedule` taint to the dedicated node pool to prevent non-Ray workloads from scheduling on it. Then configure matching tolerations in your Anyscale cluster configuration so Ray pods are admitted to the tainted pool. This setup keeps Ray workers isolated from operator and system pods on the default node pool.

For production deployments, pair dedicated node pools with [declarative compute configs](https://docs.anyscale.com/configuration/compute) to define instance types, resource requirements, and workload placement in code. This is the preferred approach for Anyscale on Azure.

For GPU workloads, you need a node pool backed by a GPU-capable VM SKU. If your subscription doesn't have sufficient GPU quota, [request a quota increase in the Azure portal](/azure/quotas/quickstart-increase-quota-portal) before creating the node pool.

For supported VM types and Ray sizing recommendations, see [Supported instance types](https://docs.anyscale.com/configuration/compute#supported-types) in the Anyscale documentation. To map model size to GPU memory for batch inference workloads, see [GPU costs and selection](https://docs.anyscale.com/llm/batch-inference/resource-allocation/cost-performance#gpu-costs).

For full details on creating and configuring AKS node pools, see [Manage node pools in AKS](/azure/aks/manage-node-pools).

## Accept the Anyscale agreement for CLI or template deployments

The portal **Create** flow accepts the Anyscale terms of use inline on the **Review + submit** tab. If you deploy the Anyscale cloud with the Azure CLI or an Azure Resource Manager (ARM) template instead of the portal, you must accept the agreement through the Anyscale Agreements API before you create the cloud. Anyscale gates cloud creation until the subscription has an active agreement.

The agreement is a subscription-scoped resource named `default` under the `Anyscale.Platform` resource provider. You accept it once per subscription. This section assumes you already registered the `Anyscale.Platform` resource provider and its feature flag in [Register the Anyscale resource provider](#register-the-anyscale-resource-provider).

<!-- DJS 18 Sep 2026: RP + DefaultFeature registration is owned by PR #61 (djs-260918-ga-spec-corrections), which adds a "Register the Anyscale resource provider" H3 earlier in this file. This section deliberately doesn't duplicate it and links to that anchor instead. Sequence this branch after #61 (stack on it, or rebase once it merges), since both edit this file. -->

<!-- DJS 18 Sep 2026: This documents the GA (2026-09) CLI/ARM path. GA cutover applied: the Public Preview include and the "during Preview" phrasing on the CLI read-only note are removed. The CLI-read-only / portal-only cloud-lifecycle limitation is retained as a standing limitation; confirm whether it's actually lifted at the 09-01 API GA, since this page's CLI/ARM cloud-deployment content implies CLI cloud deployment is now possible. Confirm section placement before publish. -->

> [!NOTE]
> The Terraform examples linked at the top of this quickstart accept the agreement for you through the `accept_anyscale_platform_agreement` variable. Follow the steps in this section only when you deploy without those examples.

### Review the agreement

Retrieve the agreement to review its terms and status. Replace `<subscription-id>` with your subscription ID and remove the angle brackets:

```azurecli
az rest \
  --method GET \
  --url "https://management.azure.com/subscriptions/<subscription-id>/providers/Anyscale.Platform/agreements/default?api-version=2026-09-01"
```

The response includes an `agreementLink` property that points to the terms of use. It also includes a `status` property that reads `Pending` until you accept.

### Accept the agreement

Accept the agreement with a PUT request to the same URL:

```azurecli
az rest \
  --method PUT \
  --url "https://management.azure.com/subscriptions/<subscription-id>/providers/Anyscale.Platform/agreements/default?api-version=2026-09-01" \
  --body '{"properties":{}}'
```

<!-- DJS 18 Sep 2026: Accept verb confirmed by Daniel Arrizza in #azure-internal-dev (2026-09-18): PUT is the GA path, POST /accept is deprecated. https://anyscale.enterprise.slack.com/archives/C09UDKEEJTD/p1789746342814339 -->

### Confirm the agreement is active

Acceptance isn't immediately consistent. Check the agreement status until it reads `Active`:

```azurecli
az rest \
  --method GET \
  --url "https://management.azure.com/subscriptions/<subscription-id>/providers/Anyscale.Platform/agreements/default?api-version=2026-09-01" \
  --query properties.status -o tsv
```

When the command returns `Active`, the subscription is ready. If you create the Anyscale cloud before the agreement is `Active`, the deployment fails. Accept the agreement, wait for `Active`, then create the cloud.

## Create an Anyscale cloud resource

In this section, you create an Anyscale cloud resource in the Azure portal and link it to your AKS cluster. The Anyscale cloud resource represents the cluster in the Anyscale control plane and allows you to run Ray workloads on it.

> [!NOTE]
> The Anyscale Operator is also available through Azure Marketplace, but Anyscale doesn't recommend that route. Use the Anyscale Clouds Resource Provider in the Azure portal instead.

In the [Azure portal](https://portal.azure.com), search for **Anyscale clouds** in the global search bar and select **Anyscale clouds** under **Services** from the results.

:::image type="content" source="media/quickstart/quickstart-anyscale-clouds-landing.png" alt-text="Anyscale clouds page in the Azure portal showing a list of existing Anyscale cloud resources.":::

Select **Create**. In the **Create Anyscale Operator** pane, complete the following steps:

1. On the **Basics** tab, enter or select the following information:

   - **Subscription**: Select the Azure subscription where you created your AKS cluster.
   - **Resource group**: Select the resource group where you created your AKS cluster.
   - **Cloud name**: Enter a unique name for your Anyscale cloud. This is the name that appears in the Anyscale console and CLI.
   - **Region**: Select the same region where you created your AKS cluster.
   - **Cluster**: Select the AKS cluster you created.

   :::image type="content" source="media/quickstart/quickstart-create-basics-filled.png" alt-text="Basics tab with subscription, resource group, cloud name, region, and AKS cluster filled in.":::

   Select **Next**.

1. On the **Infrastructure settings** tab, the portal prepopulates a **Storage account name** and **Anyscale operator identity name**. Accept the defaults or enter custom names. Select **Next**.

1. On the **Container registry** tab, select an **ACR mode**:

   - **Create new ACR** (default): The portal prepopulates a name. Accept the default or enter a custom name. Role assignments are configured automatically.
   - **Use Existing ACR**: Select an existing ACR from the dropdown. Role assignments are configured automatically.
   - **No ACR**: Skip ACR configuration. You can [configure container image builds](configure-container-image-builds.md) later.

   > [!NOTE]
   > This ACR is used exclusively for Anyscale container image builds. To configure your cluster to pull Ray images from a different registry, see [Configure a custom container image registry](https://docs.anyscale.com/container-image/image-registry) in the Anyscale documentation.

   Select **Next**.

1. On the **Networking** tab, under **Install ingress controller**, choose how Anyscale reaches workspaces, jobs, and services:

   - **Install the bundled Traefik ingress controller (quick start)** (default): The operator installs Traefik and creates a public load balancer for it. Anyscale publishes DNS for each endpoint. You don't need to do any extra setup after the deployment.
   - **Use my own ingress or Gateway API controller**: You install and configure the controller yourself after the deployment. To use Envoy Gateway, follow [Install the Envoy Gateway controller](#install-the-envoy-gateway-controller).

   Select **Next**.

1. On the **Support plan** tab, review the support tier for your Anyscale cloud. This value is fixed and can't be changed. For details, see [Support model](support-model.md). Select **Next**.

1. On the **Tags** tab, optionally add name/value pairs to categorize resources for billing and cost management. Select **Next**.

1. On the **Review + submit** tab, review the Marketplace terms of use. It can take a moment for validation to complete. After validation passes, select **Create**.

The portal creates the required storage, managed identity, container registry, and service account, and installs the Anyscale Kubernetes operator. The deployment takes about 5–8 minutes. Wait for it to finish before you proceed.

## Assign access to your team

After cloud creation completes, you and any teammates who need to create workspaces, jobs, or services must hold the **Anyscale Platform Contributor** role on the cloud resource. Subscription Owner or Contributor permissions on the underlying Azure resources don't carry over to the Anyscale resource provider. Workload operations require an explicit Anyscale platform role.

To assign the role, navigate to your Anyscale cloud resource in the Azure portal, select **Access control (IAM)** > **Add** > **Add role assignment**, and assign **Anyscale Platform Contributor** to the appropriate users, groups, or service principals.

For the full list of Anyscale platform roles and the resource-provider actions they control, see [Identity and access](identity-access.md#azure-built-in-roles-for-anyscale).

> [!NOTE]
> Skipping this step can cause workspace, job, or service creation to fail with a `404` error. Azure Resource Manager returns 404 instead of 403 when the caller doesn't have `read` permission on the parent Anyscale cloud resource.

## Get AKS credentials

Run the following command to configure your local `kubectl` to connect to the AKS cluster. Replace the placeholders with your resource group and cluster name:

```bash
az aks get-credentials \
  --resource-group <azure-resource-group-name> \
  --name <aks-cluster-name> \
  --overwrite-existing
```

Confirm the Anyscale operator is running:

```bash
kubectl get pods -n anyscale-operator
```

The operator pod should show a status of `Running`.

## Install the Envoy Gateway controller

If you selected **Install the bundled Traefik ingress controller (quick start)** on the **Networking** tab, skip this section and go to [Verify the deployment](#verify-the-deployment).

> [!IMPORTANT]
> Anyscale on Azure requires an ingress or gateway controller in your AKS cluster. Anyscale uses the controller to reach the Ray head node for the dashboard, terminal, Jupyter, VS Code, and Anyscale Services requests. This section installs Envoy Gateway as your own controller. Without a controller, workspace creation fails with a connectivity timeout. For details, see [Ingress or gateway controller requirement](networking.md#ingress-or-gateway-controller-requirement).

The Gateway configuration references two TLS certificate secrets that Anyscale provisions automatically, but at different times:

- `anyscale-<cloud-resource-id>-certificate` covers head node access and exists after operator installation.
- `anyscale-svc-<cloud-resource-id>-certificate` covers service access and doesn't exist until your first Anyscale service runs.

Both secret names include your Cloud Resource ID. The following table shows where to find the identifiers this section uses:

| Identifier | Format | Where to find it | Used for |
|---|---|---|---|
| **Cloud ID** | `cld_*` | `anyscale cloud list` or the Anyscale console | `anyscale cloud verify --id` |
| **Cloud Resource ID** | `cldrsrc_*` | Anyscale console, cloud settings page | TLS cert secret names in `gateway.yaml` |

Throughout this section, replace underscores in the Cloud Resource ID with hyphens: `cldrsrc-<id>`.

### Install Envoy Gateway

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.7.0 \
  --namespace envoy-gateway-system \
  --create-namespace

kubectl wait --for=condition=available deployment/envoy-gateway \
  -n envoy-gateway-system --timeout=120s
```

### Create and apply envoyproxy.yaml

```yaml
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: EnvoyProxy
metadata:
  name: envoy-proxy
  namespace: envoy-gateway-system
spec:
  provider:
    type: Kubernetes
    kubernetes:
      envoyService:
        type: LoadBalancer
        annotations:
          service.beta.kubernetes.io/azure-load-balancer-internal: "false"
```

```bash
kubectl apply -f envoyproxy.yaml
```

### Create and apply gatewayclass.yaml

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
  parametersRef:
    group: gateway.envoyproxy.io
    kind: EnvoyProxy
    name: envoy-proxy
    namespace: envoy-gateway-system
```

```bash
kubectl apply -f gatewayclass.yaml
```

### Create and apply gateway.yaml

Replace `<cloud-resource-id>` with your Cloud Resource ID from the table above, converting underscores to hyphens, for example `cldrsrc-<id>`.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: gateway
  namespace: anyscale-operator
spec:
  gatewayClassName: eg
  listeners:
  - name: http
    port: 80
    protocol: HTTP
    allowedRoutes:
      namespaces:
        from: Same
  - name: https
    port: 443
    protocol: HTTPS
    hostname: '*.i.azure.anyscaleuserdata.com'
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        name: anyscale-<cloud-resource-id>-certificate
    allowedRoutes:
      namespaces:
        from: Same
  - name: https-session
    port: 443
    protocol: HTTPS
    hostname: '*.s.azure.anyscaleuserdata.com'
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        name: anyscale-svc-<cloud-resource-id>-certificate
    allowedRoutes:
      namespaces:
        from: Same
```

```bash
kubectl apply -f gateway.yaml
```

> [!NOTE]
> Anyscale doesn't provision the `anyscale-svc-<cloud-resource-id>-certificate` secret until your first service runs. It might not exist when you apply this configuration. The `kubectl apply` command succeeds regardless. Kubernetes processes the `https-session` listener and picks up the secret automatically once Anyscale provisions it.

After applying, retrieve the load balancer address:

```bash
kubectl get gateway gateway -n anyscale-operator -o jsonpath='{.status.addresses[0].value}'
```

### Configure the Anyscale operator with gateway settings

Update the operator extension configuration. Replace `<aks-cluster-name>`, `<resource-group>`, and `<gateway-lb-address>` with your values:

```azurecli
az k8s-extension update \
  --cluster-name <aks-cluster-name> \
  --resource-group <resource-group> \
  --cluster-type managedClusters \
  --name anyscaleoperator \
  --yes \
  --configuration-settings \
    networking.gateway.enabled=true \
    networking.gateway.name=gateway \
    networking.gateway.className=eg \
    networking.gateway.namespace=anyscale-operator \
    "networking.gateway.apiVersion=gateway.networking.k8s.io/v1" \
    networking.gateway.hostname=<gateway-lb-address>
```

This command updates only the gateway settings. The update preserves all other operator configuration set during portal installation.

Anyscale on Azure installs the operator as an AKS extension, not a standalone Helm release. Use `az k8s-extension update --configuration-settings` to pass Helm values to the operator. Don't use the Helm CLI directly to configure the operator.

## Verify the deployment

After the deployment finishes and your ingress or gateway controller is running, verify that your Anyscale cloud is healthy and can communicate with the operator.

1. Set the Anyscale console URL and sign in:

   ```bash
   export ANYSCALE_HOST=https://console.azure.anyscale.com
   anyscale login
   ```

   To avoid setting `ANYSCALE_HOST` each session, add the export to your shell configuration file (`.bashrc` or `.zshrc`) and start a new shell.

1. Set your `kubectl` context to the correct cluster:

   ```bash
   kubectl config use-context <aks-cluster-name>
   ```

1. Find your cloud ID from the Anyscale console or by running:

   ```bash
   anyscale cloud list
   ```

   The cloud ID has the format `cld_*`.

1. Verify the cloud:

   ```bash
   anyscale cloud verify --id <cloud-id>
   ```

   The CLI prompts you to select your `kubectl` context and confirm the operator namespace. After you confirm, a healthy cloud returns output similar to:

   ```plaintext
   Overall Result: ALL 1 cloud resources verified successfully
   ```

> [!NOTE]
> The Anyscale CLI supports only read operations against Azure cloud resources. Manage clouds and cloud resources through the Anyscale Clouds Resource Provider in the Azure portal. For details, see [Limitations](overview.md#limitations).


## Run your first workload

Now that your cloud is set up and verified, you can run a Ray job on it. Create a simple Ray program and submit it as a job through the Anyscale CLI.

1. Create a file named `main.py`:

   ```python
   import ray
   import time

   num_ray_tasks = 5

   @ray.remote
   def process(x):
       if x == (num_ray_tasks - 1):
           print("Hello from one of the Running Ray Tasks!")
           time.sleep(200)
       return x * 2

   result = ray.get([process.remote(x) for x in range(num_ray_tasks)])
   print("The job result is", result)
   ```

1. Create a file named `job.yaml` in the same directory:

   ```yaml
   name: my-first-job
   working_dir: .
   entrypoint: python main.py
   max_retries: 1
   ```

1. Submit the job, using the cloud name as it appears in the Anyscale console or `anyscale cloud list` (it starts with `/subscriptions/`):

   ```bash
   anyscale job submit -f job.yaml --cloud <cloud-name>
   ```

   The command returns a URL to track job status and view output in the Anyscale console.

> [!NOTE]
> `anyscale job submit` uploads your local `working_dir` to the cloud's Azure Blob storage account from the machine where you run the command. When that storage account restricts access to a virtual network, the upload fails unless the machine has connectivity to that network. Run the command from inside the virtual network or from a peered network.

## Clean up resources

The Anyscale operator runs in your AKS cluster and terminates your workloads. If you delete the AKS cluster or its resource group first, your workloads can't terminate. Complete the following steps, in order, to remove the resources you created in this quickstart:

1. In the [Anyscale console](https://console.azure.anyscale.com), stop any running jobs, workspaces, and services associated with the cloud.
1. In the Azure portal, navigate to **Anyscale clouds**, select the cloud resources to delete, and select **Delete**. If you follow this guide, there should only be one cloud resource.
1. In the Azure portal, navigate to **Anyscale clouds**, select the cloud to delete, and select **Delete**.
1. In the Azure portal, navigate to your AKS cluster and select **Delete**.
1. If you created a resource group specifically for this quickstart, navigate to it in the Azure portal and select **Delete resource group** to remove any remaining resources.

If you can't delete a resource through the portal, open a support request through the Azure portal. For details, see [Support model](support-model.md).

## Add a second cloud resource

An Anyscale cloud can include multiple AKS clusters through cloud resources. Each cloud resource represents one AKS cluster, so you can run Ray workloads across different configurations within the same cloud.

To add another cloud resource to an existing Anyscale cloud, use the Azure portal:

1. Navigate to the **Anyscale clouds** page and select your cloud from the list.
1. Select **Resources** to expand the menu, then select **Cloud Resources**.
1. Select **Create** and follow the setup wizard.

## Next steps

> [!div class="nextstepaction"]
> [Architecture overview](architecture.md)

- [Networking](networking.md)
- [Identity and access](identity-access.md)
- [Configure container image builds for an existing cloud](configure-container-image-builds.md)
- [Supported regions](supported-regions.md)
- [Configure head node fault tolerance](https://docs.anyscale.com/administration/resource-management/head-node-fault-tolerance) before running production Anyscale Services
