# Rhiven — Compatibilité Lux

**19 décembre 2026 · NEFARAM-Rhiven · Skyrim SE 1.6.1170 · SSEEdit 4.1.5f**

`RHI_Nefaram_Lux_Compatibility_Patch.esp` · ESP avec flag ESL · **148 CELL** · contrôle SSEEdit réussi · rendu en jeu à confirmer.

## Origine et portée

En contrôlant Captive Player et Captive Followers, nous avons constaté que certaines cellules intérieures perdaient leur modèle d’éclairage Lux. Dans `BloodletThrone01`, par exemple, les réglages Lux disparaissaient déjà avec O Skyrim Has Insane Traps. Les plugins suivants, dont Synthesis_Food, reprenaient ces valeurs. Régénérer Synthesis pouvait donc reproduire la perte.

Le patch reprend la dernière version de chaque CELL avant le patch Rhiven et y rétablit les champs retenus depuis la source Lux identifiée. Il ne corrige ni les dialogues de Captive Player ni les objets placés, et ne remplace pas `RHI_CaptiveFollowers_Nefaram_Patch.esp`.

## Lots et champs

| Lot | CELL ajoutées | Total | Traitement |
|---|---:|---:|---|
| 1 | 38 | 38 | Modèle d’éclairage LTMP, éclairage XCLL et espace image XCIM |
| 2A | 10 | 48 | Même sélection de champs |
| 2BC | 6 | 54 | Même sélection de champs |
| 2D1 | 61 | 115 | Trois champs Lux et région météo XCCM absente. Restauration de Show Sky uniquement si la différence de DATA correspond au cas prévu |
| 2D2 | 5 | 120 | Trois champs Lux. Conservation de DATA et XCCM du gagnant |
| 3 | 28 | 148 | Même règle conservatrice, hors Lakeview Manor |

Les paramètres d’eau du gagnant (XCLW, XWEM, XCWT) sont à conserver. Pour le lot 2D2, les écarts concernent Has Water dans `BrokenTowerRedoubt01` et `FortFellhammer02`, et la région météo dans `CronvangrHall01`, `ChillwindDepths01` et `BlackreachSewer01`.

## Installation et dépendances

Dans MO2, le fichier se trouve dans **xEdit Output**. Dans le panneau Plugins, le charger après les sorties Synthesis, DynDOLOD et Occlusion, avant le groupe FWMF. Vérifier la dernière colonne de chaque CELL concernée dans SSEEdit.

Masters relevés dans le File Header : `Skyrim.esm`, `Lux.esp`, `Dawnguard.esm`, `Dragonborn.esm` et `troublesofheroine.esp`. Ce dernier est requis pour les deux cellules du lot 3, `AAAWomenTorment` et `AAAWomenTormentBasement`. En cas de retrait de ce mod, revoir ces overrides avant de réactiver le patch.

## Contrôles du 19 décembre

- **Check for Errors** sur le patch : 149 enregistrements traités, 0 erreur.
- **Audit global** : 2 459 CELL uniques, dont 1 383 avec historique Lux. Les pertes de LTMP Lux passent de 150 à 2. Aucune erreur d’analyse.
- **Deux exceptions volontaires** : `BYOHHouse1Falkreath` et `BYOHHouse1FalkreathBasement`. Conserver l’éclairage choisi dans le FOMOD de Lakeview Manor.
- **Écart secondaire inchangé** : `IvarsteadVilemyrInn` (00013A5C). LTMP Lux reste présent. XCLL et XCIM diffèrent de la source Lux dans Synthesis_Food. Examiner séparément si le rendu pose problème.
- **En jeu** : contrôler progressivement l’éclairage, le brouillard et l’eau au fil des visites. L’audit ne valide pas le rendu visuel.

Rapports de référence : `Rhiven_Audit_Lux_Global_20261219_115359.txt` et `Rhiven_Audit_Lux_Global_20261219_135520.txt`.

## Maintenance et retour arrière

1. Avant une mise à jour ou une régénération, sauvegarder le patch et l’ordre des plugins. Pour comparer les données en amont, examiner le dernier override précédant le patch.
2. Après régénération, vérifier les masters et le placement du patch. Comparer les nouvelles valeurs hors éclairage avec celles du patch, en particulier FULL, DATA et les champs d’eau. Un ancien override peut masquer une évolution même si LTMP reste correct.
3. Relancer Check for Errors et `Rhiven_Audit_Lux_Global.pas` avec le profil complet. Comparer les identifiants des exceptions au bilan ci-dessus. Les scripts de création exigent un état initial précis. Ne pas les rejouer sur les 148 CELL existantes.
4. Pour isoler une régression, désactiver uniquement ce plugin sur un profil de test, après vérification des dépendances. Pour revenir à la version précédente, restaurer la copie et son ordre de chargement.

Voir aussi [Captive Player](../06%20-%20GAMEPLAY/Captive%20Player.md) et [Captive Followers](../06%20-%20GAMEPLAY/Captive%20Followers.md).
