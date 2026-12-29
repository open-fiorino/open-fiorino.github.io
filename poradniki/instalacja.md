# Jak zainstalować OpenFiorino

> Instalacja z Dockerem na komputerze albo serwerze NAS, od pustego folderu do pierwszego konta.

Sprawdzone na wersji 0.1.0, 2026-12-28. Strona: https://open-fiorino.github.io/poradniki/instalacja

## W skrócie

Pobierasz program, ustawiasz własne hasło bazy i uruchamiasz wszystko poleceniem `docker compose up -d`. Potem otwierasz `http://localhost:4400` i zakładasz pierwsze konto.

## Czego potrzeba

- Docker z Docker Compose i 2 GB wolnej pamięci na czas budowania. Szczegóły w [wymaganiach](https://open-fiorino.github.io/poradniki/wymagania.md)
- Git i terminal. W Windows terminal WSL

## Krok po kroku

### Pobierz i uruchom

1. Pobierz program i wejdź do jego folderu. Wszystkie następne polecenia uruchamiasz w nim.

   ```
   git clone https://github.com/the-attic-lab/open-fiorino openfiorino && cd openfiorino
   ```

2. Ustaw własne hasło bazy. Zrób to przed pierwszym uruchomieniem, bo później baza pamięta to, z którym powstała.

   ```
   grep -v '^POSTGRES_PASSWORD=' .env.example > .env && echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" >> .env
   ```

3. Uruchom. Za pierwszym razem program się buduje, co może potrwać kilka minut.

   ```
   docker compose up -d
   ```

4. Otwórz `http://localhost:4400` na tym samym komputerze i kliknij **Załóż konto**. Hasło musi mieć co najmniej 12 znaków.

5. Przejdź do [pierwszej konfiguracji](https://open-fiorino.github.io/poradniki/pierwsza-konfiguracja.md).

### Otwórz go w sieci domowej

Domyślnie program odpowiada tylko na komputerze, na którym działa.

1. Zmień w pliku `.env` dwie linie. W drugiej wpisz adres swojego serwera.

   ```
   OPENFIORINO_BIND=0.0.0.0
   PUBLIC_URL=http://nas.local:4400
   ```

2. Wczytaj zmianę i otwórz ten adres na innym urządzeniu.

   ```
   docker compose up -d
   ```

> **To połączenie nie jest szyfrowane.** Rób tak tylko w domowej sieci, której ufasz. Nie przekierowuj tego portu na routerze. Do telefonu i dostępu spoza domu lepszy jest [Tailscale](https://open-fiorino.github.io/poradniki/dostep-z-telefonu.md), a wtedy tę zmianę możesz pominąć.

### Gdy NAS ma za mało pamięci

Zbuduj obraz z numerem wersji na mocniejszym komputerze i przenieś go. Serwer NAS nie potrzebuje wtedy ani kodu, ani 2 GB pamięci. Gotowego obrazu do pobrania jeszcze nie ma.

1. Na komputerze z takim samym rodzajem procesora i z Node 24 pobierz program i zbuduj obraz. Polecenie wypisze jego nazwę z numerem.

   ```
   npm run image && docker save openfiorino:0.1.0 -o openfiorino.tar
   ```

2. Przenieś `openfiorino.tar` do pustego folderu na serwerze NAS i wczytaj go.

   ```
   docker load -i openfiorino.tar
   ```

3. W tym folderze zapisz plik `compose.yml`.

   ```
   name: openfiorino
   services:
     app:
       image: openfiorino:0.1.0
       restart: unless-stopped
       depends_on:
         db:
           condition: service_healthy
       env_file: .env
       environment:
         DATABASE_URL: postgres://openfiorino:${POSTGRES_PASSWORD}@db:5432/openfiorino
       ports: ['127.0.0.1:4400:4400']
       read_only: true
       cap_drop: [ALL]
       security_opt: ['no-new-privileges:true']
       mem_limit: 800m
       volumes: ['backups:/backups']
     db:
       image: postgres:18-alpine
       restart: unless-stopped
       environment:
         POSTGRES_USER: openfiorino
         POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
         POSTGRES_DB: openfiorino
       volumes: ['db:/var/lib/postgresql']
       healthcheck:
         test: ['CMD', 'pg_isready', '-U', 'openfiorino', '-h', '127.0.0.1']
         interval: 5s
         retries: 30
   volumes:
     db:
     backups:
   ```

4. Obok utwórz plik `.env` i uruchom program.

   ```
   echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" > .env && docker compose up -d
   ```

Tu port i dostęp z sieci domowej zmienia się w linii `ports`, a nie przez `OPENFIORINO_PORT` i `OPENFIORINO_BIND`.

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
- **Budowanie kończy się słowem „Killed”** Zabrakło pamięci. Zwolnij około 2 GB albo zbuduj program na innym komputerze, jak w części „Gdy NAS ma za mało pamięci”.
- **„password authentication failed for user” w `docker compose logs app`** Hasło bazy zmieniło się po pierwszym uruchomieniu, a baza pamięta stare. Przywróć poprzednie `POSTGRES_PASSWORD` w `.env`.
- **„permission denied” przy poleceniach Dockera** Twoje konto w systemie nie ma dostępu do Dockera. Użyj `sudo` albo dodaj konto do grupy `docker`.
- **„Zakładanie nowych kont jest wyłączone na tym serwerze”** Tak ma być. Pierwsze konto zamyka rejestrację, a następne osoby zapraszasz linkiem w ekranie Domownicy.

## Instrukcja dla agenta

```text
Zadanie: Zainstaluj OpenFiorino w nowym folderze i doprowadź do działającej strony logowania.

Pełny poradnik: https://open-fiorino.github.io/poradniki/instalacja.md

Pracuj po kolei i po każdym kroku sprawdź wynik. Gdy coś się nie zgadza, zatrzymaj się i zapytaj człowieka.

Zanim zaczniesz, sprawdź:
- `docker compose version` działa i pokazuje wersję 2 albo nowszą
- Docker ma co najmniej 2 GB wolnej pamięci na budowanie
- Port 4400 jest wolny, a folder `openfiorino` jeszcze nie istnieje

Polecenia:
git clone https://github.com/the-attic-lab/open-fiorino openfiorino
cd openfiorino
grep -v '^POSTGRES_PASSWORD=' .env.example > .env
echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" >> .env
chmod 600 .env
docker compose up -d
docker compose ps
curl -fsS http://127.0.0.1:4400/api/health

Po czym poznać, że się udało:
- Ostatnie polecenie odpowiada {"ok":true}. Start trwa do pół minuty, więc w razie błędu spróbuj ponownie
- `docker compose ps` pokazuje healthy przy app i db

Zapytaj człowieka, zanim:
- użyjesz innego portu niż 4400 albo innego folderu
- otworzysz program na sieć domową (`OPENFIORINO_BIND=0.0.0.0`)
- użyjesz `sudo` albo zmienisz uprawnienia do Dockera

Granice:
- Nie zakładaj konta za człowieka i nie pytaj o jego hasło. Podaj mu tylko adres strony
- Nie uruchamiaj `docker compose down -v`, bo kasuje bazę i jej kopie
- Nie wypisuj zawartości pliku `.env` w rozmowie
```
