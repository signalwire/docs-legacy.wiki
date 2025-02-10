## Docker

Build the docs from the `Dockerfile` included in the repository using the following commands.

Run the following commands sequentially:

> [!warning]
> The following commands allocate **6gb** (6114mb) of memory to Node for the `docker run` operation, which starts the local version of the site application. Ensure you have sufficient available memory before proceeding.

```bash
docker build -t swdocs .
docker run -d -p 80:80 --name swdocs_run swdocs -e NODE_OPTIONS="--max-old-space-size=6114"
open http://localhost # for mac
```

Or run the this equivalent, single command:

```
docker build -t swdocs . && docker run -e NODE_OPTIONS="--max-old-space-size=6114" -d -p 80:80 --name swdocs_run swdocs && open http://localhost
```
