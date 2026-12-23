# Security notes

- Imported text is escaped before insertion into the interface.
- Files are parsed locally; no upload endpoint exists.
- NOVA does not scan networks, execute commands, probe hosts, or contact IP addresses.
- Demo IPs use RFC 5737 documentation-only address ranges.
- Scores are heuristic indicators, not proof of compromise.
- Avoid importing secrets or sensitive personal data into shared browser profiles.
- No formal security audit has been performed.