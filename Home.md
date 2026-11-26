# SPARDA

[Lire le graphe et les verdicts](https://github.com/zakariagharzouli/sparda/wiki/Graphe-et-verdicts)

Analyse statique locale des backends. SPARDA compile le comportement reconnu par ses analyseurs en un **Unified Behavior Graph** (UBG). Les commandes de preuve, de validation et de comparaison lisent ce graphe.

## Démarrer

Dans le dossier d’un backend pris en charge, afficher d’abord les options du paquet puis explorer les routes et le graphe détectés.

~~~sh
npx sparda-mcp --help
npx sparda-mcp ubg
npx sparda-mcp prove
npx sparda-mcp apocalypse
~~~

Depuis un clone du dépôt, après installation des dépendances, lancer l’exemple pédagogique et la suite de tests.

~~~sh
npm run wedge
npm test
~~~

## Lire les résultats

1. Vérifier la liste des routes reconnues et la couverture présentée dans le rapport.
2. Consulter les gardes, effets et invariants que le graphe a pu relier à leurs sources.
3. Lire le verdict avec son périmètre. **PROVEN (PARTIAL)** signifie que le verdict concerne une partie du comportement. **PREMISE NOT VERIFIED** signale qu’une prémisse nécessaire a échoué.
4. Pour comparer une version de référence à un changement, armer le gate sur l’état de référence avec `sparda gate --arm`, puis utiliser le mode prévu pour son environnement. Voir le guide du dépôt pour la configuration des hooks.

## Ressources

- [Guide français](https://github.com/zakariagharzouli/sparda/blob/main/docs/SPARDA-EXPLIQUE.md)
- [Spécification SBIR](https://github.com/zakariagharzouli/sparda/blob/main/docs/SBIR_SPEC_V1.1.md)
- [Série technique illustrée](https://github.com/zakariagharzouli/sparda/tree/main/assets/technical-series)
- [Résultats de compilation des routes](https://github.com/zakariagharzouli/sparda/blob/main/bench/route-proof.json)
- [Paquet sparda-mcp](https://www.npmjs.com/package/sparda-mcp) · [Dépôt](https://github.com/zakariagharzouli/sparda)

Les résultats du benchmark de compilation comptent les routes reconnues. Le rapport de preuve établit séparément le verdict et la couverture.

**English.** Start by inspecting the behavior graph and coverage. Read each verdict within its supported scope. The repository includes the command reference, the local edit-gate example and the SBIR specification.
