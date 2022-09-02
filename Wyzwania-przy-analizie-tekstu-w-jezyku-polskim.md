Zastanawiałeś się zapewne, dlaczego jest tyle różnych usług analizujących strukturę tekstu w języku angielskim.

Jedną z głównych przyczyn jest wielkość rynku USA, a tak naprawdę światowego - usługa z interfejsem w języku angielskim, operująca na języku angielskim, jest w stanie dotrzeć do kilku miliardów osób z całego świata, gdy identyczna usługa w innym języku jest efektywnie ograniczona tylko do swojego kraju, oraz niewielkiej liczby emigrantów. A to w oczywisty sposób przekłada się na wyniki finansowe.

Ale jest też drugi powód. Język angielski jest relatywnie łatwy do analizy semantycznej podczas, gdy np. język polski jest jednym z trudniejszych.

Jakie są największe problemy i wyzwania przy analizie języka polskiego? Oto nasz subiektywny ranking.

## Odmiana przez przypadki - po raz pierwszy

A właściwie odmiana różnych części zdania przez przypadki, liczby, rodzaje, czasy, formę czynną i bierną - wszystko to wymusza konstruowanie wielu reguł dla dokładnie tego samego obiektu.

Jednak naprawdę trudno robi się wówczas, gdy operujemy na kilku obiektach (np. imionach i nazwiskach, zawodach), które mają inną formę - np.:

- rzeźnik (męski) i wykładowca (męski)
- psycholog (tradycyjnie męski lub żeński, w ostatnich latach raczej tylko męski z uwagi na rosnącą popularność formy "psycholożka") i geodeta (męski)

Powoduje to, że stosowanie prostych trików (np. rozróżnianie płci po końcówce "a") sprawdza się bardzo słabo - w przeciwieństwie do języka angielskiego, gdzie takimi trikami i stosunkowo niewielką tablicą słów-wyjątków można ogarnąć większość konstrukcji językowych.

## Odmiana przez przypadki - po raz drugi

Stosowanie w tekście samych nazwisk utrudnia rozróżnienie znaczenia. Przykładowo:

- [oni] rozpoczęli współpracę z **Anną** Lewandowską
- [oni] sfotografowali **Annę** Lewandowską

Jak widać, szczególnie w przypadku nazwisk kobiecych, forma jest zawarta w odmianie przede wszystkim imienia. Na podstawie tej odmiany można więc wnioskować o aktywności wspomnianych "onych". A co się stanie, jeśli usuniemy imię?

- [oni] rozpoczęli współpracę z Lewandowską
- [oni] sfotografowali Lewandowską

Tracimy cały kontekst. Oczywiście człowiek nadal bez problemu zrozumie każdy wariant - ale automat będzie musiał "strzelać" i nie zawsze zrobi to prawidłowo.

Jeszcze trudniej robi się, gdy chcemy zamienić jedno nazwisko na drugie, np. Donalda Tuska na [Papę Smerfa](https://smerfy.eu/papa-nie-ma-watpliwosci-kto-wygra-wybory-ostatecznie-dobro-zawsze-zwycieza-121242.html). Dopóki przepisujemy imię i nazwisko, sprawę załatwiają 4 reguły i 1 wyjątek:

- Donald Tusk -> Papa Smerf
- **Donalda** Tuska -> **Papy** Smerfa
- Donaldem Tuskiem -> Papą Smerfem
- Donaldowi Tuskowi -> Papie Smerfowi

Czego tu brakuje? Oczywiście biernika: kogo zobaczył? Papę Smerfa, a nie Papy Smerfa. Dochodzi więc jeden wyjątek: 

- **Donalda** Tuska -> **Papę** Smerfa

Ale prawdziwy problem powstaje, gdy chcemy prawidłowo przepisać samo nazwisko Tusk w odmianie przez przypadki i formy. Wówczas mamy tylko 3 formy podstawowe, ale aż 19 wyjątków, opierających się o to, co jest przed i po nazwisku:

- Tusk -> Papa
- Tuskiem -> Papą
- Tuskowi -> Papie

Jak widać, "Tuska" nawet nie występuje jako reguła podstawowa, gdyż bez dodatkowych informacji jest ona bezużyteczna. Forma podstawowa łącząca dopełniacz i biernik jest użyteczna tylko wtedy, gdy robimy podmianę obiektów odmieniających się w dokładnie ten sam sposób. Przykładowo:

- Rydzyk -> Imperator
- Rydzyka -> Imperatora

itd.


- dodatkowo wiele konkretnych konstrukcji językowych utrudnia analizę tekstu - np. same nazwiska kobiet uniemożliwiają rozróżnienie dopełniacza od biernika [zweryfikować nazwy przypadków], np. [Annę] Lewandowską vs [z Anną] Lewandowską


- zbyt krótkie nazwy własne, np. zespół Queen
- nazwy własne zapisywane z apostrofami, myślnikami lub spacjami - np. zespół Guns'n'Roses, nazwiska Jankowska-Cieślak ale już Gąsienica Makowski - zwłaszcza jeśli nałożymy na to odmianę przez przypadki, nazwiska [typu Ursula von der Leyen](https://pl.sawakinome.com/articles/words/difference-between-von-and-van-3.html) (bywają skracane i odmieniane na wiele sposobów), podwójne imiona typu Jean-Claude Juncker (kwestia, czy odmiana ma dotyczyć tylko ostatniego członu imienia, czy wszystkich członów - [Jeana-Claude'a](https://amu.edu.pl/nauka/popularyzacja-nauki/wyklady-otwarte/wyklady-otwarte-prof.-jeana-claudea-kaufmanna) vs [Jean-Claude'a](https://pl.wikipedia.org/wiki/Komisja_Jean-Claude%E2%80%99a_Junckera))
- nietypowe znaki diakrytyczne, np. przy niektórych znakach ukraińskich, funkcja preg_match przestaje prawidłowo działać - trzeba uważać, co się dodaje do słowników, szczególnie w kontekście wojny Rosja-Ukraina i ukraińskich technologii wojskowych
