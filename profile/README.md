<div align="center">
  <a href="https://github.com/melodee-project/melodee">
    <img src="https://raw.githubusercontent.com/melodee-project/melodee/main/graphics/logo/png/melodee-circular-badge-512.png" alt="Melodee logo" width="144" />
  </a>
  <h1>Melodee</h1>
  <p><strong>Your music. Your server. Your rules.</strong></p>
  <p>Open-source, self-hosted music management and streaming, designed for very large music collections.</p>
  <p>
    <a href="https://github.com/melodee-project/melodee">Melodee</a> &nbsp;·&nbsp;
    <a href="https://github.com/melodee-project/melodee/blob/main/design/STATUS.md">Development status</a> &nbsp;·&nbsp;
    <a href="https://github.com/melodee-project/melodee-net">Existing .NET server</a> &nbsp;·&nbsp;
    <a href="https://www.melodee.org">Website</a>
  </p>
  <p>
    <a href="https://github.com/melodee-project/melodee"><img src="https://img.shields.io/badge/Melodee-In%20development-64748b?style=flat-square" alt="New Melodee distribution in development" /></a>
    <a href="https://github.com/melodee-project/melodee/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-64748b?style=flat-square" alt="MIT-licensed distribution" /></a>
    <a href="https://discord.gg/bfMnEUrvbp"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord community" /></a>
  </p>
</div>

---

## Your collection, without compromise

Melodee is built for music collectors, enthusiasts and homelab operators who want to own their music, organize it intelligently and listen to it on their own terms. The project brings music ingestion, catalog management, streaming, administration and listening applications together in an open ecosystem that you host yourself.

The next generation of Melodee is being developed around a Rust backend, PostgreSQL, dedicated web interfaces and a native command-line client. Our goal is a single, straightforward deployment that can grow with your collection, whether it lives on a home server or across multiple storage volumes.

## One product. One place to start.

**[melodee-project/melodee](https://github.com/melodee-project/melodee)** is the official distribution repository for the new Melodee. It is the home of Docker Compose deployment, coordinated component releases, installation documentation, configuration and system-level qualification.

The distribution is designed to include the API, administration UI, authentication UI and CLI out of the box, together with PostgreSQL and an HTTPS entry point. There is no requirement for users to clone and build each application separately. Android and desktop listening clients are installed independently.

> [!IMPORTANT]
> The new distribution is under active development and is **not yet a production-qualified, installable release**. Component implementation and automated verification do not imply that the assembled system is ready for deployment. Follow the [distribution status](https://github.com/melodee-project/melodee/blob/main/design/STATUS.md) and [roadmap](https://github.com/melodee-project/melodee/blob/main/design/ROADMAP.md) for progress. For the established C#/.NET server, use [melodee-net](https://github.com/melodee-project/melodee-net).

## What makes Melodee different?

The new architecture is designed around the following principles:

- **Music comes first.** Canonical Music Architecture (CMA) gives each distinct Track a stable identity. Releases reference those Tracks, allowing remasters, reissues and compilations to coexist without needlessly duplicating media or breaking favorites and playlists.
- **A curated collection.** Ingestion, metadata enrichment, duplicate detection, audio normalization and quality assessment are integral to the catalog rather than afterthoughts.
- **Built for scale.** A headless Rust service, a normalized PostgreSQL catalog and multiple Storage Volumes are designed for large collections and flexible local or NAS-backed storage.
- **Listen your way.** Native APIs and OpenSubsonic and Jellyfin compatibility are part of the design, alongside Melodee's own listening applications.
- **Operate your way.** A dedicated administration interface and an included, scriptable CLI support both browser-based management and automation, with jobs, reporting and operational visibility.
- **Your server, your accounts.** Self-hosted authentication and authorization are designed around explicit permissions, secure sessions and scoped credentials.

Read more about [Canonical Music Architecture](https://github.com/melodee-project/melodee-api/blob/main/design/OVERVIEW.md).

## The Melodee ecosystem

### Server and administration

| Project | Purpose | Technology |
| --- | --- | --- |
| **[Melodee](https://github.com/melodee-project/melodee)** | Official self-hosted distribution, deployment and operational documentation | Docker Compose, PostgreSQL |
| [Melodee API](https://github.com/melodee-project/melodee-api) | Canonical catalog, media processing, streaming, search, jobs, identity and API contracts | Rust, PostgreSQL, OpenAPI |
| [Melodee Admin UI](https://github.com/melodee-project/melodee-admin-ui) | Web-based catalog and system administration | TypeScript, React, Mantine |
| [Melodee Auth UI](https://github.com/melodee-project/melodee-auth-ui) | Browser sign-in, device consent, account security and recovery | TypeScript, React, Mantine |
| [Melodee CLI](https://github.com/melodee-project/melodee-cli) | Native command-line access, scripting, playlist management and administration; included in the new distribution | Rust |

These projects are developed and versioned independently. The distribution repository coordinates compatible component versions and qualifies them as a complete product.

### Listening applications

| Project | Experience |
| --- | --- |
| [Melodee for Android](https://github.com/melodee-project/melodee-android-app) | Native Android music client with integrated Android Auto, built with Kotlin, Jetpack Compose and Media3. |
| [MeloAmp](https://github.com/melodee-project/meloamp) | Cross-platform desktop music client targeting Linux, Windows and macOS, built with Electron and React. |

Listening applications have their own installation and release lifecycles. Check each client's repository for its supported server versions, platform requirements and release status; compatibility with the new distribution is not assumed.

### Existing implementations

| Project | Purpose |
| --- | --- |
| [Melodee .NET](https://github.com/melodee-project/melodee-net) | The original C#/.NET music server and web application, previously hosted at `melodee-project/melodee`. Existing installation documentation and history remain here. |
| [Melodee Player](https://github.com/melodee-project/melodee-player) | The earlier native Android and Android Auto client. |

The new Melodee is a separate architecture, not an in-place update to the .NET server. Do not point a new installation at an existing .NET database or media library as an upgrade. Migration guidance will be documented in the [official distribution repository](https://github.com/melodee-project/melodee/blob/main/docs/legacy-migration.md).

## Get involved

Whether you are building a homelab, managing a large collection, developing a music client or contributing to an open-source project, there is a place for you in the Melodee ecosystem.

- **Follow the new distribution:** [melodee](https://github.com/melodee-project/melodee), including its [installation guide](https://github.com/melodee-project/melodee/blob/main/docs/installation.md), [architecture](https://github.com/melodee-project/melodee/blob/main/design/ARCHITECTURE.md) and [roadmap](https://github.com/melodee-project/melodee/blob/main/design/ROADMAP.md).
- **Build an integration:** Explore the [native OpenAPI contract](https://github.com/melodee-project/melodee-api/blob/main/openapi/v1/openapi.json) and [API design](https://github.com/melodee-project/melodee-api/tree/main/design).
- **Contribute:** Read the [distribution contribution guide](https://github.com/melodee-project/melodee/blob/main/CONTRIBUTING.md) and open issues or pull requests in the repository responsible for the feature or defect.
- **Join the community:** Visit [melodee.org](https://www.melodee.org) or join the [Melodee Discord](https://discord.gg/bfMnEUrvbp).

The official Melodee distribution is released under the [MIT License](https://github.com/melodee-project/melodee/blob/main/LICENSE). Refer to each repository's license for its own code and to the respective licenses for third-party dependencies.

---

<div align="center">
  <p><strong>Built for people who love music enough to own their collection.</strong></p>
</div>
