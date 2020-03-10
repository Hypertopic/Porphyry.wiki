Même si les scénarios d'usage ont vocation à être définis *avant* l'implémentation d'un logiciel (voire même avant la conception des interfaces), il arrive couramment qu'on les définisse *après* : 

- pour améliorer la gestion de la qualité d'un projet existant, 
- pour se familiariser avec le logiciel à améliorer (lors par exemple d'un recrutement),
- pour se familiariser avec la syntaxe et les outils de définition des scénarios.

C'est votre cas ! Pendant tout le semestre, vous allez rejoindre le collectif *Hypertopic* et allez contribuer à l'amélioration du logiciel *Porphyry*. Vous travaillerez en plusieurs équipes, chacune dans un domaine d'application très différent (avec des "parties prenantes" différentes, travaillant à l'UTT ou à l'extérieur).

# S'approprier le logiciel à travers ses fonctionnalités et ses scénarios

Le logiciel Porphyry est très générique : il permet de classifier tout ce que l'on veut. La démonstration concerne son usage pour des œuvres d'art anciennes : les vitraux du département de l'Aube.

## Fonctionnalités

1. Ouvrez le [site vitrine du collectif Hypertopic](https://hypertopic.org), lisez la page d'accueil puis la page de présentation du logiciel "Porphyry",
2. Vérifiez que chaque fonctionnalité est formulée selon les deux critères donnés en cours.
3. Si la formulation d'une fonctionnalité n'est pas claire, notez pourquoi. Vous proposerez plus tard une meilleure formulation.

## Scénarios

Suivez dans deux onglets différents de votre navigateur : 
- le lien `Essayer en ligne`,
- l'entrepôt `Porphyry` sur GitHub.

Les scénarios, au format Gherkin, sont disponibles dans le dossier `features`.

Suivez le déroulement des scénarios sur le site de démonstration (comme s'il s'agissait d'un manuel d'utilisation). Pour chacun de ces scénarios, évaluez sa qualité : 
- Est-il bien rédigé pour les usagers et non pour l'équipe de développement ?
- Décrit-il bien un cas précis et réaliste ?
- Est-il "minimal" pour expliquer la fonctionnalité ou est-ce que certaines étapes ou données pourraient être supprimées ?
- Reste-t-il valable même si l'interface change mais que la fonctionnalité demeure ?
- Les conditions du scénario restent-elles valables si on suit le scénario plusieurs fois ? si on suit d'autres scénarios ?
- Les conditions du scénario restent-elles valables si on ajoute des données sur le serveur ?
- La fonctionnalité du scénario correspond-t-elle à une fonctionnalité "officielle" du logiciel ?

# Rédiger des scénarios pour une fonctionnalité existante

1. Dans la liste des fonctionnalités "officielles", repérez celles qui ne font encore l'objet d'aucun scénario. Choisissez-en une. 

2. Vérifiez que vous disposez de l'éditeur "Atom" sur votre ordinateur, sinon installez le. Dans les préférences d'Atom, **install**er les paquetages `language-gherkin-i18n`. Créez un fichier en `.feature`. 

3. En vous inspirant des scénarios et des critères de qualité vus plus haut), écrivez un scénario qui illustre la fonctionnalité choisie.

4. Faudrait-il d'autres scénarios pour illustrer d'autres cas du comportement de la fonctionnalité ? Lesquels ? 

5. Faites évaluer vos scénarios par un autre binôme. Corrigez vos scénarios en conséquence.