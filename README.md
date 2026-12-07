# ha-breaker-show-as

Dwie poprawki źródłowe Home Assistanta dodają **Breaker** do natywnego menu **Show as** w ustawieniach istniejącej encji `switch.*` z wpisem w rejestrze encji. Wybór zapisuje `device_class: breaker` jako ustawienie tej samej encji. Identyfikator i domena pozostają te same, więc polecenia `switch.turn_on`, `switch.turn_off`, `switch.toggle` i automatyzacje odwołujące się do tego identyfikatora działają dalej. Automatyzacje filtrujące po wartości `device_class` odczytają nową wartość.

## Wersje

| Komponent | Tag | Commit | Poprawka |
| --- | --- | --- | --- |
| [Home Assistant Core](https://github.com/home-assistant/core/tree/7574142344f54a1d052918c7ecb7c5172f2a7dcb) | `2026.12.0` | `7574142344f54a1d052918c7ecb7c5172f2a7dcb` | [core.patch](patches/core.patch) |
| [Home Assistant Frontend](https://github.com/home-assistant/frontend/tree/088640642c8c27ea762641867c4ce07c1d01d5bd) | `20261125.4` | `088640642c8c27ea762641867c4ce07c1d01d5bd` | [frontend.patch](patches/frontend.patch) |

- **Core** dodaje `SwitchDeviceClass.BREAKER`, angielską nazwę i domyślną ikonę. Rejestr encji korzysta z istniejącego pola `device_class` i komendy WebSocket `config/entity_registry/update`.
- **Frontend** wyświetla opcję obok **Outlet** i zapisuje ją tą samą ścieżką co klasę gniazdka. Domena pozostaje `switch`, a gałąź służąca do tworzenia helpera `switch_as_x` jest pomijana. Edytor automatyzacji uwzględnia nową wartość atrybutu w podpowiedziach. Etykieta źródłowa to **Breaker** w angielskiej lokalizacji.
- **Ikona** dla obu stanów to `mdi:fuse`. Sprawdzono pliki ikon frontendu `20261125.4` i jego przypiętą bibliotekę `@mdi/svg@7.4.47`. Biblioteka i frontend zawierają `fuse`, a nazwa `circuit-breaker` jest niedostępna. Ikona ustawiona ręcznie przez użytkownika zachowuje pierwszeństwo.
- **HACS** instaluje integracje niestandardowe poza kodem Core. Oficjalny mechanizm integracji nie udostępnia rozszerzania `SwitchDeviceClass` ani listy opcji we wbudowanym edytorze encji, dlatego projekt zawiera poprawki do źródeł obu komponentów.

## Nałożenie poprawek i testy

Poniższe polecenia uruchom z katalogu projektu, na dwóch czystych kopiach źródeł. Testy używają osobnych środowisk i danych testowych.

```sh
project="$(pwd)"
git clone --depth 1 --branch 2026.12.0 https://github.com/home-assistant/core.git ha-core
git clone --depth 1 --branch 20261125.4 https://github.com/home-assistant/frontend.git ha-frontend
git -C ha-core apply --check "$project/patches/core.patch"
git -C ha-frontend apply --check "$project/patches/frontend.patch"
git -C ha-core apply "$project/patches/core.patch"
git -C ha-frontend apply "$project/patches/frontend.patch"
```

```sh
(
  cd ha-core
  script/setup
  .venv/bin/python -m pytest -q tests/components/switch tests/components/config/test_entity_registry.py
)
(
  cd ha-frontend
  pnpm install --frozen-lockfile
  pnpm test test/common/entity/get_states.test.ts
  pnpm exec playwright install chromium
  SKIP_FETCH_NIGHTLY_TRANSLATIONS=1 pnpm test:e2e:app:dev --background
  trap 'pnpm test:e2e:app:dev --stop' EXIT
  pnpm test:e2e:app --project=chromium -g 'selects Breaker'
)
```

Opcja `SKIP_FETCH_NIGHTLY_TRANSLATIONS=1` wystarcza dla testu angielskiego menu. Domyślna konfiguracja Playwright używa portu 8095 i zakłada, że jest wolny. Test Core sprawdza zapis przez WebSocket, cofnięcie klasy, ikonę, niezmieniony identyfikator, sterowanie oraz istniejący wyzwalacz automatyzacji. Test jednostkowy frontendu sprawdza podpowiedzi w edytorze automatyzacji. Test przeglądarkowy sprawdza wybór i cofnięcie wyboru w natywnym menu.

Do ręcznego sprawdzenia obu poprawek razem użyj osobnej instancji deweloperskiej z Core z poprawką. Zbuduj frontend poleceniem `pnpm build` w `ha-frontend` i ustaw `frontend.development_repo` na bezwzględną ścieżkę tego katalogu w konfiguracji **instancji testowej**. Wybierz **Breaker** dla testowego `switch.*`, zapisz, otwórz ustawienia ponownie i sprawdź ikonę oraz sterowanie. Przed przejściem na inną wersję sprawdź obie poprawki na jej tagach. Przed wycofaniem poprawek przywróć poprzednią opcję **Show as** w testowanych encjach.

Poprawki do źródeł Home Assistanta podlegają licencji Apache-2.0 tych projektów.
