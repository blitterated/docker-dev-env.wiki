### To really, really prune all cached layers used by docker build

```sh
docker build prune -af
```

Reference:
[docker builder prune](https://docs.docker.com/engine/reference/commandline/builder_prune/)