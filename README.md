# PerfStation CLI

`perfstation` is the command-line client for [PerfStation](https://perfstation.com), a
self-hosted application that stores and analyzes the results of performance tests.

Use it to publish k6, JMeter and Locust results from your computer or a CI job, and to
read runs, baselines, findings and SLA readiness as text or JSON.

This repository contains the releases of the CLI. It does not contain the source code.

## Install

### npm

Requires Node.js 24:

```sh
npm install -g https://github.com/nullgrain/perfstation-cli/releases/latest/download/perfstation-cli.tgz
```

### Standalone binary

Does not require Node.js. Each [release](https://github.com/nullgrain/perfstation-cli/releases)
has a file for these systems:

| System | File |
| --- | --- |
| macOS, Apple silicon | `perfstation-v<version>-darwin-arm64.tar.gz` |
| macOS, Intel | `perfstation-v<version>-darwin-x64.tar.gz` |
| Linux, x64 | `perfstation-v<version>-linux-x64.tar.gz` |
| Linux, arm64 | `perfstation-v<version>-linux-arm64.tar.gz` |
| Windows, x64 | `perfstation-v<version>-win-x64.zip` |

For example, on Linux x64:

```sh
version=v0.1.0-beta.4
file="perfstation-$version-linux-x64.tar.gz"
curl -fsSLO "https://github.com/nullgrain/perfstation-cli/releases/download/$version/$file"
curl -fsSLO "https://github.com/nullgrain/perfstation-cli/releases/download/$version/SHA256SUMS.txt"
grep " $file\$" SHA256SUMS.txt | sha256sum -c -
tar -xzf "$file" perfstation
mkdir -p ~/.local/bin && mv perfstation ~/.local/bin/
```

On macOS, use `shasum -a 256 -c -` instead of `sha256sum -c -`. Make sure that
`~/.local/bin` is in your `PATH`.

## Connect to your PerfStation

Create an [API token](https://perfstation.com/docs/api-tokens) in PerfStation, then run:

```sh
export PERFSTATION_CLI_API_TOKEN='your-token'
perfstation config set-url https://perfstation.example.com
perfstation capabilities
```

The CLI reads the token only from this variable and does not save it. In CI, keep the
token in the secret store of your CI provider.

If the server uses a self-signed certificate or a private CA, give the certificate to the CLI:

```sh
export PERFSTATION_CA_CERT=/path/to/fullchain.pem
```

## Publish a test run

Check a result file on your computer. This does not send data and does not need a token:

```sh
perfstation publish --file results.jtl --project shop --scenario checkout --environment staging --dry-run
```

Publish it, and let the CI job fail if the run does not pass:

```sh
perfstation publish --file results.jtl --project shop --scenario checkout --environment staging --wait --fail-on-result
```

The project and the scenario must exist. The token needs the permission to write. For k6,
create the file with `k6 run --out json=results.json.gz`.

## Read results

```sh
perfstation projects list
perfstation reports list --project shop --scenario checkout --limit 10 --json
perfstation help
```

`--json` writes one JSON value for scripts and AI assistants. See the
[documentation](https://perfstation.com/docs/cli-and-automation) for more examples.

## License

PerfStation CLI is proprietary software. The
[PerfStation EULA](https://perfstation.com/eula) applies to its use. The licenses of
third-party components are in `THIRD_PARTY_NOTICES.txt` in each package.
