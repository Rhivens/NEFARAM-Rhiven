# Environnement de développement Papyrus — retour d'expérience

**Date :** 9 décembre 2026  
**Statut :** bibliothèque de 222 PSC recensée, compilation complète non résolue ; contournement PEX validé statiquement.

## 1. Organisation

Mod MO2 dédié : Rhiven - Papyrus Compile Sources - developper, répertoire Source/Scripts. Il sert aux imports du compilateur et n'a pas vocation à être actif en jeu. Les fichiers PSC ne remplacent pas les PEX exécutés. Éviter de copier des binaires ou plugins de développement dans le profil courant.

Le compilateur et ses bibliothèques sont déjà présents dans Game Root/Papyrus Compiler. Ne pas installer le Creation Kit uniquement pour résoudre des sources manquantes : son compilateur a lui aussi besoin des dépendances.

## 2. Commande de référence

```powershell
$root = 'C:\JEUX\NEFARAM'
$mods = "$root\mods"
$compiler = "$root\Game Root\Papyrus Compiler\PapyrusCompiler.exe"
$flags = "$root\Game Root\Data\Source\Scripts\TESV_Papyrus_Flags.flg"
$imports = "$mods\Rhiven - Papyrus Compile Sources - developper\Source\Scripts"
$patch = "$mods\Slap da Butt - SkyrimSouls Fix 2.2.0 - Rhiven\Scripts"
$source = "$patch\Sources\_ButtSlap.psc"
$vanilla = Split-Path $flags -Parent
$sourceDir = Split-Path $source -Parent
$importPaths = "$sourceDir;$imports;$vanilla"
$log = "$env:USERPROFILE\Downloads\Papyrus_Compile.log"
& $compiler $source "-f=$flags" "-i=$importPaths" "-o=$patch" 2>&1 |
    ForEach-Object { $_.ToString() } |
    Set-Content -Path $log -Encoding UTF8

```

Vérifier les chemins avec Test-Path avant exécution. Ne pas confondre Source/Scripts, Scripts/Source et le dossier Sources choisi pour le patch. Les imports physiques permettent de travailler hors du VFS MO2. Utiliser un dossier de sortie temporaire pour les nouveaux essais si un PEX validé existe déjà.

## 3. Sources intégrées pendant la session

| Fournisseur | Sources / observations |
|---|---|
| Skyrim / SKSE | Bibliothèque existante et sources vanilla |
| powerofthree's Papyrus Extender | PO3_SKSEFunctions, Debris, FootstepSet, LightingTemplate, MaterialObject |
| Mod d'origine | _ButtSlapMFGRef |
| Extension 2.2.0 Main SL | _ButtSlapMCM (version correspondante) |
| SlaveTatsNG | SlaveTats et SlaveTatsNG |
| SLO Aroused NG | OArousedScript, slaconfigscr, slaInternalModules, slamainscr, slax et les autres PSC livrés |
| SexLab | Sources déjà disponibles ; deux erreurs de paramètres résolues par le réglage régional |
| SkyUI | SDK 5.1, SKI_ConfigBase et SKI_QuestBase |
| Devious Devices NG | Sources disponibles intégrées sans écraser celles déjà présentes ; dépendances encore manquantes |

SkyUI 5.2 SE fournit notamment des PEX dans son BSA ; les PEX ne suffisent pas pour compiler. Le SDK 5.1 officiel a fourni les signatures AddInputOption, SetInputDialogStartText et SetInputOptionValue qui manquaient dans la bibliothèque. Sauvegarder les anciens PSC avant remplacement. Source : https://github.com/schlangster/skyui/wiki#skyui-sdk

La compatibilité de l'ensemble des sources n'est pas certifiée : vérifier les versions des interfaces contre les PEX réellement installés. Ne pas remplacer des sources par des versions aléatoires ni installer un framework facultatif dans le jeu pour satisfaire le compilateur.

## 4. Piège du séparateur décimal Windows

Erreurs observées :
- sslThreadController.psc : incompatibilité des valeurs par défaut de CenterOnCoords avec sslThreadModel.
- SexLabFramework.psc : incompatibilité de NewThread entre états.

Les signatures examinées étaient identiques, notamment les valeurs flottantes 0.0 et 30.0. Sur Windows configuré en français, le symbole décimal était la virgule.

Solution observée : ouvrir intl.cpl, Paramètres supplémentaires, remplacer temporairement le symbole décimal par un point. Vérifier :

```powershell
Get-ItemProperty 'HKCU:\Control Panel\International' |
    Select-Object sDecimal,sThousand

```

Les deux erreurs ont disparu après cette modification. Ce constat est spécifique à l'environnement testé. Rétablir la valeur d'origine après les travaux.

## 5. Dépendances non résolues

Le compilateur analyse aussi des dépendances transitives de modules facultatifs. Les principaux groupes bloquants étaient Devious Devices (zadBaseEvent, zadBaseDeviceQuest, zadAssets, zadBenchmark, zadDeviousMagic, zadEventSlots, zadHeavyBondageQuestScript, zadPrebuildedExpressions et variantes du nom ReliableForceGreet), OStim (OActorUtil, OFurniture, OJSON, OLibrary, OSexIntegrationMain, OThread, OThreadBuilder, OUtils), VRIK, SLIF_Main et SexLabStatistics. XPMSELib.psc a été localisé dans XP32 Maximum Skeleton Special Extended/scripts/source, mais son intégration n'a pas été poursuivie.

Certains noms dans les erreurs sont des variables, pas des classes à rechercher. Ne pas confondre symptômes et dépendances racines.

```powershell
Get-Content $log | ForEach-Object {
    if ($_ -match '(?:unable to locate script|unknown type|variable)\s+([a-zA-Z_][a-zA-Z0-9_]*)') {
        $Matches[1]
    }
} | Sort-Object -Unique
(Get-ChildItem $imports -File -Filter '*.psc').Count

```

Résultat de l'inventaire : 222 sources. Ce nombre n'est pas un objectif universel ni une preuve que la bibliothèque est complète. À terme, organiser les imports par framework et version, et maintenir un manifeste des sources et licences.

## 6. Décision finale

Le correctif ne nécessitait que trois instructions supplémentaires. Plutôt que de poursuivre les dépendances, nous avons utilisé PapyrusAssembler.exe, déjà installé, pour désassembler, modifier, réassembler et comparer le bytecode. Voir [le guide PEX](PAPYRUS-PEX-SKYRIMSOULS-FIX.md).

Le compilateur PSC reste utile pour les créations et modifications complexes. La bibliothèque de 222 fichiers est conservée comme base de travail, non comme SDK certifié. Aucun PSC tiers ni outil Bethesda n'est redistribué dans cette documentation.
