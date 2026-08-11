# aiduetoferty

Prywatne narzędzie jednego gospodarstwa domowego do przeglądania ofert w serwisie Allegro przez oficjalne Allegro REST API.

To repozytorium istnieje po to, żeby pod adresem podanym w nagłówku `User-Agent` dało się sprawdzić, czym jest aplikacja o tej nazwie i po co wysyła zapytania.

## Do czego służy

Pomaga wybrać sprzęt i materiały kupowane na własne potrzeby domowe: porównać ceny tego samego produktu u różnych sprzedawców, sprawdzić dostępność, odszukać ofertę po kodzie katalogowym producenta. Zamiast przeglądać kilkanaście kart w przeglądarce, pytanie zadaje się raz.

Typowy przykład użycia: ustalenie, czy dany zestaw narzędzi sprzedawany pod kilkoma podobnymi nazwami to na pewno ten model, który ma właściwy skład.

## Czego nie robi

- **Nie kupuje i nie licytuje.** Aplikacja nie ma uprawnień zapisu.
- **Nie zmienia niczego na koncie.** Wszystkie żądane uprawnienia są wyłącznie odczytowe.
- **Nie wystawia ofert.** To nie jest narzędzie sprzedawcy.
- **Nie pobiera stron serwisu.** Korzysta wyłącznie z oficjalnego API.
- **Nie działa komercyjnie.** Nie świadczy usług osobom trzecim, nie ma użytkowników poza właścicielem konta.

## Jak korzysta z API

- Autoryzacja przez OAuth 2.0: przepływ client credentials do danych publicznych oraz Device Flow do danych własnego konta.
- Uprawnienia ograniczone do odczytu.
- Każde zapytanie wysyła nagłówek `User-Agent` wygenerowany w portalu dla deweloperów Allegro.
- Ruch jest rzędu pojedynczych zapytań na potrzebę, nie ciągłego odpytywania. Aplikacja nie prowadzi masowego pobierania katalogu ani monitoringu cen w pętli.

## Skala

Jedno konto, jedno gospodarstwo domowe, użycie okazjonalne przy zakupach domowych.

## Kontakt

Sprawy dotyczące działania aplikacji najlepiej zgłaszać przez zakładkę Issues w tym repozytorium. Odpowiadam na nie osobiście.

## Uwagi prawne

Projekt nie jest powiązany z Allegro.pl sp. z o.o. ani przez nią wspierany. Nazwa Allegro należy do jej właściciela i użyto jej wyłącznie opisowo.
