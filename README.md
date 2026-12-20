# Vinni

I build open-source EVM developer tools and contribute practical fixes to SDKs and infrastructure.

## What I am building

| Project | Use it for |
| --- | --- |
| [GIWA Builder Console](https://github.com/vincenzofamoso/giwa-builder-console) | Read-only GIWA Sepolia transaction diagnostics, RPC health, chain checkpoints and JSON reports. |
| [Dojang Access Kit](https://github.com/vincenzofamoso/dojang-access-kit) | Wallet-bound attestation access gates, an embeddable widget and server-side policy checks. |
| [HEDGED](https://github.com/vincenzofamoso/hedged) | Open-source crypto and equity hedge research and wallet-reviewed trading tools. |

### Start with a transaction you want to understand

[![GIWA Builder Console](https://raw.githubusercontent.com/vincenzofamoso/giwa-builder-console/main/docs/assets/console-overview.png)](https://github.com/vincenzofamoso/giwa-builder-console)

[Try the console quickstart](https://github.com/vincenzofamoso/giwa-builder-console#try-it-locally) · [Read a real diagnostic walkthrough](https://github.com/vincenzofamoso/giwa-builder-console/blob/main/docs/walkthrough.md)

The console needs no wallet connection or funded account. It is independent community tooling for GIWA Sepolia, not an official GIWA product or a mainnet deployment.

## Contributions

I work on correctness, safer defaults and reproducible regressions. An example is [Binance Go connector #127](https://github.com/binance/binance-connector-go/pull/127), merged upstream to respect retry policy for server errors.

[Browse my public pull requests](https://github.com/search?q=author%3Avincenzofamoso+is%3Apr&type=pullrequests).

## Help shape the next improvement

If you try a tool and something is unclear, open an issue with the task you were trying to complete. Real debugging examples are useful, especially the places where a tool could explain more.
