The configuration file is the base for all environments. This document outlines the syntax and available settings.

```yaml
name: Example Configuration
paths:
  stacks: ./stacks
stacks:
  gateway:
    configuration:
      url: git@github.com:msplat/example-configuration.git
      environment: default
      branch: master
```
