# Czego potrzeba, żeby uruchomić OpenFiorino

> Komputer albo serwer NAS z Dockerem i około 100 MB pamięci. Gotowy obraz niczego nie buduje.

Sprawdzone na wersji 0.2.0, 2026-12-30. Strona: https://open-fiorino.github.io/poradniki/wymagania

## W skrócie

Wystarczy komputer albo serwer NAS z Dockerem. Program z bazą zajmuje około 100 MB pamięci i około 1,5 GB dysku. Więcej potrzeba tylko wtedy, gdy budujesz go z kodu.

## Czego potrzeba

- Urządzenie, które jest włączone wtedy, gdy chcesz zajrzeć do finansów
- Docker z Docker Compose w wersji 2 albo nowszej
- Przeglądarka na komputerze lub telefonie. Aplikacji w sklepie nie ma i nie trzeba

## W liczbach i na co dzień

### Ile czego

| Co                 | Gotowy obraz                                                                                                          |
| ------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Pamięć na co dzień | około 60 MB program i 20-50 MB baza                                                                                   |
| Pobieranie         | około 210 MB: program 85 MB, baza 125 MB                                                                              |
| Dysk               | około 840 MB: program 390 MB, baza 450 MB, do tego Twoje dane. Przy aktualizacji mieszczą się obok siebie dwie wersje |
| Internet           | do pobrania, potem kursy walut i ceny akcji, jeśli wybierzesz źródło                                                  |
| Procesor           | x86-64 albo ARM64                                                                                                     |

Budowanie z kodu potrzebuje 2 GB wolnej pamięci i około 3 GB dysku. Wgranie bardzo dużego pliku zajmuje na kilka sekund do 512 MB pamięci więcej.

> Sprawdziliśmy to na Linuksie z procesorem x86-64. Na ARM64, macOS i Windows jeszcze nie.

### Jak się z tego korzysta

1. Raz [instalujesz program](https://open-fiorino.github.io/poradniki/instalacja.md) i zakładasz konto.

2. Otwierasz go w przeglądarce, jak zwykłą stronę. Na telefonie w domu i poza nim działa [przez Tailscale](https://open-fiorino.github.io/poradniki/dostep-z-telefonu.md).

3. Transakcje pobierają się codziennie z [połączonego banku](https://open-fiorino.github.io/poradniki/pierwsza-konfiguracja.md) (zalecane) albo wgrywasz wyciąg w **Imporcie**. Historię od maklera wgrywasz z pliku. Powtórzone operacje pomijamy.

4. Zaglądasz do [kopert](https://open-fiorino.github.io/poradniki/koperty.md), portfela albo kredytu. [Kopia danych](https://open-fiorino.github.io/poradniki/kopia-danych-i-aktualizacja.md) robi się sama codziennie, a drugą, na innym dysku, ustawiasz raz.

## Po czym poznać, że działa

Polecenie `docker compose version` wypisuje wersję 2 albo nowszą, a na dysku i w pamięci jest tyle miejsca, ile w tabeli.

## Gdy coś nie działa

- **Serwer NAS ma tylko 1 GB pamięci** Wystarczy na gotowy obraz. Budowanie z kodu przerwie się, więc wybierz [instalację z obrazu](https://open-fiorino.github.io/poradniki/instalacja.md).
- **Nie wiesz, czy NAS obsługuje Dockera** Poszukaj w jego sklepie z aplikacjami pakietu Docker albo Container Manager. Bez niego program się nie uruchomi.

## Instrukcja dla agenta

```text
Zadanie: Sprawdź, czy na tym komputerze da się uruchomić OpenFiorino, i powiedz, czego brakuje.

Pełny poradnik: https://open-fiorino.github.io/poradniki/wymagania.md

Pracuj po kolei i po każdym kroku sprawdź wynik. Gdy coś się nie zgadza, zatrzymaj się i zapytaj człowieka.

Zanim zaczniesz, sprawdź:
- Dostęp do terminala na urządzeniu, na którym ma działać program

Polecenia:
docker --version
docker compose version
docker info --format '{{.MemTotal}} bajtów pamięci, {{.Architecture}}'
df -h .

Po czym poznać, że się udało:
- Docker Compose jest w wersji 2 albo nowszej
- Architektura to x86_64 albo aarch64, bo dla takich jest gotowy obraz
- Na dysku są co najmniej 2 GB wolnego miejsca

Zapytaj człowieka, zanim:
- zainstalujesz albo zaktualizujesz Dockera
- usuniesz cokolwiek, żeby zwolnić miejsce

Granice:
- Nie uruchamiaj `docker system prune`, bo może skasować cudze dane
```
