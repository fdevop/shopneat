---
title: ShopNeat
---

# ShopNeat

ShopNeat est une application iPhone de recettes, de semainier et de liste de courses. On y importe une recette depuis une adresse web, un texte collé ou une photo de livre. L'app la range en ingrédients et en étapes, on planifie ses repas de la semaine, et elle en tire une liste de courses aux quantités additionnées.

L'application est **en cours de développement** et n'est pas encore diffusée.

## Ce que l'application envoie sur Internet

ShopNeat fonctionne sans réseau, sans compte et sans mesure d'audience. Aucune donnée sur la personne qui l'utilise ne quitte l'iPhone.

L'app ne touche le réseau que sur un geste de l'utilisateur ou selon un réglage qu'il a choisi :

- **Import par adresse** : la page de la recette est téléchargée, et seulement elle.
- **Photos libres** : le titre de la recette, ou une partie de ce titre, est envoyé à [Wikidata](https://www.wikidata.org), [Wikimedia Commons](https://commons.wikimedia.org) et [Openverse](https://openverse.org) pour proposer des photos sous licence libre, créditées à leurs auteurs.
- **Créateurs suivis** : l'app lit les flux publics (YouTube, blogs) des créateurs que l'utilisateur a choisi de suivre.
- **Navigateur intégré** : les sites que l'utilisateur ouvre lui-même.
- **Contenus ShopNeat** : l'app lit les listes publiques de ce site ([`suggestions.json`](suggestions.json), [`recettes.json`](recettes.json), [`semaines.json`](semaines.json)) et leurs photos, pour proposer des créateurs, des recettes et des semaines toutes prêtes. C'est une simple lecture, sans rien envoyer ; l'utilisateur peut la couper dans Moi.

Chaque requête vers Wikimedia porte l'en-tête `User-Agent: ShopNeat/<version> (https://fdevop.github.io/shopneat/)`, comme le demande la [politique de Wikimedia](https://foundation.wikimedia.org/wiki/Policy:Wikimedia_Foundation_User-Agent_Policy).

## Contact

Pour une question ou un problème, y compris de la part des équipes de Wikimedia ou d'Openverse : [ouvrir une discussion](https://github.com/fdevop/shopneat/issues).
