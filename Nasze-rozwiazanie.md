**Zacznijmy od podsumowania naszej usługi w kilku prostych punktach:**

1. Indeksujemy artykuły z setek stron z Internetu. Skupiamy się tylko na języku polskim.
2. Dokładnie analizujemy te artykuły i opisujemy je różnymi parametrami (np. treści polityczne, orientacja skrajnie prawicowa).
3. **Tworzymy dla naszych klientów dedykowane serwisy informacyjne o pożądanym profilu treści. Naszą wartością dodaną jest możliwość bardzo precyzyjnego dostrojenia profilu artykułów do potrzeb klienta**, np. tylko artykuły ze zdjęciem dobrej jakości i długą, merytoryczną treścią, przedstawiające określone poglądy polityczne.
4. Dostarczamy też klientom narzędzia do automatycznej transformacji oryginalnych artykułów tak, aby treści w ich serwisach informacyjnych były zawsze unikalne.

Zobacz [artykuł demonstracyjny](https://smerfy.eu/gargamel-uwaza-ze-nie-stac-nas-na-nowy-rodzaj-emerytur-w-niemczech-pobieraja-je-od-10-lat-129181.html). Ze względów prawnych, na naszych stronach demonstracyjnych:

- prezentujemy tylko treści udostępniane przez RSS (w docelowym serwisie newsowym możemy prezentować zawsze pełną wersję artykułu)
- nie ukrywamy źródła oryginalnego artykułu, ani nie usuwamy z jego treści wzmianek o tym źródle (docelowo teksty mogą być przepisywane tak, aby wyglądały na całkowicie oryginalne)


## Jak to działa?

### 1. gromadzenie danych

Sercem naszego systemu jest analizator treści w języku polskim, potrafiący do pewnego stopnia "zrozumieć", czego dotyczy tekst:

- jakiej [dziedziny życia](Lista-dziedzin) (np. polityka, sport, zdrowie, bezpieczeństwo IT, Islam, gry komputerowe itd.)
- jakiego kierunku (np. w przypadku wojny, sympatii w kierunku Rosji czy Ukrainy)
- kogo lub czego konkretnie (np. konkretnych polityków, konkretnych technologii wojskowych, konkretnego filmu o Jamesie Bondzie itd.)

Pobierane z różnych stron treści są więc kategoryzowane w taki sposób, aby można było na późniejszym etapie wykorzystać **dokładnie te teksty, które już na wstępie zawierają określony punkt widzenia**.

### 2. docelowa usługa

Na Twojej domenie, na unikalnym adresie IP, wystawiamy do Internetu serwis informacyjny z odpowiednio wyselekcjonowanymi treściami. Zobacz kilka stron demonstracyjnych:

- o [wypadkach](https://wypadki.auto.pl/) (głównie samochodowych, ale nie tylko)
- o [pożarach](https://niezlyogien.pl/) i innych nieszczęściach
- o polityce: [standardowo](https://polityka.co.pl/) i [językiem Smerfów](https://smerfy.eu/)
- o [spektrum autyzmu](https://autyzmforum.pl/), Zespole Aspergera, depresji i psychologicznych zaburzeniach odżywiania
- o [wojnie](https://ukraina.co.pl/) Rosji z Ukrainą
- o [bezpieczeństwie IT](https://spolecznosc.payload.pl/)

Twój serwis informacyjny może być zbudowany na bazie:

1. Naszego domyślnego szablonu, który umożliwia bardzo daleko idącą customizację wyglądu (przyjrzyj się różnicom pomiędzy poszczególnym stronom demonstracyjnym).

2. Dowolnego innego [szablonu html](https://themeforest.net/category/site-templates/entertainment) (dostosowanie go jest dodatkowo płatne).

3. Zewnętrznego Wordpressa, Joomli lub dowolnego innego silnika, odpowiedzialnego za budowanie stałych elementów strony, do którego dołączymy kod pobierający odpowiednie dane i przygotowujący je do wyświetlenia w Twoim serwisie.

### 3. budowanie wiarygodności

Tak uruchomiony serwis, jak każdy inny, wymaga zbudowania wiarygodności, zanim będzie w stanie odgrywać znaczącą rolę. Wspieramy to na kilka sposobów:

1. Dostarczamy Ci algorytmy i słowniki pozwalające na automatyczne:

   - przepisywanie treści, np. określonych [nazw własnych na inne](Wyzwania-przy-analizie-tekstu-w-jezyku-polskim)
   - usuwanie wstawek reklamowych i analitycznych
   - usuwanie linków do innych artykułów na źródłowej stronie (albo zastępowanie ich linkami do Twojego serwisu, jeśli linkowane artykuły też już zostały zindeksowane)
   - usuwanie całych bloków niepotrzebnej lub niepożądanej treści (np. związanych z oceną artykułu na źródłowej stronie)
   - wstawianie linków do zdefiniowanych fraz lub słów kluczowych
   - inne przekształcenia wg potrzeb

2. Mamy zbudowane mechanizmy integracyjne z różnymi usługami, w tym:

   - szybką notyfikację wyszukiwarek Google i Bing o świeżo zindeksowanych artykułach (znamy wiele przypadków, gdzie nasza wersja artykułu została zindeksowana szybciej od oryginału)
   - integrację z Twitterem (podsumowania artykułów mogą być w pełni automatycznie publikowane jako tweety, opcjonalnie z nałożeniem dodatkowych kryteriów filtrowania i z podziałem na wiele różnych kont na Twitterze)

3. Mamy kontrakty na usługi SEO i SEM w atrakcyjnych cenach - możemy uruchomić takie działania również dla Twojego serwisu.


## Architektura techniczna

### warstwa aplikacji

Nasz system oparty jest na przebudowanej, komercyjnej aplikacji [InBefore](https://codecanyon.net/item/inbefore-news-aggregator-search-engine-youtube-downloader/24809255). Zmian w stosunku do oryginału jest bardzo dużo, ale:

- utrzymujemy pełną kompatybilność na poziomie schematu bazy danych
- utrzymujemy identyczną strukturę ścieżek do plików (obrazków, JS, CSS, elementów szablonu i tłumaczeń)
- zmiany w kodzie szablonów są na tyle niewielkie i punktowe (w większości po prostu podmiana funkcji `feat_img_url` na bardziej rozbudowany odpowiednik)

Dzięki temu, jeśli chcesz zacząć eksperymenty z układem strony jeszcze przed nawiązaniem współpracy z nami, możesz zacząć od wersji oryginalnej InBefore, a potem na swój kod nanieść nasze zmiany, które otrzymasz w postaci tzw. diffa.

#### co zmieniliśmy w InBefore

1. Dodaliśmy nasz analizator treści (w oryginale artykuły po prostu dziedziczą kategorię po kategorii strony źródłowej).

2. Przebudowaliśmy importer artykułów, dzięki czemu jesteśmy w stanie sprawdzać kolejki co 5 minut i indeksować w razie potrzeby nawet 200 nowych artykułów na minutę:

   - podział jednej kolejki na 11 osobnych, każda dla artykułów innego typu (np. 3 polityka, 4 technologia, 5 celebryci, 6 sport itd.)
   - osobna kolejka dla źródeł "problematycznych" (gdzie ktoś lub coś próbuje nas blokować lub robić throttling), oraz mechanizmy do łatwej identyfikacji takich problematycznych źródeł
   - użycie memcached i różne optymalizacje, aby odciążyć bazę danych
   - integracja z Google, Bingiem i Twitterem (powiadamianie o nowych artykułach), możliwość dopinania kolejnych klas integracyjnych
   - pełny monitoring wszystkich działań: drożności poszczególnych kolejek, drożności powiadomień itd. (z użyciem [Heartbeat](https://github.com/serverfarmer/heartbeat-server) i [Uptimerobot](https://uptimerobot.com/))

3. Mocno usprawniliśmy wyszukiwanie obrazków w treści importowanych feedów RSS. Dzięki temu ponad 3x więcej importowanych artykułów posiada obrazek.

4. Dodaliśmy obsługę wielu różnych stron na różnych domenach:

   - każda strona ma własny plik konfiguracyjny, wg nazwy domeny
   - funkcja `get_option` najpierw czyta ustawienia z plików konfiguracyjnych, dopiero potem z bazy danych i innych mechanizmów InBefore
   - każda strona obsługuje tylko "swoje" kategorie, a do pozostałych kategorii funkcja `post_url` automatycznie tworzy linki do innych stron
   - każda strona ma swój logotyp, obrazek OpenGraph, favicon, oraz dedykowany plik ze stylami CSS

5. Dodaliśmy obsługę cross-linkowania pomiędzy stronami i kategoriami:

   - podstawą są klastry tematyczne kategorii (np. kategorie [Pozostały hardware](https://telefony.co.pl/), [Motoryzacja](https://moto.biz.pl/) i [Wyścigi](https://sport.media.pl/category/wyscigi) są w tym samym klastrze)
   - [artykuły](https://telefony.co.pl/targi-ifa-2022-w-berlinie-bez-zaskoczen-ale-sporo-udanych-rozwiazan-relacja-z-targow-berlinskich-wsz-129090.html) zawierają dwie osobne sekcje linków: Powiązane (inne artykuły z tej samej kategorii) i Polecane (artykuły z innych stron w ramach klastra tematycznego)

6. Dodaliśmy tryb "restricted", czyli bardzo uproszczony tryb strony ([przykład](https://niezlyogien.pl/)) - strona taka ma:

   - trwale wyłączone oba sidebary
   - schowane nazwy kategorii (w założeniu większość takich stron pokazuje tylko jedną kategorię, mamy tylko 2 wyjątki)
   - slider ze zdjęciami poszerzony na całą szerokość strony

7. Dla pozostałych stron dodaliśmy możliwość wyłączania widgetów na prawym sidebarze (wyłączany jest nie tylko widok widgetu, ale również wyciąganie danych do niego).

8. Poszczególne artykuły są pokazywane na podstawie szeregu kryteriów jakościowych i kierunkowych:

   - dla każdego kryterium możliwa biała lub czarna lista
   - np. na stronie głównej pomijane są artykuły bez zdjęć, oraz źródła, dla których zostały zidentyfikowane zabezpieczenia przez hotlinkowaniem zdjęć, lub inne problemy techniczne
   - możliwe jest tworzenie list źródeł spełniających określone założenia (np. tylko strony prorosyjskie, albo strony z obrazkami bardzo niskiej jakości) i podpinanie ich jako czarne lub białe listy 

9. Cały kod do obsługi wyszukiwania artykułów z klasy `SiteController` został przeniesiony do dedykowanej klasy, która obsługuje wspomniane wyżej dodatkowe funkcjonalności. To jest przypuszczalnie największa z naszych zmian, z punktu widzenia ilości zmienionych linii kodu.

10. Napisany na nowo mechanizm przepisywania artykułów:

   - przepisywanie następuje już na etapie zwracania wyniku zapytania SQL, a więc działa też w trybach RSS, sitemap, wyszukiwarce i wszystkich innych
   - przepisywanie jest też robione na etapie powiadamiania o nowych artykułach, podczas ich importu
   - do poszczególnych stron możliwe jest podłączanie różnych słowników przekształceń, np. [tutaj](https://polityka.co.pl/) jest słownik podstawowy, a [tutaj](https://smerfy.eu/) smerfowy
   - same słowniki mają nadal identyczny format jak w InBefore, możesz więc użyć pliku `site/plugins/article-rewriter/dict/English.php` jako przykładu

11. Dodaliśmy obsługę strony-konsoli do łatwej moderacji treści:

   - widoczne są wszystkie kategorie
   - można ad hoc włączać i wyłączać widoczność artykułów z poszczególnych kategorii i źródeł


### warstwa systemowa





![Architektura tresci.net](https://spolecznosc.payload.pl/site/uploads/2022/Sep/04/tresci-architektura.drawio.png "Architektura tresci.net")



kolejny opis
