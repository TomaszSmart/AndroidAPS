# TomaszSmart/AndroidAPS – opis tego forka

*English: [B-HUBIT.md](B-HUBIT.md)*

To prywatny fork Tomasza z [nightscout/AndroidAPS](https://github.com/nightscout/AndroidAPS).
Buduje **AAPS na Androida (full, telefon master)**, którego używa jego syn, **podpisany własnym
kluczem Tomasza**, z jedną zmianą: AAPS pokazuje **strzałkę trendu z samego CGM** (Dexcom G7)
zamiast strzałki, którą sam wylicza. Prace nad AAPSClient na iOS są w innym forku: `b-hubit/AndroidAPS`.

`CLAUDE.md` w tym repozytorium należy do oficjalnego projektu (pisany pod komputery z Windows i Mac
jego twórców). Ten plik opisuje część dotyczącą forka.

## Gałęzie

| Gałąź | Co to jest | Build |
|---|---|---|
| `master` | Oficjalny `master` + workflow budowania. Aktualizuj przez **Sync fork**. | ręcznie |
| `dev` | Oficjalny `dev` + workflow budowania. Aktualizuj przez **Sync fork**. | ręcznie |
| `native-trend-arrow` | **Codzienny build.** Najnowsze oficjalne wydanie + zmiana strzałki + workflow. | **przy każdym push** |
| `dev-trend-arrow` | Oficjalny `dev` + strzałka. Tylko do testowania funkcji przed wydaniem. | ręcznie (`Run workflow`, gałąź `dev-trend-arrow`) |

Przy push buduje się tylko `native-trend-arrow` – tylko ona jest na liście `push:` w workflow.
Każdą inną gałąź budujesz przez **Actions → Build signed AAPS (fork) → Run workflow**, po wybraniu
gałęzi.

Aktualizacja `dev-trend-arrow`: **Sync fork** na `dev`, potem merge `dev` do `dev-trend-arrow`.
Nie merguj do niej `native-trend-arrow`: ta gałąź ma commity wydania (numer wersji), których nie ma
w `dev`.

Zmiana strzałki to dwa commity w `TrendCalculatorImpl.kt` (i jego testach): „Show the CGM source's
trend arrow when current” i „Show the source arrow before bucketed data exists”. Jeśli źródło
przysłało strzałkę dla najnowszego odczytu, AAPS jej używa; jeśli nie (albo jest stara), AAPS
wylicza strzałkę jak wcześniej.

## Workflow „Build signed AAPS (fork)”

Plik: `.github/workflows/build-signed-fork.yml`.

1. Uruchamia testy strzałki.
2. Buduje APK (domyślnie `fullRelease`, można wybrać `aapsclientRelease`) albo aplikację na zegarek
   Wear OS (`module: wear`).
3. Podpisuje kluczem z sekretów repozytorium `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`,
   `KEY_PASSWORD`.
4. Wysyła na Google Drive (sekret `GDRIVE_OAUTH2`) do folderu dla danej wersji:
   `AAPS/fork-builds/<wersja> <nazwa gałęzi ze spacjami>`, np.
   `AAPS/fork-builds/4.0.2 native trend arrow`. Build oficjalnego tagu (`sourceTag`) trafia do
   `<tag> oficjalny z moim kluczem`. Workflow sam tworzy folder, jeśli go nie ma. Nazwa pliku
   zawiera wariant, nazwę gałęzi, datę i commit.
   - Workflow prawdopodobnie widzi tylko foldery, które sam utworzył (jego logowanie Google ma chyba
     dostęp tylko do własnych plików: na Dysku są dwa foldery `AAPS/fork-builds`). Folder o tej
     samej nazwie zrobiony ręcznie może nie zostać użyty i workflow zrobi obok własny. Niech
     foldery tworzy workflow.
   - Konektor Google Drive w Claude nie może przenosić ani usuwać plików wgranych przez workflow.
     Takie pliki porządkuje się na Dysku ręcznie.
   - Buildy tej samej wersji uruchamiaj po kolei, nie w tej samej chwili: dwa buildy, które naraz
     nie znajdą folderu, mogą każdy utworzyć swój.

`sourceTag` buduje oficjalny tag (np. `4.0.1`) bez zmian, tylko podpisany tym kluczem.

## Przejście na nowe oficjalne wydanie

1. **Sync fork** na `master`.
2. Scal `master` do `native-trend-arrow` (wystarczy pull request w tym repozytorium). Konflikty mogą
   być tylko w `TrendCalculatorImpl.kt` albo w workflow.
3. Push uruchamia build; APK pojawia się na Google Drive.
4. Przed instalacją: eksport ustawień w AAPS. Instaluj tylko wersję **nie starszą** niż ta na
   telefonie – niższa wersja bazy danych kasuje historię AAPS.

## Instalacja wersji dev

Wersja z literami albo `-dev` (np. `4.0.2-dev-a`) działa **tylko w pętli otwartej** (bez pętli
zamkniętej i bez SMB). Żeby włączyć pętlę zamkniętą, utwórz pusty plik `engineering_mode` w
podfolderze `extra` folderu AAPS na telefonie i uruchom AAPS ponownie. Wydania (`4.0.1`) tego nie
potrzebują.

## Zasady

- Nigdy nie commituj keystore ani haseł; są tylko w sekretach repozytorium.
- Autor commitów: Tomasz Biszczak, z dopiskiem `Co-Authored-By: Claude`, gdy pisał je Claude.
- **Żadnych pull requestów z pracy AI do nightscout/AndroidAPS** – oficjalny CONTRIBUTING.md
  zabrania PR tworzonych przez AI. Problemy zgłaszamy jako **issues**, z informacją, że pomagało AI.
- Workflow uruchamiany przy `push` startuje w każdym repozytorium, do którego trafi gałąź. Nie
  wypychaj tych gałęzi do innych repozytoriów (raz tak się stało z `b-hubit/AndroidAPS`).
- Dokumentacja: domyślnie po angielsku, z kopią po polsku (`X.md` + `X.pl.md`).

## Dla nowej sesji Claude

Zacznij od tego pliku. W grudniu 2026 Tomasz przeniósł się na inne konto Claude, więc wcześniejsze
rozmowy nie są dostępne; ten plik jest zapisem tego, co zrobiono i ustalono. Do Tomasza pisz po
polsku.

### Urządzenia

- Główny AAPS (full, telefon master, pętla zamknięta): Samsung S21 FE – build z `native-trend-arrow`.
- AAPSClient na tablecie z Androidem – build z `native-trend-arrow` (`aapsclientRelease`).
- Aplikacja Wear OS – build z `native-trend-arrow` (`module: wear`).
- Dwie instalacje AAPSClient na iOS – budowane w `b-hubit/AndroidAPS`, nie tutaj.

### Dziennik

**2026-12-29 – aktualizacja do 4.0.2**
- `master` zsynchronizowany do oficjalnego `4.0.2` (`0ea8a1a`, commit merge, bez konfliktów).
- `master` scalony do `native-trend-arrow` (bez konfliktów). `TrendCalculatorImpl.kt` i jego test
  są takie same w oficjalnym 4.0.1 i 4.0.2, więc zmiana strzałki przeszła bez zmian. Wersja bazy
  danych to nadal 36, więc przejście z 4.0.1 na 4.0.2 zachowuje historię.
- Testy strzałki przeszły na scalonym kodzie 4.0.2.
- Workflow: APK trafia teraz do folderu dla danej wersji na Dysku (patrz wyżej). Pierwsze dwa
  buildy 4.0.2 zostały zatrzymane, żeby nie wgrały plików w stare miejsce; tylko APK zegarka
  `AAPS-wear-fullRelease-native-trend-arrow-20261229-00f4671.apk` był już w `AAPS/fork-builds`
  i ma ten sam kod co nowy (można go ręcznie usunąć).
- Podpisane buildy 4.0.2 w `AAPS/fork-builds/4.0.2 native trend arrow`, wszystkie z
  `native-trend-arrow`, commit `339ce71`:
  - `AAPS-fullRelease-native-trend-arrow-20261229-339ce71.apk` (telefon)
  - `AAPS-wear-fullRelease-native-trend-arrow-20261229-339ce71.apk` (zegarek)
  - `AAPS-aapsclientRelease-native-trend-arrow-20261229-339ce71.apk` (tablet)
- Co 4.0.2 zmienia w tym zestawie (release notes): telefon master tylko wysyła do Nightscout i
  niczego stamtąd nie bierze; zmiany z AAPSClient docierają do mastera tylko przez client control
  (sparuj klienta, włącz „Allow client control” na masterze); najstarszy obsługiwany Nightscout to
  15.0.9.

**2026-12-01**
- `master` zsynchronizowany do oficjalnego `4.0.1`, `dev` do oficjalnego `4.0.2-dev-a` (commity
  merge, bez konfliktów; od oficjalnych gałęzi różnią się tylko workflow, a `master` także tymi
  notatkami).
- `dev-trend-arrow` odbudowana: aktualny oficjalny `dev` + dwa commity strzałki + te notatki
  (wcześniej był to ten sam commit co `dev`, bez strzałki).
- Poprawiona tabela gałęzi: przy push buduje się tylko `native-trend-arrow`.
- Podpisane buildy 4.0.1 na Google Drive `AAPS/fork-builds`, wszystkie z `native-trend-arrow`:
  - `AAPS-fullRelease-native-trend-arrow-20261201-da65ad4.apk` (telefon; kod taki sam jak `895a154`)
  - `AAPS-wear-fullRelease-native-trend-arrow-20261201-895a154.apk` (zegarek)
  - `AAPS-aapsclientRelease-native-trend-arrow-20261201-895a154.apk` (tablet)
- Cross-check zmiany strzałki z oficjalną aplikacją (wynik: **tylko wyświetlanie**):
  - `TrendCalculator` jest używany w 5 miejscach, wszystkie to wyświetlanie: ekran główny (kółko BG,
    opis trendu, pasek w dialogach), widgety, stałe powiadomienie, dane wysyłane na zegarek.
  - Nie korzystają z niego pętla/APS, SMB, automatyzacje, SMS, wysyłka do Nightscout, Garmin, Tizen
    ani OpenHumans (używają delt glukozy albo strzałki zapisanej przy odczycie).
  - Nic nie jest zapisywane: zmiana czyta kopię odczytów pod blokadą (`getBgReadingsDataTableCopy`).
  - Oficjalne testy `TrendCalculatorImplTest` są nietknięte (4 dodane, żaden nieusunięty) i przechodzą.
  - Celowe różnice względem oficjalnej wersji: przy włączonym wygładzaniu wartość jest wygładzona, a
    strzałka to surowa strzałka Dexcoma (oficjalne 4.0.0 zawsze liczy z danych bucketed – commit
    `97495eb3f0`); przy mniej niż 3 odczytach widać strzałkę z sensora, a w oficjalnej wersji żadną.
    „NOT COMPUTABLE” z sensora to `NONE`, więc AAPS wtedy liczy strzałkę sam.

### Otwarte sprawy

- `dev` i `dev-trend-arrow` są za oficjalnym `dev` (bez synchronizacji od 2026-12-01).
  Zsynchronizować, gdy potrzeba.
- Po instalacji 4.0.2: sprawdzić, czy tablet i oba AAPSClient na iOS są sparowane z masterem do
  client control. Klient iOS zbudowany w `b-hubit/AndroidAPS` ze starszego kodu może nie umieć
  wysyłać zmian do mastera 4.0.2.
- Propozycja w oficjalnym repo, założona przez użytkownika 2026-12-30:
  [#5918](https://github.com/nightscout/AndroidAPS/issues/5918) – warunek automatyzacji „Workday”
  (święta państwowe per kraj + własne dni wolne), na wzór pomocnika Workday z Home Assistant.
  Tylko pomysł, bez kodu (żadnych PR z AI do nightscout). Jeśli twórcy będą mieli wątpliwości co do
  danych o świętach per kraj, mniejszym pierwszym krokiem jest lista własnych dni wolnych (daty i
  zakresy dat).
- `TrendCalculatorImpl.kt` jest w `commonMain`, ale używa `System.currentTimeMillis()` (tylko JVM).
  Na Androidzie działa; dla iOS się nie skompiluje. Zmienić (na zegar projektu) przed przeniesieniem
  strzałki do AAPSClient na iOS w `b-hubit/AndroidAPS`.
- Pełny oficjalny zestaw testów (`unit-tests.yml`) nie był uruchomiony w tym forku: działa tu tylko
  przy zmiennej repozytorium `RUN_CI` = `true`, co uruchamiałoby go też przy każdym push na
  `master`/`dev`. Nie ustawiona – decyzja Tomasza.

### Notatki robocze

- Maven Central czasem odpowiada HTTP 429 w zadaniu testów. To nie błąd kodu: ponów tylko nieudane
  zadanie (`gh run rerun <id> --failed`); APK nie jest budowany od nowa.
- Pełny klon jest duży. Do synchronizacji wystarczy `git clone --filter=blob:none` (historia bez
  treści plików); `git merge-tree --write-tree` + `git commit-tree` robi merge bez checkoutu.
- Commity zmieniające tylko notatki mają `[skip ci]`, więc nie uruchamiają buildu.
- Build i wysyłka: `gh workflow run build-signed-fork.yml --ref native-trend-arrow
  -f variant=fullRelease -f module=app` (albo `variant=aapsclientRelease`, albo `module=wear`).
