# Procedury Prawnet — pisma w sporach

Each procedure: when · facts to fix · tools · structure · checks. Deadlines given here are orientation only — always confirm with `termin_procesowy` (it holds the presets and the legal basis) and the court's instruction.

## P1. Sprzeciw od nakazu zapłaty (postępowanie upominawcze)
- When: payment order in the summary procedure, user is the defendant. Term: 2 weeks from service (art. 503 § 1 k.p.c.) — `termin_procesowy` zdarzenie for the objection.
- Facts: date and channel of service, claim and its basis, what is disputed (whole / part), evidence.
- Tools: `przedawnienie` (limitation defence), `odsetki` (check claimed interest), `tresc_przepisu`, `wiodace_orzeczenia`.
- Structure: oznaczenie sądu i sygnatury · strony · zaskarżenie w całości/części · wniosek o uchylenie nakazu i oddalenie powództwa · zarzuty (merytoryczne, przedawnienie, wysokość) · wnioski dowodowe · koszty · podpis, załączniki.
- Checks: all pleas and evidence must be raised now (later ones may be precluded); fee: `oplata_sadowa` rodzaj `sprzeciw-upominawcze`.

## P2. Zarzuty od nakazu zapłaty (postępowanie nakazowe)
- Term: 2 weeks (art. 493 k.p.c.). Fee: ¾ (`oplata_sadowa` `zarzuty-nakaz`, consumer variant `zarzuty-nakaz-konsument`).
- Structure like P1; add a request to suspend enforcement of the order if relevant.

## P3. Odpowiedź na pozew
- Term: set by the court (not shorter than 2 weeks) — read it from the summons.
- Facts: claim, factual allegations, documents, defences, counterclaim or set-off.
- Tools: `przedawnienie`, `tresc_przepisu`, `wiodace_orzeczenia`, `sprawdz_sygnature`; opponent profile `profil_procesowy` (institutions, insurers).
- Structure: wnioski (oddalenie, koszty) · stanowisko co do każdego twierdzenia powoda (przyznanie / zaprzeczenie) · zarzuty · uzasadnienie faktyczne i prawne · wnioski dowodowe · załączniki.

## P4. Pozew o zapłatę (upominawczy / EPU / zwykły)
- Use skill `windykacja` for numbers; draft: oznaczenie sądu (`wlasciwy_sad`) · strony z danymi (KRS via `firma_krs`) · WPS · żądanie z odsetkami (type and start date) · wniosek o nakaz zapłaty · uzasadnienie · informacja o próbie polubownego rozwiązania (art. 187 § 1 pkt 3 k.p.c.) · dowody · koszty.
- Template: https://prawnet.pl/wzory-pism/pozew-o-zaplate-w-postepowaniu-upominawczym

## P5. Wniosek o doręczenie wyroku z uzasadnieniem
- Term: 1 week from the announcement (art. 328 § 1 k.p.c.); fee `oplata_sadowa` `uzasadnienie-wyrok`. Needed before an appeal in most cases.

## P6. Apelacja (cywilna)
- Term: 2 weeks from service of the judgment with reasons (art. 369 k.p.c.; three weeks variant when the court extended the reasons — the tool reports it). Fee: `oplata_sadowa` `apelacja` with the appealed value.
- Facts: judgment, scope of appeal, errors of fact and law, new evidence (only if allowed).
- Tools: `tresc_przepisu`, `wiodace_orzeczenia` for each plea, `aktualnosc-orzeczenia` checks, `ile_trwa_sprawa` (repertorium Ca / ACa) for the client's expectations.
- Structure: zaskarżenie (całość/część, wartość przedmiotu zaskarżenia) · zarzuty (naruszenie prawa procesowego — e.g. art. 233 § 1 k.p.c. with concrete evidence; naruszenie prawa materialnego — wrong interpretation / application) · wnioski (zmiana / uchylenie) · uzasadnienie zarzut po zarzucie · koszty.

## P7. Zażalenie
- Term: 1 week from service (art. 394 § 2 k.p.c.); fee ⅕ (`oplata_sadowa` `zazalenie`). Check first whether the order is appealable at all (art. 394 § 1 k.p.c. list or a special provision).

## P8. Odwołanie od decyzji ZUS
- Term: 1 month from service, filed through ZUS (art. 477⁹ § 1 k.p.c.); no fee for the insured (verify with `oplata_sadowa` `pozew-pracownik` / notes).
- Structure: oznaczenie decyzji · żądanie zmiany · zarzuty · dowody · wniosek o rozpoznanie sprawy.

## P9. Odwołanie od decyzji podatkowej / skarga do WSA
- Tax appeal: 14 days, through the authority (art. 223 Ordynacji podatkowej). Complaint to WSA: 30 days, through the authority (art. 53 § 1 p.p.s.a.). Confirm with `termin_procesowy`.
- Tools: `szukaj_interpretacji` / `interpretacja`, `sady_administracyjne_w_liczbach`, NSA/WSA case law via `szukaj_orzeczen` (data up to 5.03.2025 — say so).

## P10. Chronologia akt / pytania do świadków / przygotowanie do negocjacji
- Chronology: table date | event | source document | significance; mark gaps.
- Witnesses: questions grouped by fact to prove, no leading questions to own witnesses.
- Negotiations: BATNA from `strategia-sprawy` (amounts, duration, costs with n), interest accruing per month (`odsetki`), costs of continuing (`oplata_sadowa`, `koszty_zastepstwa`), settlement proposal with instalments.

## P11. Opinia prawna / memo
See skill `pytanie-prawne`, section „Written opinion”.
