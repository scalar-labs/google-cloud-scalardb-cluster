FROM gcr.io/cloud-marketplace-tools/k8s/deployer_helm/onbuild

COPY tests/schema.yaml /data-test/schema.yaml
COPY tests/test-manifests/chart /tmp/test/chart
RUN mkdir -p /data-test/chart \
    && tar -czf /data-test/chart/chart.tar.gz -C /tmp/test chart \
    && rm -rf /tmp/test
