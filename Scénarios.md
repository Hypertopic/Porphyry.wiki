Ce TP (à faire en binôme) est la première étape (parmi trois) d'un **livrable que vous devrez rendre au plus tard le 17 mars 2019**.

Même si les scénarios d'usage ont vocation à être définis *avant* l'implémentation d'un logiciel (voire même avant la conception des interfaces), il arrive couramment qu'on les définisse *après* : 

- pour améliorer la gestion de la qualité d'un projet existant, 
- pour se familiariser avec le logiciel à améliorer (lors par exemple d'un recrutement),
- pour se familiariser avec la syntaxe et les outils de définition des scénarios.

C'est votre cas ! Pendant tout le semestre, vous allez rejoindre le collectif *Hypertopic* et allez contribuer à l'amélioration du logiciel *Porphyry*. Vous travaillerez en plusieurs équipes, chacune dans un domaine d'application très différent (avec des "parties prenantes" différentes, travaillant à l'UTT ou à l'extérieur).

# S'approprier les scénarios existants et le logiciel

Dans différents onglets :

  - ouvrez le [site vitrine du collectif Hypertopic](https://hypertopic.github.io), lisez la page d'accueil puis la page de présentation du logiciel "Porphyry",
  - suivez à partir de la page de Porphyry le lien de démonstration,
  - ouvrez les [scénarios](https://github.com/Hypertopic/Porphyry/tree/v7/features) (fichiers se terminant par `.feature`) créés par les étudiants l'an dernier.

Le logiciel Porphyry est très générique : il permet de classifier tout ce que l'on veut. La démonstration concerne son usage pour des œuvres d'art anciennes : les vitraux du département de l'Aube.

Suivez les scénarios sur le site de démonstration (comme s'il s'agissait d'un manuel d'utilisation). Pour chacun de ces scénarios, évaluez sa qualité : 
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