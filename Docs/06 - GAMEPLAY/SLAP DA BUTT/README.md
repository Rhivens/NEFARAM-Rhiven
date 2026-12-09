# NEFARAM-Rhiven — Slap da Butt 2.2.0

**Date :** 9 décembre 2026  
**Environnement :** NEFARAM-Rhiven 17.3.8, Skyrim AE 1.6.1170, SKSE 2.2.8, MO2, ReSaver++ v96, SSEEdit et Pandora.  
**Statut :** préparation et contrôles statiques terminés ; validation fonctionnelle en jeu en attente.

> [!WARNING]
> L'auteur déconseille la migration de l'ancien plugin vers la version ESP-FE sur une partie existante. Cette procédure est un retour d'expérience expérimental, pas une garantie de compatibilité. Une nouvelle partie reste la solution prudente. Ne jamais écraser la sauvegarde de retour arrière.

## 1. Objectif et configuration

Migration de Slap da Butt SE (2.0.0 beta 1) vers l'extension Slap da Butt with Spank Tats 2.2.0, variante Main SL. L'extension n'était pas installée auparavant. Le mod de base fournit toujours les ressources et scripts non remplacés par l'extension. Le correctif historique SkyrimSouls + Scale Fix n'est pas compatible tel quel avec le nouveau script. Le réglage Scale Patch est maintenant présent dans la nouvelle version ; seul le contrôle de menu est reporté dans notre patch.

## 2. Sauvegardes et retrait de l'ancien plugin

1. Sauvegarder le profil MO2, modlist.txt, plugins.txt, loadorder.txt, les fichiers de configuration et la paire ESS/SKSE.
2. Dans le MCM d'origine, activer Suspend Mod et attendre quelques minutes hors menu dans une cellule calme. Créer une sauvegarde manuelle distincte (Save1034 dans ce test).
3. Avec ReSaver++ v96, effectuer d'abord une simulation ciblée. Ne pas supprimer globalement les instances orphelines.

```powershell
# Adapter les chemins et le nom de sauvegarde.
$root = 'C:\JEUX\NEFARAM'
$profile = "$root\profiles\Eleanor 17.3.8 - Naked Defeat"
$save = 'CHEMIN_COMPLET_SAVE1034.ess'
Set-Location "$root\tools\ReSaver PP v96"
.\resaverpp-cli.exe "$save" --remove-mod "ButtSlap.esp" --sources "$root\mods" --profile "$profile" --dry-run
```

Résultat du dry-run : 17 instances, 8 tableaux, 1 queued unbind, 6 ChangeForms, 4 définitions de scripts exclusives ; aucun thread, stack ou appel en attente ciblé. Une référence externe dans mcmunlockedmarkerscript devait devenir None. Vérifier ces résultats sur chaque sauvegarde : ne pas reproduire aveuglément les suppressions.

```powershell
.\resaverpp-cli.exe "$save" --remove-mod "ButtSlap.esp" --sources "$root\mods" --profile "$profile" -o "$profile\saves\Eleanor_TEST_ButtSlap_Removed.ess"
```

4. Vérifier la réouverture de la nouvelle ESS et la présence de sa co-save SKSE. Le filtre ButtSlap ne retournait plus ni instance ni ChangeForm.
5. Désactiver le mod original, son ancien patch et ses replacers audio. Ne pas encore activer la nouvelle extension. Régénérer Pandora (40 390 animations dans ce test).
6. Charger la sauvegarde nettoyée, accepter l'avertissement de plugin manquant, vérifier les déplacements, puis sauvegarder dans un nouveau slot. Le plugin disparaît alors de la liste de plugins de la sauvegarde. La référence MCM externe devient None.
7. Si la sauvegarde personnalisée apparaît dans un autre groupe de personnages, vérifier les filtres de sauvegardes. Conserver ESS et SKSE ensemble.

## 3. MCM Unlocked — menus fantômes

La suppression du plugin ne suffit pas toujours à retirer son ancien menu. Dans ce test, trois menus fantômes étaient visibles : Slap da Butt, Practical Defeat et Yamete Kudasai. La suppression des deux anciennes entrées dans le JSON utilisateur (après sauvegarde) n'a pas suffi.

Solution observée : ouvrir le MCM, utiliser Ctrl+R (MCM Unlocked), choisir **Reconstruire l'indexation**, et non Réinitialisation complète. Les trois menus fantômes ont disparu sans réinitialiser volontairement tous les réglages.

Créer une nouvelle sauvegarde de référence : Save1037. ReSaver++ : 2031 plugins, 215394 instances, 113653 ChangeForms, 14502 scripts, 6 threads, aucun message ni stack suspendu, 1 queued unbind. Trois anciens marqueurs MCM avec CREATED FORM MISSING ont été laissés en place, leurs scripts cibles étant encore valides et d'autres marqueurs présents. Ne pas supprimer un marqueur sur la seule base de son ancien FormID dynamique : celui-ci peut être réutilisé (FF0008D9 a été réattribué à un autre menu dans ce test).

## 4. Installation MO2

Ordre relatif du panneau gauche (du haut vers le bas) :

| Mod | État |
|---|---|
| Slap da Butt SE - Rhiven | ON |
| Slap da Butt with Spank Tats - Rhiven (Main SL 2.2.0) | ON |
| Slap da Butt - SkyrimSouls + Scale Fix Patch - Rhiven | OFF |
| Slap da Butt - SkyrimSouls Fix 2.2.0 - Rhiven | ON |
| Slap.Da.Butt_Revocalized-v1.2-Main.File - Rhiven | ON |
| Slap da Butt - Sound.03 Optional - Rhiven | ON |

Conserver les ressources nécessaires de SlaveTatsNG et du pack de marques déjà installé. Le nouveau patch doit gagner uniquement le conflit PEX visé. L'extension doit fournir ButtSlap.esp, ButtSlapTattoo.esp et _ButtSlapMCM.pex. La bibliothèque de sources de développement n'est pas nécessaire en jeu.

Voir [le correctif bytecode](PAPYRUS-PEX-SKYRIMSOULS-FIX.md) et [le journal de compilation](PAPYRUS-DEVELOPMENT-ENVIRONMENT.md).

## 5. Contrôles SSEEdit et SEQ

Les deux plugins sont ESL-flagged, Form Version 44, header 1.71. ButtSlap.esp : 25 records vérifiés, 0 erreur. ButtSlapTattoo.esp : 9 records vérifiés, 0 erreur. Les masters du second sont Skyrim.esm, ButtSlap.esp et SexLab.esm. Vérifier les VMAD gagnants et les propriétés nouvelles. Aucun ESP modifié localement.

### Changement des identifiants locaux

| Record | Ancien | Nouveau |
|---|---|---|
| Quête principale | 000D62 | 000D62 |
| MFGQuest | 004E09 | 00080C |
| MCMQuest | 00536C | 00080D |
| Marker002 | 003DE1 | 000809 |
| Idle | 008EA5 | 00080A |
| Package | 008EA6 | 00080B |
| Six globals | 0048A6, 0058CF, 00791C, 00A991, 00AEF4, 00B9B9 | 000810 à 000815 |

Les préfixes FE dépendent du load order ; ne pas les coder en dur dans un guide général.

Dans SSEEdit lancé via MO2, clic droit ButtSlap.esp > Other > Create SEQ File. Le fichier a été régénéré dans le chemin virtuel Data/Seq/ButtSlap.seq et, physiquement, dans le mod original. Fermer SSEEdit sans enregistrer de modification ESP. Redémarrer MO2 si la vue Data ne se rafraîchit pas.

```powershell
$seq = "$root\mods\Slap da Butt SE - Rhiven\Seq\ButtSlap.seq"
Get-Item $seq | Select-Object FullName,Length,LastWriteTime
Format-Hex -Path $seq
```

Résultat observé (12 octets) :
```
0C 08 00 01 0D 08 00 01 62 0D 00 01
```

Trois identifiants relatifs aux masters du plugin : 0100080C, 0100080D, 01000D62. Conserver le SEQ régénéré ; sauvegarder l'ancien avec le profil de rollback. Pas de SEQ séparé généré pour les simples overrides de ButtSlapTattoo.esp.

## 6. Pandora et validation en jeu

Génération terminée : 40 400 animations, 10,74 s, soit +10 par rapport à la phase de retrait.

- [x] Nettoyage ciblé et réindexation MCM.
- [x] Correctif PEX validé statiquement et copie vérifiée.
- [x] Contrôles SSEEdit, SEQ et Pandora.
- [ ] Confirmer que le séparateur décimal Windows et le mod de sources de développement ont été remis dans leur état normal.
- [ ] Charger Save1037, attendre hors menu, vérifier mouvements et absence d'A-pose.
- [ ] Vérifier apparition du MCM et nouveaux réglages, sans forcer une réinitialisation.
- [ ] Tester le déclenchement normal et l'absence de déclenchement dans les menus non bloquants de SkyrimSouls.
- [ ] Vérifier la reprise normale après fermeture du menu, cooldown, contrôles et sauvegarde/rechargement.
- [ ] Contrôler les logs Papyrus et une nouvelle sauvegarde dans ReSaver++.

En cas d'échec, revenir à la paire ESS/SKSE et au profil complet d'avant migration, y compris les versions originales des plugins, scripts, SEQ et sorties Pandora. Ne pas mélanger les deux états.

## 7. Conclusion provisoire

La préparation technique est réussie. La migration sur une partie existante et le comportement de la protection de menu ne sont pas encore validés en jeu. Aucun fichier binaire tiers n'est redistribué ici.
