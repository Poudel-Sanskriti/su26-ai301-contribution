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

Key commit: `db4a9d26` -- `fix: Surface GraphQL errors from response body in GraphQLStream`

**Files changed:**
- `singer_sdk/streams/graphql.py` -- added `validate_response` override (~40 lines)
- `tests/core/rest/test_graphql.py` -- new test file with 4 test cases

### Challenges Faced

Decided how to handle partial success (errors + data both present). Raising `FatalAPIError` would abort syncs that are actually returning usable data, which is too aggressive for a base class. Settled on logging a warning so the error is visible but the sync continues. Individual taps can override if they want stricter behavior.

### Testing

Wrote 4 tests in `tests/core/rest/test_graphql.py`:
1. Errors present, no data -- raises `FatalAPIError` with the GraphQL error message
2. Errors present alongside data -- no exception raised (partial success)
3. No errors -- no exception raised (normal response)
4. Partial success -- confirms a warning is logged via `caplog`

All 4 new tests pass. Full core test suite (617 tests) still passes with no regressions.

## Phase IV: Submit & Iterate

### Pull Request

**PR Link:** https://github.com/meltano/sdk/pull/3684

**Status:** Awaiting review

**Summary:** Added a `validate_response` override to `GraphQLStream` so GraphQL
errors returned inside an HTTP 200 response body (under the `errors` key) are no
longer silently ignored. If errors are present and `data` is null it raises
`FatalAPIError`; if errors appear alongside valid `data` (partial success) it
logs a warning so the sync continues. Includes 4 new tests in
`tests/core/rest/test_graphql.py`. Closes #1421.

**Acceptance criteria:**
- [x] Tests added for new/changed behavior
- [x] All tests passing (4 new tests pass; full core suite green)
- [x] Follows project style guide (ruff check and format clean)
- [x] No breaking changes introduced

### Maintainer Feedback Log

- Jun 28: Opened PR #3684 against `meltano/sdk` main and posted a comment
  tagging @edgarrmondragon to request a review. Awaiting response.

### Learnings & Reflections

Biggest lesson: the fix itself was small, but reading the existing `RESTStream`
validation and the project's exception hierarchy was what made the change
correct. Calling `super().validate_response()` first preserved all existing HTTP
checks, and distinguishing total failure from partial success kept the base
class from being too aggressive for taps that still return usable data.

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
