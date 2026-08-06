## HugMesh Systems

Self-hosted, federated community platform: an Angular native-federation host shell backed by reactive Spring Boot BFFs, fronted by a Casdoor-secured gateway, plus a separate Gentoo-based sovereign appliance-image pipeline for running the whole stack on owned hardware.

> GitHub org login is still `Snapdragon-Systems` (unchanged) — every repo underneath it has already been renamed from its old `snapdragon-*` prefix to `hugmesh-*`. The live deployment domain, `snapdragon.systems`, and the real k8s namespace literals (`snapdragon-frontend`, `snapdragon-backend`) are likewise unchanged and kept verbatim throughout this page — they're real, unrenamed infra identifiers, not brand references.

### Architecture

```mermaid
flowchart TD
    Client(["Browser"]) --> Shell["hugmesh-host-shell<br/>Angular native-federation shell"]

    subgraph HugMeshSystemsNS["snapdragon.systems namespace"]
        direction TB
        subgraph HugMeshFrontend["snapdragon-frontend"]
            Shell
        end
        subgraph HugMeshBackend["snapdragon-backend"]
            Gateway["Gateway layer<br/>hugmesh-gateway / -fe-gateway / -be-gateway / -pki-gateway<br/>Casdoor OAuth2 + routing"]
            BFFs["Feature BFFs<br/>admin / user / mod / wiki / tube / owncast / forum / mesh / character-forge"]
        end
    end

    Shell --> Gateway
    Shell -.->|"federated module manifests"| FedAPI["hugmesh-federation-api"]
    Shell -.->|"static remote bundles"| Fragments["hugmesh-remote-fragment"]
    Gateway --> BFFs
    BFFs --> Shared["Shared Java libs<br/>hugmesh-parent -&gt; hugmesh-commons -&gt; hugmesh-auth-core"]
    Shared --> CI["hugmesh-build-config + hugmesh-actions<br/>shared CI / static analysis"]

    subgraph Appliance["Sovereign appliance build (separate pipeline)"]
        Generator["hugmesh-generator<br/>Gentoo stage4 image build, K8s bring-up, MDM, Studio wizard"]
    end

    subgraph GamesPortal["hugmesh.games portal (loosely integrated)"]
        Games["hugmesh-games<br/>Godot 4 WASM multiplayer portal"]
    end
```

Each feature area (admin, user, mod, wiki, tube, owncast, forum, mesh, matrix/mastodon, character studio, character forge) is a paired reactive BFF + Angular federated UI remote, mounted into the host shell at runtime. `hugmesh-generator` and `hugmesh-games` are architecturally separate from the web platform above, with narrow integration points.

### Repos

#### Platform core / gateway

| Repo | Description |
|---|---|
| [hugmesh-host-shell](https://github.com/Snapdragon-Systems/hugmesh-host-shell) | HugMesh Systems mainpage — Angular native-federation host shell that mounts the feature UI remotes; deployed at snapdragon.systems. |
| [hugmesh-gateway](https://github.com/Snapdragon-Systems/hugmesh-gateway) | Spring Cloud Gateway for HugMesh Systems. |
| [hugmesh-fe-gateway](https://github.com/Snapdragon-Systems/hugmesh-fe-gateway) | Per-node front-end Spring Cloud Gateway (reuses hugmesh-gateway code/image). |
| [hugmesh-be-gateway](https://github.com/Snapdragon-Systems/hugmesh-be-gateway) | Per-node back-end Spring Cloud Gateway (reuses hugmesh-gateway code/image). |
| [hugmesh-pki-gateway](https://github.com/Snapdragon-Systems/hugmesh-pki-gateway) | Reactive Spring Cloud Gateway with Postgres-backed routes and Casdoor OAuth2. |
| [hugmesh-federation-api](https://github.com/Snapdragon-Systems/hugmesh-federation-api) | Dynamic federation registry + manifest API (DB-hosted federated modules). |
| [hugmesh-remote-fragment](https://github.com/Snapdragon-Systems/hugmesh-remote-fragment) | Sync-and-serve-static nginx fleet serving federated, DB-hosted fragment bundles for snapdragon.systems. |

#### Shared libraries & build infra

| Repo | Description |
|---|---|
| [hugmesh-parent](https://github.com/Snapdragon-Systems/hugmesh-parent) | Ecosystem metapom: Spring Boot 3.5.5 / Java 21 reactive-BFF baseline (shared starters, dependencyManagement, pluginManagement, GitLab Maven publishing). |
| [hugmesh-commons](https://github.com/Snapdragon-Systems/hugmesh-commons) | Canonical shared security/tenancy/config/web building blocks (Casdoor authorities, issuer→domain registry, role/tenant helpers, multi-issuer wiring, ApiException). |
| [hugmesh-auth-core](https://github.com/Snapdragon-Systems/hugmesh-auth-core) | Shared auth core: account/session/bff-session store, Casdoor-admin client, MFA subsystem, session-cookie + internal-token filters. Consumed by user-bff (login/OIDC) and admin-bff. Depends on hugmesh-commons. |
| [hugmesh-build-config](https://github.com/Snapdragon-Systems/hugmesh-build-config) | Shared static-analysis rulesets (PMD/Checkstyle/SpotBugs); referenced by hugmesh-parent. |
| [hugmesh-actions](https://github.com/Snapdragon-Systems/hugmesh-actions) | Shared CI actions for the HugMesh hybrid architecture. |

#### Sovereign appliance pipeline

| Repo | Description |
|---|---|
| [hugmesh-generator](https://github.com/Snapdragon-Systems/hugmesh-generator) | Crossdev-based Catalyst scripts for building hardened Gentoo stage4 images (RPi 5 / aarch64 + Kubernetes). |

#### Identity, admin & access

| Repo | Description |
|---|---|
| [hugmesh-login-ui](https://github.com/Snapdragon-Systems/hugmesh-login-ui) | Login micro-frontend (federated UI remote). |
| [hugmesh-admin-bff-api](https://github.com/Snapdragon-Systems/hugmesh-admin-bff-api) | Admin-scoped reactive BFF. |
| [hugmesh-admin-ui](https://github.com/Snapdragon-Systems/hugmesh-admin-ui) | Admin federated UI remote (paired with hugmesh-admin-bff-api). |
| [hugmesh-user-bff-api](https://github.com/Snapdragon-Systems/hugmesh-user-bff-api) | User-scoped reactive BFF for snapdragon.systems — profile, cards, self-block, federation client. |
| [hugmesh-user-ui](https://github.com/Snapdragon-Systems/hugmesh-user-ui) | User federated-remote UI for snapdragon.systems (paired with hugmesh-user-bff-api). |
| [hugmesh-mod-bff-api](https://github.com/Snapdragon-Systems/hugmesh-mod-bff-api) | Moderator-scoped reactive BFF for snapdragon.systems — federation client + Matrix/Mastodon moderation. |
| [hugmesh-mod-ui](https://github.com/Snapdragon-Systems/hugmesh-mod-ui) | Moderator federated-remote UI for snapdragon.systems (paired with hugmesh-mod-bff-api). |
| [hugmesh-superadmin-service-catalog-ui](https://github.com/Snapdragon-Systems/hugmesh-superadmin-service-catalog-ui) | Superadmin App-Store console — native-federation remote over hugmesh-admin-bff-api `/bff/superadmin/service-store` + `/bff/superadmin/app-profiles`; mounted by the host at `/appstore`. |

#### Federation & chat

| Repo | Description |
|---|---|
| [hugmesh-matrix-ui](https://github.com/Snapdragon-Systems/hugmesh-matrix-ui) | Matrix + Mastodon Angular micro-frontends for the snapdragon.systems host. |
| [hugmesh-mastodon-ui](https://github.com/Snapdragon-Systems/hugmesh-mastodon-ui) | Mastodon micro-frontend (federated UI remote). |
| [hugmesh-mesh-bff-api](https://github.com/Snapdragon-Systems/hugmesh-mesh-bff-api) | Mesh BFF: Meshtastic node directory, bridge sync, and mesh functions for the HugMesh platform. |
| [hugmesh-user-mesh-ui](https://github.com/Snapdragon-Systems/hugmesh-user-mesh-ui) | User-facing mesh dashboard — federated Angular remote: LoRa node directory, my mesh devices, mesh-enabled channels; paired with hugmesh-mesh-bff-api. |
| [hugmesh-character-forge-bff-api](https://github.com/Snapdragon-Systems/hugmesh-character-forge-bff-api) | 3D character forge: BFF API + Godot character-maker game + federated UI — maps SVG VN characters to 3D avatars (anime/FF/furry/D&D) for the Shadows-of-the-Net XR chat room. |

#### Community services

| Repo | Description |
|---|---|
| [hugmesh-wiki-bff-api](https://github.com/Snapdragon-Systems/hugmesh-wiki-bff-api) | Wiki BFF (Kiwix-backed) — writable content store + role-gated edit/access, ZIM rebuild source of truth. |
| [hugmesh-wiki-ui](https://github.com/Snapdragon-Systems/hugmesh-wiki-ui) | Wiki management UI — native-federation remote, role-gated content + access console over hugmesh-wiki-bff-api. |
| [hugmesh-tube-bff-api](https://github.com/Snapdragon-Systems/hugmesh-tube-bff-api) | Tube BFF (LocalTube) — use grant/timeout/ban overlay + Google-subs/yt-dlp download + owner-private viewing (x86+GPU optional service). |
| [hugmesh-tube-ui](https://github.com/Snapdragon-Systems/hugmesh-tube-ui) | Tube service Angular federated UI remote — My Tube console + admin access grants + storage budgets. |
| [hugmesh-owncast-bff-api](https://github.com/Snapdragon-Systems/hugmesh-owncast-bff-api) | Owncast BFF — broadcast grant/timeout/ban overlay + per-streamer provisioning (x86+GPU optional service). |
| [hugmesh-owncast-ui](https://github.com/Snapdragon-Systems/hugmesh-owncast-ui) | Owncast streaming Angular federated UI remote — My Stream console + admin broadcast-grant console + mod view. |
| [hugmesh-forum-api](https://github.com/Snapdragon-Systems/hugmesh-forum-api) | phpBB 3.3 headless JSON API extension — the forum-bff backend. |
| [hugmesh-forum-bff-api](https://github.com/Snapdragon-Systems/hugmesh-forum-bff-api) | Forum-scoped reactive BFF (paired with hugmesh-forum-api and hugmesh-forum-ui). |
| [hugmesh-forum-ui](https://github.com/Snapdragon-Systems/hugmesh-forum-ui) | Forum (headless phpBB) Angular native-federation remote — served at `/social/forum`, consumes `/bff/forum/**`. |
| [hugmesh-character-studio-ui](https://github.com/Snapdragon-Systems/hugmesh-character-studio-ui) | VN character studio — Gaia/Picrew-style layered SVG anthro/furry avatar creator (native-federation remote, optional mesh feature). |

#### Dev tools

| Repo | Description |
|---|---|
| [hugmesh-api-docs](https://github.com/Snapdragon-Systems/hugmesh-api-docs) | Admin-gated federated remote: browse the platform OpenAPI specs (reuses hugmesh.games api-docs). |

#### Games portal

| Repo | Description |
|---|---|
| [hugmesh-games](https://github.com/Snapdragon-Systems/hugmesh-games) | Godot 4 WASM game studio and portal: self-hosted, SSE multiplayer sessions, built-in RPG and visual-novel authoring. |

#### Org meta

| Repo | Description |
|---|---|
| [.github](https://github.com/Snapdragon-Systems/.github) | This repo — org-wide community health files and public profile. |
| .github-private | Org-wide defaults for private repos. |
