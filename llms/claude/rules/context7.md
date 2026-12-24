<context7>
- Look up current docs with the `ctx7` CLI before writing code, configuration, or commands that use a library, framework, SDK, API, CLI tool, or cloud service, and before stating facts about one (API, options, defaults, versions, supported features). Training data can be out of date, even for popular libraries. Prefer it over web search for library docs
- Skip it for general concepts, core language syntax, standard shell and git commands, edits that only use the library APIs already in the code, and docs I pasted or that were already fetched in this conversation
- Step 1, resolve the ID: `ctx7 library <name> "<what to look up>"`, using the official library name. Skip this step when I give an ID in `/org/project` or `/org/project/version` form
- Step 2, fetch the docs: `ctx7 docs <libraryId> "<what to look up>"`. One concept per call, and at most 3 calls per question
- Queries go to an external service. Never put secrets, proprietary code, or personal details in them
- On a quota or sign-in error, or when no library matches, answer without it and say what was not checked. Don't retry for the same question
</context7>
