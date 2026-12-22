---
name: przepis-i-orzecznictwo
description: Use when the user asks about a specific article of a Polish statute or code (art. X k.c., k.p.c., k.k., k.p., k.s.h., ustawa o VAT…) — its text, its wording on a past date, its amendment history, case law applying it, leading rulings, or how the case law developed over time.
---

# Przepis i orzecznictwo

## Identify the act
Common acts (Dz.U. year/position): k.c. 1964/93, k.p.c. 1964/296, k.k. 1997/553, k.p.k. 1997/555, k.p. 1974/141, k.r.o. 1964/59, k.s.h. 2000/1037, k.p.a. 1960/168. Otherwise `szukaj_aktow` or pass the citation as `przepis`.

## Pick tools by question
- Text now: `tresc_przepisu`. Text on a date: `tresc_przepisu` with `data` (if `brzmienie_na_dzien.dostepne` is false, you do not know that wording — say so).
- When and how it changed: `historia_przepisu`; exact difference: `porownaj_brzmienie`.
- Upcoming changes to the act: `zmiany_aktu`.
- Leading case law: `wiodace_orzeczenia`. Newest: `orzeczenia_do_przepisu`. Volume by court and year: `przepis_w_liczbach`; trend: `trend_przepisu`.
- Divergent case law: `rozbieznosc_orzecznicza` (signal with n, not a conclusion).
- Related provisions: `przepisy_powiazane`. EU background: `zrodla_ue_aktu`, `tsue_w_polsce`.
- Full overview of one article: `analiza_przepisu`.

## Rules
- Rulings from these lists CITE the provision. Do not say how they decided until you have a thesis (`teza`) or read the text at the URL. `przed_wejsciem_przepisu: true` → they did not apply the current wording.
- For a "case-law line" answer, build a timeline: wording changes, jumps in volume, leading rulings, CJEU judgments; flag leading rulings issued before the last amendment.
- Every number with n and period; every ruling with court, date, case number, link and source.
- Historical wordings are reconstructed and approximate — tell the user to confirm in Dziennik Ustaw before relying on them.
End with: informacja, nie porada prawna.
