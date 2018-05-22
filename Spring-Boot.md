### Czym jest Spring Framework?
Jest to **szkielet (framework)** tworzenia aplikacji w języku **Java**. Jest najbardziej popularnym tego typu rozwiązaniem pozwalającym na tworzenie aplikacji typu "enterprise" w Javie. Miliony programistów na świecie używa Springa by tworzyć wysokowydajny, łatwo testowalny i wielokrotnie używalny kod. Spring powstał na bazie kodu opublikowanego w książce Roda Johnsona "Design and Development". Pierwsze jego wydanie pojawiło się w 2002 roku. 

Spring powstał jako alternatywa dla programowania aplikacji z użyciem Enterprise JavaBeans. Programowanie z użyciem EJB narzucało wiele ograniczeń – wymagając między innymi przyjęcia określonego modelu tworzenia oprogramowania. Funkcjonalność EJB okazała się także za "ciężka" do wszystkich zastosowań. Odmienna koncepcja Springa – lekkiego szablonu, który nie wymusza specyficznego modelu programowania, stała się bardzo popularna wśród programistów Javy.

### Słów kilka o Dependency Injection
Koncepcja, z którą Spring jest najbardziej identyfikowany to **Wstrzykiwanie Zależności (Dependency Injection)**, które jest pewnym uogólnieniem koncepcji **Odwrócenia Sterowania (Inversion of Control)**. Odwrócenie sterowania jest ogólną koncepcją i może być wyrażona przez wiele różnym sposobów. Wstrzykiwanie zależności jest tylko jednym z przykładów IoC. 

Gdy piszemy złożoną aplikację w Javie, klasy powinny być tak bardzo niezależne od innych klas jak to tylko jest możliwe. Robimy to po to by zwiększyć możliwość użycia wielokrotnego tych klas i testowania ich niezależnie od innych klas podczas wykonywania testów jednostkowych. Dependency Injection pomaga nam "sklejać" te klasy razem a przy tym zachowywać je niezależnie. 

Czym jest wstrzykiwanie zależności dokładnie? Rozważmy oba słowa tej nazy oddzielnie. Słowo "zależność" oznacza powiązanie między dwiema klasami. Na przykład klasa A jest zależna od klasy B. Teraz spójrzmy na słowo "wstrzykiwanie". Oznacza ono, że klasa B zostanie wstrzyknięta do klasy A dzięki IoC. 

Dependency Injection może zostać zrealizowane na przykład poprzez przekazanie parametrów do konstruktora albo przez użycie metod "setterów". 

### Czym jest Spring Boot?
Spring Boot został "zbudowany" na podwalinach Springa. Przyświeca mu idea "convention over configuration". Założeniem jego powstania była redukcja ilości konfiguracji potrzebnej aby stworzyć aplikację z użyciem Springa. Ponieważ Spring jest bardzo rozbudowany, posiada on wiele opcji i możliwości konfiguracji. Spring Boot zawiera dokładnie to czego zdecydowana większość użytkowników potrzebuje na starcie. Dzięki temu pozwala na szybki start z tą technologią bez zbędnych konfiguracji. Oczywiście można wszystko dostosować do swoich potrzeb ale w większści przypadków nie będzie to potrzebne. 

* Spring Boot zapewnia nam najczęściej używane zależności "out of the box" unikając kolizji wersji. 
* Aplikacje stworzone przy użyciu Spring Boot mogą działać niezależnie (standalone) używając wbudowanych kontenerów albo mogą zostać umieszczone jako WAR w zewnętrznych kontenerach. 
* Spring Boot zapewnia wiele sposobów na uruchomienie aplikacji: `java -jar`, `mvn spring-boot:run` lub tradycyjny WAR.
* Spring Boot zapewnia prosto z pudełka wiele cech, które są przydatne dla wielu rodzajów projektów, np. wbudowane serwery, bezpieczeństwo, metryki, sprawdzanie stanu aplikacji, zewnętrzną konfigurację. 

### Jak rozpocząć zabawę ze Spring Boot?
Jest na to kilka sposobów:
* Stworzenie projektu przy użyciu Mavena
* Użycie Spring Initializr
* Użycie Spring Boot CLI
* Użycie Spring Tool Suite IDE

W tym artykule pokażę pierwszy z wymienionych sposobów. A więc zaczynajmy!

### Pierwszy projekt



