# Prywatność

Bocian działa lokalnie. Poniżej opisujemy, co zostaje na Twoim komputerze, a co trafia do usług zewnętrznych.

## Co zostaje lokalnie

- projekty, pliki, terminale, sesje agentów i historia rozmów,
- konfiguracja aplikacji, układy paneli i plansza,
- tokeny i dane logowania do agentów — szyfrowane magazynem systemowym (DPAPI na Windows, Keychain na macOS),
- serwery MCP i ich poświadczenia; hub nasłuchuje wyłącznie na `127.0.0.1` i używa tokenu per sesja.

Aplikacja nie wysyła telemetrii ani analityki.

## Konto (opcjonalne)

Bocian działa bez konta (tryb gościa). Jeśli założysz konto, używamy Supabase do uwierzytelniania. Przechowywane są:

- adres e-mail i identyfikator użytkownika,
- informacja, czy konto jest administratorem,
- data utworzenia konta.

Hasło obsługuje Supabase Auth — aplikacja go nie przechowuje. Sesja logowania jest zapisana lokalnie w zaszyfrowanym magazynie systemowym.

Konto możesz usunąć, pisząc na adres e-mail podany w [profilu GitHub](https://github.com/Mil0s7).

## Agenci i providerzy

Bocian uruchamia zainstalowane przez Ciebie CLI agentów. To, co agent wysyła do swojego providera (prompty, kod, kontekst), podlega polityce tego providera — nie Bociana. Bocian nie pośredniczy w tych połączeniach i nie wysyła ich treści na własne serwery.

## Strona internetowa

Strona projektu używa pierwszej strony analityki wizyt wyłącznie po zaakceptowaniu banera cookie. Zapisujemy losowy identyfikator odwiedzającego, ścieżkę, host źródła i czas. Nie zapisujemy adresu IP, user-agenta ani fingerprintu. Odrzucenie zgody usuwa identyfikator i nic nie jest wysyłane.

## Zmiany

Jeśli zakres danych się zmieni, zaktualizujemy ten dokument i datę poniżej.

Ostatnia aktualizacja: 2026-11-06.
