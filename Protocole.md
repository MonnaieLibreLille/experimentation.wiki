L'expérimentation vise à évaluer la faisabilité d'une version de test de la monnaie libre dans des réseaux d'échanges de biens et de services réels

# Description de la monnaie libre

| | Monnaie dette (euro) | SEL | Monnaie libre |
|-|----------------------|-----|---------------|
| Gérance | banques privées | admin sys ou utilisateurs | utilisateurs |
| Création | crédit / intérêts | nouveau membre ou injection arbitraire | périodique et équitable |
| Usage | 95% numérique, sous condition du gérant | web ou papier | 95% numérique, billet à usage unique |
| Compte | coûte/rapporte intérêt, RIB/IBAN | // | distribué et à vie |
| fraudes et fausse monnaie | oui | oui | non |
| inflation | oui | non | non |

Pour plus de détails, voir le [wiki de la formation](https://github.com/monnaielibrelille/formation/wiki)

# Cadre de l'expérimentation

Le logiciel [duniter](http://www.duniter.fr/), par le biais d'internet, permet à n'importe qui de lancer une monnaie libre n'importe où et n'importe quand.

Il est toujours en version de test utilisateur, mais le code ne changera pas avant la version de production prévue à la fin de l'année 2017.

Pour définir le cadre de l'expérimentation, nous nous inspirons de pratiques déjà existantes sur les [monnaies locales complémentaires](http://monnaie-locale-complementaire-citoyenne.net/) et sur le [SEL](https://fr.wikipedia.org/wiki/Syst%C3%A8me_d%27%C3%A9change_local)

## Risques

Comme toute expérimentation, les expérimentateurs sont les premiers aventuriers dans une expédition qui peut comporter des risques :

- cette monnaie de test est éternelle mais risque d'avoir moins d'utilisateurs que la future monnaie de production, car cette dernière va profiter de paramètres issus de cette expérimentation qui ne sont pas modifiables dans une monnaie libre.
- d'autres risques imprévus sont à prévoir, c'est pourquoi il est préférable d'utiliser la monnaie pour réaliser des petits échanges (nous déconseillons de changer tout un modèle économique d'une activité économique comme la production de biens).

Question: Faut-il prévoir un budget pour payer les gens afin de les inciter à participer ?

# Identification des réseaux d'échange

## concepts

Un réseau est constitué de
- membres : personne ou organisation offrant ou sollicitant des services ou des biens
- échanges orientées : offre de service ou de bien possibles d'un membre vers un autre membre. Cette offre est catégorisée par la nature de l'échange (pain, cours de guitare), et a à différentes instants, un poids qui correspond au montant de l'échange (5 unités de monnaie, etc.)
- puit : membre qui empêche la monnaie de circuler en ne sollicitant pas d'échanges.

## Pratique

- constituer des animateurs/formateurs qui vont sensibiliser les futurs membres sur la théorie de la monnaie par le biais du jeu [geconimicus](http://geconomicus.glibre.org/) et les former à [utiliser cesium, sakia et duniter](http://www.duniter.fr/utiliser/)
- cibler les échanges réels : la toile de confiance doit s'étendre vis à vis d'offres et de sollicitations d'échange réelles
  + échanges de services entre membres d'un espace de coworking
  + vente de pain entre un boulanger et ses clients et livraison de viennoiseries entre clients
- éviter les puits ? Tout nouveau participant doit offrir et solliciter 3 types d'échanges durant les deux premières semaines, mais il peut être intéressant de voir les puits qui se forment dans une utilisation sans règles

Pour aider les participants à identifier les échanges possibles, il peut être utile de [développer un annuaire de services et de biens comme le bon coin par exemple](https://github.com/MonnaieLibreLille/experimentation/issues/1)

### Gestion des membres

Le logiciel duniter utilise une toile de confiance pour fonctionner, où tout nouveau participant doit se faire certifier par X personnes qui sont à une distance d'au moins Y entre elles de par leurs certifications.

X et Y sont paramétrables.

Est-ce que cette toile de confiance est satisfaisante ? Il n'est pas possible d'avoir un système parfait, mais il faut tendre vers quelque chose qui contribue à un maximum d'équilibre monétaire pour tous. Et la marge est énorme comparé au système monétaire traditionnel.

La monnaie de test [gtest](http://gtest.duniter.fr) nécessite de passer par le forum pour se faire identifier et certifié par au moins trois personnes à distance d'au moins trois certificats les uns des autres, où chaque membre peut certifier une autre personne par jour, et la durée de vie des certificats est d'un mois (ce qui est particulièrement compliqué pour un réseau de plus de 100 personnes). Ce qui donne lieu à des durées de certifications d'au moins une semaine...

Question : [Doit-on utiliser cette monnaie, ou faut-il choisir d'autres paramètres pour l'expérimentation ?](https://github.com/MonnaieLibreLille/experimentation/issues/3)

# Évaluation

Il est important de pouvoir observer les échanges pour quantifier les critères suivants

- masse critique : à partir de combien d'utilisateurs la monnaie libre devient populaire ?
- fréquence de création de monnaie adéquate : journalière, hebdomadaire, etc. ?
- monnaie complémentaire ou euro v2 : types et montant des échanges appropriés à cette monnaie

Cette observation doit servir également à motiver les membres de la monnaie, ainsi que toute personne curieuse de voir l'évolution de l'expérimentation

Question : est-ce qu'il est possible de [récupérer ces informations à partir d'un serveur duniter](https://github.com/MonnaieLibreLille/experimentation/issues/2), ou bien on doit demander aux membres de nous fournir un compte rendu