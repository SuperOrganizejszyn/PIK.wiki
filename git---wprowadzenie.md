Git jest szeroko wykorzystywanym w branży IT systemem kontroli wersji. Umożliwia efektywną współpracę przy tworzeniu oprogramowania, dlatego każdy programista powinien potrafić sprawnie posługiwać się tym narzędziem. Istnieją wprawdzie alternatywne systemy takie jak CVS, subversion, czy mercurial, ale to git wyszedł na prowadzenie kilka lat temu i jego przewaga wciąż rośnie.

Zanim zadamy sobie pytanie “jak wersjonować przy użyciu gita?”, myślę, że najpierw warto odpowiedzieć na pytanie “po co?”. Jak już wspomniałem we wstępie, systemy kontroli wersji umożliwiają tworzenie grupowych projektów, ale jak to się właściwie objawia? Przede wszystkim pozwala na równoległe wykonywanie wielu zadań. Dzięki mechanizmowi gałęzi (ang. branch), każdy członek zespołu może pracować niezależnie nad swoją wersją kodu. Gdy zachodzi taka potrzeba, gałęzie mogą być ze sobą scalane (ang. merge), np. gdy dane zadanie, czy też funkcjonalność zostaną ukończone, przetestowane i gdy dokonane zmiany mogą zostać bezpiecznie dołączone do głównej gałęzi. Ze scalaniem związany jest też mechanizm obsługi konfliktów. Gdy dany plik został niezależnie zmieniony na dwóch różnych gałęziach w sposób, gdy niemożliwe jest stwierdzenie która wersja jest tą “słuszną”, git wychwytuje takie sytuacje i oznacza je jako konflikty. Dzięki temu, programista dokonujący scalania może sam stwierdzić, który fragment kodu powinien znaleźć się w wynikowej wersji, a który jest już zbędny.
Drugą ważną zaletą wersjonowania jest możliwość wycofywania się ze zmian wprowadzonych w kodzie. W czasie tworzenia oprogramowania zdarza się, że implementowana przez nas koncepcja jest błędna, dlatego chcielibyśmy wycofać zmiany do momentu sprzed rozpoczęcia pracy nad tą koncepcją. Jest to możliwe i wygodne dzięki tzw. commitom. Za każdym razem gdy ukończymy jakiś spójny fragment kodu (np. dodamy nową funkcję, wprowadzimy poprawkę), mamy możliwość zapisać zmiany w commicie. Historia commitów jest zapisywana w aktualnej gałęzi, dzięki czemu możemy się ze swoich zmian dowolnie wycofać.
Wersjonowanie posiada jeszcze jedną istotną cechę. Jeśli każda zmiana w kodzie jest udokumentowana jako commit, możliwe jest sprawdzenie kiedy, przez kogo i dlaczego dana zmiana została wykonana.
W czasie omawiania korzyści płynących z wersjonowania, padły terminy takie jak commit, branch, merge. Starałem się delikatnie nakreślić ich rolę w systemie git, ale niewątpliwie wymagają jeszcze dokładniejszego omówienia. Jednak zanim przejdziemy bezpośrednio do nich, postaram się objaśnić jak właściwie wygląda praca z gitem. Posłuży mi do tego poniższy schemat. 
![](https://git-scm.com/book/en/v2/images/areas.png)

Widzimy tutaj 3 linie: obszar roboczy, przechowalnia oraz repozytorium. Gdy pracujemy nad kodem, zmiany dokonywane są na jego lokalnej kopii w tzw. obszarze roboczym. W momencie gdy praca nad danym fragmentem kodu zostaje ukończona, zmienione pliki dodajemy do przechowalni. Na podstawie zawartości przechowalni zostanie utworzony utworzony commit, zapisany w repozytorium. Taki mechanizm daje użytkownikowi pewną swobodę. To użytkownik decyduje o tym które z dokonanych przez niego zmian znajdą się w następnym commicie. Górna strzałka reprezentuje natomiast wczytanie aktualnej wersji kodu z repozytorium.

Myślę że termin commita jest już w miarę jasny, ale jak commit ma się do brancha? Najprostszy branch wygląda następująco: 

![](https://git-scm.com/figures/18333fig0310-tn.png)

Kolejne commity (zielone prostokąty) tworzą listę, historię kolejnych zmian kodu. Szary prostokąt master reprezentuje wskaźnik na aktualną wersję, koniec brancha. Gdy nasze repozytorium lokalne ustawione jest na gałąź master, do naszego obszaru roboczego trafi wersja kodu reprezentowana przez commit wskazywany właśnie przez wskaźnik master.

Gdy rozpoczynamy pracę np nad nową funkcjonalnością, czy też poprawiamy dany błąd, zalecane jest utworzenie w tym celu oddzielnej gałęzi. Gdy utworzymy nową gałąź, sytuacja będzie wyglądać następująco:

![](https://git-scm.com/figures/18333fig0311-tn.png)

Na naszego aktualnego commita wskazują teraz dwie gałęzie. Teraz gdy będąc na jednej z gałęzi, dodamy nowego commita, wskaźnik aktualnej gałęzi przesunie się, natomiast drugi wskaźnik zostanie na swoim miejscu. W ten sposób tworzone są rozgałęzienia, reprezentujące niezależnie ścieżki rozwoju projektu. 

![](https://git-scm.com/figures/18333fig0315-tn.png)

Przejdźmy teraz do dokładniejszego omówienia procesu scalania. Załóżmy że sytuacja w naszym repozytorium wygląda tak jak na rysunku powyżej. Zadanie, dla którego utworzona została gałąź iss53 zostało wykonane i teraz chcemy zmiany wcielić w gałęzi master. W tym celu musimy przełączyć się na gałąź do której chcemy wprowadzić zmiany, a następnie poleceniem merge wskazać gałąź z której chcemy zmiany zaczerpnąć. Jeśli wszystko odbędzie się bez komplikacji, konfliktów o których wspominałem wcześniej, schemat powinien zmienić się na następujący:

![](https://git-scm.com/figures/18333fig0317-tn.png)

Jak widać pojawił się nowy commit C6. Jest to tzw. merge commit. Wersja kodu reprezentowana przez ten commit zawiera zarówno zmiany dokonane w commicie C4 jak i C3 i C5. Warto zwrócić uwagę, że wskaźnik gałęzi master przesunął się na nowy commit, a gałęzi iss53 pozostał na swoim miejscu. 


Omówiliśmy już podstawowe idee związane z pracą z lokalnym repozytorium gita. Nie są to oczywiście wszystkie aspekty i warto być świadomym istnienia innych mechanizmów, ponieważ są one bardzo przydatne w codziennym posługiwaniu się gitem. Teraz przejdę do przeglądu podstawowych komend pozwalających na wykorzystywanie gita w praktyce.

`git init `

Służy do stworzenia pustego repozytorium w aktualnym katalogu

`git clone [URL]`

Tworzy repozytorium w aktualnym katalogu i kopiuje do niego repozytorium wskazane przez podany adres

`git add <ścieżki plików>`

Dodaje wybrane pliki do przechowalni. Przydatna jest tutaj flaga -A (lub --all) która dodaje wszystkie zmienione pliki.

`git commit -m <nazwa>`

Tworzy commit na podstawie aktualnego stanu przechowalni. Każdy commit musi posiadać nazwę. Można ją określić od razu dodając do polecenia -m 

`git checkout <nazwa_gałęzi>`

Przełącza aktualną gałąź na wymienioną w komendzie. Do obszaru roboczego zostaje załadowany stan kodu w danej gałęzi. Dodanie przed nazwą gałązi -b pozwala na na utworzenie nowej gałęzi przed przełączeniem się na nią. 

`git merge <nazwa_gałęzi>`

Scala podaną gałąź z aktualną gałęzią.
