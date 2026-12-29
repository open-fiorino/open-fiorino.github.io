# Kopia danych i aktualizacja

> Jak robić kopię, sprawdzić ją, zaktualizować aplikację i wrócić, gdy coś pójdzie źle.

Sprawdzone na wersji 0.1.0, 2026-12-28. Strona: https://open-fiorino.github.io/poradniki/kopia-danych-i-aktualizacja

## W skrócie

Program sam kopiuje bazę codziennie i przed aktualizacją, ale na ten sam dysk. Ustaw więc drugą kopię w innym miejscu poleceniem `openfiorino backup` i raz sprawdź, że da się ją wczytać. Przywraca ją `openfiorino restore`.

## Czego potrzeba

- Działająca aplikacja i terminal otwarty w jej folderze, tam gdzie leży `compose.yml`
- Linux, macOS albo terminal WSL w Windows. W PowerShell przywracanie w tej postaci nie zadziała
- Drugi dysk albo inne urządzenie, najlepiej szyfrowane

## Krok po kroku

### Co program robi sam

| Kiedy                                | Ile zostaje |
| ------------------------------------ | ----------- |
| Codziennie                           | ostatnie 14 |
| Zanim aktualizacja zmieni układ bazy | ostatnie 3  |

Listę pokazuje polecenie:

```
docker compose exec app openfiorino backups
```

> **Te kopie leżą na tym samym dysku co baza.** Gdy dysk się zepsuje, przepadną razem z nią. Kasuje je też `docker compose down -v`.

Liczbę codziennych kopii zmienisz w `.env` ustawieniem `BACKUPS_KEPT`. Zero je wyłącza.

### Zrób kopię do pliku

1. Przygotuj folder na kopie obok folderu aplikacji.

   ```
   mkdir -p ../kopie
   ```

2. Zrób kopię. Aplikacja może w tym czasie działać.

   ```
   docker compose exec -T app openfiorino backup > ../kopie/openfiorino-$(date +%F).dump
   ```

   Na końcu zobaczysz „The copy is complete.”

3. Przenieś kopię na inny dysk albo urządzenie. Leżąc na tym samym dysku, zginie razem z nim.

> **Kopia zawiera wszystkie Twoje finanse i nie jest zaszyfrowana.** Trzymaj ją tam, gdzie nikt obcy nie zajrzy. Nie wysyłaj jej mailem.

### Zapisz to, czego kopia nie obejmuje

1. Plik `.env`, jeśli go masz: hasło bazy, adres, port i klucze. Najważniejszy jest `OPENFIORINO_SECRET_KEY`. Bez niego klucze Enable Banking oraz hasła do skrzynki i plików PDF trzeba podać od nowa. Trzymaj ten plik osobno od kopii, na przykład w menedżerze haseł.

2. Wgrane pliki z banku i od maklera. Aplikacja przechowuje to, co z nich odczytała, ale nie same pliki.

3. Sam program. Na nowym komputerze instaluje się go od nowa.

### Niech kopia trafia w inne miejsce sama

1. Otwórz harmonogram poleceniem `crontab -e` i dopisz jedną linię. Zamiast `/sciezka/do/aplikacji` wpisz swój folder, a zamiast `../kopie` najlepiej folder na innym dysku.

   ```
   0 3 * * * cd /sciezka/do/aplikacji && docker compose exec -T app openfiorino backup > ../kopie/noc.part && mv ../kopie/noc.part ../kopie/openfiorino-$(date +\%F).dump && find ../kopie -name 'openfiorino-*.dump' -mtime +30 -delete
   ```

   Kopia powstaje o 3 w nocy, a starsze niż 30 dni znikają. Swoją nazwę dostaje dopiero, gdy jest cała, więc nieudana nie zastąpi dobrej.

2. Następnego dnia sprawdź, czy plik jest i nie ma 0 bajtów.

   ```
   ls -lh ../kopie
   ```

### Sprawdź kopię bez ruszania swoich danych

1. Wczytaj ją do osobnej, próbnej aplikacji. W każdym poleceniu musi być `-p proba-kopii`. Bez tego działałoby na Twoich prawdziwych danych. Zamiast daty wpisz datę swojej kopii.

   ```
   docker compose -p proba-kopii run --rm -T app openfiorino restore --yes < ../kopie/openfiorino-2026-12-26.dump
   ```

2. Uruchom ją na innym porcie.

   ```
   OPENFIORINO_PORT=4401 MAIL_CHECK_MINUTES=0 docker compose -p proba-kopii up -d
   ```

3. Otwórz `http://127.0.0.1:4401` na tym samym komputerze i zaloguj się jak zwykle. Wpisz dokładnie ten adres: pod `localhost` wylogowałoby Cię z prawdziwej aplikacji.

4. Na koniec usuń próbną aplikację razem z jej danymi. **Sprawdź przed Enterem, że jest `-p proba-kopii`**, bo to polecenie kasuje bazę.

   ```
   docker compose -p proba-kopii down -v
   ```

### Przywróć kopię

> **Przywracanie zastępuje wszystko, co jest teraz w aplikacji.** Dane dopisane po zrobieniu kopii przepadną. Jeśli aplikacja jeszcze działa, najpierw zrób kopię obecnych danych.

1. Zatrzymaj aplikację. Baza zostaje włączona.

   ```
   docker compose stop app
   ```

2. Wczytaj kopię.

   ```
   docker compose run --rm -T app openfiorino restore --yes < ../kopie/openfiorino-2026-12-26.dump
   ```

   Zły albo ucięty plik niczego nie zmieni. Możesz też wczytać kopię, którą program zrobił sam. Wpisz jej nazwę z listy `openfiorino backups`:

   ```
   docker compose run --rm app openfiorino restore NAZWA --yes
   ```

3. Uruchom aplikację. Wszyscy muszą zalogować się od nowa, a jednorazowe linki przestają działać.

   ```
   docker compose start app
   ```

4. Jeśli korzystasz z agenta AI, obejrzyj jego klucze dostępu w aplikacji. Odwołane po zrobieniu kopii znów działają, więc odwołaj je jeszcze raz.

### Przenieś dane na inny komputer

1. Zainstaluj aplikację na nowym komputerze, ale jej nie uruchamiaj. Przenieś `.env`. Jeśli zmienia się adres, pod którym otwierasz aplikację, popraw w nim `PUBLIC_URL`, bo od niego zaczynają się jednorazowe linki. [Klucze dostępu](https://open-fiorino.github.io/poradniki/logowanie.md) działają tylko pod starym adresem, więc kto ich używa, niech najpierw ustawi hasło.

2. Wczytaj kopię. Baza uruchomi się sama.

   ```
   docker compose run --rm -T app openfiorino restore --yes < ../kopie/openfiorino-2026-12-26.dump
   ```

3. Uruchom aplikację i sprawdź dane. Dopiero potem wyłącz starą.

   ```
   docker compose up -d
   ```

### Zaktualizuj aplikację

1. Zapisz, jaką masz wersję, i zrób kopię. To Twoja droga powrotna.

   ```
   git log -1 --format=%h > ../kopie/wersja.txt
   ```

   ```
   docker compose exec -T app openfiorino backup > ../kopie/przed-aktualizacja.dump
   ```

2. Pobierz nową wersję i uruchom ją. Baza dostosuje się sama przy starcie, a jeśli jej układ się zmienia, program najpierw zrobi własną kopię.

   ```
   git pull && docker compose up -d --build
   ```

3. Zaloguj się i sprawdź, czy konta i kwoty są takie jak przedtem.

Instalacja, która pobierała ceny z Yahoo Finance, zanim można było wybrać źródło, robi to dalej. Inne ustawisz w [konfiguracji](https://open-fiorino.github.io/poradniki/pierwsza-konfiguracja.md).

### Zaktualizuj gotowy obraz z numerem

Dotyczy instalacji [bez kodu na serwerze](https://open-fiorino.github.io/poradniki/instalacja.md). `docker compose exec app openfiorino version` mówi, co teraz działa.

1. Zrób kopię, tak jak wyżej.

2. Zbuduj i wczytaj nowy obraz, a w `compose.yml` zmień jego numer. Potem uruchom program. Jeden numer to zawsze ten sam kod, więc gdy `npm run image` odmawia, nowej wersji z własnym numerem jeszcze nie ma.

   ```
   docker compose up -d
   ```

3. Żeby wrócić, zatrzymaj program przez `docker compose stop app`, wpisz poprzedni numer, [przywróć kopię](#przywróć-kopię) i uruchom go znowu.

### Wróć, gdy aktualizacja się nie udała

1. Zatrzymaj aplikację i wróć do poprzedniej wersji programu.

   ```
   docker compose stop app
   ```

   ```
   git checkout $(cat ../kopie/wersja.txt) && docker compose build app
   ```

2. Wczytaj kopię sprzed aktualizacji. Dane dopisane po niej przepadną. Nie pomijaj tego kroku: starsza wersja nie uruchomi się na nowszej bazie.

   ```
   docker compose run --rm -T app openfiorino restore --yes < ../kopie/przed-aktualizacja.dump
   ```

   ```
   docker compose up -d
   ```

3. Gdy wyjdzie poprawiona wersja, wróć do zwykłych aktualizacji poleceniem `git switch main`, a potem zacznij aktualizację od początku.

## Po czym poznać, że działa

Po przywróceniu kopii polecenie wypisuje „Restored” i liczbę kont, a po zalogowaniu widzisz dane z dnia kopii. Spróbuj tego raz na osobnej kopii aplikacji, zanim będzie potrzebne.

## Gdy coś nie działa

- **„The app is running” albo „Something is connected to the database”** Aplikacja jeszcze działa. Zatrzymaj ją poleceniem `docker compose stop app` i powtórz przywracanie.
- **„The copy is from a newer version of the app”** Kopia pochodzi z nowszej wersji niż ta, która jest uruchomiona. Najpierw zaktualizuj aplikację.
- **„The copy was not restored. The database is as it was.”** Plik jest zły albo ucięty. Nic się nie zmieniło, więc spróbuj innej kopii.
- **„The database is from a newer version of the app” w `docker compose logs app`** Starsza wersja trafiła na nowszą bazę, więc program odmówił startu i niczego nie ruszył. Wróć do nowej wersji albo wczytaj kopię sprzed aktualizacji.
- **Po aktualizacji program nie startuje, a w `docker compose logs app` jest „the copy before the update failed”** Kopia się nie udała, najczęściej z braku miejsca, więc program niczego nie zmienił w bazie. Zwolnij miejsce i uruchom `docker compose up -d`.
- **Plik kopii ma 0 bajtów** Kopia się nie udała, zwykle dlatego, że baza nie działała. Uruchom aplikację przez `docker compose up -d` i zrób kopię jeszcze raz.
- **Masz starszą kopię `backup.sql`, zrobioną przez `pg_dump`** Pasuje tylko do pustej bazy. W nowej instalacji uruchom samą bazę przez `docker compose up -d --wait db`, wczytaj plik przez `docker compose exec -T db psql -U openfiorino openfiorino < backup.sql`, a potem uruchom resztę przez `docker compose up -d`.

## Instrukcja dla agenta

```text
Zadanie: Zrób kopię danych programu OpenFiorino, sprawdź, że da się ją wczytać, a potem go zaktualizuj.

Pełny poradnik: https://open-fiorino.github.io/poradniki/kopia-danych-i-aktualizacja.md

Pracuj po kolei i po każdym kroku sprawdź wynik. Gdy coś się nie zgadza, zatrzymaj się i zapytaj człowieka.

Zanim zaczniesz, sprawdź:
- Jesteś w folderze programu, tam gdzie leży `compose.yml`
- `docker compose ps` pokazuje healthy przy app i db
- `git status --short` nie pokazuje zmian, a obok folderu programu jest miejsce na kopię

Polecenia:
mkdir -p ../kopie
git log -1 --format=%h > ../kopie/wersja.txt
docker compose exec -T app openfiorino backups   # kopie, które program zrobił sam
docker compose exec -T app openfiorino backup > ../kopie/nowa.part && mv ../kopie/nowa.part ../kopie/przed-aktualizacja.dump
ls -l ../kopie/przed-aktualizacja.dump
# próba na osobnej bazie; -p proba-kopii jest w każdym poleceniu
docker compose -p proba-kopii run --rm -T app openfiorino restore --yes < ../kopie/przed-aktualizacja.dump
docker compose -p proba-kopii down -v
# aktualizacja
git pull && docker compose up -d --build
docker compose ps

Po czym poznać, że się udało:
- Kopia kończy się słowami „The copy is complete.”, a plik nie ma 0 bajtów
- Próba wypisuje „Restored” i taką samą liczbę kont jak `docker compose exec -T app openfiorino accounts`
- Po aktualizacji `docker compose ps` pokazuje healthy przy app i db

Zapytaj człowieka, zanim:
- zaczniesz aktualizację, gdy próba kopii się nie udała
- przywrócisz kopię do prawdziwej bazy, bo zastępuje wszystko, co w niej jest
- usuniesz stare kopie albo dopiszesz coś do harmonogramu

Granice:
- Nie uruchamiaj `down -v` bez `-p proba-kopii`, bo skasuje prawdziwą bazę i kopie, które program zrobił sam
- Nie wysyłaj kopii poza to urządzenie. Zawiera wszystkie finanse domu i nie jest zaszyfrowana
```
