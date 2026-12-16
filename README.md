# My biggest project - SKC

SKC is a Yu-Gi-Oh! card database and toolset, live at [thesupremekingscastle.com](https://thesupremekingscastle.com). It's a one-person project, started in June 2019, that has grown from a single website into a set of front ends, APIs and data tools.

This document maps the projects and how they connect, with a section for each.

**Jump to:** [skc-site](#skc-site---the-website) · [skc-swift](#skc-swift---the-ios-app) · [skc-droid](#skc-droid---the-android-app) · [skc-rcl](#skc-rcl---the-component-library) · [skc-api](#skc-api---the-card-database-api) · [skc-suggestion-engine](#skc-suggestion-engine---suggestions-search-and-trending) · [skc-go](#skc-go---ygo-service-and-the-shared-go-module) · [skc-deck-api](#skc-deck-api---deck-lists) · [nebu-api](#nebu-api---card-prices) · [heart-api](#heart-api---content-and-community)

## Project map

The projects live in the [ygo-skc](https://github.com/ygo-skc) org, plus heart-api from [project-next](https://github.com/project-next). Boxes are coloured by language; each project's own section shows its databases and outside services.

```mermaid
flowchart LR
    subgraph apps [Apps]
        direction TB
        site[skc-site<br/>web app]
        swift[skc-swift<br/>iOS and iPadOS]
        droid[skc-droid<br/>Android, unreleased]
    end
    rcl[skc-rcl<br/>component library] -. "npm package" .-> site

    subgraph public [APIs every app calls]
        direction TB
        api[skc-api<br/>cards, products, ban lists]
        sugg[skc-suggestion-engine<br/>suggestions, trending]
        heart[heart-api<br/>project-next<br/>YouTube, events, messages]
    end

    subgraph internal [Behind the scenes]
        direction TB
        go[skc-go<br/>ygo-service + shared Go module]
        deck[skc-deck-api<br/>deck lists]
        nebu[nebu-api<br/>card prices]
    end

    apps ==> public
    swift -. "gRPC" .-> go
    api -- "views" --> sugg
    sugg -- "gRPC" --> go
    deck -- "gRPC" --> go

    classDef ts fill:#dbeafe,stroke:#3178c6,stroke-width:2px,color:#1d1d1f
    classDef golang fill:#e0f7fb,stroke:#00add8,stroke-width:2px,color:#1d1d1f
    classDef kotlin fill:#ede4ff,stroke:#7f52ff,stroke-width:2px,color:#1d1d1f
    classDef swiftc fill:#ffe8de,stroke:#f05138,stroke-width:2px,color:#1d1d1f
    classDef rust fill:#f3e9e2,stroke:#a0522d,stroke-width:2px,color:#1d1d1f

    class site,rcl,heart ts
    class sugg,deck,go golang
    class api,droid kotlin
    class swift swiftc
    class nebu rust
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
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#00ADD8', 'pie2': '#7F52FF', 'pie3': '#3178C6', 'pie4': '#F05138', 'pie5': '#A0522D', 'pieSectionTextColor': '#ffffff', 'pieStrokeColor': '#ffffff'}}}%%
pie showData title Public SKC repos by main language
    "Go" : 3
    "Kotlin" : 2
    "TypeScript" : 2
    "Swift" : 1
    "Rust" : 1
```

- **TypeScript + React:** the website and the component library it's built from. Once I started using TypeScript, plain JavaScript and I stopped talking.
- **Go:** my favourite these days 🐹, and it keeps taking over more of the backend - the suggestion engine, the deck API and the shared `skc-go` module.
- **Kotlin:** the original API and the Android app. Java got fully phased out.
- **Swift:** the iOS app.
- **Rust:** the new kid, still settling in at `nebu-api`.

| Project | Language | What it does | Code |
| --- | --- | --- | --- |
| [skc-site](#skc-site---the-website) | TypeScript | The website | [repo](https://github.com/ygo-skc/skc-site) |
| [skc-rcl](#skc-rcl---the-component-library) | TypeScript | Shared React card UI - previews, card art, frame colours | [repo](https://github.com/ygo-skc/skc-rcl) |
| [skc-api](#skc-api---the-card-database-api) | Kotlin | Cards, products, ban lists, search, stats | [repo](https://github.com/ygo-skc/skc-api) |
| [skc-suggestion-engine](#skc-suggestion-engine---suggestions-search-and-trending) | Go | Card links, archetypes, similar cards, trending, card of the day | [repo](https://github.com/ygo-skc/skc-suggestion-engine) |
| [skc-deck-api](#skc-deck-api---deck-lists) | Go | Stores and serves deck lists | [repo](https://github.com/ygo-skc/skc-deck-api) |
| [skc-go](#skc-go---ygo-service-and-the-shared-go-module) | Go | ygo-service (gRPC card data) and the shared Go module | [repo](https://github.com/ygo-skc/skc-go) |
| [nebu-api](#nebu-api---card-prices) | Rust | Card prices by set and rarity | [repo](https://github.com/ygo-skc/nebu-api) |
| [skc-swift](#skc-swift---the-ios-app) | Swift | iOS and iPadOS app, on the [App Store](https://apps.apple.com/app/id6737700875) | [repo](https://github.com/ygo-skc/skc-swift) |
| [skc-droid](#skc-droid---the-android-app) | Kotlin | Android app, not yet released | [repo](https://github.com/ygo-skc/SKCDroid) |
| [heart-api](#heart-api---content-and-community) | TypeScript | YouTube uploads, events and site messages (lives in project-next) | [repo](https://github.com/project-next/heart-api) |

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

<details>
<summary><b>Diagrams and engineering highlights</b></summary>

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

</details>

[↑ Back to the project map](#project-map)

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

<details>
<summary><b>Diagrams and engineering highlights</b></summary>

### What's inside

```mermaid
flowchart TB
    subgraph rcl [skc-rcl]
        direction LR
        card[Card UI<br/>YGOCard, YGOCardPreview,<br/>attribute and level icons,<br/>frame colour indicators]
        photo[Images<br/>card art, product covers]
        display[Data display<br/>Section, Tile, SKCTable,<br/>stat grid, date badges, pie chart]
        card ~~~ photo ~~~ display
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

</details>

[↑ Back to the project map](#project-map)

---

## skc-api - the card database API

The original SKC backend: a REST API over the card database that serves cards, products, ban lists, card search and browse, and database stats. It has been running since June 2019, alongside the website.

| | |
| --- | --- |
| Stack | Kotlin, Spring Boot 4 (WebFlux), coroutines, Spring Data JPA |
| Database | MariaDB - it owns the card database's schema, which ygo-service also reads |
| API docs | OpenAPI / Swagger UI, generated from the code |
| Testing | JUnit unit tests, Cucumber integration tests (6 feature files), Gatling load tests in Scala |
| Quality gates | GitHub Actions builds and runs the tests on every push; ktlint enforces the official Kotlin style |
| Observability | OpenTelemetry tracing, structured JSON logs |
| Hosting | Docker container on AWS |
| Size | ~5.1k lines of Kotlin, 2,200+ commits since 2019 |

<details>
<summary><b>Diagrams and engineering highlights</b></summary>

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

</details>

[↑ Back to the project map](#project-map)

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

<details>
<summary><b>Diagrams and engineering highlights</b></summary>

### How it fits

```mermaid
flowchart LR
    apps[skc-site and<br/>the mobile apps] --> engine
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
    rrf --> boost["Boost matching type,<br/>attribute, monster type<br/>(similar cards only)"]
    boost --> rerank[Rerank top 30<br/>with Voyage AI]
    rerank --> hydrate[Card details<br/>from ygo-service]
```

### Engineering highlights

- **Hybrid search.** Vector search catches cards that mean the same thing, BM25 catches exact wording, and Reciprocal Rank Fusion blends the two before a reranker orders the final list. Retrieval, fusion and boosts all run inside one MongoDB aggregation pipeline.
- **Concurrent by default.** Independent calls fan out in parallel, using wait groups and channels - for example, an archetype is looked up three ways at once.
- **Built to run small.** The container runs under a 60 MiB memory cap, so the code avoids allocations: pooled gzip writers and lean database projections.
- **Fails soft.** Batch endpoints return valid, empty results for empty or partly unknown input, and the status endpoint reports each dependency separately instead of failing as a whole.
- **Documented in depth.** A system design doc pins down every endpoint's contract, algorithm and tuning numbers, with sequence diagrams.

</details>

[↑ Back to the project map](#project-map)

---

## skc-go - ygo-service and the shared Go module

A Go monorepo holding two things the other Go services build on: **ygo-service**, a gRPC service that serves card data, and **common**, a shared module with the gRPC contracts, clients and utilities. Each is versioned and released on its own.

| | |
| --- | --- |
| Stack | Go, gRPC + Protocol Buffers |
| Database | The shared card database (MySQL), read-only |
| API | 17 RPCs across 5 services - Health, Card, Product, Card Restriction, Score |
| Testing | Go unit tests (testify) |
| Quality gates | CodeQL security scanning |
| Hosting | Docker container on AWS, gRPC over TLS |
| Size | ~2.8k lines of Go, 450+ commits since January 2025 |

<details>
<summary><b>Diagrams and engineering highlights</b></summary>

### How it fits

```mermaid
flowchart LR
    subgraph skcgo [skc-go]
        direction TB
        common[common module<br/>proto contracts, gRPC clients,<br/>logging, middleware, text parser]
        ygo[ygo-service<br/>gRPC server]
        common -- "contracts" --> ygo
    end

    sugg[skc-suggestion-engine] -- "gRPC" --> ygo
    common -. "Go module" .-> sugg
    common -. "Go module" .-> deck[skc-deck-api]
    ygo --> db[(Card database)]
    api[skc-api] -- "owns the schema" --> db
```

The contracts live in `common`, so ygo-service and every client compile against the same definitions.

### What ygo-service serves

| Service | What clients get |
| --- | --- |
| Card | Cards by ID or name (one or a batch), cards that reference a name in their text, archetype members and inclusions/exclusions, card colours, a random card |
| Product | A product's cards, product summaries (one or a batch), products released the same day |
| Card Restriction | A card's ban list timeline for a format |
| Score | Genesys format point scores per card and date, current and scheduled |
| Health | The service's status |

### Engineering highlights

- **Contract first.** The `.proto` files are the source of truth; servers and clients are generated from them, so a breaking change shows up at compile time.
- **Thin handlers, rich repositories.** gRPC handlers only adapt requests; all SQL and domain logic lives in repositories, so each layer is easy to test.
- **Batch lookups that report gaps.** Batch RPCs return what they found plus the IDs or names they didn't, instead of failing, and skip the database entirely for empty input.
- **Shared plumbing.** Request-scoped structured logging, interceptors and middleware come from `common`, so every Go service logs the same fields the same way.
- **Defensive defaults.** TLS, keepalives, message size and header caps are set on the server, and it fails fast at startup if the database isn't reachable.

</details>

[↑ Back to the project map](#project-map)

---

## skc-deck-api - deck lists

A Go API for storing and retrieving Yu-Gi-Oh! deck lists. It checks every submitted list against real card data, sorts it into Main and Extra Deck, enforces deck building rules, and can find the decks that feature a given card. It started in January 2024. Submitting decks isn't open to everyone yet, and skc-site doesn't call it yet.

| | |
| --- | --- |
| Stack | Go, chi router, gRPC client (shared skc-go module) |
| Database | MongoDB |
| Testing | Go unit tests |
| Quality gates | GitHub Actions unit tests, CodeQL security scanning |
| Hosting | Docker container on AWS, HTTPS only (HTTP/2) |
| Size | ~1k lines of Go, 370+ commits since January 2024 |

<details>
<summary><b>Diagrams and engineering highlights</b></summary>

### How a deck list is saved

```mermaid
flowchart LR
    submit[Deck list submitted<br/>name, list, tags, video] --> check[Format checks<br/>name, encoding, URL, tags]
    check --> parse[Read the card IDs<br/>and quantities]
    parse --> lookup[Look up every card<br/>ygo-service over gRPC]
    lookup --> split[Split into Main and<br/>Extra Deck, sort A-Z]
    split --> rules[Deck rules<br/>Main 40-60, Extra up to 15,<br/>no unknown or repeated cards]
    rules --> clean[Rewrite the list<br/>in one clean format]
    clean --> store[(MongoDB)]
```

Only the quantity and card ID on each line are read - card names and headings are rebuilt by the server, so every stored list ends up in the same clean format however it was typed.

### What it serves

| Endpoint | What clients get |
| --- | --- |
| Save a deck list | Validates, cleans up and stores a new list |
| Get a deck list | The list with full card details for its Main and Extra Deck |
| Decks featuring a card | Every stored deck that runs a given card |
| Status | The API's health and its downstream dependencies |

### Engineering highlights

- **Two-stage validation.** Cheap format checks run first; only lists that pass make the gRPC round trip to check the cards and the deck building rules.
- **Normalised storage.** Lists are rewritten into one canonical format before they're stored, and card details are filled in from live card data when read, so stored decks never hold stale card text.
- **Shared foundations.** The gRPC client, logging and middleware come from the skc-go module, the same plumbing the suggestion engine uses.

</details>

[↑ Back to the project map](#project-map)

---

## nebu-api - card prices

The newest and smallest SKC service, written in Rust: given a card name, it returns that card's current prices for each printing, by set and rarity. It's a lightweight layer over a card marketplace's price search, started in April 2026, and skc-site doesn't call it yet.

| | |
| --- | --- |
| Stack | Rust (2024 edition), axum, tokio, reqwest, serde |
| Logging | Structured JSON logs (tracing) |
| Size | ~460 lines of Rust, 40+ commits since April 2026 |

<details>
<summary><b>Diagrams and engineering highlights</b></summary>

### How a price lookup works

```mermaid
flowchart LR
    client([Client]) -- "card name,<br/>optional sets and rarities" --> nebu[nebu-api]
    nebu -- "price search" --> market[Card marketplace]
    market --> nebu
    nebu -- "set, rarity, lowest price,<br/>market price" --> client
```

nebu-api narrows the search to Yu-Gi-Oh! singles, sorts by market price, keeps only exact name matches, and returns each printing's lowest price (with shipping, where known) and market price.

### Engineering highlights

- **Typed end to end.** The upstream request is built with small builder methods (`with_rarities`, `with_sets`, `as_card`), and both the request and response are strongly typed with serde, so a change in the upstream shape fails loudly instead of returning bad data.
- **Tuned for a tiny footprint.** The release build uses link-time optimisation, a single codegen unit, stripped symbols and abort on panic, and swaps in the jemalloc allocator.
- **Small responses.** Responses over 1 KB are gzip-compressed, and every response carries a short cache header.

</details>

[↑ Back to the project map](#project-map)

---

## skc-swift - the iOS app

SKC as a native iPhone and iPad app, written in SwiftUI: search, browse, ban lists, trending, and AI-powered card suggestions. It's live on the [App Store](https://apps.apple.com/app/id6737700875). It's a pure client, started in January 2023, that reads from the same backends as the website - and calls ygo-service directly over gRPC.

| | |
| --- | --- |
| Stack | Swift, SwiftUI, SwiftData, gRPC Swift 2 + Protocol Buffers, Kingfisher |
| Platforms | iOS and iPadOS 18.6+, with iOS 26 touches where available |
| Status | Live on the [App Store](https://apps.apple.com/app/id6737700875) |
| Sync | Recently viewed history synced across the user's devices with iCloud |
| Testing | XCTest unit and UI test targets |
| Size | ~14.5k lines of Swift, 1,100+ commits since January 2023 |

<details>
<summary><b>Diagrams and engineering highlights</b></summary>

### How it fits

```mermaid
flowchart LR
    subgraph app [skc-swift]
        direction TB
        views[SwiftUI views<br/>5 tabs, each with its own<br/>navigation stack]
        vms[View models]
        net[Network layer<br/>REST + gRPC]
        store[(SwiftData<br/>recently viewed)]
        views --> vms --> net
        vms --> store
    end

    net -- "REST" --> api[skc-api]
    net -- "REST" --> sugg[skc-suggestion-engine]
    net -- "REST" --> heart[heart-api]
    net -- "gRPC" --> ygo[ygo-service<br/>in skc-go]
    store <-. "iCloud sync" .-> cloud[(iCloud)]
```

REST covers most screens; gRPC serves ban list timelines, Genesys scores and products released on a given day.

### Screens

```mermaid
flowchart LR
    subgraph tabs [Tabs]
        direction TB
        home[Home<br/>card of the day, releases,<br/>upcoming products, YouTube]
        restrictions[Restrictions<br/>TCG, Master Duel, Genesys]
        browse[Browse<br/>cards and products]
        trending[Trending<br/>cards and products]
        search[Search<br/>results, picks, recents]
    end

    card[Card<br/>stats, effect breakdown,<br/>releases, ban history,<br/>suggestions, similar cards]
    product[Product<br/>contents, metric charts,<br/>suggestions]
    archetype[Archetype<br/>members, inclusions,<br/>exclusions]

    home & restrictions & browse & trending & search --> card
    browse & trending --> product
    card <--> product
    card --> archetype
```

### Engineering highlights

- **REST and gRPC side by side.** Most data comes over JSON, while a few calls use generated gRPC Swift clients built from the same `.proto` contracts as the Go services.
- **Native navigation.** Each tab keeps its own navigation stack, and typed destinations let any list - search, suggestions, trending, browse, ban lists - open a card, product or archetype screen. On iOS 26, the tab bar shrinks on scroll and screens zoom in from where they were tapped.
- **Consistent loading states.** Nearly every section shares one pattern: a loading view, an error view with Retry, and an empty state.
- **Caching built in.** Responses are cached with `URLCache` and images with Kingfisher, each with size and time limits; Settings shows each cache's size and lets the user clear it.
- **Genesys support.** Alongside TCG and Master Duel ban lists, the app shows the Genesys point format, with score ranges and sorting.

</details>

[↑ Back to the project map](#project-map)

---

## skc-droid - the Android app

SKC's Android app, built with Jetpack Compose and Material 3. It's an early build, started in November 2025, and hasn't been released on Google Play yet. So far it covers the home feed, trending, search and the card screen.

| | |
| --- | --- |
| Stack | Kotlin, Jetpack Compose, Material 3, Navigation 3, Retrofit + Moshi, Coil |
| Platforms | Android 13+ (API 33), targeting API 36 |
| Status | In development, not on Google Play |
| Size | ~2.9k lines of Kotlin, 260+ commits since November 2025 |

<details>
<summary><b>Diagrams and engineering highlights</b></summary>

### How it fits

```mermaid
flowchart LR
    subgraph app [skc-droid]
        direction TB
        ui[Compose screens<br/>Home, Trending, Card,<br/>search overlay]
        vms[ViewModels]
        repo[Repositories]
        svc[Retrofit services]
        ui --> vms --> repo --> svc
    end

    svc -- "stats, cards, search" --> api[skc-api]
    svc -- "card of the day, trending" --> sugg[skc-suggestion-engine]
    svc -- "upcoming products" --> heart[heart-api]
```

### Screens

```mermaid
flowchart TB
    home[Home<br/>database stats, card of the day,<br/>upcoming products]
    trending[Trending<br/>cards and products]
    search{{Search overlay}}
    card[Card<br/>stats, products it's in]

    home --> card
    trending --> card
    search --> card
```

### Engineering highlights

- **Modern Android stack.** Jetpack Compose with Material 3 and the new Navigation 3 library, where the back stack is a plain list the app owns.
- **Layered like the iOS app.** Screens talk to ViewModels, which go through repositories to typed Retrofit services, so each layer can be swapped or tested on its own.
- **Same backends, same look.** It reads from the same APIs as the website and iOS app, and carries the card frame colours and date badges over from the rest of SKC.

</details>

[↑ Back to the project map](#project-map)

---

## heart-api - content and community

A TypeScript and Express API in the [project-next](https://github.com/project-next) org that serves the content around SKC rather than card data: recent YouTube uploads, upcoming events (like product releases), and site messages. It's built to be shared - any of my sites, channels or podcasts can use it - and has been running since May 2021.

| | |
| --- | --- |
| Stack | TypeScript, Node.js, Express 5, Mongoose |
| Database | MongoDB |
| Auth | Signed tokens (JWT) protect the routes that write data or reach private YouTube features |
| Testing | Mocha unit tests with c8 coverage, Cucumber integration tests, Stryker mutation testing |
| Quality gates | GitHub Actions: unit tests and eslint |
| Hosting | Docker container on AWS |
| Size | ~1.2k lines of TypeScript, 2,400+ commits since May 2021 |

<details>
<summary><b>Diagrams and engineering highlights</b></summary>

### How it fits

```mermaid
flowchart LR
    site[skc-site] --> heart
    swift[skc-swift] --> heart
    droid[skc-droid] --> heart

    subgraph heart [heart-api]
        direction TB
        routes[Express routes<br/>auth middleware]
        ctrl[Controllers]
        routes --> ctrl
    end

    ctrl --> mongo[(MongoDB<br/>messages, events)]
    ctrl -- "uploads, video info,<br/>comments" --> yt[YouTube Data API]
```

### What it serves

| Area | What clients get |
| --- | --- |
| YouTube | A channel's recent uploads and a video's details |
| Giveaways | A random winner picked from a video's commenters who left the required code |
| Messages | Announcements for a site's readers, such as the SKC messages popup |
| Events | Upcoming dates for a service, such as the upcoming TCG products on SKC's home page |
| Status | The API's health |

### Engineering highlights

- **One API, many front ends.** Content that isn't card data lives in one place, so the website and both mobile apps show the same messages and events.
- **Token-protected writes.** Reads are open, while adding messages and events or using the giveaway tool needs a short-lived signed token.
- **Fewer calls to YouTube.** Video lookups are memoised, which saves YouTube API quota and speeds up repeat requests.
- **Tested three ways.** Unit tests with coverage, Cucumber scenarios against the running API, and Stryker mutation testing to check that the tests catch real changes.

</details>

[↑ Back to the project map](#project-map)
