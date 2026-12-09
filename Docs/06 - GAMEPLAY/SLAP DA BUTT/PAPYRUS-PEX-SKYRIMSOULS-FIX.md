# Correctif SkyrimSouls 2.2.0 — modification directe du PEX

**Date :** 9 décembre 2026. **Statut :** validation statique réussie, test en jeu à effectuer.

## 1. Objectif

Empêcher l'exécution de DoButtSlap lorsque Utility.IsInMenuMode() retourne True, avant toute modification du cooldown. Ne pas réintroduire l'ancien correctif d'échelle. Ce changement ne protège pas contre l'ouverture d'un menu après le début de la fonction ; la couverture effective des menus SkyrimSouls devra être testée.

Équivalent PSC à placer au début de la fonction existante :

```papyrus
If Utility.IsInMenuMode()
    Return
EndIf
```

Le compilateur PSC est bloqué par des dépendances transitives ; PapyrusAssembler permet ici une modification localisée du bytecode sans les sources des frameworks.

## 2. Préparation et cycle témoin

```powershell
$root = 'C:\JEUX\NEFARAM'
$assembler = "$root\Game Root\Papyrus Compiler\PapyrusAssembler.exe"
$work = "$env:USERPROFILE\Downloads\Papyrus_Assembler_Work"
$originalPex = "$root\mods\Slap da Butt with Spank Tats - Rhiven\Scripts\_ButtSlap.pex"
New-Item -ItemType Directory -Path $work -Force | Out-Null
Set-Location $work
Copy-Item -LiteralPath $originalPex -Destination '_ButtSlap.pex'
Copy-Item '_ButtSlap.pex' '_ButtSlap.ORIGINAL.pex'
& $assembler "_ButtSlap" -D
Copy-Item '_ButtSlap.disassemble.pas' '_ButtSlap.pas'
& $assembler "_ButtSlap" -V
Get-FileHash '_ButtSlap.pex','_ButtSlap.ORIGINAL.pex'
& $assembler "_ButtSlap" -D

```

Important : passer le nom sans extension à PapyrusAssembler. Avec ".pex", l'outil échouait avec Cannot open store for class. Ne pas utiliser -S (suppression du debug). La première génération conserve la taille de 13 369 octets mais change le SHA256, notamment en réordonnant les tables. Le diff brut n'est donc pas suffisant.

## 3. Comparaison normalisée

L'ordre des fonctions, variables, propriétés et la numérotation globale des labels peuvent changer. Le script suivant compare les blocs, normalise les références et définitions des labels de manière cohérente au sein de chaque fonction, ainsi que l'alignement des commentaires de ligne. Il ne suffit pas de supprimer les labels : les destinations des sauts doivent être préservées.

```powershell
function Get-PapyrusFunctions {
    param([string]$Path)
    $content = Get-Content -LiteralPath $Path -Raw
    $pattern = '(?ms)^[ \t]*\.function[ \t]+.*?^[ \t]*\.endFunction[ \t]*'
    [regex]::Matches($content, $pattern) | ForEach-Object {
        $labels = @{}
        [regex]::Replace($_.Value.Trim(), '\b(?:_label\d+|_RhivenMenuOK)\b', {
            param($m)
            $key = $m.Value
            if (-not $labels.ContainsKey($key)) {
                $labels[$key] = "_L" + $labels.Count
            }
            return $labels[$key]
        }) -replace '[ \t]+(?=;@line)', ' '
    } | Sort-Object
}
function Get-PapyrusDeclarations {
    param([string]$Path)
    $content = Get-Content -LiteralPath $Path -Raw
    [regex]::Matches($content,
        '(?ms)^[ \t]*\.(variable|property)[ \t]+.*?^[ \t]*\.end\1[ \t]*') |
        ForEach-Object { $_.Value.Trim() } | Sort-Object
}
$a = @(Get-PapyrusFunctions "_ButtSlap.pas")
$b = @(Get-PapyrusFunctions "_ButtSlap.disassemble.pas")
$a.Count; $b.Count
Compare-Object $a $b -CaseSensitive
Compare-Object @(Get-PapyrusDeclarations "_ButtSlap.pas") @(Get-PapyrusDeclarations "_ButtSlap.disassemble.pas") -CaseSensitive

```

Résultat observé avec la méthode de normalisation : dix fonctions identiques et déclarations identiques. Une absence de différences n'est significative que si les blocs ont réellement été extraits. Ce contrôle n'est pas une preuve d'identité binaire ni un test d'exécution. La variante ci-dessus regroupe les normalisations utilisées pendant la session.

## 4. Insertion et réassemblage

Dans _ButtSlap.pas, trouver la fonction DoButtSlap, puis sa section .code. La variable locale ::temp16 est déjà déclarée Bool ; elle est réécrite ensuite avant son utilisation normale. Ajouter seulement les lignes suivantes avant le premier Cast du cooldown :

```text
CallStatic utility IsInMenuMode ::temp16
JumpF ::temp16 _RhivenMenuOK
Return None
_RhivenMenuOK:
```

Ne modifier aucune autre instruction. Conserver l'encodage. Enregistrer et exécuter :

```powershell
& $assembler "_ButtSlap" -V
& $assembler "_ButtSlap" -D
Select-String -Path "_ButtSlap.disassemble.pas" -Pattern "IsInMenuMode" -Context 3,8

```

Résultat : 479 instructions dans DoButtSlap au lieu de 476 ; 0 erreur, 0 avertissement. L'étiquette personnalisée est renumérotée lors du désassemblage.

Pour la comparaison finale, ignorer aussi les annotations de debug de ligne et l'indentation (les trois instructions ajoutées n'avaient pas d'annotation explicite). Comparer au PAS modifié, et non au PAS original.

```powershell
$expected = @(Get-PapyrusFunctions "_ButtSlap.pas" | ForEach-Object {
    $_ -replace '[ \t]*;@line[^\r\n]*', '' -replace '(?m)^[ \t]+', ''
})
$actual = @(Get-PapyrusFunctions "_ButtSlap.disassemble.pas" | ForEach-Object {
    $_ -replace '[ \t]*;@line[^\r\n]*', '' -replace '(?m)^[ \t]+', ''
})
$diff = Compare-Object $expected $actual -CaseSensitive
if ($expected.Count -eq 10 -and $actual.Count -eq 10 -and $null -eq $diff) {
    Write-Host "PEX CORRIGE - VALIDATION REUSSIE" -ForegroundColor Green
} else { $diff | Format-List }
Compare-Object @(Get-PapyrusDeclarations "_ButtSlap.pas") @(Get-PapyrusDeclarations "_ButtSlap.disassemble.pas") -CaseSensitive

```

La session réelle a obtenu PEX CORRIGE - VALIDATION REUSSIE après remplacement temporaire de _RhivenMenuOK par _label9999 avant normalisation. La variante ci-dessus incorpore directement le label personnalisé dans le motif. Le contrôle final supplémentaire des déclarations est recommandé.

## 5. Installation

```powershell
$patch = "$root\mods\Slap da Butt - SkyrimSouls Fix 2.2.0 - Rhiven\Scripts"
New-Item -ItemType Directory -Path $patch -Force | Out-Null
Copy-Item -LiteralPath "$work\_ButtSlap.pex" -Destination $patch -Force
Get-FileHash "$work\_ButtSlap.pex", "$patch\_ButtSlap.pex"

```

Résultats de la session :

| Contrôle | Original | Corrigé |
|---|---:|---:|
| Taille | 13 369 | 13 415 |
| Instructions DoButtSlap | 476 | 479 |
| Fonctions | 10 | 10 |

SHA256 original : 508DDA6D5E844E59935C83B143E6C5CBE77A85B7A74AA8BC357D46A36792D4B9  
SHA256 corrigé et copie MO2 : 8E690A98A505A31E43836A913C23347CE1A4BD60C8D6A1066CAD2094F993E8EF

Conserver le PSC modifié à titre de référence dans le dossier Sources du patch ; seul le PEX est exécuté par le jeu. Activer le patch après l'extension et vérifier qu'il gagne le conflit. Ancien patch désactivé. Ne jamais distribuer un binaire tiers modifié sans permission.

## 6. Limites

Ne pas appliquer automatiquement ce procédé à une autre version. Vérifier les types, les paramètres, les branchements, les états, les tables et les métadonnées. Le réassemblage ne valide pas les appels natifs en jeu ; les nombres flottants affichés dans un désassemblage peuvent aussi masquer des différences de représentation. Pour des modifications importantes, préférer une compilation PSC avec les bonnes dépendances. Les tests fonctionnels restent à faire, en particulier le comportement des menus et du cooldown. Voir [intégration](README.md).
