# Athean's Internal Crawl4AI

This is an internally maintained version of [crawl4ai](https://github.com/athean-1/crawl4ai).

## Overview

We maintain this fork to ensure compatibility with our internal scraping infrastructure while keeping up with the latest improvements from the main crawl4ai repository.

## Development Workflow

### Branch Strategy

- **Main Branch**: We try to keep our main branch up to date with the main branch from crawl4ai
- **Custom Features**: Any customizations we make should be kept on separate branches
- **Rebasing**: Try to rebase with main often to stay current with upstream changes

### Compatibility Requirements

Crawl4AI is actively maintained, so ensure that all new changes are backwards compatible with the scraping code in our:

- `athean-backend`
- `athean-data`

## Build and Deployment Scripts

### `build_push` Script

This script can be run locally or from a GitHub workflow to:

- Take the latest code from the `BRANCH_NAME`
- Deploy it to our production internal crawl4ai cluster on ECS

**Usage:**

```bash
./build_push
```

### `local_build` Script

This script can be run locally to:

- Take the latest code from the `BRANCH_NAME`
- Build and start a local Docker container for testing functionality

**Usage:**

```bash
./local_build
```

## Local Development

### Prerequisites

- Docker Desktop properly configured
- Local environment set up

### Local Testing

- **Port**: The local container runs on port `11235`
- **Playground**: Access the playground at `localhost:11235/playground`
- **API Endpoints**: Make requests to endpoints using `localhost:11235/md` (and other endpoints)

### Best Practices

1. **Build Locally First**: Always build locally before deploying
2. **Test Integration**: Test the scraping utility functions in `athean-backend` and `athean-data` with `localhost:11235`
3. **Verify Compatibility**: Ensure changes won't break any of our existing code

### Important Note

Currently, if the environment is not production, it will make requests to `localhost:8777` → **THIS IS STILL MAKING REQUESTS TO THE PROD SERVER, just through a local tunnel**

## Configuration

### Branch Configuration

Update the `BRANCH_NAME` in the following scripts according to your working branch:

- `local_build`
- `build_push`

## Contributing

When making changes:

1. Create a feature branch from main
2. Make your changes
3. Test locally using the `local_build` script
4. Ensure backwards compatibility with existing scraping code
5. Rebase with main regularly
6. Update `BRANCH_NAME` in scripts when switching branches
