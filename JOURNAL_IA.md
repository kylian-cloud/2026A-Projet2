# Journal d'utilisation de l'IA

> Au moins 5 entrées. Au moins une entrée doit montrer une vérification qui a changé une décision.

## Partie A — Kylian (données, validation des saisies, tests des données, documentation)

| # | Outil | Ce que nous avons demandé | Réponse reçue | Vérification faite (documentation, test, exécution) | Décision (gardé, modifié, rejeté) |
|---|---|---|---|---|---|


## Partie B — Aziz (modèle, historique, point d'entrée, tests du modèle)

<table>
<thead>
<tr><th>#</th><th>Outil</th><th>Ce que nous avons demandé</th><th>Réponse reçue</th><th>Vérification faite (documentation, test, exécution)</th><th>Décision (gardé, modifié, rejeté)</th></tr>
</thead>
<tbody>
<tr><td>9</td><td>Codex</td><td>Compléter l'entraînement du modèle et l'encodage de <code>POS</code>.</td><td>Pipeline scikit-learn avec <code>RandomForestRegressor</code> et <code>OneHotEncoder</code>; comparaison à <code>DummyRegressor</code> avec la RMSE.</td><td>Catégories POS repérées dans le CSV; tests de la RMSE et de la reproductibilité ajoutés, mais non exécutés.</td><td>Gardé; tests à exécuter après l'intégration.</td></tr>
<tr><td>10</td><td>Codex</td><td>Définir la sauvegarde et le rechargement du modèle.</td><td>Pipeline enregistré avec <code>joblib</code>; métadonnées enregistrées en JSON.</td><td><code>DECISIONS.md</code> lu : le JSON doit contenir les variables, la cible, le modèle et la métrique; le format a été adapté en conséquence.</td><td>Modifié pour suivre le format décidé.</td></tr>
<tr><td>11</td><td>Codex</td><td>Compléter l'historique CSV, l'interface et le point d'entrée.</td><td>Ajout et lecture du CSV; affichage de la prédiction et de son graphique; commandes pour entraîner ou lancer Streamlit.</td><td><code>git diff --check</code> réussi. Tests non exécutés; l'intégration dépend encore de la partie A.</td><td>Gardé; validation complète à faire après l'intégration.</td></tr>
</tbody>
</table>
