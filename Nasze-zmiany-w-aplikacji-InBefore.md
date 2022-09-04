Nasz system oparty jest na przebudowanej, komercyjnej aplikacji [InBefore](https://codecanyon.net/item/inbefore-news-aggregator-search-engine-youtube-downloader/24809255). Zmian w stosunku do oryginału jest bardzo dużo, ale:

- **utrzymujemy pełną kompatybilność na poziomie schematu bazy danych** (dołożyliśmy tylko kilka indeksów)
- utrzymujemy identyczny schemat routingu do poszczególnych typów podstron
- utrzymujemy identyczną strukturę ścieżek do plików (obrazków, JS, CSS, elementów szablonu i tłumaczeń)
- nie robimy żadnych zmian w oryginalnych plikach JS i CSS
- oryginalne style CSS nadpisujemy własnymi, podpinanymi w osobnych plikach (szczegóły niżej)
- zmiany w kodzie szablonów (katalog `site/themes/default`) są na tyle niewielkie i punktowe (w większości po prostu podmiana funkcji `feat_img_url` na bardziej rozbudowany odpowiednik)

Ogólnie staramy się modyfikować tą aplikację w taki sposób, aby przede wszystkim minimalizować ilość zmienianych linii oryginalnego kodu, jednocześnie przenosząc niektóre funkcjonalności do własnego kodu.

Dzięki temu, jeśli chcesz zacząć eksperymenty z układem strony jeszcze przed nawiązaniem współpracy z nami, możesz zacząć od zakupu oryginalnej wersji [InBefore](https://codecanyon.net/item/inbefore-news-aggregator-search-engine-youtube-downloader/24809255), a potem na swój kod nanieść nasze zmiany, które otrzymasz w postaci tzw. diffa.

### import artykułów

1. Dodaliśmy nasz [analizator języka polskiego](Nasze-rozwiazanie) (w oryginale artykuły po prostu dziedziczą kategorię po kategorii strony źródłowej).

2. Przebudowaliśmy importer artykułów, dzięki czemu jesteśmy w stanie sprawdzać kolejki co 5 minut i indeksować w razie potrzeby nawet 200 nowych artykułów na minutę:

   - podział jednej kolejki na 11 osobnych, każda dla artykułów innego typu (np. 3 polityka, 4 technologia, 5 celebryci, 6 sport itd.)
   - osobna kolejka dla źródeł "problematycznych" (gdzie ktoś lub coś próbuje nas blokować lub robić throttling), oraz mechanizmy do łatwej identyfikacji takich problematycznych źródeł
   - użycie memcached i różne optymalizacje, aby odciążyć bazę danych
   - integracja z Google, Bingiem i Twitterem (powiadamianie o nowych artykułach), możliwość dopinania kolejnych klas integracyjnych
   - pełny monitoring wszystkich działań: drożności poszczególnych kolejek, drożności powiadomień itd. (z użyciem [Heartbeat](https://github.com/serverfarmer/heartbeat-server) i [Uptimerobot](https://uptimerobot.com/))

3. Mocno usprawniliśmy wyszukiwanie obrazków w treści importowanych feedów RSS. Dzięki temu ponad 3x więcej importowanych artykułów posiada obrazek.

### obsługa wielu niezależnych domen i stron

1. Dodaliśmy obsługę wielu różnych stron na różnych domenach:

   - każda strona ma własny plik konfiguracyjny, wg nazwy domeny
   - funkcja `get_option` najpierw czyta ustawienia z plików konfiguracyjnych, dopiero potem z bazy danych i innych mechanizmów InBefore
   - każda strona obsługuje tylko "swoje" kategorie, a do pozostałych kategorii funkcja `post_url` automatycznie tworzy linki do innych stron
   - każda strona ma swój logotyp, obrazek OpenGraph, favicon, oraz dedykowany plik ze stylami CSS

2. Dodaliśmy obsługę cross-linkowania pomiędzy stronami i kategoriami:

   - podstawą są klastry tematyczne kategorii (np. kategorie [Pozostały hardware](https://telefony.co.pl/), [Motoryzacja](https://moto.biz.pl/) i [Wyścigi](https://sport.media.pl/category/wyscigi) są w tym samym klastrze tematycznym)
   - [artykuły](https://telefony.co.pl/targi-ifa-2022-w-berlinie-bez-zaskoczen-ale-sporo-udanych-rozwiazan-relacja-z-targow-berlinskich-wsz-129090.html) zawierają dwie osobne sekcje linków: Powiązane (inne artykuły z tej samej kategorii) i Polecane (artykuły z innych stron w ramach klastra tematycznego)

3. Dodaliśmy obsługę strony-konsoli do łatwej moderacji treści:

   - widoczne są wszystkie kategorie
   - można ad hoc włączać i wyłączać widoczność artykułów z poszczególnych kategorii i źródeł

### funkcjonalność strony

1. Dodaliśmy tryb "restricted", czyli bardzo uproszczony tryb strony ([przykład](https://niezlyogien.pl/)) - strona taka ma:

   - trwale wyłączone oba sidebary
   - schowane nazwy kategorii (w założeniu większość takich stron pokazuje tylko jedną kategorię, mamy tylko 2 wyjątki)
   - slider ze zdjęciami poszerzony na całą szerokość strony

2. Dla pozostałych stron dodaliśmy możliwość selektywnego wyłączania poszczególnych widgetów na prawym sidebarze (wyłączany jest nie tylko widok widgetu, ale również zaciąganie danych do niego).

3. Możliwe jest również tworzenie nowych, własnych widgetów i osadzanie ich na prawym sidebarze.

4. Detekcja urządzeń mobilnych za pomocą [Mobile Detect](https://github.com/serbanghita/Mobile-Detect/), możliwość delikatnego fine-tuningu strony pod dany typ urządzeń:

   - strony typu "restricted" na przeglądarkach desktopowych mają pełniejsze i ładniejsze listy artykułów na stronie głównej (poniżej slidera)


### wyświetlane treści i jakość

1. Poszczególne artykuły są pokazywane na podstawie szeregu kryteriów jakościowych i kierunkowych:

   - dla każdego kryterium możliwa biała lub czarna lista
   - np. na stronie głównej pomijane są artykuły bez zdjęć, oraz artykuły ze źródeł, dla których zostały zidentyfikowane zabezpieczenia przez hotlinkowaniem zdjęć, lub inne problemy techniczne, przez które zdjęcia się nie wyświetlają
   - możliwe jest tworzenie list źródeł spełniających określone założenia (np. tylko strony prorosyjskie, albo strony z obrazkami bardzo niskiej jakości) i podpinanie ich jako czarne lub białe listy 

2. Cały kod do obsługi wyszukiwania artykułów z klasy `SiteController` został przeniesiony do dedykowanej klasy, która obsługuje wspomniane wyżej dodatkowe funkcjonalności. To jest przypuszczalnie największa z naszych zmian, z punktu widzenia ilości zmienionych linii kodu.

3. Napisany na nowo mechanizm przepisywania artykułów:

   - przepisywanie następuje już na etapie zwracania wyniku zapytania SQL, a więc działa też w trybach RSS, sitemap, wyszukiwarce i wszystkich innych
   - przepisywanie jest też robione na etapie powiadamiania o nowych artykułach, podczas ich importu
   - do poszczególnych stron możliwe jest podłączanie różnych słowników przekształceń, np. [tutaj](https://polityka.co.pl/) jest słownik podstawowy, a [tutaj](https://smerfy.eu/) smerfowy
   - same słowniki mają nadal identyczny format jak w InBefore, możesz więc użyć pliku `site/plugins/article-rewriter/dict/English.php` jako przykładu
