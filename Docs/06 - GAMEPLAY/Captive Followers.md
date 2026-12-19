# Captive Followers 2.7 — Intégration Rhiven

**Date :** 18 décembre 2026  
**Profil :** NEFARAM-Rhiven — Skyrim SE 1.6.1170  
**Statut :** intégration technique effectuée ; validation fonctionnelle progressive.

## Plugins et contrôles SSEEdit

| Plugin | Records contrôlés | Erreurs |
|---|---:|---:|
| CaptiveFollowers.esp | 3149 | 0 |
| CaptiveFollowers-SkyrimSewers.esp | 76 | 0 |
| RHI_CaptiveFollowers_Nefaram_Patch.esp | 30 | 0 |

## Ordre MO2

Le patch Rhiven est placé après les deux plugins Captive Followers et avant les sorties Synthesis, DynDOLOD, Occlusion et FWMF. Les éventuels overrides ultérieurs restent à considérer en cas d’anomalie.

## Patch de compatibilité

- Résolution des conflits Lux et Water.
- Traitement des champs XWEM et XCLW concernés.
- Contrôle des hauteurs et jonctions de cellules.
- Patch final conservé en l’état après les tests.

## Références supprimées

Audit : 43 suppressions relevées, dont 41 encore gagnantes (37 REFR et 4 ACHR). Deux références sont finalement désactivées par Synthesis_Food.esp.

Aucune conversion massive des suppressions en désactivations : l’intention de l’auteur n’est pas suffisamment établie. Réexaminer individuellement les références si un problème apparaît.

## Tests en jeu

Dix cellules sur treize ont été parcourues ou considérées comme contrôlées dans le bilan précédent ; FaldarsTooth01 n’a pas fait l’objet d’une confirmation individuelle explicite. Aucun défaut majeur de compatibilité visuelle constaté lors des visites rapportées.

- HagsEnd01 : anomalie physique sur deux PNJ, corrigée temporairement par disable/enable. Phénomène déjà rencontré avant l’installation du mod.
- CTD au rechargement d’une sauvegarde accidentelle : JContainers64.dll 4.3.3, EXCEPTION_ACCESS_VIOLATION, lecture à l’adresse 0x8. Origine non confirmée. Aucun lien causal établi avec Captive Followers.
- Aucun changement de JContainers ni nettoyage de sauvegarde décidé.

Les tests exploratoires sont arrêtés volontairement pour préserver la découverte narrative. Les sauvegardes de test ne doivent pas être utilisées pour poursuivre l’aventure.

## Étapes restantes

- [ ] Traduire CaptiveFollowers.esp avec xTranslator.
- [ ] Traduire CaptiveFollowers-SkyrimSewers.esp.
- [ ] Vérifier les textes hérités dans le patch Rhiven et les éventuelles chaînes MCM/scripts.
- [ ] Valider progressivement le fonctionnement pendant l’aventure d’Eleanor.

## Règle de maintenance

Pas de modification préventive supplémentaire sans anomalie concrète. Préserver les rapports SSEEdit et crash logs pour les diagnostics futurs. Éviter les spoilers dans la documentation.

## Éclairage des cellules — 19 décembre 2026

Le [patch de compatibilité Lux](../03%20-%20PATCHES%20FIXES/RHI_Nefaram_Lux_Compatibility_Patch.md) traite les conflits d’éclairage relevés pendant ce chantier. Sa validation dans SSEEdit porte sur les cellules. La validation du gameplay reste distincte.
