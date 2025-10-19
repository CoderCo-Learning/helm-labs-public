# Install Helm

The Helm community provides the ability to install Helm using popular package managers like macOS and Windows. 

## Homebrew (macOS)

`brew install helm`

## Chocolatey (Windows)

`choco install kubernetes-helm`

## Binary Install (Linux)

1. Download your desired version from the [repo](https://github.com/helm/helm/releases)
2. Unpack the zip file
   * `tar -zxvf helm-v3.0.0-linux-amd64.tar.gz`
3. Find the helm binary and move it to the desired location
   * `mv linux-amd64/helm /usr/local/bin/helm`

[Source Documentation](https://helm.sh/docs/intro/install/).