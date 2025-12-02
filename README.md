# cpp-project-template

Project template for C++ for use with VSCode Dev Container plugin.

## Initial setup

Install Conan profiles and templates

```
$ conan config install conan-config
```

## Create your project

```
$ mkdir hello; cd hello
$ conan new cmake_exe -d name=hello -d version=0.0.1
$ conan create . --profile x86_64-clang-release --build=missing
```

## Change image

```
$ docker run --rm -i -v $(pwd)/.devcontainer/hadolint.yaml:/.config/hadolint.yaml \
  ghcr.io/hadolint/hadolint < .devcontainer/Dockerfile

$ docker buildx build .devcontainer/
```
