# The Supreme King's Castle (SKC) - system overview

SKC is a Yu-Gi-Oh! card database and toolset, live at [thesupremekingscastle.com](https://thesupremekingscastle.com). It's a one-person project, started in June 2019, that has grown from a single website into a set of front ends, APIs and data tools.

This document maps the projects and how they connect. Each project gets its own section as it's mapped; so far that's **skc-site**, **skc-rcl**, **skc-api** and **skc-suggestion-engine**.

## Project map

The projects live in the [ygo-skc](https://github.com/ygo-skc) org, plus heart-api from [project-next](https://github.com/project-next). Boxes are coloured by language; solid borders are mapped, dashed ones are still to be mapped.

```mermaid
flowchart LR
    reader([Reader's browser])

    subgraph skc [ygo-skc]
        direction LR
        subgraph frontends [Front ends]
            site[skc-site<br/>web app]
            rcl[skc-rcl<br/>component library]
            swift[skc-swift<br/>iOS]
            droid[skc-droid<br/>Android]
        end

        subgraph services [Services]
            api[skc-api<br/>cards, products, ban lists]
            sugg[skc-suggestion-engine<br/>suggestions, trending]
            deck[skc-deck-api]
            nebu[nebu-api]
            batch[skc-batch]
            go[skc-go<br/>shared Go code]
        end
    end

    subgraph pn [project-next]
        heart[heart-api<br/>YouTube, events, messages]
    end

    reader --> site
    rcl -. npm package .-> site
    site --> api
    site --> sugg
    site --> heart
    api -- "card and product views" --> sugg
    api --> apidb[(MariaDB)]
    sugg -- "gRPC: cards, products" --> go
    sugg --> suggdb[(MongoDB)]
    sugg -- "embeddings, rerank" --> voyage[Voyage AI]

    classDef ts fill:#dbeafe,stroke:#3178c6,stroke-width:2px,color:#1d1d1f
    classDef golang fill:#e0f7fb,stroke:#00add8,stroke-width:2px,color:#1d1d1f
    classDef kotlin fill:#ede4ff,stroke:#7f52ff,stroke-width:2px,color:#1d1d1f
    classDef swiftc fill:#ffe8de,stroke:#f05138,stroke-width:2px,color:#1d1d1f
    classDef rust fill:#f3e9e2,stroke:#a0522d,stroke-width:2px,color:#1d1d1f
    classDef todo stroke-dasharray:5 4

    class site,rcl,heart ts
    class sugg,deck,go golang
    class api,droid,batch kotlin
    class swift swiftc
    class nebu rust
    class heart,deck,go,droid,batch,swift,nebu todo
```

🟦 TypeScript · 🩵 Go · 🟪 Kotlin · 🟧 Swift · 🟫 Rust

---

## 🧰 Languages

![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Go](https://img.shields.io/badge/go-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white)
![Kotlin](https://img.shields.io/badge/kotlin-%230095D5.svg?style=for-the-badge&logo=kotlin&logoColor=white)
![Swift](https://img.shields.io/badge/swift-F54A2A?style=for-the-badge&logo=swift&logoColor=white)
![Rust](https://img.shields.io/badge/rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white)

```mermaid
pie showData title Public SKC repos by main language
    "Go" : 3
    "Kotlin" : 3
    "TypeScript" : 2
    "Swift" : 1
    "Rust" : 1
```

- **TypeScript + React:** the website and the component library it's built from. Once I started using TypeScript, plain JavaScript and I stopped talking.
- **Go:** my favourite these days 🐹, and it keeps taking over more of the backend - the suggestion engine, the deck API and the shared `skc-go` module.
- **Kotlin:** the original API, the Android app and batch jobs. Java got fully phased out.
- **Swift:** the iOS app.
- **Rust:** the new kid, still settling in at `nebu-api`.

| Project | Language | What it does | Status |
| --- | --- | --- | --- |
| [skc-site](https://github.com/ygo-skc/skc-site) | TypeScript | The website | Mapped below |
| [skc-rcl](https://github.com/ygo-skc/skc-rcl) | TypeScript | Shared React card UI - previews, card art, frame colours | Mapped below |
| [skc-api](https://github.com/ygo-skc/skc-api) | Kotlin | Cards, products, ban lists, search, stats | Mapped below |
| [skc-suggestion-engine](https://github.com/ygo-skc/skc-suggestion-engine) | Go | Card links, archetypes, similar cards, trending, card of the day | Mapped below |
| [skc-deck-api](https://github.com/ygo-skc/skc-deck-api) | Go | - | To map |
| [skc-go](https://github.com/ygo-skc/skc-go) | Go | Shared Go code | To map |
| [skc-batch](https://github.com/ygo-skc/skc-batch) | Kotlin | - | To map |
| [nebu-api](https://github.com/ygo-skc/nebu-api) | Rust | - | To map |
| [skc-swift](https://github.com/ygo-skc/skc-swift) | Swift | iOS app | To map |
| [skc-droid](https://github.com/ygo-skc/SKCDroid) | Kotlin | Android app | To map |
| [heart-api](https://github.com/project-next/heart-api) | TypeScript | YouTube uploads, events and site messages (lives in project-next) | To map |

---

## skc-site - the website

The web front end of SKC: search every card, browse by type and attribute, read ban lists and what changed between them, explore products and archetypes, and use tools like a tier list maker and a pull cost calculator.

| | |
| --- | --- |
| Stack | React 19, TypeScript, react-router 7, MUI 9, webpack |
| Testing | Jest + Testing Library (72 test files), Stryker mutation testing |
| Quality gates | GitHub Actions: build, unit tests, eslint on every push |
| Hosting | AWS, served through a CDN |
| Size | ~13.8k lines of TypeScript, 3,600+ commits since 2019 |
| Built with | Agentic AI coding since v3.0.0 (Oct 2026) |

### Built with agentic AI since v3

Since v3.0.0 (October 2026), the site has been written entirely with agentic AI coding tools. The goal is to learn and adopt AI on a real product with real readers, not a demo. Since then, 240+ commits have gone through that workflow.

The engineering standards didn't change. Every change still goes through tests, type checks and lint, and the AI works from written project rules for design, accessibility and behaviour. Changes are reviewed and committed in small pieces.

### Where its data comes from

```mermaid
flowchart LR
    subgraph browser [Browser]
        site[skc-site]
        ls[(localStorage<br/>recently viewed, tier list,<br/>settings)]
    end

    site <--> ls
    site -- "cards, products, ban lists,<br/>search, stats" --> api[skc-api]
    site -- "card links, archetypes, similar cards,<br/>trending, card of the day" --> sugg[skc-suggestion-engine]
    site -- "YouTube uploads, upcoming<br/>events, site messages" --> heart[heart-api]
    site -- "card art" --> img[Image CDN]
    site -- "online members" --> discord[Discord widget]
```

### Pages

```mermaid
flowchart TB
    home[Home<br/>search, card of the day, trending,<br/>upcoming products, YouTube, Discord]

    subgraph browse [Browse]
        cardBrowse[Card Browse<br/>filter ~13.5k cards]
        productBrowse[Product Browse<br/>every release by year]
        banList[Ban List<br/>TCG and Master Duel]
    end

    subgraph detail [Detail pages]
        card[Card page<br/>printings, ban history,<br/>suggestions, mechanics]
        product[Product page<br/>contents, rarities]
        archetype[Archetype page<br/>members and stats]
    end

    subgraph tools [Tools]
        tier[Tier List maker<br/>drag and drop]
        pull[Pull Cost calculator<br/>odds of a chase card]
    end

    search{{Search palette<br/>cmd/ctrl + K, any page}}

    home --> browse
    home --> tools
    cardBrowse --> card
    productBrowse --> product
    banList --> card
    card <--> product
    card --> archetype
    product --> archetype
    search -.-> card
    search -.-> product
```

### Engineering highlights

- **Back is instant.** Going back to any page restores it exactly - scroll position, data, filters, "Show more" counts - with no refetch. A small hook stores state per browser history entry, and pages skip their fetches when restored.
- **Search from anywhere.** A Spotlight-style palette (cmd/ctrl + K) searches cards by name or passcode, previews the highlighted card, and suggests cards and archetypes from the reader's history.
- **Natural-language filters.** Card Browse reads "light dragon lv 4 tuner" as four filters.
- **Accessibility as a rule.** 15px minimum text, 4.5:1 contrast, sequential headings, screen reader labels, and keyboard shortcuts that can be turned off (WCAG 2.1.4).
- **Design system.** A consistent Apple-inspired look built on MUI's theme, with card UI shared through the skc-rcl component library.
- **Lean delivery.** Every page is code-split. Deploys upload the new bundles before the page that points to them, so open tabs keep working through a release.

### How it ships

```mermaid
flowchart LR
    push[Push to GitHub] --> ci[GitHub Actions<br/>build, test, lint]
    ci --> build[webpack production build]
    build --> host[(AWS static hosting)]
    host --> cdn[CDN]
    cdn --> reader([thesupremekingscastle.com])
```

Dependencies are kept current by Renovate.

---

## skc-rcl - the component library

The shared React component library behind SKC's web UI: card previews, card art, attribute and level icons, frame colours, stat tiles and tables. It's published to npm as [`skc-rcl`](https://www.npmjs.com/package/skc-rcl), and every component can be browsed live in its [Storybook](https://ygo-skc.github.io/skc-rcl).

| | |
| --- | --- |
| Stack | React 19, TypeScript, MUI 9 (peer dependency), rollup |
| Testing | Jest + Testing Library (13 test files) |
| Docs | Storybook (24 stories), deployed to GitHub Pages |
| Quality gates | GitHub Actions: unit tests, build (library and Storybook), eslint |
| Distribution | npm package with CommonJS, ES module and type definitions |
| Size | ~1.1k lines of TypeScript, 2,000+ commits since March 2023 |

### What's inside

```mermaid
flowchart LR
    subgraph rcl [skc-rcl]
        direction TB
        card[Card UI<br/>YGOCard, YGOCardPreview,<br/>attribute and level icons,<br/>frame colour indicators]
        photo[Images<br/>card art, product covers]
        display[Data display<br/>Section, Tile, SKCTable,<br/>stat grid, date badges, pie chart]
    end

    rcl -- "npm package" --> site[skc-site]
    rcl -- "Storybook" --> pages[GitHub Pages]
```

### Engineering highlights

- **Consumer-agnostic by design.** The library ships neutral defaults and never takes on a site's palette. Each app themes components through `--<component>-*` CSS custom properties, so the same card preview fits any SKC front end.
- **Text follows the app's theme.** Components use MUI Typography variants and set no font sizes of their own, so they match whatever theme the app uses.
- **One source of truth for card colours.** Card frame and ATK/DEF colours live here only, and tests check that any copy stays identical to the source.
- **Semantic markup.** Label/value facts use `<dl>`, tables use scoped headers, and icons carry alt text ("Dark attribute", "Level").
- **Self-contained bundle.** Icons are bundled as data URIs and each component's CSS is injected at runtime, so apps only install the package.

---

## skc-api - the card database API

The original SKC backend: a REST API over the card database that serves cards, products, ban lists, card search and browse, and database stats. It has been running since June 2019, alongside the website.

| | |
| --- | --- |
| Stack | Kotlin, Spring Boot 4 (WebFlux), coroutines, Spring Data JPA |
| Database | MariaDB |
| API docs | OpenAPI / Swagger UI, generated from the code |
| Testing | JUnit unit tests, Cucumber integration tests (6 feature files), Gatling load tests in Scala |
| Quality gates | GitHub Actions builds and runs the tests on every push; ktlint enforces the official Kotlin style |
| Observability | OpenTelemetry tracing, structured JSON logs |
| Hosting | Docker container on AWS |
| Size | ~5.1k lines of Kotlin, 2,200+ commits since 2019 |

### How a request flows

```mermaid
flowchart LR
    client([skc-site and other clients]) --> filters[Request and response filters<br/>logging, tracing, cache headers]
    filters --> controllers[Controllers<br/>card, search, browse, product,<br/>ban list, stats, status]
    controllers --> services[Services<br/>business logic, ban list diffs,<br/>browse criteria]
    services --> dao[DAO layer<br/>JDBC and Hibernate]
    dao --> db[(MariaDB)]
    services -- "card and product views" --> sugg[skc-suggestion-engine]
```

Card and product views are reported to the suggestion engine in the background, which is what powers the site's Trending section.

### What it serves

| Area | What clients get |
| --- | --- |
| Cards | A card's full details, search by name, browse by criteria (attribute, type, level...) |
| Products | Every product, by type, and a product's full card list |
| Ban lists | Available list dates per format, a list's cards, and what was added or removed since the previous list |
| Stats | Database totals and monster type breakdowns |
| Status | The API's health and its downstream services' |

### Engineering highlights

- **Non-blocking end to end.** Built on WebFlux with Kotlin coroutines, so independent queries run concurrently and request context (logs, traces) follows across threads.
- **Ban list diffs.** The API works out what changed between two lists, which drives the site's "What changed" view.
- **Three layers of testing.** Fast unit tests, Cucumber scenarios that read like plain-English specs, and Gatling simulations for load.
- **Caching where it pays.** Responses carry short client cache headers (never for server errors), and rarely changing data like browse criteria is cached in memory.
- **Lean runtime.** Unused dependencies (Tomcat, HTTP/3, AspectJ) are excluded, and the app runs on a minimal JRE image.

---

## skc-suggestion-engine - suggestions, search and trending

A Go service that adds the "smart" layer on top of the card data. It works out how cards relate to each other, finds similar cards with AI-powered hybrid search, decides archetype membership, picks a card of the day, and tracks what's trending. It started in June 2022 as a way to learn Go.

| | |
| --- | --- |
| Stack | Go, chi router, gRPC + Protocol Buffers |
| Database | MongoDB Atlas, with Atlas Vector Search and Atlas Search |
| AI | Voyage AI embeddings and reranking |
| Testing | Go unit tests (testify) with mocked dependencies |
| Quality gates | GitHub Actions unit tests, CodeQL security scanning |
| Hosting | Docker container on AWS, HTTPS only (TLS 1.3, HTTP/2) |
| Size | ~3.3k lines of Go, 1,200+ commits since 2022 |

### How it fits

```mermaid
flowchart LR
    site[skc-site] --> engine
    api[skc-api] -- "card and product views" --> engine

    subgraph engine [skc-suggestion-engine]
        direction TB
        handlers[HTTP handlers<br/>validation, gzip, logging]
        suggest[Suggest<br/>card text parsing, ranking]
        handlers --> suggest
    end

    engine -- "gRPC" --> ygo[ygo-service<br/>in skc-go]
    ygo --> carddb[(Card database)]
    engine --> mongo[(MongoDB<br/>traffic, card of the day,<br/>archetypes, embeddings,<br/>card mechanics)]
    engine -- "embed and rerank" --> voyage[Voyage AI]
```

Card data comes from `ygo-service` over gRPC; the engine's own data (traffic, card of the day, archetypes, embeddings, mechanics) lives in MongoDB.

### What it serves

| Area | What clients get |
| --- | --- |
| Card suggestions | The materials and cards a card names, the cards that name it, and related archetypes - one card or a batch |
| Similar cards | Cards whose text reads like a given card's |
| Semantic search | Free-text search over card text |
| Product suggestions | The cards a product's contents link to |
| Archetypes | An archetype's members, plus cards included or excluded by card text |
| Card mechanics | A card's text broken into fields: summoning requirements, per-effect tags, frequency |
| Card of the day | One card picked and cached each day |
| Trending | The most viewed cards and products, with their change over time |
| Status | The engine's health and its downstream dependencies |

### How similar cards are found

```mermaid
flowchart LR
    q[Card text or query] --> embed[Embed with<br/>Voyage AI]
    embed --> vec[Vector search<br/>meaning]
    q --> bm25[BM25 text search<br/>keywords]
    vec --> rrf[Reciprocal Rank Fusion<br/>65% vector, 35% text]
    bm25 --> rrf
    rrf --> boost[Small boosts for shared<br/>type, attribute, monster type<br/>similar cards only]
    boost --> rerank[Rerank top 30<br/>with Voyage AI]
    rerank --> hydrate[Card details<br/>from ygo-service]
```

### Engineering highlights

- **Hybrid search.** Vector search catches cards that mean the same thing, BM25 catches exact wording, and Reciprocal Rank Fusion blends the two before a reranker orders the final list. Retrieval, fusion and boosts all run inside one MongoDB aggregation pipeline.
- **Concurrent by default.** Independent calls fan out in parallel, using wait groups and channels - for example, an archetype is looked up three ways at once.
- **Built to run small.** The container runs under a 60 MiB memory cap, so the code avoids allocations: pooled gzip writers and lean database projections.
- **Fails soft.** Batch endpoints return valid, empty results for empty or partly unknown input, and the status endpoint reports each dependency separately instead of failing as a whole.
- **Documented in depth.** A system design doc pins down every endpoint's contract, algorithm and tuning numbers, with sequence diagrams.
