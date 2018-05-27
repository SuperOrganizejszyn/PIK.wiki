# Czym jest Nexus Repository Manager?
**Nexus Repository Manager**, jest to doskonałe narzędzie do zarządzania artefaktami, w jednym miejscu. Ponadto wyświetla informacje na temat bezpieczeństwa artefaktów, ich licencji oraz stopniu zaawansowaniu błędów występujących w danym repozytorium(health check). Ponadto Nexus Repository Manager, cachuje artefakty lokalnie na dysku. Współpracuje z maven/gradlem, npm, dockerem i innymi narzędziami. Jest zintegrowany z popularnymi środowiskami developerskimi: Eclipse, Intelij, Jenkins.  

# Jak zacząć?
Wymagane środowisko: Linux
Wymagane oprogramowanie: Java JDK w wersji 1.8, oraz ustawiona ścieżka JAVA_HOME

Stwórz użytkownika z uprawnieniami do uruchomienia nexusa:
```
adduser nexus
```
Pobierz najnowszą wersje oraz wypakuj ją:
```
wget www.sonatype.org/downloads/nexus-latest-bundle.tar.gz
tar -zxvf nexus-latest-bundle.tar.gz
mv -s nexus-* nexus
```
Skopiuj plik uruchomieniowy nexusa, a następnie ustaw mu uprawnienia 755:
```
cp /home/nexus/nexus/bin/nexus /etc/init.d/nexus
chmod 755 /etc/init.d/nexus
```
Edytuj plik startowy nexusa /etc/init.d/nexus, a następnie ustaw mu zmienne:
```
NEXUS_HOME="/home/nexus/nexus"
RUN_AS_USER=nexus
PIDDIR="/home/nexus"
```
Ustaw aby nexus repository manager uruchamiał się jako usługa
```
cd /etc/init.d
update-rc.d nexus defaults
service nexus start
```
W swoim pliku pom.xml, swojego projektu dodaj:
```
	<repositories>
		<repository>
			<id>maven-group</id>
			<url>http://nazwa_hosta:8082/repository/maven-group/</url>
		</repository>
	</repositories>
```

I koniec, wejdź na localhost:8082, domyślne dane logowania to admin/admin123
![](http://www.mtitek.com/tutorials/tools/nexus-welcome.png)

# Repozytoria
Domyślnie dodane są wszystkie podstawowe repozytoria mavena

Aby dodać własne repozytorium, takie do którego możemy dodać własny plik, należy wejść:
```
Ustawienia -> Repository -> Repositories -> Create Repository
```
Z listy wybieramy
```
raw(hosted)
```
![](https://preview.ibb.co/edqWXd/nexusrepo.png)

Następnie podaj nazwę repozytorium i wciśnij Create repository

# Wysyłanie pliku na repozytorium

1. Uruchom stronę główną, a następnie z menu kontekstowego po lewej stronie wybierz Upload
2. Wybierz nasze stworzone repozytorium
3. Wybierz plik do udostępnienia, a następnie folder w jakim ma on się znaleźć w podanym repozytorium
4. Wciśnij upload
