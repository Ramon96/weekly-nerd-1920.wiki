Tijdens onze workshop bij Funda was er 1 grote angst tussen de teams, merge conflicts.
Lars (de persoon die de workshop begeleide) hoopte er eigenlijk op dat we juist deze merge conflicts zouden tegenkomen omdat dit ook in de praktijk gebeurt. 

Nu wil ik me meer verdiepen in samenwerken (waaronder merge conflicts) en wat je kan doen om samenwerking zo soepel mogelijk te maken.
Kortom dit word de ultieme guide voor samenwerken.

## Mergetools
Merge conflicts hoeven helemaal niet zo eng te zijn als ze klinken. 
Een merge conflict onstaat meestal wanneer mensen in dezelfde bestanden werken. 

Dus hoe kan je ze makkelijk oplossen? 
Merge tools.

### Wat is een mergetool?
Wanneer je een merge conflict hebt dan wijst git aan wat hij zelf niet kan mergen. je kriigt wat hij remote heeft binnen hebt gehaald en wat jij lokaal al had staan. Je kan samen met persoon die verantwoordelijk is voor dat stukje met de hand oplossen wat er niet klopt.

Maar een mergetool kan dit niet alleen visueler in kaart brengen, maar het oplossen van deze conflicter sneller en simpeler maken.

Een mergetool die ik zou aanraden is [Kdiff3](http://kdiff3.sourceforge.net/)
om hem te kunnen gebruiken is er wel wat configuratie nodig.

Voor windows
```git
git config --global merge.tool kdiff3
git config --global mergetool.kdiff3.path "C:/Program Files/KDiff3/kdiff3.exe"
git config --global mergetool.kdiff3.trustExitCode false

git config --global diff.guitool kdiff3
git config --global difftool.kdiff3.path "C:/Program Files/KDiff3/kdiff3.exe"
git config --global difftool.kdiff3.trustExitCode false
```

en voor mac
```git 
it config --global --add merge.tool kdiff3 
git config --global --add mergetool.kdiff3.path  "/Applications/kdiff3.app/Contents/MacOS/kdiff3" 
git config --global --add mergetool.kdiff3.trustExitCode false

git config --global --add diff.guitool kdiff3
git config --global --add difftool.kdiff3.path "/Applications/kdiff3.app/Contents/MacOS/kdiff3"
git config --global --add difftool.kdiff3.trustExitCode false
```

op het moment dat je het werk van je teamgenoot binnenhaalt en ziet dat je een merge conflict hebt kan je simpel weg de command `git mergetool` aanroepen. Dit opent automatisch kdiff3.

Nu komt het echte werk.

![https://www.cis.upenn.edu/~matuszek/cit594-2011/Images/kdiff3.png](https://www.cis.upenn.edu/~matuszek/cit594-2011/Images/kdiff3.png)

Hierboven zie je een scherm van Kdiff3
Je ziet 3 vakjes en daaronder 1 wijt vakje.

De 3 vakjes zijn van links naar rechts A B en C.
Vakje A is de basis, dat is hoe de code is zonder local en remote te mergen.
Vakje B zijn de local changes. 
en Vakje C zijn wat je remote binnen haalt.

Dat wijde vakje is hoe de code eruit komt te zien met de changes.

Boven in de toolbar zie je wat pijltjes. Die kan je gebruiken om tussen de conflicten te springen.
Ik zelf kies ervoor om helemaal naar het eerste conflict te gaan met het pijltje met het streepje erboven.

Als de binnengehaalde verandering de juiste verandering is dan klik je op C om die binnen te halen.
Als jou verandering de juiste verandering is dan klik je in de toolbar op B.
Als geen van beide de juist verandering is dan klik je op A.
Als zowel de binnengehaalde als jou verandering juist zijn dan klik je op zowel B als C.

vervolgens kijk je in het wijde vakje of je de gewenste uitkomst hebt en klik je op het volgende pijltje om verder te gaan.
Zo ga je alle conflicten af.
Als je alle conflicten hebt gehad klik je op het icoon van de floppy disk om de veranderingen op te slaan en sluit je kdiff3 af.

Dit is misschien de eerste keer een beetje verwarrend, maar als je dit eenmaal on de knie hebt zal je zien dat merge conflicts helemaal niet meer zo spannend zijn.


## Branches

Een goede manier om samen te werken is doormiddel van branches.
Het is bijna nooit een goed idee om met z'n alle in de master branch te werken. 
In de ideale wereld heb je:
Een master branch: voor stable releases
Dev Branch: hier komt iedereens werk samen
Feature branch: Als jij voor je team aan een functionaliteit gaat werken, al is het alleen al voor styling dan is het slim om een eigen branch te maken.

![branchen](https://jlord.us/git-it/assets/imgs/branches.png)

Door in branches te maken voorkom je dat je niks hebt om te laten zien als iets kapot is.
Voorkom je dat problemen onvindbaar worden omdat iedereen door elkaar werkt.

### hoe doe je dit?

Om een branch te maken gebruik je de command
`git checkout -b <NAAM VAN JE BRANCH>`\
je word gelijk in je nieuwe branch gestopt.

Nu kan je groepje nog niet meteen bij je branch.
Dus je moet je branch nog pushen

```git
git add .
git commit -m "Just made an awesome new branch"
git push origin <NAAM VAN NIEWE BRANCH>
```
En boem nu staat je nieuwe branch online.

Als je de branch van je team mate binnen wilt halen doe ik altijd het volgende.

Ik begin met `git fetch`
Dan krijg ik de naam te zien van de nieuwe branch.\
vervolgens doe ik\
`git checkout -b <de naam van je teammates branch>`\
om een nieuwe branch aan te maken (deze hebben nog niet het werk van je teammate)
en vervolgens doe ik `git pull` om het werk van me teammate binnen te halen.

Wanneer je klaar bent met het werken van je feature dan kan je je werk met de volgende commando's samen voegen in het werk.

1. je gaat naar de gewenste branch bijvoorbeeld 'Dev'.\
`git checkout dev`

2. Je merged deze branch met jou branch.\
`git merge feature-shoppingcard`

3. Je pushed de merge. (je hoeft geen git add . en git commit te gebruiken, wanneer je je branches merges maakt git daar automatisch een commit message van.)\
`git push origin dev`

Tada! 🎉  je bent nu de koning(in) in het gebruiken van branches.
## Code conventions

### Eslint

## Pair programming

### Live share

## Gebruikte bronnen
[http://kdiff3.sourceforge.net/](http://kdiff3.sourceforge.net/)\
[https://stackoverflow.com/questions/33308482/git-how-configure-kdiff3-as-merge-tool-and-diff-tool](https://stackoverflow.com/questions/33308482/git-how-configure-kdiff3-as-merge-tool-and-diff-tool)\
[https://guides.github.com/introduction/flow/](https://guides.github.com/introduction/flow/)\
[http://jlord.us/git-it/challenges/branches_arent_just_for_birds.html](http://jlord.us/git-it/challenges/branches_arent_just_for_birds.html)

