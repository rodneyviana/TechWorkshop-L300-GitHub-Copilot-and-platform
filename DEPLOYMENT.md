# GitHub Actions deployment setup

This repository includes a workflow that builds the .NET app container from `src`, pushes it to Azure Container Registry, and deploys it to the existing Azure App Service defined in your infrastructure.

## Configure GitHub secrets
- **AZURE_CREDENTIALS**: Service principal JSON with access to the resource group and ACR.
  ```bash
  az ad sp create-for-rbac \
    --name github-actions-sp \
    --role contributor \
    --scopes /subscriptions/<subscription-id>/resourceGroups/<resource-group> \
    --json-auth
  ```
  Grant the service principal `AcrPush` on the registry if it is not covered by the scope above:
  ```bash
  az role assignment create \
    --assignee <appId from JSON> \
    --role AcrPush \
    --scope /subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.ContainerRegistry/registries/<acr-name>
  ```
  Add the JSON output as the `AZURE_CREDENTIALS` secret under **Settings → Secrets and variables → Actions → New repository secret**.

## Configure GitHub variables
Add repository variables under **Settings → Secrets and variables → Actions → Variables**:
- **AZURE_CONTAINER_REGISTRY_NAME**: Registry name without `.azurecr.io`.
- **AZURE_APP_SERVICE_NAME**: App Service name from your infra deployment.

## How the workflow runs
- File: `.github/workflows/deploy-container.yml`
- Triggers: push to `main`, pull requests targeting `main`, or manual run.
- It builds using `src/Dockerfile`; ensure that file matches your app's containerization.
- Image tags: `${{ github.sha }}` and `latest` pushed to `${{ vars.AZURE_CONTAINER_REGISTRY_NAME }}.azurecr.io` and deployed to the App Service.
