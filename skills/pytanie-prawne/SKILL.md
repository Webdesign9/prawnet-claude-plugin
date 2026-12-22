---
name: pytanie-prawne
description: Answers a single question of Polish or EU law — "czy mogę", "czy wolno", "czy muszę", "czy przysługuje mi", "czy odpowiada za", "co grozi za", "jak złożyć / zaskarżyć", "kto ma rację" — or writes a legal opinion or memo with a recommendation, based on provisions in the wording on the date of the event and on verified case law. Not for contract review (umowy), pleadings (spory) or company checks (kontrahent).
---

# Pytanie prawne

## Steps
1. **Facts.** Date of the event, who is who, what exactly the user wants to know. Ask only about facts that change the answer.
2. **Provisions.** Find the act (`szukaj_aktow`, `szukaj_wiedzy`, `procedura` for "how do I…" questions) and fetch every provision you rely on with `tresc_przepisu` and `data` = date of the event. If it changed over time: `historia_przepisu` / `porownaj_brzmienie`; upcoming changes: `zmiany_aktu`.
3. **Case law for every thesis.** `wiodace_orzeczenia` / `orzeczenia_do_przepisu` / `szukaj_orzeczen`; for a contested point `rozbieznosc_orzecznicza`; EU-derived law `tsue_w_polsce`. Without a thesis (`teza`) or text, do not say how a ruling decided. Where no fitting ruling was found, say so next to the thesis.
4. **Administrative practice.** Tax: `szukaj_interpretacji` / `interpretacja` (KIS). Personal data: `szukaj_decyzji_uodo`.
5. **How to act** (if asked): `wlasciwy_sad`, `oplata_sadowa`, `termin_procesowy`, `przedawnienie`, `rachunki_urzedowe`.
6. **How courts decide in practice** (if the question is about chances or amounts): `jak_orzekaja_sady`, `ile_zasadzaja`, `ile_trwa_sprawa` — statistics with n and period, never a forecast.

## Answer
- First the direct answer (yes / no / it depends on X), then the basis: provisions with links, rulings with court, date, case number, link and source.
- If the result depends on an unknown fact, show both variants.
- Quote provisions only from `tresc_przepisu` output (check any wording taken from elsewhere with `sprawdz_cytat`) (`cytat` gives the correct citation form). Never build URLs yourself — use `citations`.

## Written opinion / memo
Structure: 1. Pytanie i stan faktyczny (with assumptions) · 2. Odpowiedź w skrócie · 3. Podstawa prawna (quoted provisions, wording on the event date) · 4. Orzecznictwo (verified) · 5. Ryzyka i warianty · 6. Rekomendacja i następne kroki · 7. Źródła (tool, date of state). Before handing over run the checks of `weryfikacja-cytatow` and the rules of `redakcja` for „opinia”.

End with: „Wyniki mają charakter informacyjny i nie stanowią porady prawnej.”
