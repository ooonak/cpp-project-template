# cpp-project-template
Project template for C++

## Chage image

```
$ docker run --rm -i -v $(pwd)/.devcontainer/hadolint.yaml:/.config/hadolint.yaml \
  ghcr.io/hadolint/hadolint < .devcontainer/Dockerfile

$ docker buildx build .devcontainer/
```