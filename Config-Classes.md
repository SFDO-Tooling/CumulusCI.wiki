# Config Classes in CumulusCI Core

The config-class hierarchy looks like this:

```mermaid
classDiagram
    BaseConfig <|-- BaseTaskFlowConfig
    BaseConfig <|-- OrgConfig
    OrgConfig <|-- SfdxOrgConfig
    SfdxOrgConfig <|-- ScratchOrgConfig
    BaseTaskFlowConfig <|-- BaseProjectConfig
    BaseTaskFlowConfig <|-- UniversalConfig
    BaseConfig <|-- ProjectConfigPropertiesMixin
    ProjectConfigPropertiesMixin <|-- UniversalConfig
    ProjectConfigPropertiesMixin <|-- BaseProjectConfig
    BaseConfig <|-- ConnectedAppOAuthConfig
    FlowConfig <|-- BaseConfig
    TaskConfig <|-- BaseConfig
    BaseProjectKeychain <|-- EncryptedFileProjectKeychain
    ServiceConfig <|-- BaseConfig
    OAuth2ServiceConfig <|-- MarketingCloudServiceConfig
    ServiceConfig <|-- OAuth2ServiceConfig
    BaseConfig <|-- BaseProjectKeychain

```

Every config class has a `config` member. It's a `dict`, which is parsed from the YAML, and is therefore very difficult to type comprehensively.

Access to the `config` member is asymmetric. We have a `__getattr__()` override on `BaseConfig` that attempts to parse `__`-separated config paths and look them up dynamically in the `config` member. There's a new `lookup()` method that is the preferred route to dynamically lookup config paths (rather than using `getattr()`). However, updates to config are done by _directly accessing_ the `config` member - `BaseConfig` does _not_ override `__setitem__()` or similar. This is done either via assignment:

```python
some_config.config["some_var"] = some_value
```
or `dict` methods:
```python
some_config.config.update(some_dict)
```

This pattern breaks encapsulation and prevents us from using typing effectively on most config classes, and is a long-term challenge we need to fix.

---

Because of the way we've moved (some) config classes between modules in the past, while attempting to preserve backwards compatibility, the config classes are _very_ sensitive to import order. Adding type annotations in ways that cause config modules to import from other config modules can cause very counterintuitive errors. Using `if TYPE_CHECKING:` as a guard around imports can help resolve this.

## Small Challenges We Can Address

- There's a potential issue in `BaseConfig`: the init method accepts a `keychain` optional kwarg but does nothing with it.
- In `ProjectConfig`, replacing all of the `repo_info` machinery with a Pydantic settings class would be nifty.

## Long-Term Challenges

- Replacing untyped dicts with strictly-typed Pydantic models, and adjusting value access throughout the codebase.
- Discarding backwards-compatible shims to address import-order dependencies.