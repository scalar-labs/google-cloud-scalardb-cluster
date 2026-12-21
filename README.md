# ScalarDB Cluster in Google Marketplace (Kubernetes Apps)

## For users

See [README](./premium/docs/README.md).

## For developers in Scalar, Inc.

### Prerequisites

- Install [crane](https://github.com/google/go-containerregistry/blob/main/cmd/crane/README.md) to add annotation to container images.

### Premium

#### Push ScalarDB Cluster container image

Note: We release container image manually for now. In the future, we will release it automatically by using GitHub Actions in the `scalardb-cluster` repository.

1. Clone the ScalarDB Cluster repository.

    ```console
    git clone --depth 1 --branch v3.20.2 https://github.com/scalar-labs/scalardb-cluster.git
    ```

1. Navigate to the `scalardb-cluster/` directory.

    ```console
    cd ./scalardb-cluster/
    ```

1. Build a container image.

    ```console
    GPR_USERNAME={your GitHub username} \
    GPR_PASSWORD={your GitHub PAT} \
    ./gradlew \
      -PenableMetering \
      -Pgoogle \
      :meter:buildPremiumImage
    ```

    Note: See [README](https://github.com/scalar-labs/scalardb-cluster/blob/main/meter/README.md) of the ScalarDB Cluster repository for more details.

1. Rename the container image name.

    ```console
    docker tag \
      ghcr.io/scalar-labs/scalardb-cluster-node-google-premium:3.20.2 \
      us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/scalardb-cluster-node-google-premium:3.20.2
    ```

1. Push the container image.

    ```console
    docker push us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/scalardb-cluster-node-google-premium:3.20.2
    ```

1. Add an annotation to the pushed image.

    ```console
    crane mutate \
      --annotation "com.googleapis.cloudmarketplace.product.service.name=services/scalardb-cluster-enterprise-premium.endpoints.scalarlabs-public.cloud.goog" \
      --tag us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/scalardb-cluster-node-google-premium:3.20.2 \
      us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/scalardb-cluster-node-google-premium:3.20.2
    ```

1. Check if the annotation `com.googleapis.cloudmarketplace.product.service.name` is added.

    ```console
    docker buildx imagetools inspect \
      us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/scalardb-cluster-node-google-premium:3.20.2 \
      --raw \
      | jq .annotations
    ```

1. Add a minor version tag.

    ```console
    crane tag us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/scalardb-cluster-node-google-premium:3.20.2 3.20
    ```

1. Navigate to the root directory of the `google-cloud-scalardb-cluster` repository for the next step.

    ```console
    cd "$(git -C "$(git rev-parse --show-toplevel)/.." rev-parse --show-toplevel)"
    ```

#### Copy a Helm chart of ScalarDB Cluster

1. Clone the Helm Chart repository.

    ```console
    git clone --depth 1 --branch scalardb-cluster-1.14.0 https://github.com/scalar-labs/helm-charts.git
    ```

1. Remove old charts if exists.

    ```console
    rm -rf ./premium/chart/scalardb-cluster/
    ```

1. Copy the `scalardb-cluster` chart.

    ```console
    cp -pr ./helm-charts/charts/scalardb-cluster/ ./premium/chart/
    ```

1. Build a dependency of the ScalarDB Cluster chart.

    ```console
    helm dependency build ./premium/chart/scalardb-cluster/
    ```

#### How to release premium manually

1. Navigate to the `premium/` directory.

    ```console
    cd premium
    ```

1. Build a deployer container image.

    ```console
    docker build -t us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/deployer:3.20.2 .
    ```

1. Push the deployer container image.

    ```console
    docker push us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/deployer:3.20.2
    ```

1. Add an annotation to the pushed deployer image.

    ```console
    crane mutate \
      --annotation "com.googleapis.cloudmarketplace.product.service.name=services/scalardb-cluster-enterprise-premium.endpoints.scalarlabs-public.cloud.goog" \
      --tag us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/deployer:3.20.2 \
      us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/deployer:3.20.2
    ```

1. Check if the annotation `com.googleapis.cloudmarketplace.product.service.name` is added.

    ```console
    docker buildx imagetools inspect \
      us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/deployer:3.20.2 \
      --raw \
      | jq .annotations
    ```

1. Add a minor version tag.

    ```console
    crane tag us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/deployer:3.20.2 3.20
    ```

1. Run a verification process.

    ```console
    mpdev verify --deployer=us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/deployer:3.20.2
    ```

#### How to deploy in the actual GKE environment

1. Create a namespace.

    ```console
    kubectl create ns premium
    ```

1. Deploy PostgreSQL as the backend database for testing.

    ```console
    kubectl apply -n premium -f ./tests/test-manifests/chart/templates/postgresql.yaml
    ```

1. Deploy to an actual GKE cluster. The ScalarDB Cluster node properties in this command are for testing purposes only; they connect to the PostgreSQL that you deployed in the previous step.

    ```console
    mpdev install \
      --deployer=us-central1-docker.pkg.dev/scalarlabs-public/scalardb-cluster-enterprise-premium/deployer:3.20.2 \
      --parameters='{
        "name": "premium",
        "namespace": "premium",
        "googleReportingSecret": "gs://cloud-marketplace-tools/reporting_secrets/fake_reporting_secret.yaml",
        "scalardbCluster.image.pullPolicy": "Always",
        "scalardbCluster.scalardbClusterNodeProperties": "scalar.db.cluster.membership.type=KUBERNETES\nscalar.db.cluster.membership.kubernetes.endpoint.namespace_name=${env:SCALAR_DB_CLUSTER_MEMBERSHIP_KUBERNETES_ENDPOINT_NAMESPACE_NAME}\nscalar.db.cluster.membership.kubernetes.endpoint.name=${env:SCALAR_DB_CLUSTER_MEMBERSHIP_KUBERNETES_ENDPOINT_NAME}\nscalar.db.storage=jdbc\nscalar.db.contact_points=jdbc:postgresql://postgresql.premium.svc.cluster.local:5432/postgres\nscalar.db.username=postgres\nscalar.db.password=postgres\nscalar.db.sql.enabled=true\nscalar.db.cluster.auth.enabled=true"
      }'
    ```

    Note: You can see the details on the fake reporting secret in the [Getting a Reporting Secret for Testing](https://github.com/GoogleCloudPlatform/marketplace-k8s-app-tools/blob/master/docs/billing-integration.md#getting-a-reporting-secret-for-testing) page.

### Standard

We will release the standard edition in the future.
