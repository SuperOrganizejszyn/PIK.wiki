# Czym tak właściwie jest Continuous Integration(CI) ?

**Continuous Integration (pl. ciągła integracja)** to praktyka stosowana podczas rozwoju oprogramowania, polegająca na częstym, regularnym włączaniu (integracji) bieżących zmian w kodzie do głównego repozytorium i każdorazowej weryfikacji zmian, poprzez zbudowanie projektu.
Warto podkreślić, że prawidłowy proces budowania to nie tylko kompilacja, ale jednoczesne wykonanie testów, inspekcja kodu oraz wdrożenie.

## Zalety stosowania ciągłej integracji:

* spadek kosztów i ilości pracy niezbędnej do łączenia prac wykonanych przez różne osoby
* wcześniejsze wykrycie błędów i lokalizacja przyczyny
* stała kontrola nad stanem projektu
* dostęp do zawsze aktualnych wersji tworzonego oprogramowania
* powtarzalność procesu oraz zmniejszenie ryzyka niepowodzenia projektu
* automatyzacja procesu testowania i budowania, co ułatwia refaktoryzację i zdejmuje z programistów obowiązek powtarzania tych czynności
* obrona przed różnicami między środowiskiem deweloperskim a docelowym(**_"u mnie działa"_**)

## Jak zacząć?

Proces ciągłej integracji wymaga wsparcia kilku narzędzi: **repozytorium kodu** (GitHub, GitLab, Bitbucket, SVN), **serwer ciągłej integracji** (Travis CI, Jenkins, Hudson, TeamCity).

**Serwer ciągłej integracji** odpowiada za dwie podstawowe czynności: okresową przebudowę projektu i udostępnienie wyników. Interwał przebudowywania projektu możemy dowolnie konfigurować. Dobrze sprawdza się przebudowywanie projektu po każdej publikacji nowego kodu.
Jeden serwer może obsługiwać kilka projektów jednocześnie.

![](http://3lsqjy1sj7i027fcn749gutj-wpengine.netdna-ssl.com/wp-content/uploads/2015/12/409-images-for-snap-blog-postedit_image1.png)

[Źródło: www.mindtheproduct.com/2016/02/what-the-hell-are-ci-cd-and-devops-a-cheatsheet-for-the-rest-of-us/](www.mindtheproduct.com/2016/02/what-the-hell-are-ci-cd-and-devops-a-cheatsheet-for-the-rest-of-us/)

#### Dodatkowe funkcjonalności zapewniane przez serwer to:
* automatyczne _triggerowanie_(uruchamianie) budowania spowodowane na przykład zmianą w repozytorium kodu
* powiadamianie zespołu o problemach poprzez mail, komunikator.
* cykliczne przeprowadzanie statycznej analizy kodu.

## Travis CI
![](https://github.com/travis-ci/docs-travis-ci-com/blob/master/images/travis-mascot-200px.png)

[Źródło: https://github.com/travis-ci/docs-travis-ci-com/blob/master/images/travis-mascot-200px.png](https://github.com/travis-ci/docs-travis-ci-com/blob/master/images/travis-mascot-200px.png)

W naszym projekcie jako serwer ciągłej integracji wybraliśmy Travis CI, który jest darmowy i bardzo łatwy w użytkowaniu.

### Kilka słów o Travisie

Serwer ten świetnie współpracuje z wybranym przez nas repozytorium kodu **GitHub** oraz narzędziem do deploymentu **Heroku**.

Dostarcza wiele dodatkowych funkcjonalności, które na co dzień ułatwiają nam pracę nad projektem: odsyłanie odpowiedzi zwrotnej z wynikami budowania do GitHuba, uruchamianie deployowania aplikacji z użyciem Heroku.

### Jak to działa?

Po uruchomieniu **_builda_**, Travis CI klonuje repozytorium do wirtualnego środowiska i wykonuje serię zadań budujących i testujących. Jeśli coś pójdzie nie tak, końcowy status oznaczony jest jako **broken**, w przeciwnym przypadku **passed**.
W przypadku pozytywnego scenariusza Travis CI może uruchomić deployment na serwerze webowym lub hoście aplikacyjnym.

### Podstawowe pojęcia

1. **Job** - zautomatyzowany proces, który klonuje repozytorium i wykonuje serię faz(**_phase_**). Jego status oznaczony jest jako ```failed``` w momencie gdy ```script```_** _**phase**_ **_zwróci niezerowy wynik.
2. **Phase** - sekwencyjny krok będący częścią **_joba_**. Przykładowo ```install``` phase występuje przed ```build``` _**phase**_.
3. **Build** - grupa _**jobów**_.
4. **Stage** - grupa _**jobów**_ uruchamianych równolegle, składających się na sekwencyjny _**build**_.

### Wirtualne środowisko

Travis CI daje możliwość wyboru jednego z trzech rodzajów środowiska, w którym uruchomione zostanie budowanie projektu.

1. **Container-based** - jest to domyślna opcja, dostępne środowisko to system Ubuntu uruchamiany w kontenerze.
2. **Sudo-enabled** - system Ubuntu jest w tym przypadku uruchamiany na wirtualnej maszynie, dodatkowa funkcjonalność dostarczana przez to środowisko to wykonywanie czynności jako ```superuser```.
3. **OS X** - używa jednego z kilku systemów operacyjnych z rodziny OS X.

### Konfiguracja

Po założeniu konta na stronie [https://travis-ci.com/](https://travis-ci.com/) i połączeniu z kontem na GitHubie można rozpocząć integrację obu systemów.
Aby zintegrować Travis CI ze swoim projektem należy dodać plik z konfiguracją ```.travis.yml``` do swojego repozytorium.
Przykładowy plik:

```yaml
language: java
deploy:
  provider: heroku
  api_key:
    secure: ****
  app: pik-projekcik
  on:
    all_branches: true
```
Powyższa konfiguracja specyfikuje język w jakim wykonany jest projekt ```language```, szczegóły i parametry deploymentu: sekcja ```deploy```, gdzie wskazujemy m.in serwer: ```provider```. Oprócz tego wskazane jest, że budowanie ma być wyzwalane zmianą na każdej gałęzi w repozytorium ```on: all_branches: true ```.

### Dodatkowe informacje

#### Całość budowania można dzielić na wiele faz m.in:
* ```before_install```
* ```install```
* ```before_script```
* ```script```
* ```before_cache```
* ```after_success```
* ```after_failure```
* ```before_deploy```
* ```deploy```
* ```after_deploy```
* ```after_script``` itd.

Travis CI dostarcza wiele udogodnień i możliwości dostosowania procesu do własnych potrzeb, poprzez dodawanie faz i kroków do pliku ```.travis.yml```. Wspiera wiele języków i technologii. Po więcej informacji odsyłam do oficjalnej [dokumentacji](https://docs.travis-ci.com/) tego narzędzia.

### Travis CI a nasz projekt

W naszym projekcie wykorzystujemy Travis CI do budowania każdej zmiany w repozytorium (aktualnie na każdej gałęzi). Po otwarciu **pull requesta** następuje oczekiwanie na status wyzwolonych **buildów**, dopiero w momencie gdy zwrócony wynik będzie **pozytywny** następuje możliwość zmergowania kodu i zamknięcie **pull requesta**. Deployment naszej aplikacji jest wykonywany przy użyciu Heroku. Travis zapewnia nam pełną automatyzację tego procesu, logi a także dostosowanie go do naszych potrzeb poprzez proste zmiany w pliku konfiguracyjnym.

![](https://github.com/SuperOrganizejszyn/PIK/blob/master/travis.png)

Ważnym argumentem przy wyborze tego narzędzia był fakt, że jest on darmowy a serwer _stawia się_ praktycznie sam, w przeciwieństwie do np. Jenkinsa.

Użycie tego serwera ciągłej integracji przybliżyło nam idee CI, przekonało, że takie podejście przyspiesza proces tworzenia oprogramowania, ułatwia współpracę oraz zmniejsza ryzyko wystąpienia błędów w logice aplikacji. 