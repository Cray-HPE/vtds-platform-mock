# vtds-platform-mock

A mock Platform Layer implementation for the Virtual Test Development
System (vTDS), used for testing other layers and the vTDS Core.

## Description

This layer provides the Platform API without installing or configuring
anything. It exists so that the vTDS Core and the other layers can be
exercised without deploying a real platform such as
`vtds-platform-ubuntu`. It is typically combined with the mock Provider,
Cluster and Application layers to form an all-mock stack (see
`vtds-mock.yaml` in
[vtds-configs](https://github.com/Cray-HPE/vtds-configs)).

### Lifecycle behavior

| Operation  | Output                              |
|------------|-------------------------------------|
| `prepare`  | `Preparing vtds-platform-mock`      |
| `validate` | `Validating vtds-platform-mock`     |
| `deploy`   | `Deploying vtds-platform-mock`      |
| `remove`   | `Removing vtds-platform-mock`       |

`validate`, `deploy` and `remove` raise an error if `prepare` has not
been called first. They do nothing else.

### Platform API

The only Platform API calls that return real values are the ones that
describe the Python environment used on Virtual Blades:

- `get_blade_venv_path()` returns `python.blade_venv_path` from the
  configuration, or `/root/blade-venv` if it is not set.
- `get_blade_python_executable()` returns the `bin/python3` path under
  that virtual environment (always with `/` separators, since it names a
  path on a Linux blade).

Nothing is created at those paths by this layer.

## Configuration

The base configuration contains empty placeholders only, and no
settings are consumed other than `python.blade_venv_path`:

```yaml
platform:
  nodes: {}
  networks: {}
  bmc: {}
  dhcp_server: {}
  dns_server: {}
```

## Using the layer

The layer requires Python 3.10 or later and is published on PyPI.
Select it as the Platform Layer in your vTDS core configuration.

From PyPI:

```yaml
core:
  layers:
    platform:
      package: vtds-platform-mock
      module: vtds_platform_mock
      source_type: pypi
      metadata:
        version: null    # null means the latest release
```

From GitHub:

```yaml
core:
  layers:
    platform:
      package: vtds-platform-mock
      module: vtds_platform_mock
      source_type: git
      metadata:
        url: "git@github.com:Cray-HPE/vtds-platform-mock.git"
        version: null    # null means the main branch
```
