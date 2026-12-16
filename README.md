# setup-docker-mirror

A GitHub Actions step for jobs that use Docker on GitHub-hosted runners. Docker Hub rate-limits anonymous pulls by IP
address (100 pulls per 6 hours), and the runners share addresses, so builds fail with `429 Too Many Requests`.

This step:

1. points the runner's Docker daemon at a Docker Hub mirror (Google's `mirror.gcr.io` by default). Every
   `docker pull` / `docker run`, `docker/setup-qemu-action`, Testcontainers and the BuildKit container image itself go
   through it. A pull the mirror can't serve falls back to Docker Hub;
2. logs in to Docker Hub when given a user name and an access token (`docker/login-action`), so a fallback pull counts
   against the account, not the shared address;
3. outputs a `buildkitd.toml` for `docker/setup-buildx-action`, so the builds' own `FROM` pulls use the mirror too.

```yaml
- name: Docker Hub mirror and login
  id: mirror
  uses: PlayGrifball/setup-docker-mirror@<full commit sha>
  with:
    username: ${{ secrets.DOCKERHUB_USERNAME }}
    password: ${{ secrets.DOCKERHUB_TOKEN }}

- uses: docker/setup-buildx-action@<sha>
  with:
    buildkitd-config-inline: ${{ steps.mirror.outputs.buildkitd-config }}
```

Without `username`/`password` (a pull request from a fork has no secrets) it only sets the mirror. On a runner without
sudo (a container job) the daemon is left alone and the step warns.
