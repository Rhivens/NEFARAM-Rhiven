# Captive Player — Chantier d’intégration

**Date :** 18 décembre 2026  
**Profil :** NEFARAM-Rhiven — Skyrim SE 1.6.1170  
**Statut :** en attente ; intégration non validée.

## Préparation

- Simple Slavery++ mis à jour en 6.3.30.
- Captive Followers 2.7 et son extension Skyrim Sewers intégrés techniquement.
- Patch RHI_CaptiveFollowers_Nefaram_Patch.esp contrôlé sans erreur SSEEdit.
- Traduction française de Captive Followers encore à réaliser.

## Architecture cible

Acheron conserve Naked Defeat à 100 % et Captive Player à 0 % dans ses réglages d’issues. L’objectif est d’éviter deux voies concurrentes de gestion de la défaite et d’étudier l’intégration de Captive Player via Simple Slavery++.

Cette architecture est une décision de configuration, pas une validation du fonctionnement complet de la chaîne.

## Plan de travail

- [ ] Vérifier la version de Captive Player et ses dépendances.
- [ ] Installer dans MO2 après finalisation de Captive Followers.
- [ ] Contrôler les plugins et conflits dans SSEEdit.
- [ ] Créer un patch Rhiven uniquement si nécessaire.
- [ ] Vérifier les paramètres MCM et les issues de Simple Slavery++.
- [ ] Vérifier et réaliser la traduction française si nécessaire.
- [ ] Valider en jeu sans révéler volontairement les scénarios.

## Suivi

Le CTD JContainers constaté précédemment reste un incident isolé non attribué. Captive Player n’était pas encore intégré lors de cet incident.

La validation finale sera progressive, au fil de l’aventure d’Eleanor. Aucun numéro de version de Captive Player ni résultat de test n’est renseigné avant vérification.

## Éclairage des cellules — 19 décembre 2026

Le [patch de compatibilité Lux](../03%20-%20PATCHES%20FIXES/RHI_Nefaram_Lux_Compatibility_Patch.md) traite les conflits d’éclairage relevés pendant ce chantier. Sa validation dans SSEEdit porte sur les cellules. La validation du gameplay reste distincte.
