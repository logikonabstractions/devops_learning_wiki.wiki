This document summarises security issues & best pratices.

# What goes where?

## Golden rules:
* Human uses it: keep it locally
* App uses it: secret manager

## Human-access stuff

Such as SSH private keys, aws-cli keys, things that app doesn't care about. Also `terraformer` user for IAM.

* Keep in: local machine (e.g. a single dev's access stuff). `~/.aws/`, `~/.ssh1`

## App & runtime

Such as DB passwords, API keys, signing keys.

* Keep in: AWS SSM parameter store, Secret manager
* Read by: apps at runtime via IAM user