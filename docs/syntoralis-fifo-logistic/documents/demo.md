<div class="page-logo"><img src="../../img/logo-syntoralis.rs.png" alt="Logo Syntoralis"></div>

# <img src="../../img/logo-syntoralis.rs.png" alt="Logo Syntoralis" width="90" style="vertical-align:middle; margin-right:12px;"> Syntoralis FIFO Logistic — Démo à l'écran
<br />
<table>
<tbody>
<tr><td><strong>Document</strong></td><td>Démo guidée — présentation à l'écran</td></tr>
<tr><td><strong>Produit</strong></td><td>Syntoralis FIFO Logistic</td></tr>
<tr><td><strong>Éditeur</strong></td><td>Syntoralis EURL</td></tr>
<tr><td><strong>Version</strong></td><td>1.0.0.57</td></tr>
<tr><td><strong>Plateforme</strong></td><td>Microsoft Dynamics 365 Business Central 27.0+ (Cloud)</td></tr>
<tr><td><strong>Public</strong></td><td>Consultant / client (démo en direct)</td></tr>
<tr><td><strong>Usage</strong></td><td>Support visuel projeté à l'écran pendant la présentation</td></tr>
<tr><td><strong>Documentation</strong></td><td><a href="https://syntoralis.github.io/BCApps/syntoralis-fifo-logistic/">Documentation en ligne</a></td></tr>
</tbody>
</table>

<p class="promesse"><strong>Objectif de la démo :</strong> montrer, étape par étape, comment Syntoralis FIFO Logistic garantit la rotation physique du stock le plus ancien sur tous les processus d'entrepôt Business Central — sans changer les processus existants. Chaque étape est accompagnée d'un court extrait vidéo.</p>

<div class="page"></div>

### Table des matières

- [Introduction & contexte](#introduction--contexte)
- [Étape 1 — Paramétrage global FIFO](#étape-1--paramétrage-global-fifo)
- [Étape 2 — Activation FIFO par magasin](#étape-2--activation-fifo-par-magasin)
- [Étape 3 — Initialisation (Recalcul FIFO)](#étape-3--initialisation-recalcul-fifo)
- [Étape 4 — Prélèvement FIFO sur une commande de vente](#étape-4--prélèvement-fifo-sur-une-commande-de-vente)
- [Étape 5 — Vérification des couches FIFO](#étape-5--vérification-des-couches-fifo)
- [Étape 6 — Audit & traçabilité](#étape-6--audit--traçabilité)
- [Comparatif : standard BC vs FIFO Logistic](#comparatif--standard-bc-vs-fifo-logistic)
- [Conclusion & questions](#conclusion--questions)

<div class="page"></div>

<a id="introduction--contexte"></a>

## Introduction & contexte

**Problème :** dans un entrepôt Business Central, le prélèvement standard ne garantit pas que le stock le plus ancien soit sorti en premier. Résultat : vieillissement des stocks, pertes, non-conformité aux règles FIFO/FEFO.

**Solution :** Syntoralis FIFO Logistic ajoute une rotation physique du stock fondée sur la date/heure du dernier mouvement d'entrée en stock (*Stock-in DateTime*), sans modifier les processus standards de Business Central.

**Ce que montre cette démo :**

1. Paramétrage global et par magasin.
2. Initialisation des données existantes (Recalcul FIFO).
3. Prélèvement FIFO automatique sur une commande de vente.
4. Vérification des couches FIFO et traçabilité.

> **Vidéo — Introduction** : [videos/01-introduction.mp4](videos/01-introduction.mp4)

<div class="page"></div>

<a id="contexte-standard-bc"></a>

## Contexte : un magasin en standard BC

Prenons un magasin standard de Business Central (sans extension FIFO) :

- Le magasin possède plusieurs emplacements (bins).
- Les articles sont stockés dans ces emplacements.
- Les prélèvements sont générés selon la politique de sélection des emplacements configurée (par défaut : First In First Out sur le bin, ou sélection par classement, ou manuelle).
- Le système ne suit pas la date d'entrée en stock de chaque unité pour forcer la sortie du stock le plus ancien.

**Conséquence :** rien ne garantit physiquement que le stock le plus ancien soit prélevé en premier. Le préparateur peut prendre le stock le plus accessible, ce qui fait vieillir le stock ancien.

> **Vidéo — Contexte standard BC** : [videos/c01-standard-bc.mp4](videos/c01-standard-bc.mp4)

<div class="page"></div>

<a id="limites-du-standard"></a>

## Limites du standard

Sur un magasin en standard BC, on observe souvent :

- Vieillissement du stock : les anciennes unités restent au fond des emplacements.
- Erreurs d'allocation : le préparateur choisit selon l'accessibilité, pas l'ancienneté.
- Non-conformité aux règles FIFO/FEFO imposées par les audits ou les clients.
- Pas de traçabilité de la date d'entrée par unité au niveau emplacement.
- Pertes : stock périmé ou obsolète à éliminer.

> Ces limites existent même avec une politique de sélection d'emplacement bien configurée, car le standard ne force pas la rotation physique par date d'entrée en stock.

> **Vidéo — Limites du standard** : [videos/c02-limites-standard.mp4](videos/c02-limites-standard.mp4)

<div class="page"></div>

<a id="étape-1--paramétrage-global-fifo"></a>

## Étape 1 — Paramétrage global FIFO

**Où :** Rechercher *Paramétrage FIFO (FIFO Setup)* dans Business Central.

**Actions :**

1. Ouvrir la page Paramétrage FIFO.
2. Cocher le champ **Activer** (interrupteur global).
3. Valider.

**Règles clés :**

- L'activation globale doit rester désactivée tant que l'initialisation (Recalcul) n'est pas terminée pour tous les magasins concernés.
- Une fois activé, le moteur FIFO est opérationnel pour les magasins configurés.

> **Vidéo — Étape 1 : Paramétrage global** : [videos/02-parametrage-global.mp4](videos/02-parametrage-global.mp4)

<div class="page"></div>

<a id="étape-2--activation-fifo-par-magasin"></a>

## Étape 2 — Activation FIFO par magasin

**Où :** Fiche Magasin (Location) dans Business Central.

**Actions :**

1. Ouvrir la fiche d'un magasin.
2. Cocher **Prise FIFO sur mouvement d'entrée** (*Pick Stock-in Movement*).
3. Enregistrer.

**Règles automatiques appliquées par le système :**

- Politique de sélection des emplacements = *Bin Ranking*.
- Sélection automatique de l'emplacement (*Default Bin Selection*) vidée.
- Les emplacements FIFO ne peuvent pas utiliser d'emplacements par défaut, fixes ou dédiés.

> Le traitement FIFO n'est appliqué que si `Paramétrage FIFO.Activer = TRUE` ET `Magasin.Pick Stock-in Movement = TRUE`.

> **Vidéo — Étape 2 : Activation par magasin** : [videos/03-activation-emplacement.mp4](videos/03-activation-emplacement.mp4)

<div class="page"></div>

<a id="étape-3--initialisation-recalcul-fifo"></a>

## Étape 3 — Initialisation (Recalcul FIFO)

**Pourquoi :** sur un environnement déjà utilisé, les couches FIFO doivent être reconstruites à partir de l'historique d'entrepôt.

**Actions :**

1. Lancer la fonction **Recalculer** (*Recompute*) sur le magasin concerné.
2. Attendre la fin du traitement (peut être long selon le volume de données).
3. Vérifier le statut : succès sans erreur.

**Résultat :** les couches FIFO sont initialisées et prêtes pour l'usage opérationnel.

> **Vidéo — Étape 3 : Recalcul FIFO** : [videos/04-recalcul-fifo.mp4](videos/04-recalcul-fifo.mp4)

<div class="page"></div>

<a id="étape-4--prélèvement-fifo-sur-une-commande-de-vente"></a>

## Étape 4 — Prélèvement FIFO sur une commande de vente

**Scénario :** créer une commande de vente, générer le prélèvement, observer que le stock le plus ancien est proposé en premier.

**Actions :**

1. Créer une commande de vente pour un article géré en FIFO.
2. Lancer la création du prélèvement (*Create Pick*).
3. Ouvrir le document de prélèvement généré.
4. Vérifier que les lignes proposent les emplacements selon l'ancienneté du stock (les plus anciens en premier).

**Résultat attendu :** le prélèvement suit la rotation FIFO sans intervention manuelle.

> **Vidéo — Étape 4 : Prélèvement FIFO** : [videos/05-prelevement-fifo.mp4](videos/05-prelevement-fifo.mp4)

<div class="page"></div>

<a id="étape-5--vérification-des-couches-fifo"></a>

## Étape 5 — Vérification des couches FIFO

**Où :** Page *Couches FIFO (FIFO Layers)* / contenus d'emplacement.

**Actions :**

1. Ouvrir les couches FIFO pour l'article et le magasin concernés.
2. Vérifier les dates d'entrée en stock (*Stock-in DateTime*).
3. Vérifier les quantités restantes par couche.
4. Confirmer que les prélèvements ont consommé les couches les plus anciennes en premier.

**Résultat attendu :** visibilité complète de la rotation réelle du stock.

> **Vidéo — Étape 5 : Couches FIFO** : [videos/06-couches-fifo.mp4](videos/06-couches-fifo.mp4)

<div class="page"></div>

<a id="étape-6--audit--traçabilité"></a>

## Étape 6 — Audit & traçabilité

**Points à montrer :**

- Historique des mouvements d'entrée/sortie par couche FIFO.
- Respect des règles de conformité (FIFO, lots, numéros de série, compatibilité FEFO).
- Absence de modification des processus standards Business Central.

> **Vidéo — Étape 6 : Audit & traçabilité** : [videos/07-audit-tracabilite.mp4](videos/07-audit-tracabilite.mp4)

<div class="page"></div>

<a id="comparatif--standard-bc-vs-fifo-logistic"></a>

## Comparatif : standard BC vs FIFO Logistic

### Le même magasin avec FIFO Logistic

Même magasin, mêmes emplacements, mêmes articles — mais avec Syntoralis FIFO Logistic activé :

1. Paramétrage global : champ **Activer** cochée.
2. Par magasin : champ **Prise FIFO sur mouvement d'entrée** cochée — le système impose la politique *Bin Ranking* et vide la sélection automatique d'emplacement.
3. Initialisation : fonction **Recalculer** pour reconstruire les couches FIFO à partir de l'historique.
4. Résultat : chaque unité porte une date d'entrée en stock (*Stock-in DateTime*) et le prélèvement propose automatiquement le stock le plus ancien.

> Aucun changement des processus standards Business Central : les commandes de vente, les prélèvements et les mouvements d'entrepôt restent identiques.

> **Vidéo — Le même magasin avec FIFO** : [videos/c03-magasin-fifo.mp4](videos/c03-magasin-fifo.mp4)

### Comparatif côte à côte

| Critère | Magasin en standard BC | Même magasin avec FIFO Logistic |
|---|---|---|
| Prélèvement | Selon politique de sélection d'emplacement (bin ranking, classement, manuel) | Forcé par date d'entrée en stock (*Stock-in DateTime*) |
| Rotation du stock | Non garantie physiquement | Garantie : le plus ancien sort en premier |
| Date d'entrée par unité | Non suivie au niveau emplacement | Suivie et visible (FIFO Layers) |
| Traçabilité | Limitée | Complète (couches FIFO, dates, quantités) |
| Lots / N° série | Selon règles standard | Selon dernier mouvement d'entrée en stock |
| Compatibilité FEFO | Selon paramétrage | Compatibilité dédiée FIFO/FEFO |
| Audit-ready | Partiel | Visibilité complète des couches FIFO |
| Changement de processus | — | Aucun (s'intègre aux processus standards) |
| Initialisation | — | Fonction Recalculer sur environnement existant |

> **Vidéo — Comparatif côte à côte** : [videos/c04-comparatif.mp4](videos/c04-comparatif.mp4)

<div class="page"></div>

<a id="conclusion--questions"></a>

## Conclusion & questions

**Résumé :**

- Rotation physique du stock le plus ancien, automatique.
- Aucun changement des processus Business Central existants.
- Compatible lots, numéros de série et FEFO.
- Initialisation possible sur environnement existant via Recalcul FIFO.

**Bénéfices mesurables :**

- Réduction du vieillissement des stocks (rotation effective du plus ancien).
- Moins d'erreurs d'allocation lors des prélèvements.
- Conformité aux règles FIFO/FEFO exigées par les audits et les clients.
- Traçabilité complète : couches FIFO, dates d'entrée, quantités restantes.
- ROI rapide : moins de pertes et de coûts de stockage.
- Pas de rupture : aucune modification des processus Business Central existants.

**Questions fréquentes :**

- **Faut-il modifier mes processus existants ?** Non.
- **Peut-on activer le FIFO sur certains magasins seulement ?** Oui.
- **Que se passe-t-il avec les articles suivis par lot et numéro de série ?** Gérés selon le dernier mouvement d'entrée en stock.
- **Est-ce compatible avec FEFO ?** Oui.
- **Comment initialiser sur un environnement déjà utilisé ?** Via la fonction **Recalcul FIFO**, qui reconstruit les couches FIFO à partir de l'historique d'entrepôt (traitement potentiellement long selon le volume de données existantes).

> **Message clé pour le client :** vous gardez vos processus, vous gagnez la conformité et la réduction du vieillissement.

> **Vidéo — Conclusion** : [videos/08-conclusion.mp4](videos/08-conclusion.mp4)

<div class="page"></div>

*Document de démonstration — Syntoralis FIFO Logistic — Syntoralis EURL.*

