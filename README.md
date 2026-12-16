# The Supreme King's Castle (SKC) - system overview

SKC is a Yu-Gi-Oh! card database and toolset, live at [thesupremekingscastle.com](https://thesupremekingscastle.com). It's a one-person project, started in June 2019, that has grown from a single website into a set of front ends, APIs and data tools.

This document maps the projects and how they connect. Each project gets its own section as it's mapped; so far that's **skc-site**.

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
    class rcl,heart,sugg,deck,go,api,droid,batch,swift,nebu todo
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
| [skc-rcl](https://github.com/ygo-skc/skc-rcl) | TypeScript | Shared React card UI - previews, card art, frame colours | To map |
| [skc-api](https://github.com/ygo-skc/skc-api) | Kotlin | Cards, products, ban lists, search, stats | To map |
| [skc-suggestion-engine](https://github.com/ygo-skc/skc-suggestion-engine) | Go | Card links, archetypes, trending, card of the day | To map |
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
