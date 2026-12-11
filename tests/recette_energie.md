# Fiche de recette — énergie

| Scénario | Résultat attendu | Résultat observé | Verdict |
|---|---|---|---|
| Rejeu du CSV d’essai, graine 42 | Trois relevés transmis via MQTT/TLS et stockés avec leur horodatage d’origine | Trois confirmations MQTT/TLS et trois confirmations InfluxDB à 12 h 15 UTC, le 8 décembre 2026 | Réussi |
| Mesures normales (`fixtures/mesures-normales.csv`) | Trois mesures stockées à 10 h UTC | InfluxDB confirme 800 W, 600 W et 900 W pour les trois compteurs | Réussi |
| Valeur impossible (`fixtures/valeur-impossible.csv`) | Un incident au statut `invalide` et aucun point dans `mesures` pour le relevé à -500 W | MQTT/TLS confirme la réception à 10 h 05 UTC. InfluxDB contient le détail et le statut du même incident, sans point dans `mesures` | Réussi |
| Pic de puissance (`fixtures/pic.csv`) | Avec un seuil de test de 1 000 W, ouvrir un incident à 1 500 W, garder le même incident à 1 600 W, puis le résoudre au retour à 1 000 W | Jeu de test prêt. Détection du pic absente de la version examinée. Le scénario n’a pas été exécuté sur la pile locale | À rejouer après intégration |
| Silence d’un compteur (`fixtures/silence.csv`) | Avec un délai de test de 20 minutes, ouvrir un seul incident `silence` pour `cpt-b1-01` à 11 h 20 UTC, puis le résoudre à 11 h 30 avec le même `incident_id`. Les deux autres compteurs restent actifs | Jeu de test prêt. Détection du silence absente de la version examinée. Scénario non exécuté sur la pile locale | À rejouer après intégration |
| Puissance au-dessus du plafond (`fixtures/au-dessus-du-plafond.csv`) | Avec un plafond de 20 000 W, le relevé à 25 000 W doit produire un incident `valeur_impossible` au statut `invalide`, sans point dans `mesures` pour le même compteur au même instant. | Sur le commit `9cb4608`, MQTT/TLS a reçu le relevé de `cpt-b1-01` le 8 décembre 2026 à 10 h 10 UTC. InfluxDB contient l’incident attendu et aucun point dans `mesures`. Preuve : `preuve-anomalies-recette-propre.txt`. | Réussi |
## Commandes de reproduction

Suivre le README pour le démarrage de la pile, la préparation de Python et
l’emplacement des ressources. Exécuter les commandes depuis la racine du dépôt.

### Mesures normales et essai avec la graine 42

Le test rapide vérifie uniquement le premier horodatage du CSV. Il exige
un relevé de chacun des trois compteurs à cet instant.

```powershell
& .\.venv\Scripts\python.exe .\tests\recette_rejeu.py --env-file .env --csv .\tests\fixtures\mesures-normales.csv
```

Pour reproduire l’essai de démarrage à la graine 42, passer à `--csv`
le chemin du CSV d’essai correspondant. Utiliser une pile de test où
les points du premier instant ne sont pas déjà présents.

### Pic et valeurs impossibles

Lancer séparément chaque scénario. Pour le pic, régler le seuil de test
de `cpt-b1-01` à **1 000 W**. Le seuil de référence du contrat est **6 000 W**.
Pour les deux valeurs impossibles, utiliser le plafond de **20 000 W**.

```powershell
# Choisir un fichier : pic.csv, valeur-impossible.csv ou au-dessus-du-plafond.csv
$scenario = 'pic.csv'
$ca = Join-Path ([System.IO.Path]::GetTempPath()) 'smart-campus-recette-ca.crt'
docker compose cp mosquitto:/mqtt-ca/ca.crt $ca
$port = ((docker compose port mosquitto 8883) -split ':')[-1]
$motDePasse = docker compose exec -T mosquitto printenv MQTT_CPT_B1_01_PASSWORD
& .\.venv\Scripts\python.exe .\ressources\rejeu.py --fichier ".\tests\fixtures\$scenario" --hote localhost --port $port --cafile $ca --utilisateur cpt-b1-01 --mot-de-passe $motDePasse
Remove-Variable motDePasse
```

### Silence d’un compteur

La vérification de l’alerte attend le **rejeu complet** de `silence.csv`.
Suivre la procédure de rejeu complet du README pour envoyer les relevés
dans l’ordre du CSV. Vérifier une seule ouverture et une résolution avec
le même `incident_id`, tandis que les deux autres compteurs restent actifs.

## Preuves des essais sur la copie propre

Essais réalisés sur Windows avec Docker Desktop, au commit `9cb4608`.

- Graine 42 (`preuve-recette-propre.txt`) : trois lignes `MQTT/TLS OK`,
  puis trois lignes `InfluxDB OK` le 8 décembre 2026 à 12 h 15 UTC.
- Mesures normales (`preuve-mesures-normales-recette-propre.txt`) :

  ```text
  InfluxDB OK  cpt-b1-01  B1  2026-12-08T10:00:00Z  800 W
  InfluxDB OK  cpt-b1-02  B1  2026-12-08T10:00:00Z  600 W
  InfluxDB OK  cpt-b2-01  B2  2026-12-08T10:00:00Z  900 W
  ```

- Valeurs impossibles (`preuve-anomalies-recette-propre.txt`) : deux
  incidents `valeur_impossible` pour `cpt-b1-01`, à 10 h 05 UTC (−500 W)
  et à 10 h 10 UTC (25 000 W), tous deux au statut `invalide`.
  Aucun point dans `mesures` pour ce compteur à ces deux instants.
