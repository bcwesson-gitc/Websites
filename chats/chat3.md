# Lionsbridge Website Redesign

_Started 2026-04-23 03:03 UTC_

---

## User

Redesign and update the Lionsbridge investments website and create materials it is primarily using the Lionsbridge style at the moment and website is at www.lionsbridgeinvestments.co.uk match to the new Westech and Lionsbridge websites

## Assistant

I'll help you redesign the Lionsbridge Investments website. Let me first explore what's in the project to understand the current state and the reference materials.

_[tool: list_files]_

_[tool: list_files]_

_[tool: list_files]_

_[tool: list_files]_

_[tool: list_files]_

_[tool: read_file]_

Let me explore the existing Lionsbridge investments site and the reference Westech/Lionsbridge sites to understand the visual language.

_[tool: read_file]_

_[tool: read_file]_

Let me check the existing Lionsbridge Investments site draft and then look at what's needed.

_[tool: read_file]_

I have enough understanding now. Let me check the current live site and screenshots quickly, then build the redesigned Lionsbridge Investments site with matching Westech/Lionsbridge vocabulary.

_[tool: snip]_

_[tool: list_files]_

_[tool: list_files]_

I have enough context now. The existing `lionsbridge-investments-site.html` is already well-built with matched style system. The user wants it updated/redesigned to better match the Westech and Lionsbridge sites. Let me create an improved version that aligns more tightly with the visual vocabulary of those two sites.

Looking at the three sites:
- **Westech**: red (#B23621), Cinzel + Poppins, bold uppercase, industrial layout, sunrise-stripe logo, group bar with red accent, red-band divider
- **Lionsbridge (Operator)**: navy (#1F2347) + gold (#C9A35A), Cormorant Garamond italic display, § section markers, editorial/merchant-banker feel
- **Lionsbridge Investments (current draft)**: oxblood (#8A2B2F) + navy — but this breaks the family visual unity

The redesign should use **navy + gold** (Lionsbridge family palette) rather than oxblood, but distinguish Investments through layout, voice and motif — treating it as the capital/sponsor arm. I'll redesign keeping the same component vocabulary as the other two sites for consistency.

_[tool: write_file]_

_[tool: snip]_

_[tool: done]_

_[tool: snip]_

_[tool: fork_verifier_agent]_

Redesigned the Lionsbridge Investments site to align with the Westech and Lionsbridge (operator) sites:

**Visual system unified with siblings:**
- Navy (#1F2347) + gold (#C9A35A) palette shared with the Lionsbridge operator site (dropped the standalone oxblood — it broke family unity)
- Same Cormorant Garamond / Inter / JetBrains Mono type stack
- Matching group bar, topbar, § section markers, stats layout, mandate trio, CTA block, footer

**Borrowed the Westech vocabulary where it strengthens the capital-arm voice:**
- **Gold band** transition device (mirrors Westech's red-band)
- **Info box** on the CTA with direct-line key/value rows
- **Register table** for history (like Westech's project register)

**New Investments-specific sections:**
- Hero certificate motif (sovereign ledger lines + gold seal §)
- **Structure diagram** — dashed-line flow across the three Group entities with "You are here" pill
- **Capital sources** grid — sovereign / institutional / strategic / own-account

All three Group sites now cross-link cleanly through the group bar and footer.

## User

create templates for reports, letters, memos etc for each brand

## Assistant

_[tool: snip]_

_[tool: list_files]_

_[tool: list_files]_

Let me plan this efficiently. I'll create a stationery template set — letterhead, memo, and report cover — for each of the three brands, using the established visual systems.

_[tool: update_todos]_

_[tool: read_file]_

_[tool: snip]_

I'll build a unified stationery template set — one A4-page HTML file per artifact per brand, all sharing the established visual systems. Let me create the templates in a `templates/` folder.

_[tool: write_file]_

_[tool: write_file]_

_[tool: snip]_

Now let me build the Lionsbridge Investments templates — letter, memo, report cover.

_[tool: write_file]_

## Assistant

Now let me build the Lionsbridge Investments templates (letter, memo, report).

_[tool: write_file]_

_[tool: write_file]_

_[tool: write_file]_

_[tool: snip]_

_[tool: update_todos]_

Now the Lionsbridge (operator) templates. Same navy+gold system, but Sydney-based operating-company voice.

_[tool: write_file]_

_[tool: write_file]_

_[tool: write_file]_

_[tool: update_todos]_

Now the Westech (engineering) templates. Let me quickly peek at the Westech site to make sure I match its visual system correctly.

_[tool: grep]_

_[tool: read_file]_

Got the Westech system. Now the three Westech templates — Cinzel/Poppins, red + cream, sunrise stripe motif.

_[tool: write_file]_

_[tool: write_file]_

_[tool: write_file]_

_[tool: update_todos]_

_[tool: done]_

Stationery system is up. Nine A4 templates across the three Wesson Group companies, landing on an index that links them all.

**Per company, three artifacts:**
- **Letterhead** — full page with header, addressee, subject, body, signature, footer
- **Memorandum** — To/From/Date/CC fields, subject, structured body, decision block
- **Report cover** — titled cover with project metadata, revision table, classification stamp

**Brand-accurate detail:**
- **Investments (London)** — Cormorant italic wordmark, navy+gold, Mayfair return address, "Vol. III · Fol. ..." ledger register, IC routing, data-room cover
- **Lionsbridge (Sydney)** — Same navy+gold family (signals Group unity), Governor Phillip Tower address, board/operating voice, production figures panel on the memo
- **Westech (Sydney)** — Cinzel WES*TECH* wordmark, sunrise stripe header, red classification bar, project/discipline/phase reference grid, CPEng stamp, NI 43-101 revision table

All A4 with `@page { size: A4; margin: 0 }` so print-to-PDF comes out clean. Placeholders are in `[square brackets]` for drop-in use.

Next steps if useful: envelopes (DL/C5), email signature HTML blocks, business card A4 sheet layout, or a second-page continuation style.

