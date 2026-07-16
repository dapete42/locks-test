---
name: "Validate Javadoc and @API annotations"
on:
  push:
    branches: [main]
    paths: ['**.java']
  pull_request:
    paths: ['**.java']
safe-outputs:
  create-issue:
    title-prefix: "[commit-check]"
---

## Task

Validate the pushed commit against these constraints:

### Required on all `public` classes and methods:
- Must have Javadoc comments
- Must have `@API` annotations
- Existing versions `@since` and `@API.since` must match

### If the commit ADDS new `public` classes/methods:
- Javadoc must include `@since X.Y.Z` for the current version
- `@API` annotation must include `since = "X.Y.Z"` attribute for the current version

### Edge cases:
- Skip private/protected/package-private classes/methods
- Skip generated code (lombok, records, etc.)
- Skip test classes in `src/test/`

If violations are found:
- For pushes to the main branch create an issue listing each violation with file path, line number, and what's missing.
- For pull requests, add a comment to the PR in the same format.
