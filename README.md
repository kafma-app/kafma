# Kafma

**The Kafka GUI client and desktop IDE.**

Debug fast. Replay locally.<br>
Intuitive. Simple. Elegant.

Free plan with no cluster limit · No account required · No app telemetry

[Download](#download) · [Website](https://kafma.app) · [Documentation](https://kafma.app/docs) · [Pricing](https://kafma.app/pricing)

![Latest release](https://img.shields.io/github/v/release/kafma-app/kafma?label=latest&color=7c3aed)
![Platforms](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-6b7094)

[![Watch the 30-second Kafma demo on YouTube: filtering a live Kafka topic for failed payments and forwarding them to a local cluster](.github/assets/kafma-demo.png)](https://www.youtube.com/watch?v=P-i1zuH4HH4)

Watch: [Kafka GUI in 30 Seconds](https://www.youtube.com/watch?v=P-i1zuH4HH4) · [Compare Two Kafka Clusters](https://www.youtube.com/watch?v=DjOzUJ7OSc8)<br>
What's new: [Kafma 1.3.0 release notes](https://kafma.app/changelog/v1.3.0)<br>
Read: [A New Kafka Viewer for a Better Debugging Workflow](https://kafma.app/blog/kafka-viewer-debugging-workflow)

## What's inside

- **[Kafka Console](https://kafma.app/features/kafka-console)** — Produce, consume, and inspect messages in one workspace. Send batches, run loops, or produce from a file. Filter by key, value fields, headers, or metadata, and save the filters you reuse. Auto-decode Avro and Protobuf, then replay, forward, or export.
- **[Kafka Data Clone](https://kafma.app/features/kafka-data-clone)** — Copy topic configs, schemas, filtered messages, and consumer offsets to another cluster or a `.kafma` reproduction bundle, with masking. Save a clone setup as a template to run it again. The source stays read-only.
- **[Kafka Cluster Diff](https://kafma.app/features/kafka-cluster-diff)** — Compare topics, partitions, configs, and schemas across two Kafka clusters. See what differs and what's missing, then copy a Markdown report. Both clusters stay read-only.
- **[Kafka Schema Explorer](https://kafma.app/features/kafka-schema-registry)** — Browse, register, and evolve Avro, Protobuf, and JSON schemas. Preview draft changes as you type. Generate mock payloads or validate JSON against any registered version. Works with Confluent-compatible registries and AWS Glue Schema Registry.
- **[Kafka Consumer Inspector](https://kafma.app/features/kafka-consumer-groups)** — Track consumer lag by group, topic, and partition. Inspect members, assignments, and pending messages, then reset offsets or remove stale groups.
- **[Kafka Connect Manager](https://kafma.app/features/kafka-connect)** — Create, configure, and troubleshoot source and sink connectors. Kafka Connect validates every change before it applies. See why tasks fail, restart only the failed ones, and check source offsets and sink lag.
- **Topics and brokers** — Manage topics and browse configuration with an Overrides-only view.
- **Access control** — Browse Kafka ACLs read-only and simulate access against the rules visible through the Kafka Admin API.
- **Operational safety** — Read-only connections (on by default for Production), typed confirmation before cloning into production, and reverting supported changes from Activity Logs.
- **Multi-cluster workspace** — Self-hosted Kafka, Confluent Cloud, and Amazon MSK with SASL (PLAIN, SCRAM, OAUTHBEARER), mTLS, or AWS IAM. Pin favorites to Home and jump anywhere with global search.

## Download

Every download link below always points to the latest stable release.

| Platform              | Architecture  | File                                                                                                                   |
| --------------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------- |
| macOS                 | Apple Silicon | [Kafma-mac-arm64.dmg](https://github.com/kafma-app/kafma/releases/latest/download/Kafma-mac-arm64.dmg)                 |
| macOS                 | Intel         | [Kafma-mac-x64.dmg](https://github.com/kafma-app/kafma/releases/latest/download/Kafma-mac-x64.dmg)                     |
| Windows               | x64           | [Kafma-windows-x64.exe](https://github.com/kafma-app/kafma/releases/latest/download/Kafma-windows-x64.exe)             |
| Windows               | ARM64         | [Kafma-windows-arm64.exe](https://github.com/kafma-app/kafma/releases/latest/download/Kafma-windows-arm64.exe)         |
| Linux · Debian/Ubuntu | x86_64        | [Kafma-linux-x86_64.deb](https://github.com/kafma-app/kafma/releases/latest/download/Kafma-linux-x86_64.deb)           |
| Linux · Fedora/RHEL   | x86_64        | [Kafma-linux-x86_64.rpm](https://github.com/kafma-app/kafma/releases/latest/download/Kafma-linux-x86_64.rpm)           |
| Linux · AppImage      | x86_64        | [Kafma-linux-x86_64.AppImage](https://github.com/kafma-app/kafma/releases/latest/download/Kafma-linux-x86_64.AppImage) |
| Linux · Debian/Ubuntu | ARM64         | [Kafma-linux-arm64.deb](https://github.com/kafma-app/kafma/releases/latest/download/Kafma-linux-arm64.deb)             |
| Linux · Fedora/RHEL   | ARM64         | [Kafma-linux-arm64.rpm](https://github.com/kafma-app/kafma/releases/latest/download/Kafma-linux-arm64.rpm)             |
| Linux · AppImage      | ARM64         | [Kafma-linux-arm64.AppImage](https://github.com/kafma-app/kafma/releases/latest/download/Kafma-linux-arm64.AppImage)   |

Every release includes [release-manifest.json](https://github.com/kafma-app/kafma/releases/latest/download/release-manifest.json) with SHA-256 checksums for every installer. Past versions are on the [Releases page](https://github.com/kafma-app/kafma/releases). Full release notes are in the [Kafma changelog](https://kafma.app/changelog).

## First launch

- **macOS.** Signed with a Developer ID certificate and notarized by Apple. Open the DMG and drag Kafma into Applications.

- **Windows.** Installers are not code-signed, so Microsoft Defender SmartScreen may show "Windows protected your PC." Confirm that the installer was downloaded from this repository, then click **More info → Run anyway**. SHA-256 checksums are provided with every release for manual verification.

- **Linux.** DEB and RPM install through your system package manager. AppImage runs directly — `chmod +x Kafma-linux-*.AppImage` and double-click. None of the Linux packages are signed.

## Support

- **Ask a question or share feedback** → [Discussions](https://github.com/kafma-app/kafma/discussions)
- **Report a bug** → [Issues](https://github.com/kafma-app/kafma/issues)
- **Contact us directly** → [support@kafma.app](mailto:support@kafma.app)

## About

Kafma is a commercial product from [kafma.app](https://kafma.app). Kafma Free never expires, allows commercial use, and has no cluster limit. Pro features require a license — see [Pricing](https://kafma.app/pricing) and [Terms](https://kafma.app/terms).

Kafma keeps itself up to date from this repository's releases. Automatic updates can be turned off in Settings. Updates never send your license key, cluster configuration, or Kafka data — see the [privacy policy](https://kafma.app/privacy).

The application is proprietary software. This repository hosts release downloads and issue tracking. Source code is not public.
