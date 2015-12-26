Wpierw utwórz konto na https://www.openshift.com oraz zainstaluj narzędzia RHC

    $ sudo gem install rhc
    $ rhc setup

Dodaj aplikację z obsługą Python 3.3, a do niej kartridż z Postgresem

    $ rhc app create $appname python-3.3
    $ rhc cartridge add postgresql-9.2 -a $appname
 
Po stworzeniu aplikacji na OpenShift w twoim aktualnym katalogu roboczym zrobił się jej `git clone`. Domyślnie jest tak, że każdy push request uruchamia skrypty wdrażające. Dodaj więc adres ZOSIAproject do tego repo pod nazwą `upstream` i wykonaj pull

    $ cd $appname
    $ git remote add upstream -m master https://github.com/kamarkiewicz/zosiaproject.git
    $ git pull -s recursive -X theirs upstream master

Wszystkie pliki powinny być na swoim miejscu. Pozostało wykonać wdrożenie

    $ git push

Teraz możesz utworzyć [konto administracyjne](#django-admin) w celu pierwszej konfiguracji.
	
To wszystko. Możesz zobaczyć aplikację pod poniższym adresem.

    http://$appname-$yournamespace.rhcloud.com