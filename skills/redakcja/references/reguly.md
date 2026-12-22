# Reguły redakcji Prawnet

## A. Wspólne (każdy tekst)
1. Polski cudzysłów „…” i wewnętrzny »…«; półpauza „–” w zakresach i wtrąceniach, nie dywiz.
2. Indeksy górne w numerach jednostek: art. 385¹ k.c., art. 131¹ § 2 k.p.c. — nie „385(1)” ani „385^1”.
3. Spacja nierozdzielająca: po „art.”, „§”, „ust.”, „pkt”, „lit.”, przed „zł”, „r.”, „%” w tekstach sformalizowanych; daty: „7 marca 2017 r.” w pismach, „7.03.2017 r.” w notatkach — jeden sposób w całym tekście.
4. Skróty aktów jednolicie: k.c., k.p.c., k.p., k.k., k.p.k., k.r.o., k.s.h., k.p.a., p.p.s.a., Ordynacja podatkowa; pierwsze powołanie innej ustawy — pełny tytuł z datą i publikatorem (pole `cytat` z `tresc_przepisu`), dalej skrót wprowadzony w nawiasie.
5. Powołanie orzeczenia: „wyrok Sądu Najwyższego z dnia 7 marca 2017 r., II CSK 281/16” (rodzaj, sąd, data, sygnatura); uchwała, postanowienie — odpowiednio. Tylko orzeczenia sprawdzone (`sprawdz_sygnature`).
6. Jeden termin na jedno pojęcie; zdefiniowane pojęcie zawsze tą samą formą i wielką literą, jeśli tak zdefiniowano.
7. Konkretnie: kto, co, do kiedy, w jakiej formie. Kwoty cyfrą z „zł” i — w umowach i pismach — słownie przy kwocie głównej.
8. Zdanie: podmiot i orzeczenie blisko siebie; jedno zdanie = jedna myśl; strona czynna, gdy znany jest wykonawca czynności.
9. Bez ozdobników i wypełniaczy: „należy podkreślić, że”, „warto zauważyć”, „w dzisiejszych czasach”, „kompleksowy”, „kluczowy” — usuń. Bez wyliczeń po trzy z przyzwyczajenia. To jest też reguła „żeby nie brzmiało jak AI”.
10. Fakty tylko z materiału; brak = `[___]`.

## B. Umowa
- Struktura: komparycja (dane z KRS / CEIDG, reprezentacja) · definicje · przedmiot · obowiązki · wynagrodzenie i płatność (termin, odsetki) · odpowiedzialność i kary umowne (górny limit) · czas trwania i wypowiedzenie · poufność, dane osobowe · postanowienia końcowe (forma zmian, prawo właściwe, sąd).
- Odesłania wewnętrzne sprawdzone (§ i ust. istnieją). Przepisy ustaw powoływane w brzmieniu aktualnym (`sprawdz_pismo` z dzisiejszą datą).
- B2C: każdą klauzulę jednostronną sprawdź `klauzule_niedozwolone`.

## C. Pismo procesowe
- Nagłówek: miejscowość i data · sąd i wydział · sygnatura · strony z adresami i PESEL/KRS/NIP · WPS · tytuł pisma.
- Wnioski na początku, numerowane; uzasadnienie potem: stan faktyczny → podstawa prawna → orzecznictwo → wnioski dowodowe (fakt, który ma być udowodniony, przy każdym dowodzie).
- Załączniki numerowane i powołane w tekście.

## D. Pismo do organu (ZUS, US, inny)
- Oznaczenie organu, znak sprawy, numer decyzji z datą; żądanie w pierwszym akapicie; podstawa prawna z k.p.a. / Ordynacji / ustawy szczególnej; termin i droga wniesienia sprawdzone.

## E. Korespondencja (klient, sąd, urząd, zespół)
- Pierwsze zdanie = odpowiedź albo prośba. Do klienta: co się stało, co to znaczy, co robimy, czego potrzebujemy od klienta i do kiedy. Krótko, bez żargonu, z jednym następnym krokiem.

## F. Opinia / notatka
- Pytanie → odpowiedź w skrócie → podstawa → ryzyka → rekomendacja → źródła ze stanem na dzień.

## G. Tekst dla osoby spoza zawodu
- Zdania do ~20 słów; termin prawny objaśniony przy pierwszym użyciu; przykład z życia; lista kroków; kiedy iść do prawnika.

## Lista kontroli przed oddaniem
- [ ] każdy cytat przepisu = wynik `tresc_przepisu` na właściwy dzień
- [ ] każda sygnatura = `znaleziono`; brak „poza_zakresem” bez zaznaczenia
- [ ] kwoty, odsetki, opłaty, terminy z kalkulatorów, z datą wyliczenia
- [ ] dane stron z rejestru (`firma_krs`) lub od użytkownika
- [ ] brak pól `[___]` albo użytkownik o nich wie
- [ ] typografia (A1–A3), skróty (A4), jednolite pojęcia (A6)
- [ ] na końcu źródła i zastrzeżenie, że to nie porada prawna (w tekstach roboczych)
