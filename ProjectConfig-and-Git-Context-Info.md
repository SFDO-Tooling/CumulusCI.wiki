- The `ProjectConfig` stores repo context info in an untyped dict property, `_repo_info`.
- The property can be supplied to the constructor as a kwarg, where it's not validated.
- The `repo_info` property returns the underlying dict if present, but otherwise attempts to lazy-load it.

Possible keys in this dict:
- `ci`: Optional[str]
- `branch`: Optional[str]
- `commit`: Optional[str]
- `root`: Optional[Path] (string holding a filesystem path)
- `url`: Optional[AnyUrl]
- `name`: Optional[str]
- `owner` Optional[str]
- `domain`: Optional[str] - used only for GitHub Enterprise?

The sequence of data sources for `repo_info` inside `ProjectConfig` runs like this:

- If data was provided at the initializer, we use that, and no further action is taken.
- If data was already loaded from a previous call to the `repo_info` property, no further action is taken.
- If the env `CUMULUSCI_AUTO_DETECT` is set to a falsy value, no inference takes place, and the dict may be empty of Git information, holding only `ci`: `None`.
- If `HEROKU_TEST_RUN_ID` is present:
  - We set `branch` to `HEROKU_TEST_RUN_BRANCH`
  - We set `commit` to `HEROKU_TEST_RUN_COMMIT_VERSION`
  - We set `ci` to `heroku`
  - We set `root` to `/app`.
- If `CUMULUSCI_REPO_BRANCH` is set, use its value as `branch`
- If `CUMULUSCI_REPO_COMMIT`, use its value as `commit`
- If `CUMULUSCI_REPO_ROOT`, use its value as `root`
- If `CUMULUSCI_REPO_URL is set, use its value as as `url`, and also parse our `owner` and `name`.
- If and only if `ci` is truthy, we validate that the keys `branch`, `commit`, `name`, `owner`, `root`, and `url` are present. This code runs only under Heroku CI if initializer overrides were not provided

## How `ProjectConfig` Gets Actual Git Details

The `ProjectConfig` has properties:

- `repo_root`
- `server_domain`
- `repo_name`
- `repo_url`
- `repo_owner`
- `repo_branch`
- `repo_commit`

Each property checks the `repo_info` property for its related key, and returns it if found. Otherwise, it will touch the local filesystem to attempt inference, based on the idea that the local working directory is in fact a Git repo.

# Places We Inject Context Info for the `ProjectConfig`

- The `GitHubSource` class (`cumulusci/core/source/github.py`). We provide all of the known keys except `ci`.
- The `LocalFolderSource` class, which provides only `root`
- In the MetaDeploy `Publish` class, we create a ProjectConfig for the commit we've downloaded and want to publish. We provide all of the keys except `ci`, but `branch` contains either a tag or a SHA, not an actual branch name.