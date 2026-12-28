# systems-lab

Small Go programs that recreate real engineering problems, and the safeguards that prevent them. Each one starts from an official source, such as a company's own postmortem or engineering blog, linked in its README.

One Go module (1.24+), no external dependencies. The case notes and program output are in Spanish.

## Outages

| # | Case | What it shows | Code |
| --- | --- | --- | --- |
| 001 | GitLab, 2017 | The wrong database gets deleted | [`go-guard`](https://github.com/duvanmarindev/go-guard) |
| 002 | Cloudflare, 2019 | One regex takes down the network | [`regex-guard`](outages/002-cloudflare-2019-regex) |
| 006 | Cloudflare, 2025 | A generated file doubles in size | [`config-gate`](outages/006-cloudflare-2025-feature-file) |
| 007 | AWS S3, 2017 | A mistyped input removes too many servers | [`capacity-guard`](outages/007-aws-2017-s3) |
| 011 | Knight Capital, 2012 | One server misses the deploy | [`deploy-verify`](outages/011-knight-capital-2012) |
| 012 | Atlassian, 2022 | The wrong kind of ID deletes 883 sites | [`softdel`](outages/012-atlassian-2022-soft-delete) |
| L01 | CrowdStrike, 2024 | A rule reads a field that was never sent | [`content-gate`](outages/L01-crowdstrike-2024) |
| L02 | xz, 2024 | A backdoor that lived only in the release package | [`release-diff`](outages/L02-xz-2024) |

## Architecture

| # | Case | What it shows | Code |
| --- | --- | --- | --- |
| 003 | Cloudflare LavaRand | Lava lamps as a source of randomness | [`entropy-mix`](architecture/003-cloudflare-lavarand) |
| 005 | Cloudflare Quicksilver | A change reaches the planet in seconds | [`qs-mini`](architecture/005-cloudflare-quicksilver) |
| 008 | Figma | Live editing where the last writer wins | [`multiplayer`](architecture/008-figma-multiplayer) |
| 010 | Stack Overflow | Two layers of cache before the database | [`cache-bench`](architecture/010-stackoverflow-cache) |
| 013 | Slack | Consistent hashing | [`ring`](architecture/013-slack-consistent-hashing) |
| 017 | Google Spanner | Clocks that admit how wrong they could be | [`truetime`](architecture/017-spanner-truetime) |

## Performance

| # | Case | What it shows | Code |
| --- | --- | --- | --- |
| 004 | Cloudflare Pingora | One shared pool of connections | [`pool-bench`](performance/004-cloudflare-pingora) |
| 009 | Discord | A thousand identical requests, one query | [`coalesce-bench`](performance/009-discord-coalescing) |
| 018 | Twitter | Parallel calls and a retry budget | [`fanout`](performance/018-twitter-fanout) |

## News

| # | Case | What it shows | Code |
| --- | --- | --- | --- |
| B01 | PHP2Shell | Is your PHP version patched? | [`php-patch-check`](news/b01-php-patch-check) |
| B02 | Anthropic Scion | Content-addressed storage | [`content-addressed`](news/b02-content-addressed) |
| B03 | GitLab, CVE-2026-110264 | Is your GitLab version patched? | [`gitlab-patch-check`](news/b03-gitlab-patch-check) |
| B04 | Anthropic S-1 | Routing jobs across four chip families | [`chip-router`](news/b04-chip-router) |

## Try it

```bash
git clone https://github.com/duvanmarindev/systems-lab && cd systems-lab
go test ./...
go run ./outages/002-cloudflare-2019-regex/cmd/regex-guard bench
go run ./architecture/003-cloudflare-lavarand/cmd/entropy-mix demo
go run ./performance/004-cloudflare-pingora/cmd/pool-bench
go run ./architecture/005-cloudflare-quicksilver/cmd/qs-mini demo
go run ./architecture/008-figma-multiplayer/cmd/multiplayer
go run ./performance/009-discord-coalescing/cmd/coalesce-bench
go run ./architecture/010-stackoverflow-cache/cmd/cache-bench
go run ./outages/011-knight-capital-2012/cmd/deploy-verify
go run ./outages/012-atlassian-2022-soft-delete/cmd/softdel demo
go run ./architecture/013-slack-consistent-hashing/cmd/ring demo
go run ./architecture/017-spanner-truetime/cmd/truetime demo
go run ./performance/018-twitter-fanout/cmd/fanout
go run ./outages/006-cloudflare-2025-feature-file/cmd/config-gate check outages/006-cloudflare-2025-feature-file/testdata/v42.json -prev outages/006-cloudflare-2025-feature-file/testdata/v41.json
go run ./outages/007-aws-2017-s3/cmd/capacity-guard --match 's3-*' --dry-run
go run ./outages/L01-crowdstrike-2024/cmd/content-gate demo
go run ./outages/L02-xz-2024/cmd/release-diff -demo
go run ./news/b01-php-patch-check --version 8.4.27
go run ./news/b02-content-addressed checkout main
go run ./news/b03-gitlab-patch-check --version 19.4.2-ee
go run ./news/b04-chip-router
```

MIT License · [Duván Marín](https://www.duvanmarin.dev)
