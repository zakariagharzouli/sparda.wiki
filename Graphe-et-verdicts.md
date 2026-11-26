# Comprendre le graphe et les verdicts de SPARDA

## Du code au verdict

~~~mermaid
flowchart LR
    A[Sources du backend] --> B[Routes et comportements reconnus]
    B --> C[Unified Behavior Graph]
    C --> D[Preuve et couverture]
    C --> E[Comparaison à une référence]
~~~

Le graphe relie les faits reconnus sur les routes aux gardes, entrées et effets associés, avec provenance lorsque les analyseurs l’établissent. Le dépôt décrit la sérialisation sous SBIR dans `.sparda/ubg.json`.

## Vérifier un résultat

| Indication | Lecture du verdict |
| --- | --- |
| PROVEN | Les obligations décrites sont établies dans le périmètre analysé. |
| PROVEN (PARTIAL) | Une partie du comportement reste hors de la couverture de preuve. |
| NOT_PROVEN | Les obligations rapportées ne sont pas établies. |
| PREMISE NOT VERIFIED | Une prémisse nécessaire sur le périmètre a échoué. |

Lorsque le résultat est inattendu, retrouver d’abord la route dans le rapport, ouvrir les sources associées et comparer les entrées, gardes et effets à la référence. Vérifier ensuite les zones dynamiques ou non couvertes et les tests applicatifs correspondants.

## Reproduction du gate local

Depuis le clone avec les dépendances installées, exécuter `npm run wedge`. Le scénario contrôlé compare un backend de référence à une modification et expose le résultat du gate. Exécuter `npm test` pour lancer la suite du dépôt. Les indications de prise en charge évoluent avec les analyseurs, consulter les guides de la version utilisée.

[Guide SPARDA](https://github.com/zakariagharzouli/sparda/blob/main/docs/SPARDA-EXPLIQUE.md) · [Spécification SBIR](https://github.com/zakariagharzouli/sparda/blob/main/docs/SBIR_SPEC_V1.1.md) · [Série visuelle avec les états du rapport](https://github.com/zakariagharzouli/sparda/tree/main/assets/technical-series)
