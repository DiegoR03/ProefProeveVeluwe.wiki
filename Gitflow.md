# GitFlow

### Hoe werken wij met git?

### Wat voor conventions gebruiken wij voor de naamgeving van commits en branches? 

### Waar maken wij branches voor en wanneer worden deze weer gemerged? 
Wij maken voor elke feature een aparte branch aan. Pas als deze helemaal werken zonder bugs zullen deze gepushed worden naar develop

### Waar staat het eind product? En hoe behandelen wij een conflict?

### Wie is waar verantwoordelijk voor?
* Lead Artist: Lucas
* Lead Developer: Bob
* Scrum master: Noa
* Notulist: Diego
 

## Pull Request
Wij werken met pull requests vanuit github! Deze worden goedgekeurd door de Lead Developer of door een developer die niet heeft gewerkt aan die branch.

## Branches
Elke functie krijgt zijn eigen feature branch. Dit geldt dus voor elk apart kaartje in Trello. Al deze branches worden gebaseerd vanaf `develop` en niet vanaf `main`.
Op deze manier zorgen we voor orde binnen de repository zonder dan collega's in dezelfde branch zullen werken.

Deze krijgen ook allemaal een specifieke naam.<br/>
* De naam van een nieuwe branch is `feature#[kaartnummer]_naam_to_do`.
* De naam van een hotfix branch is `hotfix#[kaartnummer]_naam_to_do`.

## Hoe gaan wij om met grote files?
