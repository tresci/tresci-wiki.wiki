**Zacznijmy od podsumowania naszej usługi w kilku prostych punktach:**

1. Indeksujemy artykuły z setek stron z Internetu. Skupiamy się tylko na języku polskim.
2. Dokładnie analizujemy te artykuły i opisujemy je różnymi parametrami (np. treści polityczne, orientacja skrajnie prawicowa).
3. **Tworzymy dla naszych klientów dedykowane serwisy informacyjne o pożądanym profilu treści. Naszą wartością dodaną jest możliwość bardzo precyzyjnego dostrojenia profilu artykułów do potrzeb klienta**, np. tylko artykuły ze zdjęciem dobrej jakości i długą, merytoryczną treścią, przedstawiające określone poglądy polityczne.
4. Dostarczamy też klientom narzędzia do automatycznej transformacji oryginalnych artykułów tak, aby treści w ich serwisach informacyjnych były zawsze unikalne.

Zobacz [artykuł demonstracyjny](https://smerfy.eu/gargamel-uwaza-ze-nie-stac-nas-na-nowy-rodzaj-emerytur-w-niemczech-pobieraja-je-od-10-lat-129181.html). Ze względów prawnych, na naszych stronach demonstracyjnych:

- prezentujemy tylko treści udostępniane przez RSS (w docelowym serwisie newsowym możemy prezentować zawsze pełną wersję artykułu)
- nie ukrywamy źródła oryginalnego artykułu, ani nie usuwamy z jego treści wzmianek o tym źródle (docelowo teksty mogą być przepisywane tak, aby wyglądały na całkowicie oryginalne)


## Jak to działa?

### gromadzenie danych

Sercem naszego systemu jest analizator treści w języku polskim, potrafiący do pewnego stopnia "zrozumieć", czego dotyczy tekst:

- jakiej [dziedziny życia](Lista-dziedzin) (np. polityka, sport, zdrowie, bezpieczeństwo IT, Islam, gry komputerowe itd.)
- jakiego kierunku (np. w przypadku wojny, sympatii w kierunku Rosji czy Ukrainy)
- kogo lub czego konkretnie (np. konkretnych polityków, konkretnych technologii wojskowych, konkretnego filmu o Jamesie Bondzie itd.)

Pobierane z różnych stron treści są więc kategoryzowane w taki sposób, aby można było na późniejszym etapie wykorzystać **dokładnie te teksty, które już na wstępie zawierają określony punkt widzenia**.

### docelowa usługa

Na Twojej domenie, na unikalnym adresie IP, wystawiamy do Internetu serwis newsowy z odpowiednio wyselekcjonowanymi treściami. Zobacz kilka stron demonstracyjnych:

- o [wypadkach](https://wypadki.auto.pl/) (głównie samochodowych, ale nie tylko)
- o [pożarach](https://niezlyogien.pl/) i innych nieszczęściach
- o polityce: [standardowo](https://polityka.co.pl/) i [językiem Smerfów](https://smerfy.eu/)
- o [spektrum autyzmu](https://autyzmforum.pl/), Zespole Aspergera, depresji i psychologicznych zaburzeniach odżywiania
- o [wojnie](https://ukraina.co.pl/) Rosji z Ukrainą
- o [bezpieczeństwie IT](https://spolecznosc.payload.pl/)

Serwis może być zbudowany na bazie:

1. Naszego domyślnego szablonu, który umożliwia bardzo daleko idącą customizację wyglądu (przyjrzyj się różnicom pomiędzy poszczególnym stronom demonstracyjnym).

2. Dowolnego innego szablonu html (dostosowanie go jest dodatkowo płatne).

3. Zewnętrznego Wordpressa, Joomli lub dowolnego innego silnika, odpowiedzialnego za budowanie stałych elementów strony, do którego dołączymy kod pobierający odpowiednie dane i przygotowujący je do wyświetlenia w Twoim serwisie.



### budowanie wiarygodności





## Architektura techniczna

![Architektura tresci.net](https://spolecznosc.payload.pl/site/uploads/2022/Sep/04/tresci-architektura.drawio.png "Architektura tresci.net")



kolejny opis
