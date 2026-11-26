# Bocian

Lokalny hub dla wszystkiego, co uruchamiasz obok edytora: agenci kodowania w terminalach, serwery MCP, podgląd zmian i zużycia. Aplikacja desktopowa (Electron + React + TypeScript), działa na Twoim komputerze i Twoich kontach.

To repozytorium służy tylko do pobierania gotowych instalatorów. Kod źródłowy pozostaje prywatny.

Strona projektu: https://bocian-site.vercel.app

## Pobieranie

- **Windows 10/11, 64-bit** — [najnowszy instalator](https://github.com/Mil0s7/bocian/releases/latest)

Instalator nie jest jeszcze podpisany certyfikatem, więc Windows SmartScreen może pokazać ostrzeżenie. Kliknij „Więcej informacji” → „Uruchom mimo to”.

macOS i Linux są skonfigurowane w kodzie, ale na razie nie publikujemy dla nich buildów.

## Co robi

- **Wiele terminali w jednym oknie** — panele z układami, `node-pty` i `xterm.js`.
- **Agenci jednym kliknięciem** — 15 pozycji z `PATH`, m.in. Claude Code, Codex, OpenCode, Antigravity, Gemini, Qwen, Aider, Crush, Cursor i Copilot.
- **Wspólny hub MCP** — projektowe serwery MCP trafiają do agentów bez zapisu do plików projektu; każda sesja ma własny token i osobne połączenie.
- **Projekty i worktree** — osobny checkout i gałąź, podgląd diffa, przegląd i scalanie zmian.
- **Wątek zamiast terminala** — odpowiedzi agenta jako czat, czas pracy, tokeny, zmienione linie, pytania i tryb uprawnień.
- **Pamięć projektu** — `STATUS`, `PROGRESS`, `DECISIONS` i `IDEAS` w prawym docku; Memory Keeper dopisuje progres po scaleniu karty.
- **Tablica zadań** — karty uruchamiają agentów w worktree, Stop/Resume, przegląd, scalanie i rutyny dzienne.
- **Kanały** — czat projektu z zespołem agentów: koordynator dzieli pracę na karty, a `@agent` kieruje wiadomość do konkretnego agenta.
- **Weryfikacja przed scaleniem** — sprawdzenie konfliktów na sucho i komendy kontrolne projektu uruchamiane w worktree.
- **Nakładka rozmów** — opcjonalny pasek przy krawędzi ekranu z czatami otwartych agentów.
- **Języki** — polski, angielski, rosyjski, hiszpański i chiński.
- **Tryb wolny** — terminale jako okna na planszy z przesuwaniem, zoomem i strzałkami przekazującymi odpowiedź dalej.

## Wymagania

- Windows 10/11 x64.
- Agenci, których chcesz używać, zainstalowani i dostępni w `PATH`.
- Konto jest opcjonalne — aplikacja działa też w trybie gościa.

## Pierwsze uruchomienie

1. Pobierz i uruchom instalator.
2. Dodaj projekt (folder z repozytorium git).
3. Wybierz agenta i uruchom go w panelu.

Aktualizacje sprawdzasz w „O programie” — aplikacja nie pobiera ich po cichu.

## Prywatność

Bocian działa lokalnie. Kod projektu, terminale, sesje i tokeny zostają na komputerze; tokeny są szyfrowane magazynem systemowym (DPAPI/Keychain). Aplikacja nie wysyła telemetrii. Szczegóły: [PRIVACY.md](PRIVACY.md).

## Licencja

Kod i binarki są własnościowe — szczegóły w [LICENSE.md](LICENSE.md). Nazwy Claude, Codex, OpenCode i pozostałe należą do ich właścicieli.

## Bezpieczeństwo

Znalazłeś lukę? Nie zakładaj publicznego issue — instrukcja w [SECURITY.md](SECURITY.md).
