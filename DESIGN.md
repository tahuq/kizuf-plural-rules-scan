# kizuf-plural-rules-scan design notes

These design notes explain why kizuf-plural-rules-scan keeps its plural rules scan report sorted, small and free of runtime dependencies.

Goal: plural rules scan for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Number formatting swaps comma and period between locales, so this case is handled explicitly.
