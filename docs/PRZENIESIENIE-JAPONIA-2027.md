# Japonia XI 2027 + Wielki Łuk przesunięty na 2028 — do przeniesienia do wielki-luk-web

Przygotowane 4.12.2026 w archiwalnym repo `wielki-luk-tokio-palau`. Nic z tego nie jest na produkcji.
Publikacja = commit + push w `wielki-luk-web` (patrz CLAUDE.md tamtego projektu).

## Pliki

| Tutaj | W wielki-luk-web |
|---|---|
| `public/japonia-2027/index.html` | `public/podroze/japonia-2027/index.html` |
| `public/japonia-2027/img/kawaguchiko-momiji-tunnel-fuji.jpg` | `public/podroze/japonia-2027/img/…` |
| `home/index.html` (nowa wersja) | strona główna PL — porównać z aktualną produkcją przed podmianą, bo plik tutaj mógł się rozjechać z produkcją |

## Co zmienia strona główna
- Hero: zdjęcie jesieni (Kawaguchiko), tekst o zmianie planów na 2027.
- Nowy pasek „przesunięty · 2028”: Wielki łuk kolejowy (IX 2027) odwołany, przechodzi na 2028; listopad 2027 = Japonia.
- Licznik do 31.10.2027 20:00 (termin roboczy — poprawić po zakupie biletów: `const wylot` / `const powrot` w skrypcie).
- Trasa SVG: Warszawa → Tokio → Alpy → Kanazawa → Osaka → Kioto → Hiroszima → Kiusiu → Tokio → Warszawa.
- Karty: Japonia 2027 (nowa), Wielki łuk (stempel „przesunięty · 2028”), Tokio–Palau–Seul (link `/podroze/tokio-palau-seul/`).
- Meta description i og:image.

## Poza tym repo (do zrobienia w wielki-luk-web)
- `/bangkok-halong`: na górze pasek „Przesunięty na 2028. Wrzesień 2027 odwołany.” i zmiana dat 2027 → 2028 tam, gdzie są podane.
- Wersje `/fr` i `/el` strony głównej: ta sama zmiana (dziś mówią o wrześniu 2027).
- `/podroze/` (lista podróży): dodać Japonię 2027, oznaczyć wielki łuk jako przesunięty.
- `sitemap.xml`: dodać `/podroze/japonia-2027/`.
- Sprawdzić, czy `/tokio-palau/img/2025-shibuya-crossing-at-night.jpg` nadal działa po przekierowaniu 301 (karta na stronie głównej z niego korzysta).
