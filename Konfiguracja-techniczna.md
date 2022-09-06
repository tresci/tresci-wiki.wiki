Z uwagi na ograniczenia prawne, możemy uruchomić Twoją stronę informacyjną na 2 sposoby:

1. Jako w pełni legalny [agregator newsów](Oferta-Agregator-newsow) (podobnie jak np. [Wykop](https://www.wykop.pl/)) - wówczas wyświetlane są tylko fragmenty oryginalnych artykułów udostępniane przez mechanizm RSS, a pod każdym artykułem znajduje się link do wersji oryginalnej.

2. Jako **[samodzielną stronę](Oferta-Serwis-informacyjny), z własnymi treściami** - nadal są to artykuły pobrane wcześniej z innych stron (i odpowiednio przepisane, aby nie mogły być wprost rozpoznane jako duplikaty), więc:

   - [ktoś](Dedykowana-spolka) musi się podpisać pod taką stroną (my tylko udostępniamy technologię i gotowe do wykorzystania dane, oraz bieżącą obsługę techniczną)
   - ktoś musi być właścicielem zasobów takich jak domena, adres IP, konto cloudowe, maszyna wirtualna i ew. innych

#### modele współpracy

1. Jeśli masz własnego informatyka, albo samodzielnie ogarniasz kwestie IT, będziemy potrzebowali, abyś:

   - zarejestrował domenę (np. w [AfterMarket.pl](https://www.aftermarket.pl/))
   - utworzył konto cloudowe ([Hetzner Cloud](https://www.hetzner.com/cloud), [Amazon Web Services](https://aws.amazon.com/ec2/pricing/on-demand/), Microsoft Azure, Google Cloud lub inne)
   - skonfigurował na nim płatności (głównie podpiął działającą kartę kredytową i przeszedł weryfikację)
   - utworzył na nim jedną maszynę wirtualną ze stałym adresem IP (wymagania niżej)
   - utworzył rekord "A" dla domeny z podanym adresem IP
   - przekazał nam dane dostępowe ssh do utworzonej maszyny

2. Większością konfiguracji możemy się zająć za Ciebie. Wówczas potrzebujemy następujących dostępów:

   - tymczasowo - do konta w firmie, w której chcesz zarejestrować domenę
   - tymczasowo - do konta w usłudze cloudowej
   - na stałe - dostęp ssh do maszyny wirtualnej

3. Poszczególne konta również możemy dla Ciebie utworzyć od zera. Wówczas:

   - na pewnym etapie przekażemy Ci dostęp do nowo utworzonych kont celem skonfigurowania metod płatności i przejścia [weryfikacji](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/)
   - po zakończeniu konfiguracji przekażemy Ci na stałe dostęp

#### wymagania techniczne

- 1 maszyna wirtualna
- minimalna wielkość: 2 vCPU, 4 GB RAM (instancja typu `CX21` w Hetzner Cloud, albo `t4g.medium` w Amazon Web Services)
- system Ubuntu 22.04 LTS
- stały adres IP

#### konfiguracja DNS dla domeny

- główny rekord "A" dla domeny ustawiony na adres IP nowej maszyny
- rekord MX (umożliwiający obsługę poczty przychodzącej dla domeny) - do wyboru:
   - obsługa poczty przez klienta we własnym zakresie (wówczas konfiguracja wg wytycznych dostawcy poczty klienta)
   - obsługa poczty przez nas jako element [obsługi dedykowanego podmiotu](Dedykowana-spolka) (wówczas konfiguracja typowa dla [Home.pl](https://home.pl/poczta/))

#### zewnętrzny firewall

Zależnie od tego, z jakich usług cloudowych korzystasz, konfiguracja zewnętrznego firewalla może wyglądać bardzo różnie:

- w Hetzner Cloud możesz go po prostu wyłączyć
- w AWS, Azure, czy Google Cloud musisz ustawić konkretne reguły

Reguły do skonfigurowania:

- porty TCP 80 i 443 otwarte na cały świat (`0.0.0.0` lub "any")
- port TCP 22 otwarty na sieć `62.21.0.0/17`
- cała reszta odcięta
