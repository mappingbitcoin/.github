# Mapping Bitcoin

open-source Bitcoin ecosystem directory built on OpenStreetMap, Nostr, and Web of Trust

[![Website](https://img.shields.io/badge/mappingbitcoin.com-F7931A?style=flat&logo=bitcoin&logoColor=white)](https://mappingbitcoin.com)
[![API Docs](https://img.shields.io/badge/API_Docs-2D2D2D?style=flat&logo=readthedocs&logoColor=white)](https://mappingbitcoin.com/docs/api-reference)
[![Nostr WoT](https://img.shields.io/badge/nostr--wot.com-8B5CF6?style=flat&logo=data:image/svg+xml;base64,&logoColor=white)](https://nostr-wot.com)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

---

## what is this

most Bitcoin directories are merchant finders. Mapping Bitcoin is a directory for the entire ecosystem: places you can spend sats, organizations building infrastructure, communities growing adoption, people shaping the protocol, and knowledge worth reading

the data is open. the identity layer is user-owned. the trust system runs on social connections rather than corporate authority. the API is available for anyone to build on

## architecture

**data layer**: venue data lives on OpenStreetMap. community-maintained, transparent, survives if we disappear. contributors can add places through the platform and submissions get pushed back to OSM

**identity and social layer**: users authenticate with Nostr keypairs. reviews, ratings, and verifications are published as Nostr events, meaning your data isn't locked in our database. it exists on relays and any Nostr client can surface it

**trust layer**: Web of Trust scoring filters spam without centralized moderation. trust flows through the Nostr follow graph. reviews from people closer to you carry more weight. no blocklists, no moderators, no single point of authority

**storage**: review images stored on Blossom (decentralized). no single server owns your media

**WoT Oracle**: Rust backend maintaining a real-time graph of the Nostr follow network. bidirectional BFS, LRU caching, sub-millisecond cached queries. serves distance and trust scoring via REST API

## what's inside

**merchant map**: interactive map with Bitcoin-accepting venues across 6 continents. filtered by payment type (on-chain, Lightning, contactless), category, and verification status. 19 main business categories, 329+ specific types

**wiki**: encyclopedia of the Bitcoin ecosystem. organizations, open-source projects, key people, books, communities, events. cross-referenced entries forming a navigable knowledge graph

**treasury rankings**: companies and entities holding Bitcoin on their balance sheets

**glossary**: Bitcoin terminology and concepts

**reviews and verification**: cryptographically signed reviews weighted by Web of Trust. merchant verification is self-service and cryptographic via Nostr key + email/domain

**stats**: real-time analytics on venues, categories, countries, and verification coverage

**multilingual**: English, Spanish, Portuguese

## tech stack

- **frontend**: Next.js, TypeScript, Leaflet
- **WoT Oracle**: Rust
- **data source**: OpenStreetMap
- **protocol**: Nostr (identity, reviews, verification)
- **trust**: Web of Trust (oracle, browser extension, SDK)
- **storage**: Blossom (decentralized media)
- **API**: REST, documented at [mappingbitcoin.com/docs/api-reference](https://mappingbitcoin.com/docs/api-reference)

## related projects

| project | description | link |
|---------|-------------|------|
| **Nostr WoT** | decentralized trust infrastructure: oracle, browser extension, SDK | [nostr-wot.com](https://nostr-wot.com) |
| **WoT Extension** | browser extension exposing `window.nostr.wot` API for trust queries | [download](https://nostr-wot.com/download) |
| **WoT SDK** | client-side trust scoring, MIT-licensed | [docs](https://nostr-wot.com/docs) |
| **WoT Oracle** | Rust backend for real-time Nostr follow graph queries | [oracle](https://nostr-wot.com/oracle) |

## contributing

**add venues**: lowest friction contribution. add Bitcoin-accepting merchants you encounter, the platform handles the OSM submission

**wiki entries**: know a Bitcoin organization, project, or community not yet documented? add it to the knowledge base

**code**: Next.js frontend, Nostr protocol integration, geospatial queries. check open issues

**API integrations**: build on top of the open API. venue queries by location, category, and verification status are all available

## links

- **website**: [mappingbitcoin.com](https://mappingbitcoin.com)
- **map**: [mappingbitcoin.com/map](https://mappingbitcoin.com/map)
- **wiki**: [mappingbitcoin.com/wiki](https://mappingbitcoin.com/wiki)
- **API docs**: [mappingbitcoin.com/docs/api-reference](https://mappingbitcoin.com/docs/api-reference)
- **Nostr WoT**: [nostr-wot.com](https://nostr-wot.com)
- **WoT Extension**: [nostr-wot.com/download](https://nostr-wot.com/download)# Mapping Bitcoin

open-source Bitcoin ecosystem directory built on OpenStreetMap, Nostr, and Web of Trust

[![Website](https://img.shields.io/badge/mappingbitcoin.com-F7931A?style=flat&logo=bitcoin&logoColor=white)](https://mappingbitcoin.com)
[![API Docs](https://img.shields.io/badge/API_Docs-2D2D2D?style=flat&logo=readthedocs&logoColor=white)](https://mappingbitcoin.com/docs/api-reference)
[![Nostr WoT](https://img.shields.io/badge/nostr--wot.com-8B5CF6?style=flat&logo=data:image/svg+xml;base64,&logoColor=white)](https://nostr-wot.com)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

---

## what is this

most Bitcoin directories are merchant finders. Mapping Bitcoin is a directory for the entire ecosystem: places you can spend sats, organizations building infrastructure, communities growing adoption, people shaping the protocol, and knowledge worth reading

the data is open. the identity layer is user-owned. the trust system runs on social connections rather than corporate authority. the API is available for anyone to build on

## architecture

**data layer**: venue data lives on OpenStreetMap. community-maintained, transparent, survives if we disappear. contributors can add places through the platform and submissions get pushed back to OSM

**identity and social layer**: users authenticate with Nostr keypairs. reviews, ratings, and verifications are published as Nostr events, meaning your data isn't locked in our database. it exists on relays and any Nostr client can surface it

**trust layer**: Web of Trust scoring filters spam without centralized moderation. trust flows through the Nostr follow graph. reviews from people closer to you carry more weight. no blocklists, no moderators, no single point of authority

**storage**: review images stored on Blossom (decentralized). no single server owns your media

**WoT Oracle**: Rust backend maintaining a real-time graph of the Nostr follow network. bidirectional BFS, LRU caching, sub-millisecond cached queries. serves distance and trust scoring via REST API

## what's inside

**merchant map**: interactive map with Bitcoin-accepting venues across 6 continents. filtered by payment type (on-chain, Lightning, contactless), category, and verification status. 19 main business categories, 329+ specific types

**wiki**: encyclopedia of the Bitcoin ecosystem. organizations, open-source projects, key people, books, communities, events. cross-referenced entries forming a navigable knowledge graph

**treasury rankings**: companies and entities holding Bitcoin on their balance sheets

**glossary**: Bitcoin terminology and concepts

**reviews and verification**: cryptographically signed reviews weighted by Web of Trust. merchant verification is self-service and cryptographic via Nostr key + email/domain

**stats**: real-time analytics on venues, categories, countries, and verification coverage

**multilingual**: English, Spanish, Portuguese

## tech stack

- **frontend**: Next.js, TypeScript, Leaflet
- **WoT Oracle**: Rust
- **data source**: OpenStreetMap
- **protocol**: Nostr (identity, reviews, verification)
- **trust**: Web of Trust (oracle, browser extension, SDK)
- **storage**: Blossom (decentralized media)
- **API**: REST, documented at [mappingbitcoin.com/docs/api-reference](https://mappingbitcoin.com/docs/api-reference)

## related projects

| project | description | link |
|---------|-------------|------|
| **Nostr WoT** | decentralized trust infrastructure: oracle, browser extension, SDK | [nostr-wot.com](https://nostr-wot.com) |
| **WoT Extension** | browser extension exposing `window.nostr.wot` API for trust queries | [download](https://nostr-wot.com/download) |
| **WoT SDK** | client-side trust scoring, MIT-licensed | [docs](https://nostr-wot.com/docs) |
| **WoT Oracle** | Rust backend for real-time Nostr follow graph queries | [oracle](https://nostr-wot.com/oracle) |

## contributing

**add venues**: lowest friction contribution. add Bitcoin-accepting merchants you encounter, the platform handles the OSM submission

**wiki entries**: know a Bitcoin organization, project, or community not yet documented? add it to the knowledge base

**code**: Next.js frontend, Nostr protocol integration, geospatial queries. check open issues

**API integrations**: build on top of the open API. venue queries by location, category, and verification status are all available

## links

- **website**: [mappingbitcoin.com](https://mappingbitcoin.com)
- **map**: [mappingbitcoin.com/map](https://mappingbitcoin.com/map)
- **wiki**: [mappingbitcoin.com/wiki](https://mappingbitcoin.com/wiki)
- **API docs**: [mappingbitcoin.com/docs/api-reference](https://mappingbitcoin.com/docs/api-reference)
- **Nostr WoT**: [nostr-wot.com](https://nostr-wot.com)
- **WoT Extension**: [nostr-wot.com/download](https://nostr-wot.com/download)
