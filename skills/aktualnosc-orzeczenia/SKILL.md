---
name: aktualnosc-orzeczenia
description: Use when the user wants to know whether a Polish ruling can still be relied on — "is this judgment still good law", "was it overturned", "czy to orzeczenie jest aktualne", or before quoting a ruling in a brief, opinion or appeal.
---

# Czy orzeczenie można dziś powołać

1. `sprawdz_sygnature` — existence, court, date; read `status_orzeczenia` (colour and reasons).
2. `losy_orzeczenia` — did a higher court uphold, change or set it aside (`los`, with evidence). `brak_danych` means "not established", never "upheld". SN, NSA and TK rulings are last instance by default.
3. `cytowania_orzeczenia` with `sortuj: data` — how many rulings cite it and whether courts still do (date of the newest). Citation is not approval.
4. For every reason `podstawa_zmieniona`: `porownaj_brzmienie` for that article with `data1` = date of the ruling (no `data2` = today). Summarise the change in one sentence.
5. If the ruling concerns a contested issue (e.g. an SN resolution): `rozbieznosc_orzecznicza` for the main provision — a statistical signal with n.

## Verdict (always one of three, with the reason)
- **można powoływać** — exists, not set aside, basis unchanged, still cited;
- **powoływać ostrożnie** — e.g. the provision was amended after the ruling, or citations stopped; say what to check;
- **nie powoływać** — set aside, or based on a provision no longer in force, or not found.

Give the source of the ruling (`zrodlo`, `zrodlo_url`). End with: wynik informacyjny, nie porada prawna.
