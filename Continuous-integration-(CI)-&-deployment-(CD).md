## Troubleshooting preview and production build issues

Sometimes, it makes sense to build and run the Docker image locally for troubleshooting purposes.
If a build is failing in the preview (Netlify) or production (Github) deployment, but the issue can't be replicated in a local Docusaurus build, follow these steps:
1. **Check the Netlify and Github build logs**
   - Netlify is responsible for the preview deployment, and Github workflows are responsible for the production deployment.
   - Since the `docs` repo is public, all Github users should have access to its build logs.
   - Netlify logs are restricted and users must be added by an administrator.
2. **Build and run the Docker image locally**: see below

## Build and run Docker image locally

Build the docs from the `Dockerfile` included in the repository using the following commands.

> [!warning]
> The following commands allocate **6gb** (6114mb) of memory to Node for the `docker run` operation, which starts the local version of the site application. Ensure you have sufficient available memory before proceeding.

Run the following commands sequentially:

```bash
docker build -t swdocs .
docker run -d -p 80:80 --name swdocs_run swdocs -e NODE_OPTIONS="--max-old-space-size=6114"
open http://localhost # for mac
```

Or run the this equivalent, single command:

```
docker build -t swdocs . && docker run -e NODE_OPTIONS="--max-old-space-size=6114" -d -p 80:80 --name swdocs_run swdocs && open http://localhost
```
