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

## Code conventions

## Eslint

## Pair programming

## Gebruikte bronnen\
[http://kdiff3.sourceforge.net/](http://kdiff3.sourceforge.net/)\
[https://stackoverflow.com/questions/33308482/git-how-configure-kdiff3-as-merge-tool-and-diff-tool](https://stackoverflow.com/questions/33308482/git-how-configure-kdiff3-as-merge-tool-and-diff-tool)
