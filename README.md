# Kohlex Organization Workflows

This repository contains reusable GitHub Actions workflows for the Kohlex organization.

## Available Workflows

### deploy-static-site.yml

A reusable workflow for deploying static websites to the Kohlex EC2 infrastructure.

#### Usage

In your repository, create `.github/workflows/deploy.yml`:

```yaml
name: Deploy My Site

on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: Kohlex/.github/.github/workflows/deploy-static-site.yml@main
    with:
      container_name: my-site-web
      port: "3004"
    secrets: inherit
```

#### Required Inputs

- `container_name`: Name for the Docker container (e.g., "redline-web")
- `port`: Port to expose the container on (e.g., "3004")
- `web_dir`: (optional) Directory containing Dockerfile, defaults to "web"

#### Required Secrets

- `EC2_SSH_KEY`: Organization secret containing the SSH key for EC2 access

## Setup Instructions

1. Ensure `EC2_SSH_KEY` is configured as an organization secret
2. Grant repository access to the organization secret
3. Create a `web/` directory with your Dockerfile and static files
4. Reference this workflow from your repository