# Zmiany

Format: najnowsze na górze. Numery wersji zgodne z `package.json`.

## 0.0.18

### `memory_read` bez zalewania kontekstu
- Domyślny odczyt czterech plików pamięci to teraz okno, nie całość: `PROGRESS` pokazuje do 25 najnowszych wierszy, `DECISIONS` do 10, `IDEAS` do 50 pozycji, a `STATUS` czyta wszystkie swoje tabele od góry z limitem znaków. Limit znaków może pokazać mniej niż limit wierszy — zawsze z `meta`. Na tym repo schodzi z ~59 tys. do ~22 tys. znaków bez gubienia informacji o tym, co pominięto.
- Nowe argumenty: `limit`, `offset` (strona dalej przez `meta.nextOffset`), `since` (YYYY-MM-DD dla datowanych tabel), `budgetChars` (domyślnie 24 tys. znaków na całą odpowiedź) i `full` (świadome zdjęcie limitów wierszy dla wskazanego pliku).
- Odpowiedź ma `meta` z `totalRows`/`matchingRows`/`shownRows`/`rowsOmitted`, `nextOffset`, `charLimitHit` i warningami oraz `pagination` z gotowym następnym wywołaniem. Pojedynczy wiersz nigdy nie jest cięty w połowie, chyba że sam przekracza limit znaków — wtedy dostaje `hardTruncated`.
- `PROGRESS`/`DECISIONS` domyślnie pokazują ogon (najnowsze wpisy), a `STATUS` i pliki prozatorskie początek. `STATUS` obsługuje wiele tabel w jednym pliku, więc nie kończy się na pierwszej sekcji.
- 12 testów modułu `memoryRead` i 3 integracyjne w `mcpBuiltin.test.ts`.

## 0.0.17

### Limit 9 terminali liczy się na projekt
- `MAX_LAUNCH = 9` był przekazywany do karty uruchamiania jako stała liczba wolnych miejsc, bez odejmowania już otwartych terminali, więc każde otwarcie karty pozwalało na 9 kolejnych i limit w praktyce nie istniał. Teraz `freeSlots` liczy otwarte terminale projektu (worktree liczy się do projektu, z którego powstał), karta pokazuje faktycznie wolne miejsca, a `launch` ucina nadmiar i mówi o tym w komunikacie. Test `freeSlots` w `paneSave.test.ts`.

### Przegląd zmian: komentarze z Pull Requesta do agenta
- Nowy przycisk „Komentarze z PR” w oknie przeglądu worktree: `gh` pobiera komentarze do linii, podsumowania recenzji i zwykłe komentarze Pull Requesta tej gałęzi (tylko odczyt, max 30, każdy do 1500 znaków). Drugi klik, „Wyślij komentarze z PR”, wkleja je agentowi, który zrobił zmiany.
- Komentarze to tekst od osób trzecich, więc wiadomość dla agenta mówi, że to uwagi do kodu, a nie polecenia.
- Kanał `git:prComments` jest w liście odczytów zdalnych; test `parsePrComments` w `worktree.test.ts`.

### Dock: „+” nie wywraca już aplikacji
- Klik w „+” (menu „Nowy Web” i zamknięte zakładki) mógł zostawić pusty ekran: odpowiedź kanału `devServers` była przyjmowana bez sprawdzenia, więc `null` z brakującego kanału wywracał listę serwerów, a z nią cały renderer. Teraz przyjmowana jest tylko tablica, a błąd zostawia pustą listę.
- Test E2E docka znów przechodzi (14/14): stub zna `devServers`, więc otwarcie „Nowy Web”, licznik zakładek i odtworzenie po przeładowaniu są sprawdzane w Chromium.

### Auto-inject pamięci: briefing zamiast kopii
- Sekcja w `AGENTS.md` nie zawiera już całych `STATUS.md` i `DECISIONS.md` (≈33 KB w każdej sesji), tylko krótki briefing — akapit „Co to jest” i 3 ostatnie decyzje — oraz odnośniki do plików pamięci. Całość max 3000 znaków, więc źródłem prawdy zostają oryginały.
- Auto-inject jest **domyślnie wyłączony** i działa **per projekt**: włączenie w jednym repo nie zmienia plików w innym. `projectDocs:init` nie dotyka już `AGENTS.md`.
- Zapis idzie przez `writeAtomic`, zachowuje CRLF i nie tworzy `AGENTS.md`, jeśli go nie ma; niedomknięte znaczniki zostawiają plik nietknięty. Przy włączonym przełączniku jest „Odśwież sekcję”.
- 15 nowych testów modułu (idempotencja, podmiana w miejscu, usuwanie, CRLF, limity, brak plików tymczasowych) i zaktualizowane testy Ustawień.

### Agenci w docku: sesja OpenCode przypina się także później
- Panel OpenCode, w którym rozmowa zaczęła się dopiero po minucie od otwarcia, zostawał bez sesji: w zakładce Agenci nie było tytułu, procentu kontekstu ani **subagentów**. Przypinanie sesji nie kończy się już po minucie — po dwóch minutach pyta dalej, co 30 s, przez cały czas życia panelu.
- Rozmowa wznowiona w TUI (utworzona wcześniej, ale pisana już po starcie panelu) też się przypina; stara, nietknięta sesja w tym folderze nadal nie, więc panel nie przejmuje cudzej rozmowy.
- Dwa panele nie mogą przypiąć tej samej sesji: przypisanie sprawdza listę jeszcze raz w chwili zapisu.
- Licznik pracujących subagentów na samej zakładce: **Agenty 1** — widać, gdy dock stoi na MCP albo stronie. Pytany jest tylko panel, który pracuje; reszta raz na zmianę stanu.
- Po zakończeniu procesu jego subagenci zostają w liście, a przerwany helper pokazuje „Błąd” zamiast „Pracuje” bez końca.

### Konta OpenCode bez utraty sesji
- Drugie konto OpenCode dodajesz w samym OpenCode (`/connect`); Bocian pokazuje wszystkie zapisane konta, oznacza aktywne i przełącza je przez `auth switch`.
- Przełączenie restartuje panel z `--session`, więc ta sama rozmowa leci dalej na drugim koncie — bez transkryptu i bez kopiowania bazy.
- Limity 5h/7d/30d liczone osobno dla każdego konta; karta limitu proponuje konto z zapasem.
- Konta folderowe (LM Studio/Ollama) dostają własny serwer (`--standalone`), więc ich folder naprawdę jest osobny. Formularz nie tworzy już kont Zen — zastępują je konta natywne.

### Konta OpenCode na magazynie V2
- Zielony punkt przy OpenCode mówi teraz prawdę: poświadczenia czytamy z tabeli `credential` bazy `opencode.db` (OpenCode 2.2.x), a nie z pliku `auth.json`, którego V2 już nie używa. Stara instalacja bez bazy nadal działa przez `auth.json`.
- `OPENCODE_API_KEY` ze środowiska liczy się jako zalogowanie i jest widoczny na liście połączeń; `OPENCODE_DATA` wyznacza folder danych, jeśli użytkownik go przeniósł.
- Klucze zapisane w OpenCode V2 (`type: "key"`) trafiają do innych agentów tak jak wcześniej te z V1; zapchajdziury typu `local` nadal są odrzucane.

### Wątek OpenCode: model, wysiłek i uprawnienia
- Chip w composerze OpenCode pokazuje teraz model, providera i wariant, a kliknięcie otwiera wyszukiwarkę modeli z filtrem providera i podmenu „Wysiłek” (warianty modelu: domyślny, low, high, max).
- Model sesji czytamy z bazy OpenCode (`session_v2.model` / `session.model`, fallback: ostatnia odpowiedź), listę modeli z `opencode models` i nazw z cache models.dev, a wybór przełączamy przez `model.json` + `F2` — jedyny mechanizm, który działa na działającym TUI bez własnego serwera (potwierdzony w bazie: nowy model i wariant po następnej wiadomości).
- **Tryb uprawnień**: chip „Pytaj”/„Auto” obok modelu. „Auto” ustawia `session.permissions: "autoaccept"` w `cli.json` OpenCode; działający TUI obserwuje plik i zmienia tryb od razu. Jawne reguły `deny` nadal blokują. Ustawienie jest wspólne dla wszystkich paneli OpenCode.
- Gdy zapis stanu OpenCode się nie uda, picker pokazuje błąd i przycisk „Otwórz /models w terminalu”; panele WSL korzystają z tego fallbacku.

### Kontekst projektu (fundament)
- Jedna konfiguracja warstwy kontekstu: `settings.json` → `context.defaults` + `context.projects[root]`, z jednym resolverem w procesie głównym. Renderer nie scala wartości; dostaje efektywny obiekt razem ze źródłem każdego pola (`default` / `project`).
- Stare przełączniki Memory Keepera migrują jednorazowo i idempotentnie do `context.projects`; stary klucz `memoryKeeper` zostaje w pliku, więc downgrade nadal go znajdzie. Projekt, którego stary plik nie wymieniał, zostaje na `off` — aktualizacja nie zaczyna pisać do repo bez zgody.
- `settings.json` jest zapisywany atomowo (plik tymczasowy + `rename`), wspólnym helperem z pamięcią projektu. Crash w trakcie zapisu nie zostawia już połowy pliku z listą projektów.
- Patch konfiguracji jest walidowany w procesie głównym: nieznane pole albo zła wartość kończy się błędem, nie cichym ignorowaniem.
- Nowe kanały IPC: `context:get` (odczyt) i `context:set` (zapis, `root` sprawdzany przez `allowedRoots`).
- To fundament pod kontekst wstrzykiwany na start sesji; samo wstrzykiwanie (pole `inject`) jest zarezerwowane, ale jeszcze nie wpięte.

## 0.0.16

### Skille i pluginy
- Pluginy Claude Code są wreszcie widoczne: Ustawienia → Pluginy pokazuje listę z `claude plugin list --json` (wersja, scope, włączony/wyłączony, instalacje w projektach scalone w jedną kartę) oraz inwentarz z manifestu pluginu — skille, komendy, agentów, hooki i serwery MCP. Instalacja i włączanie zostają przy `claude plugin`; aplikacja tylko czyta, więc nie zapisuje niczego w konfiguracji Claude'a.
- Koszt kontekstu na żądanie: przycisk „Pokaż koszt kontekstu” woła `claude plugin details` i pokazuje, ile plugin zajmuje zawsze (np. ponytail ~985 tok) i ile kosztuje każde jego skille/agent przy wywołaniu. Zapytanie idzie dopiero po kliknięciu, bo CLI potrzebuje na to około sekundy na plugin.
- Panel MCP widzi serwery, które wnoszą pluginy: `pluginUserServers` czyta `mcpServers` z manifestu włączonego pluginu (inline albo ze wskazanego pliku, tak jak robią to oficjalne pluginy) i pokazuje je w „Moich MCP” oraz w docku obok projektowych, z pluginem jako miejscem („plugin supabase@claude-plugins-official”). Wcześniej serwer działał w Claude, a panel twierdził, że go nie ma.
- Serwer z pluginu jest dla mostka wpisem Claude'a z auth, więc projektowa kopia tego samego serwera dla innego agenta nie każe hubowi wstrzykiwać drugiego `supabase` do sesji Claude.
- „Moje Skille” przestały udawać, że pluginów nie ma: skille z zainstalowanych i włączonych pluginów trafiają do sekcji Globalne ze ścieżką `~/.claude/plugins/<plugin>`. Wcześniej autouzupełnianie `/` znało komendy pluginów, a panel skilli ich nie widział.
- Panel nie zgaduje: plugin wyłączony w `enabledPlugins` nie dokłada skilli, kopia projektowa nie jest globalna, a gdy CLI nie odpowie, karta pokazuje błąd zamiast pustej listy.

### Narzędzia
- e2e: stub `window.bocian` uzupełniony o `onFocusPane`, `getAllUsage` i `getUsage`. Test `bocian` (nagłówek panelu) znów przechodzi — strona wywalała się na braku tych kanałów i panele znikały, zanim zdążyły się narysować. Zostaje tylko znany „Nowy Web”.
- Pokrycie testów: `npm run test:coverage` (`@vitest/coverage-v8`, raport tekstowy + HTML w `coverage/`). Pierwszy uczciwy pomiar: 45% linii w całości, 69% w `electron/`, 24% w `src/`. Próg pilnuje tylko warstwy logiki (`electron/`: 65% linii), bo nowy moduł bez testu ma się wywalić, a warstwa UI i tak rośnie razem z e2e.

### Zużycie i limity
- Karta limitu w panelu: gdy któreś okno (5h / 7d / 30d) osiąga 95% albo agent sam wypisze komunikat o limicie, w środku tego panelu pojawia się karta — bez przyciemnionego tła i bez przejmowania focusu, więc terminal dalej przyjmuje wpisywanie. Zostaje na ekranie, dopóki czegoś nie wybierzesz; „Pracuję dalej” wycisza to okno limitowe (zapamiętane w `localStorage`), a reset okna odblokowuje kartę na nowo.
- Karta proponuje konto tego samego narzędzia z największym zapasem (albo mówi wprost, że nie zna zapasu), przejście na innego agenta i wyjście bez zmian. Przejście na konto to `moveSession` — ta sama rozmowa, bez streszczenia; inny agent dostaje transkrypt.
- Karta limitu wygląda jak okno „Sesja zatrzymana”: duża ikona agenta, pogrubiony tytuł, podtytuł z oknem i resetem, pod spodem pastylki na całą szerokość (przejście na konto, wybór agenta, „Pracuję dalej”). Nadal bez backdropu i bez focusu — to jedyna różnica.
- Karta nie wchodzi już na okno „Sesja zatrzymana”: gdy panel jest zatrzymany albo proces się skończył, limitu nie pokazujemy, bo w tym stanie nie ma czego przenosić.
- Lista agentów otwiera się w karcie, a nie jako systemowy dropdown: natywny `select` zajmował pół ekranu, świecił jasnym tłem w ciemnym motywie i pokazywał wszystkie agenty z rejestru, także te niezainstalowane. Teraz to przewijana lista z ikonami, tylko zainstalowanych agentów (`agentsInstalled`), w kolorach panelu.

### Okna
- Zamknięcie zakładki w docku przestaje być loterią: X rezerwuje pasek 28 px na prawym skraju zakładki i ma 23×24 px celu zamiast 18 px kółka na krawędzi, przez które kliknięcie obok trafiało w etykietę i tylko przełączało zakładkę.
- X w docku wygląda i zachowuje się jak X w nagłówkach terminali: ten sam znak `×`, ten sam krój (`Google Sans Flex`, 15 px / 20 px — mono dawało grubszy i szerszy znak), ten sam kolor `--muted` z rozjaśnieniem na hover — zamiast ikony SVG w kółku. Jest widoczny cały czas, nie tylko po najechaniu. Zmierzone: glif 8,38×18 px i pudełko 22,38×24 px w obu miejscach.
- `Projekty`, tytuł panelu i zakładki docka stoją na jednej linii: wszystkie trzy paski mają 34 px wysokości bez pionowego paddingu, więc środek tekstu wypada na 18 px od góry karty (wcześniej 18 / 16 / 17,4 px).
- Plusy w nagłówku `Projekty` i w docku są w tym samym klimacie co X: znak `+` zamiast ikony SVG, 15 px / 20 px, waga 400, `--muted` i rozjaśnienie na hover. Nagłówek panelu jest pogrubiony, więc plus dostał jawnie wagę 400, żeby nie odziedziczył 600.
- Plus w lewym panelu stoi tam, gdzie ten w prawym: nagłówek `Projekty` dochodzi teraz do krawędzi karty (anulowany padding boczny panelu), więc glif kończy się 14 px od prawej krawędzi w obu miejscach — wcześniej lewy był wepchnięty ~4 px głębiej przez własny padding nagłówka. Ten sam rozmiar, waga i linia (środek na 18 px).
- Układ „jeden duży i reszta obok” oraz automatyczny z trzema terminalami: duże okno znów zajmuje całą wysokość, a obok stoją dwa mniejsze — zamiast pustego miejsca w prawym dolnym rogu. Reguły układu nie sięgały paneli przez warstwy pośrednie (`.pane-layer`/`.pane-slot`); teraz przechodzą przez nie do samego panelu.

### OpenCode
- Wątek działa z OpenCode 2: rozmowa jest czytana z `session_message` (prompt, odpowiedź, narzędzia i tokeny), a sesja i jej nazwa z `session_v2`; stare tabele `message`/`part` zostają dla baz sprzed migracji. Wcześniej panel nie znajdował nowej sesji i wątek był pusty.
- Jasny motyw trafia też do OpenCode 2: Bocian wpisuje motyw w `theme` w `~/.config/opencode/cli.json` (reszta ustawień i komentarzy zostaje), więc w jasnej wersji okna OpenCode są kremowe, nie czarne. Motyw v2 czyta serwer OpenCode w tle, dlatego zmiana motywu w aplikacji przestawia otwarte panele od razu, bez restartu okna. Starych wersji OpenCode nadal dotyczy `tui.json`.

### Konta
- Koniec z zatwierdzaniem kont: konto po potwierdzeniu e-maila działa od razu, bez zgody administratora. Proces główny sprawdza ważność tokenu w Supabase Auth (`/auth/v1/user`) zamiast czytać `profiles.approved`.
- W bazie znika kolumna `approved` (`supabase/schema.sql`); tabela `profiles`, RLS i rola `is_admin` zostają.
- Sekcja Administrator w Ustawieniach traci przełącznik „Dostęp” — zostaje nadawanie roli administratora.
- Strona: logowanie prowadzi od razu do panelu zdalnego; znika stan „czeka na zatwierdzenie”.

### Pamięć projektu
- Zakładka „Projekt” w prawym docku jest dostępna dla wszystkich: czyta `STATUS.md`, `PROGRESS.md`, `DECISIONS.md` i `IDEAS.md`, pokazuje karty statusów, decyzje, pomysły, timeline i podgląd rootowych dokumentów.
- „Zainicjuj pamięć” tworzy brakujące pliki w repo (`README`, `AGENTS`, `STATUS`, `PROGRESS`, `DECISIONS`, `IDEAS`, `CHANGELOG`). Istniejących nie nadpisuje; wynik mówi, co powstało, a co pominięto. Parser w `electron/projectDocs.ts`, szablony w `electron/projectMemory.ts`.
- Pamięć jest pilnowana na żywo: proces główny obserwuje root projektu (`electron/memoryWatch.ts`), a zmiana któregokolwiek pliku pamięci odświeża dock bez klikania i bez migotania („● na żywo” w nagłówku). Watcher czyta tylko; nie zapisuje niczego w repo.
- Zapis pamięci jest odporny na realne warunki: nowy wiersz idzie przez plik tymczasowy i `rename`, więc crash nie zostawia połowy `PROGRESS.md`; plik zachowuje swoje końcówki linii (CRLF nie zamienia się w LF, więc jeden wiersz to nie cały plik w diffie); a gdy agent edytuje ten sam plik w trakcie zapisu, aplikacja czyta go ponownie, zamiast nadpisać jego zmianę. Watcher nie zostawia już listenerów po każdej zmianie projektu.

### Tablica
- Tablica zadań włączona: karty uruchamiają agentów w worktree, mają Stop/Resume, przegląd i scalanie, a rutyny dzienne startują same. Trwały ślad trafia do `PROGRESS.md` i `DECISIONS.md`.
- Karty mieszkają teraz w `board.json` w procesie głównym, nie w `localStorage`: restart ich nie gubi, każde okno czyta ten sam plik, a przy pierwszym starcie stare karty są raz przenoszone. Zmiana z MCP lub drugiego okna dociera jako `board:changed`, bez odświeżania. Model kart jest czysty (`electron/boardStore.ts`), a plik trzyma `electron/boardFile.ts`, żeby renderer nie ciągnął `fs` do bundla.
- Karta (i rutyna) może nieść notatkę decyzyjną: pole „Decyzja i powód” w formularzu, widoczne na karcie jako `◆ decyzja`. Po scaleniu trafia ona do `DECISIONS.md` bez udziału agenta.

### Wbudowany MCP
- Hub wystawia serwer `bocian` w każdej sesji: `memory_read` czyta pamięć projektu, a `memory_append` dopisuje progres, decyzję albo pomysł. Serwer działa w procesie głównym, bez nowego procesu i bez zapisu do configów projektu.
- `board_list`, `board_create` i `board_assign` pracują na tych samych kartach co Tablica: koordynator może je przeczytać, dodać i przypisać agenta. Uruchomienie karty zostaje kliknięciem, bo potrzebuje worktree i panelu (renderer); main tego nie udaje.
- Serwer `bocian` jest widoczny także w docku MCP i w „Moich MCP” jako karta `wbudowany` z licznikiem wywołań — wcześniej działał w sesji, ale panel pokazywał tylko wpisy z configów, więc wyglądał na brakujący.

### Memory Keeper
- Po scaleniu karty (albo przeniesieniu do „Gotowe”) Bocian dopisuje wiersz do `PROGRESS.md`. Opcjonalny agent Memory Keeper otwiera widoczny panel i uzupełnia `STATUS.md`, `DECISIONS.md` i `IDEAS.md`, nie nadpisując cudzych wpisów.
- Binding jest per projekt, domyślnie wyłączony; przełączniki w „Projekt” → Automatyzacje. Deterministyczna część nie zależy od agenta, więc wpis powstaje nawet wtedy, gdy agent padnie.
- Przełączniki mieszkają w `settings.json` (proces główny, `electron/memoryBinding.ts`), a nie w `localStorage`: przeżywają restart i każde okno czyta ten sam plik. Renderer pokazuje zmianę od razu i tylko potwierdza ją odpowiedzią main.
- Pamięć nie puchnie od powtórek: `PROGRESS.md` i `DECISIONS.md` pomijają wiersz o tej samej dacie i treści (także gdy w komórce jest `|`), więc dwukrotne scalenie tej samej karty dodaje jeden wpis. Notatka decyzyjna z karty jest zapisywana deterministycznie, a agent dostaje w prompcie informację, że ten wiersz już jest.
- Memory Keeper może pracować w tle: „Uruchamiaj w tle (bez okna)” włącza Claude Code w trybie `claude -p --permission-mode acceptEdits`, z promptem przez stdin i limitem 3 minut; uruchomienia idą jedno po drugim, żeby dwa agenty nie pisały do tych samych plików. Inni agenci nadal otwierają okno.

### MCP
- OpenCode V2: most zapisuje serwery pod `mcp.servers`, wyłącza własne OAuth (`oauth: false`) i Code Mode (`codemode: false`), a każdy panel startuje z `--standalone`, żeby dostał token swojej sesji. Rejestr czyta oba kształty configu (V1 i V2) i nie dubluje serwerów, które OpenCode ma już włączone globalnie.
- Hub przejmuje globalny wpis HTTP bez auth (np. Codexowy `supabase`), zamiast pomijać serwer o tej samej nazwie; wpis z własnym auth zostaje właścicielem.
- Qwen Code: hub czyta projektowy `.qwen/settings.json` (`httpUrl`/`command`), a serwery, których Qwen nie ma, dostaje przez tymczasowy system settings (`QWEN_CODE_SYSTEM_SETTINGS_PATH`) z `httpUrl` i tokenem sesji. `.mcp.json` Qwen czyta natywnie; SSE (`url`) jest na razie pomijane.
- Shim stdio (`electron/mcpShim.ts`): CLI bez per-sesyjnego HTTP dostaje stały wpis w swoim configu, a trasy i token w `BOCIAN_MCP_ROUTES`; mostek przekazuje narzędzia, notyfikacje, SSE i kanał zwrotny. Antigravity: hub czyta `~/.gemini/config/mcp_config.json` (`serverUrl`/`command`) i dopisuje stałe wpisy shim per serwer.
- Hub mówi pełniejszym Streamable HTTP (2025-06-18): `Mcp-Session-Id`, strumień GET SSE, notyfikacje w obie strony, kanał zwrotny `sampling`/`elicitation`/`roots` do agenta, przekazywanie jego id (anulowanie trafia we właściwe wywołanie), osobny upstream na sesję i kontrola `Origin`/`Host`. Zapytania `resources`, `prompts` i `completion` przechodzą bez zmian.

### Administrator
- Ustawienia → Administrator pokazuje macierz gotowości CLI: wątek, podagenci, komendy/skille, limity, konta, MCP, wznawianie, koniec tury i motyw, z procentem i listą braków. Te same dane co `PROGRESS.md` §Gotowość CLI; wątek jest sprawny w Claude, Codexie i OpenCode (OpenCode jeszcze do potwierdzenia na sesjach V2).

### Skille
- Ustawienia → Skille ma dwie strony. „Wszystkie Skille” wygląda jak katalog „Wszystkie MCP”: ma widoki **All time / Trending / Hot** pobierane z tych samych stron co skills.sh, a wyszukiwarka przeszukuje katalog bez wychodzenia z aplikacji (publiczne `/api/search`) i przyjmuje **autora** (np. `vercel-labs`). Kafelek pokazuje awatar twórcy (z GitHuba, z inicjałami jako zapasem), autora, liczbę instalacji (a w Hot także przyrost) i znacznik „oficjalny”, a pozwala otworzyć stronę skilla albo skopiować `npx skills add …` — z `-g`, jeśli ma być globalny. „Moje Skille” dzieli się na Globalne (`~/.agents/skills`, `~/.claude/skills`) i Lokalne (projekty dodane do Bociana), z wyszukiwaniem. To osobna grupa, nie część MCP. Czyta `.agents/skills` i `.claude/skills`, pokazuje nazwę, opis i ścieżkę; pluginów wtedy nie skanował — zmieniło się to wyżej, w „Skille i pluginy”.
- Ten sam skill zainstalowany w `.agents/skills` i `.claude/skills` to jedna karta z obiema ścieżkami, a nie dwa identyczne wpisy.
- Dock Skille: duplikaty scalone w jeden wpis, opis przycięty do dwóch linii, a w nagłówku licznik skilli — zamiast kilku ekranów rozwlekłego tekstu.

### Dock MCP
- Z panelu znika log wywołań (dwa bloki tekstu: transkrypt Claude Code i ruch przez hub). Zamiast niego licznik `3×` przy nazwie serwera: ile wywołań przeszło przez hub w tym uruchomieniu aplikacji i kiedy ostatnie — reszta w podpowiedzi, na czerwono, gdy któreś się nie udało. Liczba jest per nazwa serwera (hub nie zna projektu), a po restarcie startuje od zera.
- `src/mcpUsage.ts` zbiera liczby z `mcp:calls`; czytnik transkryptu (`electron/mcpActivity.ts`, `mcp:activity`) zostaje bez UI — do weryfikacji macierzy realnych sesji.
- Kafelek traci trzecią linię: plik configu, nazwa projektu i adres serwera są teraz w podpowiedzi drugiej linii. Widoczne zostaje `Claude Code · HTTP` — kto go skonfigurował i jakim transportem.
- Plakietka stanu tylko wtedy, gdy coś wymaga reakcji: `wymaga logowania` i `błąd`. Zdrowe stany (`token Bociana`, `zaimportowany`, `skonfigurowany`) przenoszą się do tej samej podpowiedzi, więc projekt bez problemów nie ma na kafelku ani jednego słowa o auth.

## 0.0.15

### Wątek
- Karta pod ostatnią odpowiedzią po turze, w której agent zmienił pliki: lista plików z `+N −N` i przyciski „Zobacz zmiany” oraz „Scal” (okna z osobnym worktree). Zmiany bierze z gita (stan plików przed turą i po niej), więc działa także, gdy agent zmienia pliki skryptem w terminalu.
- Nagrania (wideo, audio): spinacz w polu wpisywania i przeciąganie pliku dołączają je jako pastylki; do wiadomości trafia ścieżka pliku, a w wątku pokazuje ją pastylka z nazwą. Plik upuszczony na pole czatu nie jest już dodatkowo traktowany jako nowy projekt.
- Każde narzędzie ma małą ikonę zamiast nazwy i kropki statusu; czat podąża za najnowszą wiadomością także przy rosnącej treści (obrazy, rozwijane wyniki).
- Jedna ikona terminal/wątek w nagłówku okna zamiast tekstu „Kod/Wątek”; cena sesji stoi zaraz za nazwą terminala.
- Jasny motyw: pole wpisywania, chipsy i przycisk wysyłania są wyraźne i reagują na kliknięcie.

### Tryb wolny
- Przy zmianie rozmiaru okna aplikacji widok zostaje wycentrowany na tym samym miejscu zamiast uciekać w prawo i w dół; komunikat o strzałce między agentami jest zgłaszany raz, nie przy każdej turze.

### Menu konta
- Bez pozycji „Zużycie” (zostaje w pasku statusu i w Ustawieniach).

## 0.0.14

### Wątek
- Seria trzech i więcej wywołań narzędzi zwija się do jednej linii („5 wywołań · 1× Odczyt pliku · 4× Polecenie”); rozwija się sama, gdy agent nad nią pracuje, coś czeka na wynik albo jest błąd.
- Wiersz statusu pracy: pulsująca kropka, czasownik, szczegół w pastylce, a po prawej tokeny, zmienione linie (`+N −N`) i czas. Po zakończeniu zostaje „✓ Pracował 2 min 14 s”. Tokeny (nowe wejście i wyjście, odczyt z cache w podpowiedzi) dla Claude'a, Codex i OpenCode, czytane z ich logów i bazy; czas pracy bierze się ze znaczników czasu w logach (Claude, Codex, OpenCode), więc wątek otwarty w trakcie pracy liczy od wysłania promptu, a bez nich z zegara okna, pamiętanego po restarcie.
- Pytania agenta z opcjami (`AskUserQuestion`): opisy opcji, dodatkowe pozycje pod kreską i pasek zakładek nie psują już rozpoznawania.
- Listy punktowane i numerowane w odpowiedziach; ścieżka wklejonego obrazu w wiadomości pokazuje się jako miniatura, a powiększenie działa także w oknach trybu wolnego.
- Czat na całą szerokość panelu, tekst odpowiedzi do ok. 960 px; kolejka wiadomości jako pasek przyklejony do pola wpisywania; pole po kliknięciu przyjmuje ton `#232632`.
- Lista trybów uprawnień pod chipem (zamiast ślepego Shift+Tab), z opisem każdego trybu.
- Ciche wiersze narzędzi (bez wypełnienia, stonowane), równe odstępy.
- Wybór trybu uprawnień, którego Claude Code nie ma włączonego, mówi o tym zamiast cicho nie działać; strzałka między agentami zgłasza problem raz, a nie przy każdej zakończonej turze.

### Interfejs
- Terminal nie dziedziczy już globalnego `letter-spacing`/kerningu, a szerokość znaków liczy tablica Unicode 11 (`@xterm/addon-unicode11`). To naprawia rozjeżdżające się tabele, resztki znaków przy prawej krawędzi i „y”/kreski po emoji czy znakach dwuszerokich w TUI (m.in. OpenCode).
- Własna warstwa wykończenia (`modern.css`): czcionka Google Sans Flex z paczki, cienka jasna krawędź paneli, płynne przejścia, rozmycie tła okien. Usunięty niebieski blask u góry okna.
- Powiadomienia: dziesięć dźwięków do wyboru, suwak głośności, własna lista wyboru zamiast systemowej. Ta sama lista (`Select`) zastąpiła systemowe listy w ustawieniach kont OpenCode.
- Strona po logowaniu do MCP i przez GitHub w kolorach aplikacji (jasny i ciemny motyw, wariant błędu).
- Tryb wolny: minimalne okno 560×420 (wcześniej 420×260), domyślne 640×480; okna zapisane mniejsze są podnoszone do minimum.

### Konta
- Sekcja Administrator w Ustawieniach (widoczna tylko dla administratora): lista kont z przełącznikami zatwierdzenia i roli administratora (własny wiersz tylko do odczytu; usuwanie kont wymaga klucza serwisowego, którego aplikacja nie ma). W bazie nowa kolumna `profiles.is_admin` i polityki, które pozwalają administratorowi czytać i zatwierdzać profile (`supabase/schema.sql`).
- Sprawdzenie zatwierdzenia pyta o profil po id użytkownika, a nie o „pierwszy wiersz”: administrator widzi wszystkie profile, więc wcześniej mógł dostać cudzy i zostać zablokowany. Dotyczy aplikacji i strony.

### Wyłączone na razie (kod zostaje, opis i włączenie w `FUNCTIONS.md`)
- Burza mózgów, Zdalne sterowanie (telefon), Biuro, fan-out z porównaniem wyników, Tablica z rutynami i banerem przerwanych zadań.

## 0.0.13

### Plansza (tryb wolny)
- Terminale jako okna na planszy: przesuwanie, zmiana rozmiaru z każdej krawędzi, pan (scroll) i zoom (Ctrl + scroll), minimapa, powiększenie na cały ekran z zakładkami w pasku tytułu.
- Strzałki między terminalami: odpowiedź agenta trafia do następnego, z własnym szablonem; bez pętli.
- Prawy klik na tle: dodanie agenta i porządkowanie okien; Shift + prawy klik zaznacza kilka okien.
- Przełączanie providera w trakcie pracy (Claude, OpenCode, Codex): rozmowa jedzie z pierwszą wiadomością nowego agenta.
- Rutyny dzienne w Tablicy, przełącznik Kod/Wątek przy każdym terminalu, lista modelu z kontekstem i wysiłkiem.
- Ekran logowania: „Kontynuuj bez konta" (pełny dostęp).

### Poprawki
- Most MCP nie dopisuje serwera, który agent już ma pod tą nazwą (błąd Codexa „url is not supported for stdio").
- Klucze z auth.json OpenCode trafiają tylko do domyślnego konta OpenCode; konfiguracje lokalnego modelu i mostka MCP są scalane.
- Tokeny OAuth dopasowywane do serwera tylko po adresie; adresy z metadanych OAuth tylko http(s).
- Prawy panel domyślnie ma szerokość lewego.

### Wcześniejsze

### Bezpieczeństwo i dostęp
- Odpowiedź „zatwierdzono" spóźniona względem wylogowania nie przywraca już dostępu; odpowiedź 403 z Supabase kończy dostęp od razu (401, czyli przeterminowany token, nie: odświeża go okno po powrocie na pierwszy plan).
- Ekran logowania nie pokazuje aplikacji między wylogowaniem a sprawdzeniem następnego konta.
- Sesja logowania szyfrowana przez system (`safeStorage`) zamiast jawnego `localStorage`; stara sesja jest przenoszona.
- Content-Security-Policy w wersji instalacyjnej; `<webview>` ograniczony do podglądu w panelu; okna aplikacji nie przechodzą na obce adresy.
- Logowanie przez GitHub otwiera w przeglądarce tylko adres własnego projektu Supabase.
- Strażnik IPC obejmuje też `handleOnce`, `once` i `addListener`.

### Worktree
- Skopiowane pliki (`.env` itd.) nie trafiają do commitów ani PR.
- Zaufanie w `~/.claude.json` nadawane tylko projektom, które Claude już zna; polecenie `setup` z `.bocian.json` wymaga zgody.
- Git nie czeka na hasło; zapis `~/.claude.json` nie gubi zmian zrobionych równolegle przez Claude; limit czasu `setup` zabija całe drzewo procesów.

### OpenCode
- Wyszukiwanie ścieżki bazy nie blokuje już procesu głównego.
- Wątek korzysta z prawdziwych nazw narzędzi i argumentów OpenCode, ma limity rozmiaru i wersję, więc bezczynna sesja nie jest czytana ponownie.
- Panel wiąże się z własną sesją (dokładny katalog, utworzoną po starcie, niezajętą), a próby są ograniczone.

### MCP
- Lokalny hub udostępnia projektowe serwery MCP między Claude Code, Codex i OpenCode bez zmian w plikach projektu; serwery stdio wymagają zgody, a logowanie OAuth zostaje lokalnie zaszyfrowane.
- Ustawienia pozwalają wyłączyć most dla nowych sesji; dock pokazuje źródła, stan logowania i diagnostykę, także jasny komunikat dla WSL.

### Komenda `bocian`
- Instalator dodaje `bocian` do Windows: uruchomiona w folderze otwiera w Bocianie ten projekt, a `bocian claude` (lub inny agent) od razu startuje go w tym folderze. Działa też przy już otwartym Bocianie.

### Interfejs
- Ctrl+V wkleja tekst w terminalu (także w OpenCode) zamiast wysyłać surowy znak sterujący; gdy w schowku jest obraz, klawisz trafia do agenta.
- Zakładka Agenci pokazuje subagentów (Claude Code: wywołania narzędzia Task; OpenCode: sesje z `parent_id`) pod wierszem agenta, ze stanem, typem i czasem.
- Pasek adresu podglądu śledzi nawigację; odznaka konta działa bez sieci.
- Prompt zadania wklejany po uspokojeniu się ekranu startowego agenta, nie po 5 sekundach.
- Wszyscy agenci mają własny wygląd w biurze.

### Jakość
- Naprawione polskie napisy uszkodzone przez kodowanie, usunięte BOM-y.
- `.editorconfig`, `.gitattributes`, test higieny plików, CI na każdym pull requeście (Linux i Windows), test przeglądarkowy strony okna.
- `src/index.css` (1200 linii) podzielony na 12 plików w `src/styles/` według położenia, bez zmiany kolejności reguł: zbudowany CSS jest identyczny bajt w bajt.
- `main.ts` i `CodeTab.tsx` krótsze (ustawienia, zgoda na `setup`, wiązanie sesji OpenCode w osobnych modułach).
- Dane z cudzych plików trzymane jako `unknown`; serwer MCP z błędną odpowiedzią nie wywala procesu głównego.

## 0.0.12
Wersja z kontem, panelem zużycia, obsługą OpenCode i strażnikiem dostępu (commit `ca24496`).
