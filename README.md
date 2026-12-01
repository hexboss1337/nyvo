# nyvo-tests

Les tests d'entrée de ma future école.
Un binaire par niveau, ce sont ceux du site, linux/amd64, statiques.

## Utilisation

`debutant`, `gris`, `expert` : les réponses du QCM en argument, une lettre (a à d) par question, collées.

    ./debutant abcdab

`remplissage`, `zoom`, `gravite` : lisent leur entrée sur stdin.

    echo test | ./remplissage

Code de retour 0 si admis, 1 sinon.
