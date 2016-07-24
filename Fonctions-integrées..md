**Quelques fonctions integrées dans Rhonda a utiliser dans le fichier xml.**

>DIRE phrase a dire

Rhonda lit la phrase a dire.
>DIREHEURE

Rhonda donne l'heure.
>DIREDATE

Rhonda donne la date
>PROGRAMMETV

Rhonda donne le programme TV, no fait encore car trop long a lire, faire une selection par chaine.
>METEO

Rhonda donne la meteo
>DEFINITION

Rhonda donne le definition d'un mot, trouve sur Wikipedia, eg "Que veut dire le mot livre ?", Rhonda cherche toute seule le mot dans le phrase.
>RAPPELA

Rhonda vous previens a l'heure indiquée, elle cherche seule l'heure dans la phrase, eg " Rappelles moi a 20 heure"
>RAPPELDANS

Rhonda vous previens a l'heure indiquée, elle cherche seule l'heure dans la phrase, eg " Rappelles moi dans 1 heures"
>MUSIQUE ON ou MUSIQUE ON

Rhonda demarre une web radio (non selectionnable encore)
>EXIT

Fermeture de rhonda
>SHELLEXECUTE shell/test2.sh

Execute un fichier shell
>SHELLLIRE shell/infosysteme.sh

Lit le resultat d'un fichier shell
>TRANSMITTER 2 01478162 0 on

Active un recepteur chacon
>CINEMA

Donne le programme cine.
>SHOWICON 3

Affiche l'icone numero 3
>CHECKMAIL 1

Verifie les mails, 1 = Lit le resultat a chaque fois 0 = uniquement si nouveau message
>CHECKGITHUB 1

Verifie les notification github, 1 = Lit le resultat a chaque fois 0 = uniquement si nouveau message
>CHECKRSS 1

Verifie une modification de page web, 1 = Lit le resultat a chaque fois 0 = uniquement si modifications
>SENDREQUEST http://xx.xx.xx.xx:8080/json.htm?type=command&amp;param=switchlight&amp;idx=220&amp;switchcmd=On" />

Lance une requete web
