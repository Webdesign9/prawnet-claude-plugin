---
name: strategia-sprawy
description: Use when the user describes a Polish legal dispute or situation and asks about chances, how such cases end, how much courts award, how long it takes, what it costs or which court — e.g. accident compensation, Swiss-franc loan, abusive clause, dismissal, alimony, inheritance (zachowek), "czy warto iść do sądu".
---

# Mapa sprawy

Data from published rulings — describe distributions, never predict this case.

1. Classify the case: `procedura` or `szukaj_wiedzy`; main provision → `tresc_przepisu` and 3 rulings from `wiodace_orzeczenia`.
2. How such cases end: `jak_orzekaja_sady` (kategorie `kredyt_walutowy`, `klauzule_konsumenckie`, `szkoda_osobowa`), separately by who sued (`kierunek`). Report shares with n and the Wilson interval.
3. Amounts: `ile_zasadzaja` (`zadoscuczynienie` / `odszkodowanie`) — median by court level with n and period; segment by legal basis if relevant.
4. Duration: `ile_trwa_sprawa` (topic e.g. `sprawa-frankowa`, `sprawa-o-zadoscuczynienie`, `sprawa-o-zachowek`, `sprawa-o-alimenty`) — first instance and appeal separately.
5. Costs: `oplata_sadowa` (special kinds exist: `pozew-bankowy-konsument`, `pozew-pracownik`, `pozew-alimenty`) and `koszty_zastepstwa` for the claimed amount.
6. Court: `wlasciwy_sad` for the town; over 100 000 zł — sąd okręgowy.
7. Deadline: `przedawnienie` when the event date is known; procedural deadlines: `termin_procesowy`.
8. Opponent is an institution or insurer: `profil_procesowy`.

## Output
Points in order: przepisy → jak orzekają sądy → kwoty → czas → koszty → sąd → termin. Every number with n and period.
Say explicitly: this is statistics of published rulings (settlements and withdrawn claims are invisible), not an assessment of this case. For an assessment, a lawyer: https://prawnet.pl/zlecenie
Never give statistics about individual judges. End with: informacja, nie porada prawna.
