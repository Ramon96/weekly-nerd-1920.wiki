Tijdens onze workshop bij Funda was er 1 grote angst tussen de teams; merge conflicts.
Lars (de persoon die de workshop begeleidde) hoopte er eigenlijk op dat we juist deze merge conflicts zouden tegenkomen omdat dit ook in de praktijk gebeurd. 

Nu wil ik me meer verdiepen in samenwerken (waaronder merge conflicts) en wat je kan doen om samenwerking zo soepel mogelijk te maken.
Kortom, dit wordt de ultieme guide voor samenwerken.

## Mergetools
Merge conflicts hoeven helemaal niet zo eng te zijn als ze klinken. 
Een merge conflict ontstaat meestal wanneer mensen in dezelfde bestanden werken. 

Dus hoe kan je ze makkelijk oplossen? 
Merge tools.

### Wat is een mergetool?
Wanneer je een merge conflict hebt dan wijst git aan wat hij zelf niet kan mergen. Je kriigt wat hij remote binnen heeft gehaald en wat jij lokaal al had staan. Je kan samen met de persoon die verantwoordelijk is voor dat stukje met de hand oplossen wat er niet klopt.

Maar een mergetool kan dit niet alleen visueler in kaart brengen, maar het oplossen van deze conflicten sneller en simpeler maken.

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

op het moment dat je het werk van je teamgenoot binnenhaalt en ziet dat je een merge conflict hebt, kan je simpelweg de command `git mergetool` aanroepen. Dit opent automatisch kdiff3.

Nu komt het echte werk.

![https://www.cis.upenn.edu/~matuszek/cit594-2011/Images/kdiff3.png](https://www.cis.upenn.edu/~matuszek/cit594-2011/Images/kdiff3.png)

Hierboven zie je een scherm van Kdiff3
Je ziet 3 vakjes en daaronder 1 wijd vakje.

De 3 vakjes zijn van links naar rechts A B en C.
Vakje A is de basis, dat is hoe de code is zonder local en remote te mergen.
Vakje B zijn de local changes. 
en Vakje C zijn wat je remote binnen haalt.

Dat wijde vakje is hoe de code eruit komt te zien met de changes.

Bovenin de toolbar zie je wat pijltjes. Die kan je gebruiken om tussen de conflicten te springen.
Ikzelf kies ervoor om helemaal naar het eerste conflict te gaan met het pijltje met het streepje erboven.

Als de binnengehaalde verandering de juiste verandering is, dan klik je op C om die binnen te halen.
Als jouw verandering de juiste verandering is, dan klik je in de toolbar op B.
Als geen van beide de juist verandering is, dan klik je op A.
Als zowel de binnengehaalde als jouw verandering juist zijn, dan klik je op zowel B als C.

vervolgens kijk je in het wijde vakje of je de gewenste uitkomst hebt en klik je op het volgende pijltje om verder te gaan.
Zo ga je alle conflicten af.
Als je alle conflicten hebt gehad klik je op het icoon van de floppy disk om de veranderingen op te slaan en sluit je kdiff3 af.

Dit is misschien de eerste keer een beetje verwarrend, maar als je dit eenmaal onder knie hebt, zal je zien dat merge conflicts helemaal niet meer zo spannend zijn.


## Branches

Een goede manier om samen te werken is doormiddel van branches.
Het is bijna nooit een goed idee om met z'n allen in de master branch te werken. 
In de ideale wereld heb je:
Een master branch: voor stable releases
Dev Branch: hier komt iedereens werk samen
Feature branch: Als jij voor je team aan een functionaliteit gaat werken, al is het alleen al voor styling, dan is het slim om een eigen branch te maken.

![branchen](https://jlord.us/git-it/assets/imgs/branches.png)

Door in branches te werken voorkom je dat je niks hebt om te laten zien als er iets kapot is.
Hierdoor voorkom je dat problemen onvindbaar worden omdat iedereen door elkaar werkt.

### hoe doe je dit?

Om een branch te maken gebruik je de command:
`git checkout -b <NAAM VAN JE BRANCH>`\
je word gelijk in je nieuwe branch gestopt.

Nu kan je groepje nog niet meteen bij je branch.
Dus je moet je branch nog pushen.

```git
git add .
git commit -m "Just made an awesome new branch"
git push origin <NAAM VAN NIEWE BRANCH>
```
En boem, nu staat je nieuwe branch online.

Als je de branch van je teammate binnen wilt halen doe ik altijd het volgende:

Ik begin met `git fetch`
Dan krijg ik de naam te zien van de nieuwe branch.\
vervolgens doe ik\
`git checkout -b <de naam van je teammates branch>`\
om een nieuwe branch aan te maken (deze hebben nog niet het werk van je teammate)
en vervolgens doe ik `git pull` om het werk van me teammate binnen te halen.

Wanneer je klaar bent met het werken aan je feature, dan kan je je werk met de volgende commando's samen voegen in het werk:

1. je gaat naar de gewenste branch bijvoorbeeld 'Dev'.\
`git checkout dev`

2. Je merged deze branch met jouw branch.\
`git merge feature-shoppingcard`

3. Je pushed de merge. (je hoeft geen git add . en git commit te gebruiken. Wanneer je je branches merged maakt git daar automatisch een commit message van.)\
`git push origin dev`

Tada! 🎉  je bent nu de koning(in) in het gebruiken van branches.
## Code conventions
Elke programmeur schrijft anders. Dat is niet zo erg, maar als je samenwerkt kant dit best verwarrend zijn.
Daarom maken programmeurs samen afspraken wat een gewenste schrijfstijl is.
Zoiets noemen we code conventions.

Elke taal heeft net andere conventions. En om eerlijk te zijn is er niet een goed of fout in dit onderwerp, zolang je met je team op dezelfde lijn zit. 

Afspraken kunnen gaan over tabs vs whitespaces.
betekenisvolle comments.
Variabel namen.
functie namen.
camelcase vs pascalcase.
operators.
het gebruik van ++.

Ik zou zeker aanraden om naar [dit](https://www.crockford.com/code.html) artikel te kijken. 
Dit is hoe afspraken eruit zouden kunnen zien.

### Eslint
Het is super gemakkelijk om uitzonderingen te maken met dit soort conventies. Daarom raadt ik [Eslint](https://eslint.org/) aan.
Met Eslint kan je de regels die je met je groepje maakt in een configuratie bestand zetten.
Je kan er dan voor zorgen dat mensen die zich niet aan de regels houden een warning krijgen of zelfs een error, waardoor ze niet meer verder komen.

Als je eslint in de client hebt geinstalleerd kan je zien of je code voldoet door.\
`eslint <bestand>`\
Eslint geeft dan aan of er problemen zijn en hoe je deze het beste op kan lossen.

Sommige code editors hebben de mogelijkheid om een eslint plugin te installeren.
Dit raadt ik aan, zodat je tijdens ontwikkeling al foutmeldingen vermeldt krijgt.
[VS code eslint plugin](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

## Pair programming
Pair programming is precies zoals het klinkt.
Je gaat samen achter een computer werken.
Dit klinkt misschien minder efficient, maar dit is niet altijd helemaal waar.

Pair programming brengt veel voordelen met zich mee.
* Het is leuk
* Je weet allebei hoe de functionaliteit gebouwd is. 
* 2 hoofden zijn beter dan 1.
* Je denkt vanuit verschillende perspectieven.
* Er ontstaan minder fouten.
* Een goede manier van kennis overdragen.

Dit is zeker het proberen waard als je een keertje vastloopt met z'n tweeen. 
En zet vooral een lekker achtergrond muziekje op.

Omdat de een aan het werk is, betekent dat niet dat de ander niks moet gaan lopen doen.
De ander die meekijkt kan *meehelpen* met googlen, of problemen uit te schetsen.

Met de pandemie is het een stuk lastiger om samen te live coden, dus hier wat aanraders.

### Teamviewer.
Met teamviewer kan je tijdelijk op elkaar computer inbreken.
Je kan dan meekijken met wat de ander doet en zelfs de muis en toetsenbord van de ander overnemen.

### Discord.
Ik ben zelf niet een grote fan van discord, maar mijn klasgenoten wel.
Op discord kan je je scherm delen en kan meer dan 1 persoon met je meekijken.
overnemen van je muis en toetsenbord gaat hier helaas niet.

### Live share
Wel eens google documenten gebruikt?
[Live share](https://visualstudio.microsoft.com/services/live-share/) van microsoft lijkt hier heel erg op.
Je kan gebruikers uitnodigen om in jouw code editor samen te werken, en je kan zelfs je terminal delen met andere gebruikers.
Je kan zelfs zien wie aan welke regel zit te werken.

## Honorable mentions.

### Git lens
in vs code heb je een plugin genaamd [git lens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens). Je kan zien wie welk stukje code heeft geschreven en wanneer dat was.
super handig als je wilt weten wie jou code gesloopt heeft.

### Github
Werk je met je groepje op Github?
Houdt dan al je werk bij elkaar.
IPV dat je een trello board of Jira board aanmaakt, overweeg om gebruik te maken van Github projects. 

### Plugins
Als jij of je teamgenoten gebruik maken van handige plugins die invloed hebben op je workflow, deel die dan met elkaar.
Stel je maakt gebruik van een TODO plugin. Dan is het misschien handig als jouw teamgenoot hier ook gebruik van kan maken.

# Conlusie
Al met al, van al de punten die ik hier benoemd heb, geloof ik er oprecht in dat als je dit beheerst dat je een fijn persoon zal zijn om mee samen te werken. Een goede samenwerking kan ervoor zorgen dat je hele vette projecten kan opbouwen en een hoop tijd kan besparen tijdens de samenwerking.

Als er nog handige tools of methodes zijn die hier zeker bij horen, dan hoor ik het graag en zou ik het super tof vinden als je [hier](https://github.com/Ramon96/weekly-nerd-1920/issues) een issue van kan maken.


## Gebruikte bronnen
[http://kdiff3.sourceforge.net/](http://kdiff3.sourceforge.net/)\
[https://stackoverflow.com/questions/33308482/git-how-configure-kdiff3-as-merge-tool-and-diff-tool](https://stackoverflow.com/questions/33308482/git-how-configure-kdiff3-as-merge-tool-and-diff-tool)\
[https://guides.github.com/introduction/flow/](https://guides.github.com/introduction/flow/)\
[http://jlord.us/git-it/challenges/branches_arent_just_for_birds.html](http://jlord.us/git-it/challenges/branches_arent_just_for_birds.html)\
[https://www.crockford.com/code.html](https://www.crockford.com/code.html)\
[https://eslint.org/](https://eslint.org/)\
[https://stackify.com/pair-programming-advantages/](https://stackify.com/pair-programming-advantages/)\
[Live share](https://visualstudio.microsoft.com/services/live-share/)
[git lens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)