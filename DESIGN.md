# janob-base-scan design notes

These design notes explain why janob-base-scan keeps its base scan report sorted, small and free of runtime dependencies.

Goal: base scan for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Relative links resolve against the base element when one is present, so this case is handled explicitly.
