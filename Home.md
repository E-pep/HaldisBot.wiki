Welcome to the HaldisBot wiki!

# Github Branches
De master branch moet **altijd** werkend zijn, zonder bugs. Dit wilt dus zeggen dat er geen delen van features of ongeteste zaken in gepusht mogen worden.

Om te experimenteren of een bepaalde feature te implementeren, worden branches gebruikt, een soort zijtak die begint in dezelfde status als de master, maar er dan los van komt. Achteraf kan deze terug in de master gemerged worden.

## Een branch creëren
Om een nieuwe branch _branchnaam_ te creëren:

`$ git branch branchnaam`

De branch _branchnaam_ is nu gecreëerd, maar we zitten er nog niet op te werken.

Om effectief te wisselen van branch:

`$ git checkout branchnaam`

Makkelijker is om deze twee tot één commando samen te nemen:

`git checkout -b branchnaam`

## Op de branch werken
Zoals gewoonlijk: _pulls_, _adds_, _commits_ en _pushes_.

## De branch mergen
Om de branch terug in de master te mergen:
* Laatste commits doen
* `git checkout master`
* `git merge branchnaam`
* Pushen naar de remote repository