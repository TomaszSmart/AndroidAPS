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
4. Wysyła na Google Drive do folderu `AAPS/fork-builds` (sekret `GDRIVE_OAUTH2`). Nazwa pliku
   zawiera wariant i nazwę gałęzi.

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
