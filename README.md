# DoGrosza — kredyt i nadpłaty (PWA)

Kalkulator oszczędności z nadpłat kredytu (hipoteczny, firmowy, gotówkowy) w stylu nowoczesnej apki bankowej.
Liczy ratę, oszczędność na nadpłacie, RRSO, harmonogram, LTV i tarczę podatkową — z modelem **WIBOR + marża** oraz okresem stałej stopy przechodzącym na zmienną.

Działa **offline** i **instaluje się** na ekranie głównym telefonu (PWA). Dane trzymane są lokalnie na urządzeniu (localStorage), bez serwera.

## Pliki

```
index.html              # cała apka w jednym pliku (self-contained, offline)
manifest.json           # metadane PWA (nazwa, ikony, kolory)
sw.js                   # service worker (cache-first, tryb offline)
icon-180/192/512(.maskable).png   # ikony aplikacji
```

## Uruchomienie lokalnie

Sam `index.html` otworzysz dwuklikiem — apka zadziała. Aby zadziałały instalacja i tryb offline (service worker), serwuj przez HTTP(S), np.:

```bash
npx serve .
# albo
python3 -m http.server
```

## Publikacja na GitHub Pages

1. Wrzuć zawartość tego folderu do repozytorium (najlepiej do katalogu głównego lub `/docs`).
2. **Settings → Pages →** Source: `Deploy from a branch`, branch `main`, folder `/` (lub `/docs`).
3. Po chwili apka będzie dostępna pod `https://<user>.github.io/<repo>/`.

GitHub Pages serwuje po HTTPS, więc service worker i instalacja zadziałają od razu.

## Instalacja na Androidzie

1. Otwórz adres apki w **Chrome**.
2. Menu **⋮ → „Zainstaluj aplikację"** (lub „Dodaj do ekranu głównego").
3. Apka pojawi się jak natywna — z ikoną Pig, na pełnym ekranie, offline.

Na iPhonie: Safari → **Udostępnij → „Dodaj do ekranu początkowego"**.

## Uwagi

- WIBOR 3M ustawiony domyślnie na **3,86% (stan na 26.06.2026)** — wartość można zmienić w apce w polu „Oprocentowanie".
- Wyliczenia są szacunkowe (metoda 1/12) i **nie stanowią porady finansowej ani oferty**.
