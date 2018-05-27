# Czym jest Spring Framework?
Jest to **szkielet (framework)** tworzenia aplikacji w języku **Java**. Jest najbardziej popularnym tego typu rozwiązaniem pozwalającym na tworzenie aplikacji typu "enterprise" w Javie. Miliony programistów na świecie używa Springa by tworzyć wysokowydajny, łatwo testowalny i wielokrotnie używalny kod. Spring powstał na bazie kodu opublikowanego w książce Roda Johnsona "Design and Development". Pierwsze jego wydanie pojawiło się w 2002 roku. 

Spring powstał jako alternatywa dla programowania aplikacji z użyciem Enterprise JavaBeans. Programowanie z użyciem EJB narzucało wiele ograniczeń – wymagając między innymi przyjęcia określonego modelu tworzenia oprogramowania. Funkcjonalność EJB okazała się także za "ciężka" do wszystkich zastosowań. Odmienna koncepcja Springa – lekkiego szablonu, który nie wymusza specyficznego modelu programowania, stała się bardzo popularna wśród programistów Javy.

# Słów kilka o Dependency Injection
Koncepcja, z którą Spring jest najbardziej identyfikowany to **Wstrzykiwanie Zależności (Dependency Injection)**, które jest pewnym uogólnieniem koncepcji **Odwrócenia Sterowania (Inversion of Control)**. Odwrócenie sterowania jest ogólną koncepcją i może być wyrażona przez wiele różnym sposobów. Wstrzykiwanie zależności jest tylko jednym z przykładów IoC. 

Gdy piszemy złożoną aplikację w Javie, klasy powinny być tak bardzo niezależne od innych klas jak to tylko jest możliwe. Robimy to po to by zwiększyć możliwość użycia wielokrotnego tych klas i testowania ich niezależnie od innych klas podczas wykonywania testów jednostkowych. Dependency Injection pomaga nam "sklejać" te klasy razem a przy tym zachowywać je niezależnie. 

Czym jest wstrzykiwanie zależności dokładnie? Rozważmy oba słowa tej nazy oddzielnie. Słowo "zależność" oznacza powiązanie między dwiema klasami. Na przykład klasa A jest zależna od klasy B. Teraz spójrzmy na słowo "wstrzykiwanie". Oznacza ono, że klasa B zostanie wstrzyknięta do klasy A dzięki IoC. 

Dependency Injection może zostać zrealizowane na przykład poprzez przekazanie parametrów do konstruktora albo przez użycie metod "setterów". 

# Czym jest Spring Boot?
Spring Boot został "zbudowany" na podwalinach Springa. Przyświeca mu idea "convention over configuration". Założeniem jego powstania była redukcja ilości konfiguracji potrzebnej aby stworzyć aplikację z użyciem Springa. Ponieważ Spring jest bardzo rozbudowany, posiada on wiele opcji i możliwości konfiguracji. Spring Boot zawiera dokładnie to czego zdecydowana większość użytkowników potrzebuje na starcie. Dzięki temu pozwala na szybki start z tą technologią bez zbędnych konfiguracji. Oczywiście można wszystko dostosować do swoich potrzeb ale w większści przypadków nie będzie to potrzebne. 

* Spring Boot zapewnia nam najczęściej używane zależności "out of the box" unikając kolizji wersji. 
* Aplikacje stworzone przy użyciu Spring Boot mogą działać niezależnie (standalone) używając wbudowanych kontenerów albo mogą zostać umieszczone jako WAR w zewnętrznych kontenerach. 
* Spring Boot zapewnia wiele sposobów na uruchomienie aplikacji: `java -jar`, `mvn spring-boot:run` lub tradycyjny WAR.
* Spring Boot zapewnia prosto z pudełka wiele cech, które są przydatne dla wielu rodzajów projektów, np. wbudowane serwery, bezpieczeństwo, metryki, sprawdzanie stanu aplikacji, zewnętrzną konfigurację. 

# Jak rozpocząć zabawę ze Spring Boot?
Jest na to kilka sposobów:
* Stworzenie projektu przy użyciu Mavena
* Użycie Spring Initializr
* Użycie Spring Boot CLI
* Użycie Spring Tool Suite IDE

W tym artykule pokażę pierwszy z wymienionych sposobów. A więc zaczynajmy!

# Pierwszy projekt
W tej części opiszę jak stworzyć prostą aplikację webową "Hello World!", która pokaże nam przy okazji kilka cech Spring Boot. Użyjemy Mavena do budowania tego projektu, ponieważ większość IDE go wspiera.

Zanim zaczniemy, otwórz terminal i uruchom poniższe polecenia aby sprawdzić czy masz zainstalowane odpowiednie wersje Javy i Mavena. 

```
$ java -version
java version "1.8.0_102"
Java(TM) SE Runtime Environment (build 1.8.0_102-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.102-b14, mixed mode)
```

A następnie:

```
$ mvn -v
Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-10T16:41:47+00:00)
Maven home: /usr/local/Cellar/maven/3.3.9/libexec
Java version: 1.8.0_102, vendor: Oracle Corporation
```


### Stworzenie POM
Aby zacząć musimy stworzyć używany przez Mavena plik `pom.xml`. Plik ten jest "przepisem" na to w jaki sposób budować projekt. Otwórz Twój ulubiony edytor tekstu i dodaj następujące linijki:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>

	<groupId>com.example</groupId>
	<artifactId>myproject</artifactId>
	<version>0.0.1-SNAPSHOT</version>

	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>2.0.2.RELEASE</version>
	</parent>

	<!-- Additional lines to be added here... -->

</project>
```

Dzięki powyższym linijkom powinieneś mieć działający "build". Możesz przetestować to uruchamiając polecenie `mvn package` (na tą chwilę możesz zignorować ostrzeżenie “jar will be empty - no content was marked for inclusion!”). 

Na tym etapie możesz zaimportować projekt do IDE (większość nowoczesnych IDE zawiera wbudowane wsparcie dla Mavena). Jednak dla uproszczenia będziemy korzystać z prostego edytora tekstowego w tym przykładzie.

### Dodanie zależności 
Spring Boot zapewnia nam wiele "starterów", które pozwalają na dodawanie bibliotek jar do naszej ścieżki "classpath". Nasza przykładowa aplikacja używa już `spring-boot-starter-parent` w sekcji `parent` w naszym POMie. `spring-boot-starter-parent` jest specjalnym starterem, który zapewnia użyteczne domyślne opcje dla Mavena. Zapewnia także sekcję zarządzania zależnościami i dzięki temu możesz ominąć tagi `version` dla zależności. 

Inne startery zapewniają zależności, które są prawdopodobne, że będą potrzebne podczas rozwijania poszczególnych typów aplikacji. Ponieważ rozwijamy aplikację webową, dodajemy zależność `spring-boot-starter-web`. Zanim to zrobimy możemy spojrzeć na to co mamy przez wykokanie polecenia:

```
$ mvn dependency:tree

[INFO] com.example:myproject:jar:0.0.1-SNAPSHOT
```
Polecenie `mvn dependency:tree` wyświetla drzewo reprezentujące zależności Twojego projektu. Możesz zauważyć, że `spring-boot-starter-parent` sam w sobie nie dostarcza zależności. Aby dodać potrzebne zależności, edytuj `pom.xml` i dodaj zależność `spring-boot-starter-web` tuż pod sekcją `parent`. 

```xml
<dependencies>
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-web</artifactId>
	</dependency>
</dependencies>
```
Jeśli uruchomisz polecenie `mvn dependency:tree` po raz kolejny, zauważysz, że pojawiło się teraz kilka dodatkowych zależności, zawierających webserwer Tomcat i Spring Boot.

### Piszemy kod
By skończyć naszą aplikację, musimy stworzyć pojedyńczy plik Javy. Domyślnie, Maven kompiluje źródła z `src/main/java`, a więc musisz stworzyć strukturę folderów a następnie dodać plik o nazwie `src/main/java/Example.java`, który zawiera następujący kod:

```java
import org.springframework.boot.*;
import org.springframework.boot.autoconfigure.*;
import org.springframework.web.bind.annotation.*;

@RestController
@EnableAutoConfiguration
public class Example {

	@RequestMapping("/")
	String home() {
		return "Hello World!";
	}

	public static void main(String[] args) throws Exception {
		SpringApplication.run(Example.class, args);
	}

}
```
Mimo, że nie widać tu zbyt dużo kodu to tak naprawdę dzieje się tu sporo. W kolejnych częściach omówię to dokładniej.

### Adnotacje @RestController i @RequestMapping
Pierwsza adnotacja w klasie `Example` to `@RestController`. Jest to adnotacja _stereotype_. Zapewnia wskazówki dla ludzi czytających kod i dla Springa, że klasa ta odgrywa specyficzną rolę. W tym przypadku, nasza klasa jest webowym kontrolerem, a więc Spring korzysta z niej gdy zajmuje się przetwarzaniem przychodzących zapytań. 

Adnotacja @RequestMapping zapewnia informacje o "trasowaniu". Mówi Springowi, że dowolne zapytanie HTTP, które ma ścieżkę `/` powinno być zamapowane do metody `home`. Adnotacja `@RestController` mówi Springowi, żeby "renderować" wynikowy string z powrotem do wołającego. 

Adnotacje `@RestController` i `@RequestMapping` zą adnotacjami Spring MVC. Nie są specyficzne dla Spring Boota. 

### Adnotacja @EnableAutoConfiguration
Adnotacja ta mówi Spring Bootowi, żeby "zgadywał" w jaki sposób chcesz skonfigurować Springa, bazując na zależnościach w bibliotekach jar, które dodałeś. Ponieważ `spring-boot-starter-web` dodaje Tomcata i Springa MVC, autokonfiguracja zakłada, że rozwijasz aplikację webową i ustawiasz Springa w sposób pasujący do niej.

Autokonfiguracja jest stworzona by działać dobrze ze "Starterami" ale te dwie koncepcje nie są połączone bezpośrednio. Możesz wybrać zależności jar w odosobnieniu od starterów. Spring Boot wciąż zrobi co w jego mocy by autokonfigurować aplikację.

### Metoda "main"
Ostatnią częścią aplikacji jest metoda `main`. Jest to po prostu standardowa metoda, która odzwierciedla konwencje Javy dla punktu wejścia do aplikacji. Metoda `main` odnosi się do klasy `SpringApplication` przez wywołanie metody `run`. Klasa `SpringApplication` rozpoczyna działanie naszej aplikacji, startuje Springa, który to startuje zautokonfigurowany webserver Tomcata. Musimy przekazać `Example.class` jako argument do metody `run` by powiedzieć klasie `SpringApplication` co jest głównym komponentem Springa. Tablica `args` jest także przekazywana by mieć dostęp do argumentów z linii poleceń. 

### Uruchamianie 
W tym momencie Twoja aplikacja powinna działać. Ponieważ użyłeś POMa `spring-boot-starter-parent`, to powinieneś mieć użyteczny cel `run`, który możesz teraz użyć by wystartować aplikację. Wpisz `mvn spring-boot:run` aby wystartować aplikację. Powinieneś zobaczyć następujące wyjście:

```
$ mvn spring-boot:run

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::  (v2.0.2.RELEASE)
....... . . .
....... . . . (log output here)
....... . . .
........ Started Example in 2.222 seconds (JVM running for 6.514)
```
Jeśli otworzysz przeglądarkę na adresie `localhost:8080` to powinieneś zobaczyć następujące wyjście:
```
Hello World!
```
Aby zakończyć aplikację możesz użyć `ctrl-c`.

### Tworzenie wykonywalnego jara
Na koniec stworzymy pełny wykonywalny plik jar zawierający wszystko co potrzebne, który może działać na produkcji. Wykonywalne jary (czasami nazywane "grubymi") są archiwami zawierającymi Twoje skompilowane klasy razem z zależnościami, których wymaga Twój kod do uruchomienia.

Java nie zapewnia standardowych metod do ładowania zagnieżdżonych plików jar (pliki jar, które są same w sobie zawarte w jarze). Może to być problematyczne jeśli chcesz stworzyć samozawierającą się aplikację. 
Aby rozwiązać ten problem wielu programistów używa "uber" jarów. Taki jar pakuje wszystkie klasy z wszystkich zależności aplikacji w jedno archiwum. Problem z tym podejściem jest taki, że ciężko jest się połapać jakie biblioteki są w Twojej aplikacji. 
Spring Boot używa innego podejścia i pozwala na zagnieżdżanie jarów bezpośrednio.

Aby stworzyć wykonywalny jar musimy dodać `spring-boot-maven-plugin` do naszego `pom.xml`. Aby to zrobić, wstaw poniższe linie tuż pod sekcją `dependencies`:

```xml
<build>
	<plugins>
		<plugin>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-maven-plugin</artifactId>
		</plugin>
	</plugins>
</build>
```
POM `spring-boot-starter-parent` zawiera konfigurację `<executions>` do połączenia celu `repackage`. Jeśli nie używasz POMu rodzica, to musisz zadeklarować tą konfigurację samemu. 


Zapisz plik `pom.xml` i uruchom polecenie `mvn package` z linii poleceń:
```
$ mvn package

[INFO] Scanning for projects...
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building myproject 0.0.1-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] .... ..
[INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ myproject ---
[INFO] Building jar: /Users/developer/example/spring-boot-example/target/myproject-0.0.1-SNAPSHOT.jar
[INFO]
[INFO] --- spring-boot-maven-plugin:2.0.2.RELEASE:repackage (default) @ myproject ---
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```
Jeśli spojrzysz teraz na katalog `target` to powinieneś zobaczyć w nim `myproject-0.0.1-SNAPSHOT.jar`. Ten plik powinien ważyć około 10MB. Jeśli chcesz do niego zajrzeć to możesz użyć polecenia `jar tvf`:
```
$ jar tvf target/myproject-0.0.1-SNAPSHOT.jar
```
Powinieneś także zobaczyć dużo mniejszy plik nazwany `myproject-0.0.1-SNAPSHOT.jar.original` w folderze `target`. Jest to oryginalny plik jar, który Maven stworzył przed tym jak został ona przepakowany przez Spring Boota. 


Aby uruchomić aplikację, użyj polecenia `java -jar`:
```
$ java -jar target/myproject-0.0.1-SNAPSHOT.jar

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::  (v2.0.2.RELEASE)
....... . . .
....... . . . (log output here)
....... . . .
........ Started Example in 2.536 seconds (JVM running for 2.864)
```
Tak jak poprzednio, aby wyjść z aplikacji użyj `ctrl-c`. 





