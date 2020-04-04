## Préparer votre poste de travail

### 1. Sauvegarder vos modifications et revenir à la dernière révision officielle

Au cas où vous auriez fait des modifications hors-commits et/ou de nouveaux commits (dans une branche) ou encore que vous auriez fait un clone il y a longtemps :

    git stash
    git checkout v7
    git pull

Normalement `git status` doit vous dire : 

    On branch v7
    Your branch is up to date with 'origin/v7'.

### 2. Lancer une version modifiable de Porphyry

    npm start

### 3. Mettre en place son environnement de test

#### Vous utilisez "Docker Toolbox" (sous Windows Home) ?

Affichez l'adresse IP de votre machine du point de vue de votre machine virtuelle : 

    ipconfig

L'adresse se trouve dans la section `Carte Ethernet VirtualBox` à la ligne `Adresse IPv4`. Si elle est différente de `192.168.99.1`, il faudra par la suite remplacer cette dernière par la véritable adresse. 

Lancez le résultat de la commande suivante :

    docker run --rm --volume "$(pwd)":/app --tty --env APP_HOST="http://192.168.99.1:3000" benel/cucumber-capybara --retry 2

Normalement certaines étapes doivent prendre quelques secondes et passer au "vert". Les scénarios peuvent être en réussis (`passed`), en attente d'implémentation (`pending`), instables (`flaky`), mais pas échoués (`failed`).

Une fois que cela fonctionne, créez un alias (sans l'option `retry`) : 

    alias cucumber='run --rm --volume "$(pwd)":/app --tty --env APP_HOST="http://192.168.99.1:3000" benel/cucumber-capybara'

#### Vous utilisez un docker plus "standard" ?

Lancez le résultat de la commande suivante :

    docker run --rm --volume "$(pwd)":/app --tty --env APP_HOST="http://$(hostname):3000" benel/cucumber-capybara --retry 2

Normalement certaines étapes doivent prendre quelques secondes et passer au "vert". Les scénarios peuvent être en réussis (`passed`), en attente d'implémentation (`pending`), instables (`flaky`), mais pas échoués (`failed`).

Une fois que cela fonctionne, créez un alias (sans l'option `retry`) : 

    alias cucumber='docker run --rm --volume "$(pwd)":/app --tty --env APP_HOST="http://$(hostname):3000" benel/cucumber-capybara'

## Expérimenter le cycle de développement guidé par les tests
## Expérimenter les tests automatisés d'interfaces utilisateurs