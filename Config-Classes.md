# Config Classes in CumulusCI Core

The config-class hierarchy looks like this (diagram in progress as we work through classes):

```mermaid
classDiagram
    BaseConfig <|-- BaseTaskFlowConfig
    BaseTaskFlowConfig <|-- BaseProjectConfig
    BaseTaskFlowConfig <|-- UniversalConfig
    BaseConfig <|-- ProjectConfigPropertiesMixin
    ProjectConfigPropertiesMixin <|-- UniversalConfig
    ProjectConfigPropertiesMixin <|-- BaseProjectConfig
```

Every config class has a `config` member. It's a `dict`, which is parsed from the YAML, and is therefore very difficult to type comprehensively.

Access to the `config` member is asymmetric. The `lookup()` method is the preferred route to provide `__` separated config paths and get results, but the `__getattr__()` override is still in place. However, updates to config are done by _directly accessing_ the `config` member. `BaseConfig` does _not_ override `__setitem()__`. This breaks encapsulation, and is a long-term challenge we need to fix.

## Small Challenges We Can Address

- There's a potential issue in `BaseConfig`: the init method accepts a `keychain` optional kwarg but does nothing with it.
- In `ProjectConfig`, replacing all of the `repo_info` machinery with a Pydantic settings class would be nifty.