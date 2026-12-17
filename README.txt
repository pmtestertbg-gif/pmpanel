MÓJ PANEL DNIA 2.0 – instrukcja uruchomienia

Pliki:
  index.html               – cała aplikacja (HTML + CSS + JavaScript)
  manifest.webmanifest     – opis PWA (nazwa, ikony, tryb pełnoekranowy)
  sw.js                    – service worker (działanie offline)
  icon.svg, icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png – ikony

Uruchomienie na komputerze (test):
  W folderze z plikami: python3 -m http.server 8080
  Otwórz http://localhost:8080

Instalacja na iPhonie:
  1. Wgraj cały folder na dowolny hosting HTTPS (np. GitHub Pages, Netlify, Cloudflare Pages – darmowe).
  2. Otwórz adres w Safari na iPhonie.
  3. Udostępnij → Do ekranu początkowego → Dodaj.
  Aplikacja otworzy się pełnoekranowo i będzie działać bez internetu.

Dane:
  Zapisywane lokalnie (localStorage) na urządzeniu. Kopia zapasowa: Ustawienia → Eksport JSON;
  przywrócenie: Ustawienia → Import kopii JSON. Eksport CSV otwiera się w Excelu/Numbers (separator ;).

Pogoda:
  Dane na żywo z Open-Meteo (darmowe, bez klucza API). Bez internetu widać ostatni odczyt;
  można też wpisać pogodę ręcznie (karta Pogoda → Ustaw).

Aktualizacja aplikacji:
  Po zmianie plików podnieś numer CACHE w sw.js (np. v2.0.2), żeby iPhone pobrał nową wersję.
