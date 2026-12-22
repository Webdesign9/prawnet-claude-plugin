---
name: windykacja
description: Use when the user in Poland has an unpaid invoice, loan, rent or other money claim and asks what to do, how much they can claim, whether it is time-barred, what interest or court fee applies, or how to sue — e.g. "dłużnik nie płaci faktury", "jak odzyskać pieniądze", "nakaz zapłaty", "EPU".
---

# Odzyskanie należności

Ask only for what is missing: amount, what for, due date, whether both sides are businesses, debtor's town.

## Calculate (all tools are calculators, no guessing)
1. `przedawnienie` — `roszczenie`: `dzialalnosc` (B2B, 3 years, end of year), `sprzedaz-przedsiebiorca` / `dzielo` / `zlecenie` (2 years), `najem`, `ogolne` (6 years)…; `wymagalnosc` = day after the due date. If time-barred, say it first.
2. `odsetki` — from the day after the due date to today: `handlowe` when both are businesses, otherwise `za_opoznienie`.
3. `oplata_sadowa` — `pozew` with `wps` = principal + interest; report also the EPU / nakazowe variant (¼).
4. `koszty_zastepstwa` — `rodzaj: nakazowe` for EPU / order for payment.
5. `wlasciwy_sad` — debtor's town (for B2B note the commercial court listed in `sprawy_poza_sadem_rejonowym`). Above 100 000 zł: sąd okręgowy.
6. `ile_trwa_sprawa` — `temat: sprawa-gospodarcza` (B2B) or `sprawa-cywilna`; median with n and period.

## Steps to give
1. Wezwanie do zapłaty — B2B with compensation of 40/70/100 euro (art. 10 of the 2013 late-payments act): https://prawnet.pl/wzory-pism/wezwanie-do-zaplaty-w-transakcji-handlowej-z-rekompensata-za-koszty-odzyskiwania ; otherwise https://prawnet.pl/wzory-pism/wezwanie-do-zaplaty
2. Offer of instalments or acknowledgement of debt (acknowledgement interrupts limitation — art. 123 k.c.).
3. Pozew: EPU online or upominawcze: https://prawnet.pl/wzory-pism/pozew-o-zaplate-w-postepowaniu-upominawczym
Full path: https://prawnet.pl/odzyskaj-dlug

## Output
Table: principal | interest today | total | limitation date | court fee (EPU / ordinary) | costs of representation | court | typical duration. Then the steps.
Durations are statistics of published rulings, not a forecast. End with: informacja, nie porada prawna.
