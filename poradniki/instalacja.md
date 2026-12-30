# Jak zainstalować OpenFiorino

> Instalacja z Dockerem na komputerze albo serwerze NAS, od pustego folderu do pierwszego konta.

Sprawdzone na wersji 0.2.0, 2026-12-30. Strona: https://open-fiorino.github.io/poradniki/instalacja

## W skrócie

Pobierz jeden mały plik, ustaw hasło bazy i uruchom wszystko poleceniem `docker compose up -d`. Docker sam pobierze gotowy program. Potem otwórz `http://localhost:4400` i załóż pierwsze konto.

## Czego potrzeba

- Docker z Docker Compose 2. Szczegóły w [wymaganiach](https://open-fiorino.github.io/poradniki/wymagania.md)
- Terminal. W Windows terminal WSL

## Krok po kroku

### Zainstaluj z gotowego obrazu

1. Utwórz folder na program i wejdź do niego. Wszystkie następne polecenia uruchamiasz w nim.

   ```
   mkdir openfiorino && cd openfiorino
   ```

2. Pobierz plik `compose.yml` najnowszej wersji. Mówi Dockerowi, co pobrać i jak to uruchomić.

   ```
   curl -fsSLO https://github.com/the-attic-lab/open-fiorino/releases/latest/download/compose.yml
   ```

3. Utwórz plik `.env` z własnym hasłem bazy. Zrób to raz, przed pierwszym uruchomieniem, bo później baza pamięta to, z którym powstała.

   ```
   echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" > .env
   ```

4. Uruchom. Za pierwszym razem Docker pobiera program i bazę, razem około 210 MB.

   ```
   docker compose up -d
   ```

5. Sprawdź, czy działa. Po chwili przy `app` i `db` pojawi się słowo `healthy`.

   ```
   docker compose ps
   ```

6. Otwórz `http://localhost:4400` na tym samym komputerze i kliknij **Załóż konto**. Hasło musi mieć co najmniej 12 znaków.

7. Przejdź do [pierwszej konfiguracji](https://open-fiorino.github.io/poradniki/pierwsza-konfiguracja.md). Gdy wyjdzie nowa wersja, skorzystaj z [aktualizacji krok po kroku](https://open-fiorino.github.io/poradniki/kopia-danych-i-aktualizacja.md).

Program nie aktualizuje się sam. Żeby zostać przy jednej wersji także podczas aktualizacji, dopisz do `.env` linię z jej numerem, na przykład `OPENFIORINO_VERSION=0.2.0`.

### NAS bez terminala

1. W aplikacji NAS-a do Dockera, na przykład Container Manager albo Portainer, utwórz projekt o nazwie `openfiorino`.

2. Wklej do niego zawartość pliku [compose.yml](https://github.com/the-attic-lab/open-fiorino/releases/latest/download/compose.yml).

3. Dodaj zmienną `POSTGRES_PASSWORD` z długim hasłem z liter i cyfr. Dodaj też dwie zmienne z następnej części, bo program otworzysz z innych urządzeń. Jeśli nie ma miejsca na zmienne, wpisz je do pliku `.env` obok `compose.yml`.

4. Uruchom projekt i otwórz adres NAS-a z `:4400` na końcu.

> Tej drogi nie sprawdziliśmy jeszcze na NAS-ie. Ustawienia są te same co w terminalu.

### Otwórz go w sieci domowej

Domyślnie program odpowiada tylko na komputerze, na którym działa.

1. Dopisz do pliku `.env` dwie linie. W drugiej wpisz adres swojego serwera.

   ```
   OPENFIORINO_BIND=0.0.0.0
   PUBLIC_URL=http://nas.local:4400
   ```

2. Wczytaj zmianę i otwórz ten adres na innym urządzeniu.

   ```
   docker compose up -d
   ```

> **To połączenie nie jest szyfrowane.** Rób tak tylko w domowej sieci, której ufasz. Nie przekierowuj tego portu na routerze. Do telefonu i dostępu spoza domu lepszy jest [Tailscale](https://open-fiorino.github.io/poradniki/dostep-z-telefonu.md), a wtedy tę zmianę możesz pominąć.

### Druga droga: zbuduj z kodu

Potrzebny jest git, 2 GB wolnej pamięci i około 3 GB miejsca na dysku. Wybierz ją, gdy chcesz coś zmienić w kodzie.

1. Pobierz kod i wejdź do jego folderu.

   ```
   git clone https://github.com/the-attic-lab/open-fiorino openfiorino && cd openfiorino
   ```

2. Ustaw własne hasło bazy.

   ```
   echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" > .env
   ```

3. Uruchom. Program buduje się na Twoim komputerze, co może potrwać kilka minut.

   ```
   docker compose up -d
   ```

Na gotowy obraz możesz [przejść później](/poradniki/kopia-danych-i-aktualizacja#przejdź-z-kodu-na-gotowy-obraz), z tymi samymi danymi.

### Zatrzymaj albo usuń

| Co chcesz zrobić              | Polecenie                | Dane        |
| ----------------------------- | ------------------------ | ----------- |
| Zatrzymać na chwilę           | `docker compose stop`    | zostają     |
| Uruchomić znowu               | `docker compose start`   | zostają     |
| Usunąć program, zachować bazę | `docker compose down`    | zostają     |
| Usunąć wszystko               | `docker compose down -v` | **znikają** |

Ostatnie kasuje też kopie, które program robi sam. Najpierw zapisz poza nim [kopię danych](https://open-fiorino.github.io/poradniki/kopia-danych-i-aktualizacja.md).

## Po czym poznać, że działa

`docker compose ps` pokazuje przy `app` i `db` słowo `healthy`, a pod `http://localhost:4400` widać stronę z przyciskiem „Załóż konto”.

## Gdy coś nie działa

- **„port is already allocated”** Port 4400 jest zajęty. Wpisz inny w pliku `.env`, na przykład `OPENFIORINO_PORT=4480`, i uruchom ponownie `docker compose up -d`.
- **„not found” albo „manifest unknown” przy pobieraniu** Nie ma wersji o takim numerze. Porównaj `OPENFIORINO_VERSION` w pliku `.env` z [listą wydań](https://github.com/the-attic-lab/open-fiorino/releases).
- **„no matching manifest”** Komputer ma inny procesor niż x86-64 albo ARM64. Gotowego obrazu dla niego nie ma.
- **Budowanie z kodu kończy się słowem „Killed”** Zabrakło pamięci. Zwolnij około 2 GB albo użyj gotowego obrazu, który niczego nie buduje.
- **„password authentication failed for user” w `docker compose logs app`** Hasło bazy zmieniło się po pierwszym uruchomieniu, a baza pamięta stare. Przywróć poprzednie `POSTGRES_PASSWORD` w `.env`.
- **„permission denied” przy poleceniach Dockera** Twoje konto w systemie nie ma dostępu do Dockera. Użyj `sudo` albo dodaj konto do grupy `docker`.
- **„Zakładanie nowych kont jest wyłączone na tym serwerze”** Tak ma być. Pierwsze konto zamyka rejestrację, a następne osoby zapraszasz linkiem w ekranie Domownicy.

## Instrukcja dla agenta

```text
Zadanie: Zainstaluj OpenFiorino z gotowego obrazu w nowym folderze i doprowadź do działającej strony logowania.

Pełny poradnik: https://open-fiorino.github.io/poradniki/instalacja.md

Pracuj po kolei i po każdym kroku sprawdź wynik. Gdy coś się nie zgadza, zatrzymaj się i zapytaj człowieka.

Zanim zaczniesz, sprawdź:
- `docker compose version` działa i pokazuje wersję 2 albo nowszą
- `docker volume ls | grep openfiorino` niczego nie pokazuje. Jeśli pokazuje, program już tu jest: zaktualizuj go, bo nowe hasło nie pasowałoby do jego bazy
- Port 4400 jest wolny, a folder `openfiorino` jeszcze nie istnieje

Polecenia:
mkdir openfiorino && cd openfiorino
curl -fsSLO https://github.com/the-attic-lab/open-fiorino/releases/latest/download/compose.yml
echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" > .env
chmod 600 .env
docker compose up -d
docker compose ps
curl -fsS http://127.0.0.1:4400/api/health

Po czym poznać, że się udało:
- Ostatnie polecenie odpowiada {"ok":true}. Start trwa do pół minuty, więc w razie błędu spróbuj ponownie
- `docker compose ps` pokazuje healthy przy app i db

Zapytaj człowieka, zanim:
- zbudujesz program z kodu zamiast użyć gotowego obrazu
- użyjesz innego portu niż 4400 albo innego folderu
- otworzysz program na sieć domową (`OPENFIORINO_BIND=0.0.0.0`)
- użyjesz `sudo` albo zmienisz uprawnienia do Dockera

Granice:
- Nie zakładaj konta za człowieka i nie pytaj o jego hasło. Podaj mu tylko adres strony
- Nie uruchamiaj `docker compose down -v`, bo kasuje bazę i jej kopie
- Nie wypisuj zawartości pliku `.env` w rozmowie
```
