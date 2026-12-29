# Dostęp spoza domu: Tailscale Serve i Funnel

> Jak otwierać program z telefonu przez Tailscale. Prywatnie przez Serve (zalecane) albo publicznie przez Funnel.

Sprawdzone na wersji 0.1.0, 2026-12-26. Strona: https://open-fiorino.github.io/poradniki/dostep-z-telefonu

## W skrócie

Zainstaluj Tailscale na serwerze i telefonie, a na serwerze uruchom `tailscale serve --bg 4400`. Program zobaczą tylko Twoje urządzenia. Funnel też działa, ale wystawia stronę logowania całemu internetowi, więc zostaw go na wyjątkowe sytuacje.

## Czego potrzeba

- [Zainstalowany program](https://open-fiorino.github.io/poradniki/instalacja.md) na porcie 4400
- Konto Tailscale i [aplikacja Tailscale](https://tailscale.com/docs/install) w wersji 1.52 albo nowszej na serwerze i na telefonie
- [Dwuetapowe logowanie](https://open-fiorino.github.io/poradniki/pierwsza-konfiguracja.md) włączone na każdym koncie z hasłem

## Krok po kroku

### Serve czy Funnel

| Co porównujemy         | Serve (zalecane)                | Funnel                                       |
| ---------------------- | ------------------------------- | -------------------------------------------- |
| Kto otworzy stronę     | tylko urządzenia w Twojej sieci | **każdy w internecie**                       |
| Tailscale na telefonie | potrzebny                       | niepotrzebny                                 |
| Kiedy                  | na co dzień                     | gdy na urządzeniu nie da się go zainstalować |

> Poleceń Tailscale z tego poradnika nie uruchamialiśmy. Pochodzą z oficjalnej dokumentacji [Serve](https://tailscale.com/docs/reference/tailscale-cli/serve) i [Funnel](https://tailscale.com/docs/features/tailscale-funnel) z 25 grudnia 2026. Ustawienia programu, także klucze dostępu, sprawdziliśmy za lokalnym proxy z HTTPS.

### Przygotuj program

1. Sprawdź nazwę serwera w panelu Tailscale i w razie potrzeby ją zmień. **Po włączeniu HTTPS nazwa komputera i sieci trafia do [publicznego rejestru certyfikatów](https://tailscale.com/docs/how-to/set-up-https-certificates) i zostaje tam na zawsze.** Nie powinno w niej być nazwiska ani adresu.

2. Wpisz do pliku `.env` adres, pod którym będziesz otwierać program. Swój znajdziesz w panelu Tailscale.

   ```
   TRUST_PROXY=1
   PUBLIC_URL=https://serwer.twoja-siec.ts.net
   OPENFIORINO_BIND=127.0.0.1
   ```

3. Wczytaj zmiany. Dzięki ostatniej linii do programu wchodzi się tylko z tego komputera albo przez Tailscale.

   ```
   docker compose up -d
   ```

Pod takim adresem możesz też włączyć [klucze dostępu](https://open-fiorino.github.io/poradniki/logowanie.md). Są związane z nazwą serwera, więc najpierw ustal ją na stałe.

### Prywatnie: Tailscale Serve

1. Uruchom udostępnianie. Działa w tle, także po ponownym uruchomieniu serwera.

   ```
   tailscale serve --bg 4400
   ```

2. Sprawdź adres.

   ```
   tailscale serve status
   ```

3. Na telefonie włącz Tailscale i otwórz ten adres. W menu przeglądarki wybierz **Dodaj do ekranu głównego**.

4. Domownik też potrzebuje Tailscale. [Udostępnij mu](https://tailscale.com/docs/features/sharing) w panelu tylko ten jeden serwer. Loguje się potem na własne konto w programie.

5. Gdy udostępnianie przestanie być potrzebne, wyłącz je.

   ```
   tailscale serve --https=443 off
   ```

### Publicznie: Tailscale Funnel

> **Funnel wystawia stronę logowania do publicznego internetu.** Każdy może ją otworzyć i zgadywać hasła. Dokumentacja programu odradza taki dostęp do domowych finansów. Jeśli możesz, zostań przy Serve.

1. Najpierw zabezpiecz program. Każdy punkt jest potrzebny.

   - Dwuetapowe logowanie na **każdym** koncie, które ma hasło. Pokazują to kolumny `SIGN-IN` i `TWO-STEP`:

     ```
     docker compose exec app openfiorino accounts
     ```

   - Długie hasło, którego nie używasz nigdzie indziej.
   - Zamknięta rejestracja: w `.env` jest `SIGNUP=first` albo `SIGNUP=closed`, nigdy `open`.
   - Najnowsza wersja programu i świeża [kopia danych](https://open-fiorino.github.io/poradniki/kopia-danych-i-aktualizacja.md).

2. Włącz Funnel. Na tym samym porcie zastępuje Serve, bo jeden port jest albo prywatny, albo publiczny.

   ```
   tailscale funnel --bg 4400
   ```

3. Otwórz adres z urządzenia bez Tailscale. Przez pierwsze dni sprawdzaj, kto próbuje się logować.

   ```
   docker compose logs app | grep Access
   ```

4. Wyłącz Funnel od razu, gdy nie jest potrzebny. Bez tego działa dalej, także po ponownym uruchomieniu.

   ```
   tailscale funnel --https=443 off
   ```

5. Upewnij się, że nic nie jest publiczne. Potem możesz wrócić do Serve.

   ```
   tailscale funnel status
   ```

## Po czym poznać, że działa

Telefon z wyłączonym Wi-Fi otwiera adres `https://…ts.net` i pokazuje logowanie. Przy Serve po wyłączeniu Tailscale na telefonie ta sama strona już się nie otwiera.

## Gdy coś nie działa

- **Tailscale prosi o otwarcie linku** Przy pierwszym użyciu trzeba włączyć HTTPS albo Funnel w panelu. Otwórz link i potwierdź.
- **„Access denied” przy `tailscale serve`** W Linuksie dodaj na początku `sudo`.
- **Adres z Funnel się nie otwiera** Publiczny adres może pojawić się dopiero po 10 minutach. Funnel działa tylko na portach 443, 8443 i 10000.
- **Po kilku miesiącach telefon nie widzi serwera** Logowanie urządzenia w Tailscale domyślnie wygasa po 180 dniach. Dla serwera możesz to wyłączyć w panelu, w **Machines**, opcją **Disable Key Expiry**.
- **Po kilku złych hasłach nikt nie może się zalogować** Bez `TRUST_PROXY=1` wszystkie urządzenia wyglądają jak jedno, więc cudze pomyłki blokują też Ciebie. Dopisz to ustawienie do `.env` i uruchom `docker compose up -d`.

## Instrukcja dla agenta

```text
Zadanie: Udostępnij OpenFiorino urządzeniom człowieka przez Tailscale Serve. Funnel włącz tylko wtedy, gdy człowiek wyraźnie o niego poprosi.

Pełny poradnik: https://open-fiorino.github.io/poradniki/dostep-z-telefonu.md

Pracuj po kolei i po każdym kroku sprawdź wynik. Gdy coś się nie zgadza, zatrzymaj się i zapytaj człowieka.

Zanim zaczniesz, sprawdź:
- Jesteś w folderze programu, a `docker compose ps` pokazuje healthy przy app
- `tailscale version` pokazuje 1.52 albo nowszą, a `tailscale status` działa
- `tailscale serve status` jest pusty albo wiesz, co już tam działa
- Człowiek wie, że nazwa urządzenia i sieci trafi do publicznego rejestru certyfikatów

Polecenia:
# w .env, z prawdziwym adresem z `tailscale status --json` (pole Self.DNSName):
#   TRUST_PROXY=1
#   PUBLIC_URL=https://NAZWA.TWOJA-SIEC.ts.net
#   OPENFIORINO_BIND=127.0.0.1
docker compose up -d
tailscale serve --bg 4400
tailscale serve status
# wyłączenie:
#   tailscale serve --https=443 off
# TYLKO po wyraźnej zgodzie na dostęp z całego internetu:
#   docker compose exec -T app openfiorino accounts   # TWO-STEP ma być włączone u każdego, kto ma hasło
#   tailscale funnel --bg 4400
#   tailscale funnel status
#   wyłączenie: tailscale funnel --https=443 off

Po czym poznać, że się udało:
- `tailscale serve status` pokazuje adres https i proxy do http://127.0.0.1:4400
- curl -fsS https://NAZWA.TWOJA-SIEC.ts.net/api/health odpowiada {"ok":true} z drugiego urządzenia w tej sieci
- Bez zgody na Funnel `tailscale funnel status` nie pokazuje publicznego adresu

Zapytaj człowieka, zanim:
- włączysz HTTPS w panelu Tailscale, bo publikuje nazwę urządzenia
- włączysz Funnel. Powiedz wprost, że stronę logowania zobaczy każdy w internecie
- zmienisz istniejące ustawienia Serve lub Funnel na tym urządzeniu
- zmienisz `PUBLIC_URL`, gdy ktoś ma klucz dostępu (`passkey` w `openfiorino accounts`), bo stary klucz przestanie działać

Granice:
- Nie uruchamiaj `tailscale serve reset` ani `tailscale funnel reset`, bo kasują też cudze ustawienia
- Nie włączaj Funnel, gdy ktoś ma hasło bez dwuetapowego logowania albo w `.env` jest `SIGNUP=open`
- Nie otwieraj portów na routerze
```
