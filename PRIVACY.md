# Politique de confidentialité — mcp-o365

Dernière mise à jour : 1ᵉʳ décembre 2026

**mcp-o365** est un utilitaire personnel, exécuté localement sur les machines de
son propriétaire. Il n'est destiné à aucun autre utilisateur.

## Données et accès

- L'application utilise l'API Google Drive avec la portée **`drive.file`**
  uniquement : elle n'accède qu'aux fichiers **qu'elle a elle-même créés** dans
  le Google Drive du propriétaire.
- Le seul fichier manipulé est un **fichier de configuration chiffré**, déposé
  puis récupéré par le propriétaire entre ses propres appareils.
- Les fichiers sont **chiffrés de bout en bout** (AES-256) ; leur contenu n'est
  jamais lisible par l'application dans Google Drive.

## Ce que l'application ne fait pas

- Aucune donnée n'est **collectée, vendue, louée ou partagée** avec des tiers.
- Aucun **serveur tiers** n'est impliqué : le traitement est local.
- L'application ne lit, ne modifie ni ne supprime aucun autre fichier du Drive.

Cet utilitaire étant à usage strictement personnel, aucun canal de contact
public n'est fourni.
