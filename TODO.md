# TODO - Django Dan's Notifications
#### By: [Daniel Nazarian](https://danielnazarian) 🐧👹

-------------------------------------------------------
## [Unreleased]
-----





-----
### 1.4.0



#### add `metadata` field to base notification model
- add a field to the base notification model that can store extra data
- e.g.,:
    - `metadata = JSONField(blank=True, null=True)`
    - this will allow users to store extra data in the notification
    - e.g.,:
        - `{"meeting_id": "1234", "meeting_time": "2024-01-01 12:00:00"}`
-
- add to serializers and api docs



#### notification models - add more fields
- how to allow user to add extras fields?



---




#### notification basic api 'recipients' field
- only taking 1 recipient as a string - is this valid?
- if so add more docs - i.e., add docstrings to apis and stuff



#### email api - post api
- create and send emails via api
    - need some way for user to set the permissions for it
        - allowall, isauth or any class


#### EmailSender silently drops async sends after shutdown
- `EmailSender.shutdown()` (registered with atexit, or called by hand) sets `_executor = None`, but the singleton keeps `_initialized = True` and never rebuilds the pool
- every later `send_with_retry` / `send_email_async` in async mode logs "Executor not initialized" and returns None without running `func` - the email is never sent
- fix: rebuild the executor lazily on submit (or fall back to sync), and cover it with a test that calls `shutdown()` then sends


#### a fast email send closes the caller's database connection *(2026-12-14)*
- `send_email` attaches its result callback after the send is already submitted. if the send has finished by then, Python runs the callback at once in the caller's own thread, and its `connection.close()` closes the caller's connection instead of the worker's
- seen in preon-site: about 2 test runs in 1,000 die in `setUp` with `InterfaceError: connection already closed`, right after a user is created. inside a transaction a live request would fail the same way
- **done when:** a send that finishes before the callback is attached leaves the caller's connection open, shown by a test that hands `send_email_async` an already-finished future
- **needs:** nothing - ready to build
- **code:** `django_dans_notifications/models/notifications.py` (`add_done_callback` in the send path, `connection.close()` in `_make_send_result_callback`)


#### install the standard release workflow
- there is no `.github/workflows/detect-version.yml` here at all - releasing means opening
  the Actions tab and running `release.yml` by hand
    - the empty-body half of this is already closed (2026-08-23): `release.yml` was reading
      `body` from `github.event.head_commit.message` and `commit` from
      `github.event.pull_request.head.sha`, neither of which exists on a
      `workflow_dispatch` run, so every release shipped blank. It now extracts the version's
      section out of `CHANGELOG.md` - the same awk the standard uses - and fails on a
      missing or empty section *before* the PyPI upload rather than after. What is left
      here is the trigger, not the notes
- the standard makes the release a commit: a `release: [X.X.X]` subject on main tags the
  repo, cuts a `release/X.X.X` marker branch, and creates the release with notes read out
  of `CHANGELOG.md` at that SHA
- keep `release.yml` and wire it as the downstream dispatch so PyPI publishing still runs.
  It is `workflow_dispatch`, not `on: push: tags:`, so it will not stop firing once CI
  pushes the tag
- turn ON the version-source check using the **`setup.cfg`** variant - the version lives
  there, not in `pyproject.toml`
- tags stay bare (`1.3.1`, not `v1.3.1`) - all 32 existing tags are bare
- `docs/release.md` still describes the run-it-from-the-Actions-tab flow and has to be
  rewritten in the same change, or it contradicts the workflow the day it lands
- `/dan:release-setup` installs it




### [1.6.0] - 2026-MM-DD
- TODO

-------------------------------------------------------

##### Copyright 2024 © Daniel Nazarian.
