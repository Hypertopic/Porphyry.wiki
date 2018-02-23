Même si les scénarios d'usage ont vocation à être définis *avant* l'implémentation d'un logiciel (voire même avant la conception des interfaces), il arrive couramment qu'on les définisse *après* : 

- pour améliorer la gestion de la qualité d'un projet existant, 
- pour se familiariser avec le logiciel à améliorer (lors par exemple d'un recrutement),
- pour se familiariser avec la syntaxe et les outils de définition des scénarios.

C'est votre cas ! Pendant tout le semestre, vous allez rejoindre le collectif *Hypertopic* et allez contribuer à l'amélioration du logiciel *Porphyry*. Vous travaillerez en plusieurs équipes, chacune dans un domaine d'application très différent (avec des "parties prenantes" différentes, travaillant à l'UTT ou à l'extérieur).

# Identifier les fonctionnalités actuelles

1. Consultez la [future version du site vitrine du collectif Hypertopic](https://hypertopic.github.io) et en particulier la page de présentation du logiciel "Porphyry".
2. Sur la page précédente, suivez le lien de démonstration. Le logiciel est très générique : il permet de classifier n'importe quoi. La démonstration concerne son usage pour des œuvres d'art anciennes : les vitraux du département de l'Aube.
Passez un peu de temps à comprendre le mode de navigation.
3. Les scénarios étant utilisés pour décrire des "fonctionnalités", repérez la liste des fonctionnalités disponibles. Vous les trouverez dans les tickets (`issues`) fermés (`closed`) de type "fonctionnalités" (`Feature`) ainsi que dans l'historique des contributions au code (dans les messages préfixés par `FEATURE`). Ajoutez les de manière collaborative dans [notre bloc-note partagé](https://mypads.framapad.org/mypads/?/mypads/group/if05-ez2rp778/pad/view/fonctionnalites-actuelles-de-porphyry-1644io7ew). Pensez à indiquer la référence de ticket ou l'identifiant de contribution.
4. Proposez une traduction dans la langue des usagers du logiciel (français).
5. Choisissez une des fonctionnalités (autre que la consultation du portfolio) et indiquez sous la fonctionnalité que vous vous chargez de l'écriture de ses scénarios.

# Décrire des scénarios

- Vérifiez que vous disposez de l'éditeur "Atom" sur votre ordinateur, sinon installez le. Dans les préférences d'Atom, **install**er les paquetages `language-gherkin-i18n`.
- Copiez-collez le code suivant dans Atom : 
```
#language: fr

Fonctionnalité: Consulter un portfolio

Contexte:
 Soit le point de vue "Histoire de l'art" rattaché au portfolio "vitraux"
 Soit le point de vue "Histoire des religions" rattaché au portfolio "vitraux"
 Soit le corpus "Vitraux - Bénel" rattaché au portfolio "vitraux"
 Soit le corpus "Vitraux - Recensement" rattaché au portfolio "vitraux"

Scénario: Consulter le portfolio spécifié dans la configuration

 Soit "vitraux" le portfolio spécifié dans la configuration
 Quand un visiteur ouvre la page d'accueil du site
 Alors le titre affiché est "VITRAUX"
 Et un des points de vue affichés est "Histoire de l'art"
 Et un des points de vue affichés est "Histoire des religions"
 Et un des corpus affichés est "Vitraux - Bénel"
 Et un des corpus affichés est "Vitraux - Recensement"

Scénario: Consulter le portfolio correspondant au serveur virtuel

 Soit "indéfini" le portfolio spécifié dans la configuration
 Quand un visiteur ouvre la page d‘accueil d‘un site dont l‘adresse commence par "vitraux."
 Alors le titre affiché est "VITRAUX"
 Et un des points de vue affichés est "Histoire de l'art"
 Et un des points de vue affichés est "Histoire des religions"
 Et un des corpus affichés est "Vitraux - Bénel"
 Et un des corpus affichés est "Vitraux - Recensement"
```
- Enregistrez le fichier avec `.feature` comme nom d'extension. À quoi correspondent les différentes couleurs ? À quoi correspondent les différentes parties de la structure du fichier ?
- Sur le site de test, mettez en évidence la fonctionnalité choisie.
- Identifiez l'événement, les données requises et les attentes suites à l'événement. Rédigez les avec la syntaxe ci-dessus (`Soit`, `Quand`, `Alors`).
- Si des cas très différents se présentent, décrivez plusieurs scénarios. Identifier le contexte commun aux différents cas.
- Faites évaluer vos scénarios par un autre groupe. Corrigez vos scénarios en conséquence.