# Prawnet — Polish law for Claude

Plugin for Claude (claude.ai, Claude Desktop / Cowork, Claude Code). It connects Claude to the Prawnet MCP server and adds thirteen skills that Claude applies on its own while working.

## What it gives Claude

**Data (MCP server `https://api.prawnet.pl/mcp`, no account needed):** over 3 million Polish court rulings (common courts, Supreme Court, NSA/WSA, Constitutional Tribunal, KIO), 165 thousand legal acts from the Sejm ELI system with the wording history of the 50 most-cited acts, a citation graph, outcome statistics, KRS and VAT white-list lookups and legal calculators — 47 tools.

**Skills:**

| Skill | Used when |
|---|---|
| `asystent` | a general or multi-part legal matter — routes to the right skill |
| `pytanie-prawne` | a single legal question or a written opinion / memo |
| `weryfikacja-cytatow` | a case number or provision appears — verify before citing |
| `aktualnosc-orzeczenia` | is a ruling still good law: fate, citations, later amendments |
| `przepis-i-orzecznictwo` | an article: text, wording on a date, history, case-law line |
| `umowy` | a contract: are the cited provisions current, abusive clauses |
| `windykacja` | unpaid invoice: limitation, interest, court fee, court, duration |
| `kontrahent` | check a company: KRS, VAT, bank account, court history |
| `strategia-sprawy` | how such cases end, amounts, duration, costs, court |
| `spory` | pleadings and appeals, with a library of procedures (references/procedury.md) |
| `terminy` | deadlines incl. service via the court portal and e-Delivery, interest, fees, PCC |
| `redakcja` | style and form by text type, with drafting rules (references/reguly.md) |
| `pisma-procesowe` | drafting a brief: verified citations, computed amounts and deadlines |

## Install

- **claude.ai / Claude Desktop:** find *Prawnet* in the plugin directory and add it.
- **Claude Code:** `/plugin marketplace add Webdesign9/prawnet-claude-plugin`, then `/plugin install prawnet@prawnet`.
- Connector only: add the remote MCP server `https://api.prawnet.pl/mcp`.

## Links to Prawnet services in answers / Odnośniki do usług Prawnet

Some skills and one MCP prompt (`mapa_sprawy`) end an answer with a link to Prawnet's own paid service: a fixed-price matter review by a lawyer at https://prawnet.pl/zlecenie. Some answers also link to Prawnet's free pages (document templates, the debt recovery path, e-mail alerts on changes in the law). These are Prawnet's own offer, not independent advice. All MCP tools and data are free to use without an account.

Niektóre umiejętności i jeden prompt MCP (`mapa_sprawy`) kończą odpowiedź odnośnikiem do płatnej usługi Prawnet: oceny sprawy przez prawnika za stałą cenę (https://prawnet.pl/zlecenie). Część odpowiedzi zawiera też odnośniki do bezpłatnych stron Prawnet (wzory pism, ścieżka odzyskania długu, powiadomienia e-mail o zmianach przepisów). To oferta Prawnet, a nie niezależna rekomendacja. Narzędzia i dane MCP są bezpłatne i dostępne bez konta.

## Sources

SAOS, Portal Orzeczeń (Ministry of Justice), Supreme Court repository (repozytorium2.sn.pl), Constitutional Tribunal, UZP/KIO, CBOSA via the JuDDGES dataset (CC BY 4.0), ELI Sejm RP, KRS, Ministry of Finance VAT white list, NBP, EUR-Lex. Supreme Court rulings are processed automatically by Prawnet; the Supreme Court does not endorse Prawnet.

Results are information from public sources, not legal advice.

- Documentation: https://prawnet.pl/dane/api
- Support: https://prawnet.pl/kontakt · info@prawnet.pl
- Privacy: https://prawnet.pl/polityka-prywatnosci · Terms: https://prawnet.pl/regulamin

© Prawnet sp. z o.o.
