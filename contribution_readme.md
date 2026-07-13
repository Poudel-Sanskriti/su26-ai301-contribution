# Contribution README
**GitHub:** Poudel-Sanskriti

## Phase I: Issue Selection
**Issue:** https://github.com/meltano/sdk/issues/1421
**Repo Fork:** https://github.com/Poudel-Sanskriti/meltano-sdk

### Why I Chose This Issue
I chose this issue because it involves pure Python and is well scoped. The fix is clearly defined by the maintainer: add a `validate_response` method to `GraphQLStream` to catch errors that GraphQL APIs hide inside a 200 response. It is a real bug that causes silent data loss, which makes it meaningful to fix.

### Problem Summary
GraphQL APIs return HTTP 200 even when an error occurs, hiding the error inside the response body under an `errors` key. The SDK currently only checks HTTP status codes, so these errors are silently ignored and data goes missing with no warning to the user.

## Phase II: Reproduce & Plan

### Environment Setup
Cloned the fork locally and set up the project using the following steps:

```bash
pip install uv nox
uv sync --all-groups --all-extras --all-packages
```

All dependencies installed cleanly on macOS. Used `uv` for dependency management and `nox` for running tests across multiple Python versions (3.10 to 3.14).

One setup challenge: running the reproduction script with `python3` directly failed with `ModuleNotFoundError: No module named 'simplejson'` because dependencies are managed by `uv` and not installed globally. Fixed by running `uv run python repro_graphql_bug.py` instead, which uses the project's virtual environment.

### Reproduction Steps
1. Clone the repo and set up the environment as above
2. Create a mock HTTP response with status code 200 and an `errors` key in the body:
```python
mock_response.status_code = 200
mock_response.json.return_value = {
    "errors": [{"message": "Your token has insufficient scope for this request"}],
    "data": None
}
```
3. Call `validate_response` on a `GraphQLStream` instance with the mock response
4. Observe that no error is raised and the error in the body is silently ignored

**Expected behavior:** An exception should be raised because the response contains errors.

**Actual behavior:** No exception is raised. The SDK sees HTTP 200 and ignores the `errors` key in the response body entirely.

### Solution Plan (UMPIRE)

**U - Understand**
GraphQL APIs always return HTTP 200, even on errors. The actual error is inside the response body under an `errors` key. The SDK's current `validate_response` in `RESTStream` only checks HTTP status codes, so GraphQL errors are silently ignored. `GraphQLStream` has no `validate_response` of its own.

**M - Match**
This is a method override problem. `GraphQLStream` needs its own `validate_response` that first calls the parent (to keep HTTP status checking), then additionally checks the response body for the `errors` key.

**P - Plan**
1. Add `validate_response` to `GraphQLStream` in `singer_sdk/streams/graphql.py`
2. Call `super().validate_response(response)` first to keep existing HTTP error handling
3. Parse the response body with `response.json()`
4. Check if an `errors` key exists
5. If errors exist and `data` is null, raise `FatalAPIError` with the error messages
6. Write tests in `tests/core/test_streams.py` covering:
   - Response with errors and no data (should raise FatalAPIError)
   - Response with errors but data present (should not raise)
   - Normal response with no errors (should not raise)

**I - Implement**
See Phase III.

**R - Review**
Edge cases to handle:
- `errors` key exists but is an empty list (should not raise)
- `errors` key exists alongside valid `data` (raise or just log -- to confirm with maintainer)
- Response body is not valid JSON (already handled by parent)

**E - Evaluate**
The fix works if:
- Running the reproduction script raises `FatalAPIError` after the fix
- All 804 existing tests still pass
- New tests covering the GraphQL error cases all pass

## Phase III: Build

### Implementation Progress

Added `validate_response` to `GraphQLStream` in `singer_sdk/streams/graphql.py`.

The method calls `super().validate_response(response)` first to keep all existing HTTP status-code checks, then inspects the response body for a GraphQL `errors` key. If errors are present and `data` is null, it raises `FatalAPIError`. If errors are present alongside valid data (partial success), it logs a warning instead of aborting.

**Branch:** https://github.com/Poudel-Sanskriti/meltano-sdk/tree/fix/graphql-error-handling

Key commit: `ee74e6e1` -- `fix: Surface GraphQL errors returned in the response body`
(originally `db4a9d26`, later squashed together with review-driven hardening
into one commit; see the Phase IV feedback log)

**Files changed:**
- `singer_sdk/streams/graphql.py` -- added `validate_response` override (~50 lines)
- `tests/core/rest/test_graphql.py` -- new test file (grew from 4 to 13 test cases
  as review feedback came in)

### Challenges Faced

Decided how to handle partial success (errors + data both present). Raising `FatalAPIError` would abort syncs that are actually returning usable data, which is too aggressive for a base class. Settled on logging a warning so the error is visible but the sync continues. Individual taps can override if they want stricter behavior.

### Testing

Started with 4 tests in `tests/core/rest/test_graphql.py`:
1. Errors present, no data -- raises `FatalAPIError` with the GraphQL error message
2. Errors present alongside data -- no exception raised (partial success)
3. No errors -- no exception raised (normal response)
4. Partial success -- confirms a warning is logged via `caplog`

The suite grew to 13 tests through review feedback (multi-error aggregation,
malformed bodies, nonstandard `errors` shapes, empty `data` object; details in
the Phase IV feedback log). All pass, and the full core test suite (624 tests)
still passes with no regressions.

Beyond unit tests, I verified the change end to end: I built a minimal tap on
the SDK and ran it from the command line against a local mock GraphQL server
and against the live public countries GraphQL API. Querying an invalid field
now aborts the sync with the GraphQL error message, where before the fix the
same sync completed "successfully" with zero records.

## Phase IV: Submit & Iterate

### Pull Request

**PR Link:** https://github.com/meltano/sdk/pull/3684

**Status:** In review. Two rounds of maintainer feedback addressed; review
re-requested from the maintainer on Jul 12. All 36 CI checks green.

**Summary:** Added a `validate_response` override to `GraphQLStream` so GraphQL
errors returned inside an HTTP 200 response body (under the `errors` key) are no
longer silently ignored. If errors are present and `data` is null it raises
`FatalAPIError`; if errors appear alongside non-null `data` (partial success,
which the GraphQL spec allows) it logs a warning so the sync continues.
Malformed bodies (not valid JSON, or not a JSON object) also raise
`FatalAPIError` instead of slipping through. Includes 13 tests in
`tests/core/rest/test_graphql.py`. Closes #1421.

**Acceptance criteria:**
- [x] Tests added for new/changed behavior
- [x] All tests passing (13 new tests pass; full core suite green)
- [x] Follows project style guide (ruff check and format clean; mypy and ty clean)
- [x] No breaking changes introduced

### Maintainer Feedback Log

- **Jun 28:** Opened PR #3684 against `meltano/sdk` main and posted a comment
  tagging @edgarrmondragon to request a review.
- **Jun 29:** The Sourcery review bot suggested defensively handling
  `response.json()` failures, and the codecov/patch check failed because two
  lines (the silent return on non-dict bodies) were untested.
- **Jun 29:** Maintainer @edgarrmondragon commented pointing me to PR #3668, an
  older PR by another contributor addressing the same issue (#1421).
- **Jul 3:** Studied #3668 and the review feedback the maintainer had left
  there (he asked that malformed response bodies raise instead of silently
  passing). Applied the same standard to my PR: non-JSON bodies and non-object
  JSON bodies now raise `FatalAPIError`, and nonstandard `errors` shapes are
  stringified into the message instead of dropped. This also resolved the
  Sourcery suggestion and the codecov failure. Squashed into `ee74e6e1`,
  rewrote the PR description, and replied to the maintainer explaining the key
  difference of my PR: it preserves partial results per the GraphQL spec
  instead of aborting on any error.
- **Jul 10:** Maintainer reviewed the code and left an inline comment: my
  partial-success check `if json_response.get("data"):` used Python
  truthiness, so a response like `{"errors": [...], "data": {}}` (empty but
  non-null data) would be wrongly treated as total failure. He suggested
  `if "data" in json_response and json_response["data"] is not None:`.
- **Jul 12:** Applied his suggestion in commit `80d29fec` and added two tests
  locking in the behavior: `"data": {}` warns and continues (execution
  completed, so it is partial success per the spec), and a missing `data` key
  still raises. Replied on the thread, resolved the conversation, and
  re-requested review.

### Learnings & Reflections

**Technical.** The fix itself was small, but reading the existing `RESTStream`
validation and the project's exception hierarchy was what made the change
correct. Calling `super().validate_response()` first preserved all existing
HTTP checks, and distinguishing total failure from partial success kept the
base class from being too aggressive for taps that still return usable data.
The maintainer's truthiness catch (`data: {}` vs `data: null`) taught me to be
suspicious of `if some_dict.get(key):` whenever "empty" and "absent" mean
different things, which in GraphQL they do by spec.

**Process and communication.** Discovering a competing PR (#3668) for my issue
was initially discouraging, but it turned into an advantage: the maintainer's
review comments on that PR told me exactly what he cared about (malformed
bodies must fail loudly), so I applied that feedback to my own PR before he
ever reviewed it. Review feedback on sibling PRs is free information. I also
learned the GitHub review rhythm: push a small follow-up commit rather than
force-pushing during review so the reviewer can see the delta, reply with the
commit hash, resolve the conversation you addressed, and re-request review.

**AI usage.** I used AI heavily as a reading and drafting aid (understanding
the SDK's class hierarchy, drafting the override and tests, and end-to-end
verification runs), but every design decision in the PR is one I can defend:
warning instead of raising on partial success, raising on malformed bodies,
and the spec-based reasoning for the `data is not None` check. The course rule
that "the AI suggested it" is not an answer a reviewer will accept turned out
to be literally true: the maintainer's comments required understanding the
GraphQL spec, not just the code.

## AI Usage Log

Used Claude at two points: a repro script and a first draft of the fix. Wrote
the tests, made the design decisions, and verified everything myself.

```
# Task: Reproducing the bug
# Prompt: "Sketch a script that mocks a GraphQL 200 response with an errors key."
# Verification: Ran it; confirmed no error raised before the fix, matching the issue.
```

```
# Task: Drafting the validate_response fix
# Prompt: "Draft a validate_response override that calls super first and raises FatalAPIError when errors are present and data is null."
# Verification: Reviewed the logic, decided to warn (not raise) on partial success myself, then ran the tests and full suite to confirm no regressions.
```

```
# Task: Understanding and responding to review feedback
# Prompt: "Summarize the review comments on my PR and the competing PR #3668, and explain what the maintainer's feedback there implies for mine."
# Verification: Read both PRs and the maintainer's comments myself, confirmed the malformed-body behavior he asked for against the GraphQL spec, and reviewed every line of the hardening commit before pushing.
```

```
# Task: End-to-end verification of the fix
# Prompt: "Help me run a minimal tap against a mock GraphQL server and the live countries API to confirm the before/after behavior."
# Verification: Ran the tap CLI myself for every scenario (clean, error-only, partial, non-JSON body, non-object body) and confirmed the pre-fix code silently synced zero records while the fixed code fails loudly.
```
