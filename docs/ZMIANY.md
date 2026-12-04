# ZMIANY — dziennik poprawek nakładki wielki-luk.pl

Najnowsze na górze. Każdy agent (Claude, Kimi, inny) dopisuje wpis w tym samym commicie, w którym robi zmianę.
Produkcja = VPS Hostinger; cron publikuje `main` codziennie ok. 05:35 UTC (06:35 Warszawa). `home/` cron NIE publikuje.

## Szablon (skopiuj)

```
## RRRR-MM-DD HH:MM — <Agent> — <tytuł jednym zdaniem>
- Co: <1–3 zdania, co się zmieniło i dlaczego (kto zlecił)>
- Pliki: <lista ścieżek>
- Sprawdzone: <syntax ok mapy / node --check / podgląd lokalny / nic>
- Produkcja: <po cronie DD.MM ok. 06:35 | wymaga ręcznego wdrożenia na VPS (home/) | już wdrożone ręcznie>
- Commit: <sha>
```

---

## 2026-11-08 — Claude — Nocleg i dojazdy wyrównane do produkcji (RS Hotel, Matsugaya 4-25-7)
- Co: Na zlecenie właściciela. Adres hotelu, pin na mapie (35.7181,139.7889), dojazd z Narity, powroty 6.11 i 8.11, dojazdy do Meiji/Harajuku i na Fuji przeniesione 1:1 z `wielki-luk-web` (trasy przez Asakusa G19 / Marunouchi zamiast Kojima, Shin-okachimachi E10 i Inarichō G17). Plan 5.11 = tekst z produkcji (lądowanie 19:40, Keisei lub taksówka). Reszta treści tego repo nadal nie jest kopią produkcji.
- Pliki: public/tokio-palau/index.html, public/tokio-palau/mapa/index.html, CLAUDE.md
- Sprawdzone: `node --check` skryptów mapy, brak słów Kojima / Shin-okachimachi / Inarichō
- Produkcja: repo archiwalne, bez wpływu na wielki-luk.pl
- Commit: patrz git log

## 2026-11-08 — Claude — Nazwa noclegu: RS Homestay → RS Hotel
- Co: Na zlecenie właściciela. Zmieniona tylko nazwa (plan 5.11, pin hotelu na mapie). Adres i dojazdy w tym repo nadal wskazują Kojima 1-1-2 / Shin-okachimachi E10; produkcja (wielki-luk-web) ma RS Hotel, Matsugaya 4-25-7, pokój 501 i dojazdy przez Asakusa (G19).
- Pliki: public/tokio-palau/index.html, public/tokio-palau/mapa/index.html, CLAUDE.md (uwaga o rozjazdach)
- Sprawdzone: grep — brak „RS Homestay” poza historią w ZMIANY.md
- Produkcja: repo archiwalne, bez wpływu na wielki-luk.pl
- Commit: patrz git log

## 2026-11-07 15:30 UTC — Claude — Przeniesienie 16e5cdb na produkcję (wielki-luk-web) + steki Kobe na mapie 8.11
- Co: Na zlecenie właściciela. `scripts/apply-on-vps.sh` nie działa: produkcja buduje z `git archive HEAD` projektu Astro `wielki-luk-web`, a `HomePage.astro` już nie istnieje. Zmiany z 16e5cdb przeniesiono ręcznie do `wielki-luk-web/public/podroze/tokio-palau-seul/` (commit 7747775) i wdrożono od razu (`FORCE=1 deploy-from-git.sh`). Dodatkowo na mapie 8.11 trzy pinezki 🐂 ze stekami z wołowiny Kobe, bez stałej godziny (Steak Pandora Takumi — lunch i kolacja; Wagyu no Katana Nishi-Shinjuku 1 i KOBE Beef Emperor Steak Kabukichō — od 17:00); położenie przybliżone, „nawiguj” po adresie. W Astro nocleg to RS Hotel (Matsugaya 4-25-7), więc dojazdy zostały tamtejsze (Asakusa G19), nie Ōedo z Shin-okachimachi. Pliki `public/` tego repo nie zmienione — repo jest archiwalne (patrz CLAUDE.md).
- Pliki: docs/ZMIANY.md, CLAUDE.md (osobny PR)
- Sprawdzone: `node --check` skryptów mapy, `git diff --check`, curl domeny (Ōtorii, 🐂, brak Gyoen), `last-modified` 15:27 UTC
- Produkcja: już wdrożone ręcznie — https://wielki-luk.pl/podroze/tokio-palau-seul/ i /mapa/
- Commit: wielki-luk-web 7747775

## 2026-11-07 15:10 UTC — Claude — Zamiana dni 6.11 ↔ 8.11; braki z fioletowego dnia na niedzielę 8.11
- Co: Na zlecenie właściciela. Fioletowy dzień (Harajuku i Shibuya) zrobiony 6.11, więc w danych mapy i planie jest teraz pod 6.11 (bez Meiji Jingū, Yoyogi i Brandy Melville). Niedziela 8.11 (zielona): rano braki — Meiji Jingū, drewniana brama Ōtorii, park Yoyogi, Brandy Melville — potem JR Yamanote do Shinjuku: Hands, kot 3D, Kabukichō, ratusz na zachód słońca, Golden Gai. Usunięte head spa i Shinjuku Gyoen. Powrót i dojazd na Fuji przez Toei Ōedo (Shinjuku-nishiguchi E01 ↔ Shin-okachimachi E10). Nowa linia JY (JR Yamanote) w legendzie mapy. Daty 6.11/8.11 poprawione w zakupach, miejscach i liście kontrolnej.
- Pliki: public/tokio-palau/mapa/index.html, public/tokio-palau/index.html
- Sprawdzone: syntax ok mapy
- Produkcja: po cronie 8.11 ok. 05:35 UTC (14:35 w Tokio) albo ręcznie na VPS
- Commit: (ten)

## 2026-11-06 — Claude — Mapa: dzień 8.11 (fioletowy) z dojazdem od RS Homestay; poprawione numery stacji
- Co: Właściciel realizuje dziś fioletowy dzień (Harajuku i Shibuya). Pierwszy dojazd i powrót tego dnia przez Inarichō (G17), ok. 10 min pieszo od hotelu, zamiast Asakusy. Opis hotelu: Shin-okachimachi to E10 / TX02 (wcześniej błędnie E11). Pozostałe dni wciąż z Asakusy.
- Pliki: public/tokio-palau/mapa/index.html, public/tokio-palau/index.html
- Sprawdzone: syntax ok mapy
- Produkcja: po cronie 7.11 ok. 06:35 albo ręcznie na VPS (daily-refresh.sh)
- Commit: (ten)

## 2026-11-06 — Claude — Nocleg w Tokio: RS Homestay (Kojima, Taito) zamiast Tamayura Hotel Asakusa
- Co: Na zlecenie właściciela („jesteśmy w RS hotel”) ikonka hotelu na mapie Tokio przeniesiona do RS Homestay, 1-1-2 Kojima, Taito-ku (adres z Tripadvisora). Współrzędne przybliżone: środek kwartału Kojima 1-chōme (35.7049, 139.7834). Zmieniony też punkt zameldowania 5.11 i wpis 5.11 w planie. Opisy dojazdów „powrót do hotelu” nadal kończą się na stacji Asakusa (G19/A18), skąd jest ok. 15 min pieszo; najbliższa stacja to Shin-okachimachi (E11 / TX).
- Pliki: public/tokio-palau/mapa/index.html, public/tokio-palau/index.html
- Sprawdzone: syntax ok mapy; podgląd lokalny niepełny (Leaflet z CDN niedostępny w sandboksie)
- Produkcja: po cronie 7.11 ok. 06:35
- Commit: (ten)

## 2026-11-03 18:30 — Claude — Ręczne wdrożenie na VPS udokumentowane; apply-on-vps.sh bez Vercela
- Co: Z INFRA.md właściciela: cron `/etc/cron.d/wielki-luk-news` 05:35 UTC → `/root/wielki-luk-web/scripts/daily-refresh.sh`, log `/var/log/wielki-luk-news.log`. Sekcja 4 WDROZENIA.md ma teraz komendy ręcznego wdrożenia. `apply-on-vps.sh` po skopiowaniu nakładki robi tylko `npm run build` (Caddy serwuje dist); `vercel deploy` tylko przy `WITH_VERCEL=1`.
- Pliki: docs/WDROZENIA.md, scripts/apply-on-vps.sh
- Sprawdzone: `bash -n` OK; ścieżka klonu repo na VPS niezweryfikowana (oznaczone w docs)
- Produkcja: skrypt — po cronie 4.11 ok. 06:35 (albo ręcznie)
- Commit: (ten)

## 2026-11-03 16:30 — Claude — Merge PR #1 i #2, dokumentacja wdrożeń na Hostingerze, dziennik zmian
- Co: Zmergowane PR #1 (overlay-lib.sh, apply-on-vps.sh kopiuje też /palau/) i PR #2 (home/index.html = strona główna v3, zgodna z produkcją). `docs/WDROZENIA.md` i `CLAUDE.md` opisują produkcję na VPS Hostinger (Caddy, cron ~05:35 UTC), Vercel oznaczony jako nieaktualny. Nowy plik `docs/ZMIANY.md` i sekcja 7 w WDROZENIA.md (obowiązek raportowania).
- Pliki: docs/WDROZENIA.md, docs/ZMIANY.md, CLAUDE.md, scripts/*, home/index.html
- Sprawdzone: `bash -n` skryptów OK; mergowalność bez konfliktów
- Produkcja: skrypty — po cronie 4.11 ok. 06:35; home/ — bez zmian na produkcji (już jest v3)
- Commit: (ten)

## 2026-11-03 15:52 — Claude — Bez Tokyo Banana na liście zakupów /palau/
- Co: Usunięte 4 wzmianki „Tokyo Banana” (lista zakupów, plan 10.11, mapa trasy, kalkulator bagażu) na zlecenie właściciela.
- Pliki: public/palau/assets/index-L67O7rc1.js
- Sprawdzone: node --check OK
- Produkcja: po cronie 4.11 ok. 06:35
- Commit: 3dcf8f1

## 2026-11-03 15:4x — Claude — /palau/#/tokio przekierowuje do planu /tokio-palau/#tokio
- Co: Teksty o Tokio ze strony Kimi (własny, sprzeczny plan dni) wycięte przez przekierowanie trasy SPA do jedynego obowiązującego planu.
- Pliki: public/palau/assets/index-L67O7rc1.js (komponent WLR zamiast e9)
- Sprawdzone: node --check OK, test Playwright (przekierowanie działa, inne trasy bez zmian)
- Produkcja: po cronie 4.11 ok. 06:35
- Commit: b009a22

## 2026-11-03 15:47 — (PR #3, agent właściciela) — Zegary dworcowe retro
- Co: Tablica odjazdów z odliczaniem na stronie planu, mini-tablica w panelu mapy, chip na /palau/. Same dodatki, bez bibliotek.
- Pliki: public/tokio-palau/index.html, public/tokio-palau/mapa/index.html, public/palau/index.html
- Sprawdzone: wg opisu PR — node --check, zrzuty Chromium
- Produkcja: już na wielki-luk.pl (build 3.11 05:35 UTC)
- Commit: baa396a

## 2026-11-02 — Claude — Dziennik podróży: Traveler's Notebook, SELPHY z Polski; goshuin-chō; Mexico 66; bez LEGO i bez aparatu analogowego
- Co: 6.11 Hands Shinjuku (TN Regular + wkłady 003/025, Pigma Micron), 10.11 TRAVELER'S FACTORY STATION; 7.11 Sensō-ji goshuin-chō z Wielką Falą; 8.11 Onitsuka Tiger Mexico 66; usunięte LEGO i Contax.
- Pliki: public/tokio-palau/index.html, public/tokio-palau/mapa/index.html, home/index.html (nieaktualne po PR #2), public/palau/assets/index-L67O7rc1.js
- Produkcja: na wielki-luk.pl od 3.11 05:35 UTC
- Commity: ddb30c1, 993a6e3, 1e8f30b, a79d1df, 9ba04d4

## 2026-11-01 — Claude — Seul 20–23.11 (powrót rano 23.11), mapa Seulu, 20 dni wyprawy
- Co: Region Seul na mapie (metro linie 1–4 + AREX), 22.11 Seongsu/Gwangjang/DDP, 23.11 wylot o świcie; wszystkie daty 4–23.11.
- Pliki: public/tokio-palau/mapa/index.html, public/tokio-palau/index.html, public/palau/assets/*.js
- Produkcja: na wielki-luk.pl
- Commity: 82eb333, 8bc8268

## 2026-12-04 — Claude — Wielki Łuk przesunięty na 2028, plan Japonii XI 2027
- Co: Nowa strona planu `public/japonia-2027/` (30 dni sam, 31.10–30.11.2027, kolej z gór na południe, budżet 40 000 zł, JR Pass, rezerwacje). Strona główna `home/index.html`: komunikat o odwołaniu wielkiego łuku w 2027 i przesunięciu na 2028, licznik i trasa Japonii, nowe karty.
- Pliki: public/japonia-2027/*, home/index.html, docs/PRZENIESIENIE-JAPONIA-2027.md
- Sprawdzone: zrzuty Playwright 1280 i 390 px, bez poziomego przewijania; dni tygodnia 2027 policzone; suma budżetu i nocy (29) się zgadza
- Produkcja: NIE — do przeniesienia do wielki-luk-web (brak dostępu z sesji zadania zaplanowanego)
- Commit: brak
