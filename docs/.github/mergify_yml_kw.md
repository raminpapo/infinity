# Keywords Index: mergify.yml

**Source:** `.github/mergify.yml`
**Total Keywords:** 69

---


## A

### `Automatic`

```
pull_request_rules:
  - name: "Automatic queue when CI passes and approved"
    conditions:
```

[↑ Back to docs](mergify_yml_docs.md)

### `actions`

```
    conditions:
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all t...
```

[↑ Back to docs](mergify_yml_docs.md)

### `against`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `all`

```
    conditions:
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all t...
```

[↑ Back to docs](mergify_yml_docs.md)

### `and`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `approved`

```
pull_request_rules:
  - name: "Automatic queue when CI passes and approved"
    conditions:
```

[↑ Back to docs](mergify_yml_docs.md)

### `are`

```
    conditions:
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all t...
```

[↑ Back to docs](mergify_yml_docs.md)


## B

### `base`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `benchmark`

```
      - "check-success=debug_tests"
      - "check-success=release_tests and benchmark"
    merge_conditions:
```

[↑ Back to docs](mergify_yml_docs.md)

### `branch`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)


## C

### `check`

```
      - "#approved-reviews-by>=2"
      - "check-success=tests"
    actions:
```

[↑ Back to docs](mergify_yml_docs.md)

### `com`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `command`

```
    queue_conditions:
      # Mergify receives `queue` or `requeue` command, queues the PR if following conditions are all true.
      - "#approved-re...
```

[↑ Back to docs](mergify_yml_docs.md)

### `commit`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `conditions`

```
  - name: "Automatic queue when CI passes and approved"
    conditions:
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some...
```

[↑ Back to docs](mergify_yml_docs.md)

### `configuration`

```

# https://docs.mergify.com/configuration/file-format/
pull_request_rules:
```

[↑ Back to docs](mergify_yml_docs.md)


## D

### `debug_tests`

```
      - "#approved-reviews-by>=1"
      - "check-success=debug_tests"
      - "check-success=release_tests and benchmark"
```

[↑ Back to docs](mergify_yml_docs.md)

### `default`

```
queue_rules:
  - name: default
    queue_conditions:
```

[↑ Back to docs](mergify_yml_docs.md)

### `docs`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `does`

```
    conditions:
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all t...
```

[↑ Back to docs](mergify_yml_docs.md)


## E

### `etc`

```
    conditions:
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all t...
```

[↑ Back to docs](mergify_yml_docs.md)

### `event`

```
    conditions:
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all t...
```

[↑ Back to docs](mergify_yml_docs.md)


## F

### `file`

```

# https://docs.mergify.com/configuration/file-format/
pull_request_rules:
```

[↑ Back to docs](mergify_yml_docs.md)

### `following`

```
    conditions:
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all t...
```

[↑ Back to docs](mergify_yml_docs.md)

### `format`

```

# https://docs.mergify.com/configuration/file-format/
pull_request_rules:
```

[↑ Back to docs](mergify_yml_docs.md)


## H

### `here`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `https`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)


## L

### `latest`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `lifecycle`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)


## M

### `Mergify`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `merge`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `merge_conditions`

```
      - "check-success=release_tests and benchmark"
    merge_conditions:
      - "check-success=debug_tests"
```

[↑ Back to docs](mergify_yml_docs.md)

### `merge_method`

```
      - "check-success=release_tests and benchmark"
    merge_method: squash
    update_method: rebase
```

[↑ Back to docs](mergify_yml_docs.md)

### `mergify`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)


## N

### `name`

```
pull_request_rules:
  - name: "Automatic queue when CI passes and approved"
    conditions:
```

[↑ Back to docs](mergify_yml_docs.md)

### `new`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)


## O

### `opened`

```
    conditions:
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all t...
```

[↑ Back to docs](mergify_yml_docs.md)

### `over`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)


## P

### `passes`

```
pull_request_rules:
  - name: "Automatic queue when CI passes and approved"
    conditions:
```

[↑ Back to docs](mergify_yml_docs.md)

### `process`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `pull`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `pull_request_rules`

```
# https://docs.mergify.com/configuration/file-format/
pull_request_rules:
  - name: "Automatic queue when CI passes and approved"
```

[↑ Back to docs](mergify_yml_docs.md)

### `pushed`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)


## Q

### `queue`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `queue_conditions`

```
  - name: default
    queue_conditions:
      # Mergify receives `queue` or `requeue` command, queues the PR if following conditions are all true.
```

[↑ Back to docs](mergify_yml_docs.md)

### `queue_rules`

```
      queue:
queue_rules:
  - name: default
```

[↑ Back to docs](mergify_yml_docs.md)

### `queues`

```
    queue_conditions:
      # Mergify receives `queue` or `requeue` command, queues the PR if following conditions are all true.
      - "#approved-re...
```

[↑ Back to docs](mergify_yml_docs.md)


## R

### `rebase`

```
    merge_method: squash
    update_method: rebase

```

[↑ Back to docs](mergify_yml_docs.md)

### `receives`

```
    conditions:
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all t...
```

[↑ Back to docs](mergify_yml_docs.md)

### `release_tests`

```
      - "check-success=debug_tests"
      - "check-success=release_tests and benchmark"
    merge_conditions:
```

[↑ Back to docs](mergify_yml_docs.md)

### `reopened`

```
    conditions:
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all t...
```

[↑ Back to docs](mergify_yml_docs.md)

### `requests`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `requeue`

```
    queue_conditions:
      # Mergify receives `queue` or `requeue` command, queues the PR if following conditions are all true.
      - "#approved-re...
```

[↑ Back to docs](mergify_yml_docs.md)

### `resets`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `reviews`

```
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all true.
      - "#a...
```

[↑ Back to docs](mergify_yml_docs.md)


## S

### `some`

```
    conditions:
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all t...
```

[↑ Back to docs](mergify_yml_docs.md)

### `squash`

```
      - "check-success=release_tests and benchmark"
    merge_method: squash
    update_method: rebase
```

[↑ Back to docs](mergify_yml_docs.md)

### `starts`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `success`

```
      - "#approved-reviews-by>=2"
      - "check-success=tests"
    actions:
```

[↑ Back to docs](mergify_yml_docs.md)


## T

### `The`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `Therefore`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `tests`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `the`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)

### `true`

```
    conditions:
      # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all t...
```

[↑ Back to docs](mergify_yml_docs.md)


## U

### `update_method`

```
    merge_method: squash
    update_method: rebase

```

[↑ Back to docs](mergify_yml_docs.md)

### `updated`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)


## V

### `version`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)


## W

### `when`

```
pull_request_rules:
  - name: "Automatic queue when CI passes and approved"
    conditions:
```

[↑ Back to docs](mergify_yml_docs.md)

### `with`

```
# https://docs.mergify.com/merge-queue/lifecycle/
# The merge queue tests pull requests against the latest version of the base branch. Therefore, if a...
```

[↑ Back to docs](mergify_yml_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
