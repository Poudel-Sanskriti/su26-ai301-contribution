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

### Reproduction Steps

### Solution Plan (UMPIRE)

## Phase III: Build

### Implementation Progress

### Challenges Faced

### Testing

## Phase IV: Submit & Iterate

### Pull Request

### Maintainer Feedback Log

### Learnings & Reflections

## AI Usage Log
