# Evergreen Digital Menu Board integration — review proposal

Status: design only. The existing main branch and deployed image-based display remain unchanged. This public document contains only a proposed display contract, not internal business data, credentials, or customer-specific policies.

## Responsibility and compatibility

The business application will be the authoritative editor of the menu, prices and availability. This repository remains the public display/publishing target, not a second POS or inventory system. Existing image readers request `menu.jpg` through `menu10.jpg`. A legacy television app may request those image files directly rather than loading the Pages HTML. Replacing the HTML alone therefore does not guarantee television compatibility.

Phase 1: generate branded 16:9 artwork from the approved structured menu and publish it under the existing lowercase image filename(s). Preserve the live URL, image polling, rotation and last-known-good behavior. Validate layout, device rendering and readable text before activation. Do not introduce sample menus to the live board.

Phase 2: optionally add a structured browser renderer, beginning with a separate preview route. Accept only a validated public menu snapshot and retain the previous image-based fallback. Update the television software only after device-specific testing.

## Proposed public display snapshot — schema version 1

Publish an allowlisted, minimal document such as `menu.json`, containing only content intended to be visible to guests. Field names below are a review proposal, not a deployed API.

| Object | Fields |
|---|---|
| Snapshot | schema_version, publication_id, revision, published_at, effective_at, currency, board_title |
| Board style | approved layout template ID, aspect ratio, safe area, scalable colors, typography, logo asset path, guest QR asset path, fallback image path |
| Slide | opaque slide id, title, sequence, approved rotation duration, sections |
| Section | opaque section id, title, subtitle, sequence, visibility, layout region, items |
| Item | opaque display id, guest-facing name, description, note, approved display_price_cents, optional price label, status, asset path, sort, guest-facing badges |
| Status | active or sold_out (when the approved display mode shows sold-out items). Removed/hidden items are omitted from the public render payload. |

Public snapshots must NOT contain ingredient/recipe specifications, plate cost, target margin, stock counts, contracts, supplier pricing, private identifiers, account records, staff/agent identities, API keys or approval history. No editable authoring interface or privileged credentials in this repository or on the TV. Archived public snapshots and Git history may remain publicly accessible, so publish guest-facing data only.

Amounts in integer minor currency units; format according to the configured currency. Guest-visible strings are plain text, not executable HTML. Asset paths are allowlisted relative HTTPS-hosted resources; no executable content or arbitrary remote URLs. A snapshot has a revision and supports deterministic, atomic versioned publication of its referenced assets where feasible. An invalid, missing or stale update must not replace the last-known-good displayed revision. A failed update or offline board may display old data, so the authoritative POS must enforce current sale permissions and prices independently.

## Publishing integration

A trusted server-side publisher receives an approved, immutable public projection; generates artwork using the approved template; checks readability, overflow and required field integrity; and updates the existing repository using scoped GitHub credentials kept outside published content. The server records revision, artifact hashes, publication/verification state and rollback history in its own private store. No direct unrestricted AI-to-GitHub write access. GitHub Pages publication and display refresh are asynchronous; do not claim a television has refreshed without device evidence. For emergency removals, the POS must stop new sales promptly even if the legacy board cannot refresh immediately. A rollback must revalidate current availability and sale restrictions rather than silently restore an invalid menu.

## Acceptance checklist before changing main

- Existing URL, image filenames, rotation and offline/last-known-good fallback preserved.
- Field-level changes can be previewed before publication, with a valid menu image generated from the same accepted revision as the public snapshot.
- Large/long content does not overlap or clip at target resolutions, including 1920x1080 and 3840x2160; readability tested on the target TV.
- Sold-out display or hidden item behavior follows the published presentation mode; items removed from sale cannot be reintroduced by stale updates.
- POS and menu use the same approved effective price, while existing transactions retain their original price.
- Revision, asset-load failure, stale data, rejected update, network interruption, rollback and older TV compatibility tested.
- Public files and Git history contain only guest-facing information, never private operational data or secrets.
- Consolidated business application and publishing service verified in staging, with no competing item master, costing engine or inventory ledger.

Do not merge this review branch as a functional integration. Implementation and release are separate milestones, with no production display changes until testing and approval.
