# [<img src="https://s3.internetdata.io/internetdata-public/brand/mark.svg" alt="InternetData" height="28"/>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=xsoar-plugin) InternetData for Cortex XSOAR

[![license](https://img.shields.io/github/license/internetdata/xsoar-plugin)](LICENSE)

The [InternetData](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=xsoar-plugin) pack for Palo Alto's Cortex XSOAR and XSIAM. It enriches IP indicators through the standard `ip` command, with each address's location, network, company and abuse contact and whether it's a VPN, a proxy, a Tor exit or hosting, and looks up an AS or a domain.

## Getting Started

The pack goes to the Cortex Marketplace through a pull request to [`demisto/content`](https://github.com/demisto/content). Until it's listed there, install it on your own instance with Palo Alto's `demisto-sdk`, with `DEMISTO_BASE_URL` and `DEMISTO_API_KEY` set for that instance:

```console
git clone --depth 1 https://github.com/internetdata/xsoar-plugin
cd xsoar-plugin
demisto-sdk upload -i Packs/InternetData
```

Then add an instance of InternetData under **Settings** > **Integrations**, with an API key from [app.internetdata.io/api/keys](https://app.internetdata.io/api/keys?utm_source=readme&utm_medium=referral&utm_campaign=xsoar-plugin). A free key, with no card, answers the basics; a [paid plan](https://internetdata.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=xsoar-plugin), at the volume you need, adds the rest. The instance's **Test** button reads the key's details and spends no lookup.

## Commands

| Command | Answers |
|---|---|
| `!ip ip=8.8.8.8` | An address's location, the venue its network serves, its network, company and abuse contact, each detection as a tag, and a DBotScore: Suspicious for a VPN, a proxy or a Tor exit |
| `!internetdata-asn-lookup asn=AS15169` | An AS by its number: its name, country, registry and how many prefixes and peers it has |
| `!internetdata-domain-lookup domain=github.com` | A domain: whether it's registered and which DNS records it has |

Each command's context paths and an example answer are in the [integration's README](Packs/InternetData/Integrations/InternetData/README.md). Every request names `internetdata-xsoar/<version>` in its User-Agent.

## Development

The pack keeps `demisto/content`'s layout, so its folder is what the pull request adds. Its unit tests, ruff, `demisto-sdk validate` and markdownlint run against a pinned checkout of `demisto/content`, in Docker.

## Other Integrations

There are official InternetData client libraries available for many languages including PHP, Python, Go, Java, and Ruby. See our GitHub at https://github.com/internetdata for more.

## About InternetData

Geolocation, anonymity, ownership, network, service and domain data for any IP address, AS or domain, by API or as databases you download.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.internetdata.io/internetdata-public/brand/logo-dark.svg"><img src="https://s3.internetdata.io/internetdata-public/brand/logo.svg" alt="InternetData" height="40"/></picture>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=xsoar-plugin)

## License

This project is licensed under the [MIT License](LICENSE).
