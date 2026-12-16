# wisij

Lint-style exp skew checks for JSON Web Tokens, implemented in Python with zero dependencies.

Exp skew checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about exp skew
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/wisij/releases) and [wiki](https://github.com/tahuq/wisij/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/wisij
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m wisij sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tokens |
| `--stop` | halt after the first failing check |

## The problem

What goes wrong in practice: alg none must be rejected, or anyone can forge a token; and separately, base64url drops padding, so standard base64 decoders may fail.

## Checks

- Clock skew between issuer and verifier needs a small leeway.
- The payload is only encoded, not encrypted, unless it is a JWE.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Common questions

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

Alg none must be rejected, or anyone can forge a token. Base64url drops padding, so standard base64 decoders may fail. Clock skew between issuer and verifier needs a small leeway. The payload is only encoded, not encrypted, unless it is a JWE. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Example run

```
[OK] wisij token=1 alg none must be rejected, or anyone can forge a token
[WARN] wisij token=2 base64url drops padding, so standard base64 decoders may fai
[OK] wisij token=3 clock skew between issuer and verifier needs a small leeway
[FIXABLE] wisij token=4 the payload is only encoded, not encrypted, unless it is a J
[WARN] wisij token=5 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] wisij token=6 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] wisij token=7 alg none must be rejected, or anyone can forge a token
[OK] wisij token=8 base64url drops padding, so standard base64 decoders may fai
[WARN] wisij token=9 clock skew between issuer and verifier needs a small leeway
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
