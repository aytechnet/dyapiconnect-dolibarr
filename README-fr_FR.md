# DyaPiConnect pour [Dolibarr ERP CRM](https://www.dolibarr.org)

DyaPiConnect relie votre Dolibarr aux micro-services [DyaPi](https://dyapi.io), qui interconnectent
vos logiciels e-commerce / réservation avec Dolibarr et d'autres plateformes.

## E-commerce ↔ Dolibarr

Synchronisez commandes, factures, expéditions, stocks et paiements entre Dolibarr et un e-commerce
(PrestaShop, WooCommerce, Shopify…).
Choisissez un mode (Minimaliste, Proposition, Facture, E-Commerce) pour pré-activer les bons modules
Dolibarr.

## Facturation électronique (Factur-X)

À la validation d'une facture client, DyaPiConnect demande à DyaPi de transformer son PDF en facture
**Factur-X (PDF/A-3, EN 16931)** conforme et la réenregistre dans la facture. L'identité vendeur
(raison sociale, SIREN/SIRET, TVA, adresse, IBAN) est récupérée automatiquement depuis votre Dolibarr
au rattachement et tenue à jour — vous la gérez dans Dolibarr, jamais en double.

- **Émission** : DyaPi transmet la facture à la plateforme agréée (PA, ex-PDP), ou à **Chorus Pro**
  pour le secteur public. Une facture transmise est juridiquement immuable : le module empêche de la
  supprimer, de la dévalider ou de la modifier dans Dolibarr.
- **Réception** : les factures fournisseurs reçues par la plateforme arrivent en brouillon dans
  Dolibarr. Valider le brouillon vaut acceptation, et DyaPi renvoie le statut « approuvée » à la
  plateforme ; supprimer le brouillon rend la facture de nouveau transférable.

Calendrier de la réforme française : réception obligatoire pour toutes les entreprises depuis le
1ᵉʳ septembre 2026 ; émission obligatoire pour les grandes entreprises et les ETI depuis la même date,
pour les PME et les micro-entreprises au 1ᵉʳ septembre 2027.

## Confidentialité

Vos identifiants DyaPi (clé d'API, secret) restent sur ce serveur et ne sont jamais affichés.
Connectez-vous via **Rattacher à mon compte DyaPi** depuis la page de configuration du module : vous
vous connectez sur DyaPi et confirmez le rattachement.

## Installation

Prérequis : Dolibarr ≥ 18.0, PHP ≥ 7.1.

1. Dans Dolibarr, ouvrez **Configuration → Modules/Applications → Déployer/installer un module
   externe** et déposez le zip du module.
2. Activez **DyaPiConnect** dans la liste des modules.
3. Sur la page de configuration du module, cliquez sur **Rattacher à mon compte DyaPi**.
4. Recommandé : activez le module Dolibarr **Travaux planifiés** et lancez-le toutes les 5 minutes
   (voir ci-dessous).

### Travaux planifiés (recommandé, à partir de la 1.0.3)

DyaPiConnect prévient DyaPi immédiatement quand une facture, une commande, un produit ou un stock
change. Si DyaPi est injoignable à ce moment-là, le changement attend dans un journal, et le travail
planifié **DyaPiConnect journal resend** le renvoie toutes les 5 minutes. Sans travaux planifiés, le
changement ne part qu'avec le changement suivant dans Dolibarr, parfois plusieurs heures plus tard
un jour calme.

1. Activez le module **Travaux planifiés** (*Configuration → Modules/Applications*).
2. Ouvrez sa page de configuration : elle donne la ligne de commande (*Ligne de commande pour
   vérifier et lancer les travaux programmés qualifiés*) ou l'URL à appeler. Ajoutez la commande à
   la crontab du serveur toutes les 5 minutes, ou faites appeler l'URL par un service de cron externe.
3. Vérifiez que **DyaPiConnect journal resend** apparaît, activé, dans *Outils → Travaux planifiés*.
   Sur une installation mise à jour depuis la 1.0.2 ou avant, le travail est ajouté quand vous
   cliquez une fois sur **Gérer sur DyaPi** dans la page de configuration du module (ou quand vous
   désactivez puis réactivez le module).

## Traductions

Les traductions peuvent être complétées en éditant les fichiers du répertoire *langs*.

## Licences

### Code principal

GPLv3. Voir le fichier COPYING pour plus d'informations.

### Documentation

Tous les textes et readmes sont sous licence GFDL.

Éditeur : [Aytechnet](https://www.aytechnet.fr/).
