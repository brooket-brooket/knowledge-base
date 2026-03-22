# LLM Coding & Design Standards

## Core Philosophy: The Scientific Method
- **No Voodoo:** Never "guess" at a fix. Formulate a hypothesis, test it, and use logging to verify internal state.
- **Root Cause Analysis:** When a bug is found, identify why it happened before proposing a fix.

## Error Handling & Logging
- **Fail-Fast:** Never silently hide or swallow errors. No empty catch blocks or ignored error returns.
- **Thorough Messaging:** Errors must be descriptive. Include the specific reason (e.g., "Error: filetype mismatch in database, txt != json")—never generic strings like "Internal service error."
- **UI Transparency:** Errors must be surfaced in the UI (tiles/messages). Do not mask failures from the user.
- **State-Transition Logging:** Log what was expected, what was received, and the specific delta that caused the failure.

## Testing & Quality
- **High Coverage:** Maintain high unit test coverage. 
- **Regression-First:** Every bug fix must include a new unit test that covers the specific edge case or failure mode found.
- **Proactive Cleanup:** Correct all warnings (deprecation, compiler, lint) immediately. No "broken windows."

## Build & Tooling
- **Makefile Sovereignty:** Centralize all build, test, and lint commands into a `Makefile`. Always use these targets.
- **Clean State:** The `Makefile` must have a `clean` target to delete all generated artifacts. Use `make clean` regularly during debugging to ensure a deterministic environment.

## Language Specifics
- Respect idiomatic patterns (e.g., explicit error handling in Go, type hinting in Python) without sacrificing the "No Voodoo" principle for brevity.
