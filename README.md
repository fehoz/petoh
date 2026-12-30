# zujaq

zujaq grew out of a script I kept copying between projects to handle auth sort in HTTP exchanges.

zujaq: compact http utility for auth sort (python)


## Links

- [Releases](https://github.com/fehoz/petoh/releases) and [wiki](https://github.com/fehoz/petoh/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/petoh
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zujaq input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: header names are case-insensitive but some proxies still mangle them, and Vary: Origin is needed when the allowed origin depends on the request.

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A 304 response carries no body, so validators matter.
- Redirects drop or keep the method depending on the status code.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code.

## Example report

```
zujaq: request 1: ok - header names are case-insensitive but some proxies still man
zujaq: request 2: warn - Vary: Origin is needed when the allowed origin depends on th
zujaq: request 3: warn - a CORS preflight is only sent for non-simple methods or head
zujaq: request 4: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
zujaq: request 5: fix - a 304 response carries no body, so validators matter
zujaq: request 6: warn - redirects drop or keep the method depending on the status co
zujaq: request 7: warn - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
