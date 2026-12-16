# wisij design notes

These design notes explain why wisij keeps its exp skew report sorted, small and free of runtime dependencies.

Goal: exp skew for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Exp, nbf and iat are seconds since the epoch, not milliseconds, so this case is handled explicitly.
