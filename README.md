# LendHub

**Plateforme de prêt entre particuliers adossée à la blockchain Hedera**

Projet de fin de module : Génie logiciel et développement web
Année universitaire 2025-2026

---

## Binôme

| Nom et prénom | E-mail | Rôle principal |
|---|---|---|
| Youssef DOUMARI | youssef.d6801@gmail.com | Back-end, base de données, intégration Hedera |
| Abdellah BEN HAYOUN | [e-mail à compléter] | Front-end, conception UML, documentation |

Encadrant : Prof. Mahmoud EL HAMLAOUI
Établissement : [Nom de l'établissement]

---

## Table des matières

1. [Présentation du projet](#1-présentation-du-projet)
2. [Valeur ajoutée](#2-valeur-ajoutée)
3. [Acteurs et fonctionnalités](#3-acteurs-et-fonctionnalités)
4. [Règles métier](#4-règles-métier)
5. [Scénario illustré : le prêt d'Ali](#5-scénario-illustré--le-prêt-dali)
6. [Architecture](#6-architecture)
7. [Intégration blockchain](#7-intégration-blockchain)
8. [Conception UML](#8-conception-uml)
9. [Base de données](#9-base-de-données)
10. [Principes SOLID et Clean Code](#10-principes-solid-et-clean-code)
11. [Gestion de versions](#11-gestion-de-versions)
12. [Build, intégration continue et déploiement](#12-build-intégration-continue-et-déploiement)
13. [Tests](#13-tests)
14. [Processus de correction des bugs](#14-processus-de-correction-des-bugs)
15. [Installation et lancement](#15-installation-et-lancement)
16. [Démonstration vidéo](#16-démonstration-vidéo)
17. [Cadre légal et limites](#17-cadre-légal-et-limites)
18. [Améliorations futures](#18-améliorations-futures)
19. [Conclusion](#19-conclusion)

---

## 1. Présentation du projet

Obtenir un petit crédit reste difficile pour beaucoup de personnes : étudiants, artisans, petits commerçants ou indépendants sans historique bancaire. Les banques traitent mal les faibles montants, et l'alternative est souvent le prêt informel entre proches, sans règles ni traces.

À l'inverse, beaucoup d'épargnants laissent dormir leur argent sur des comptes qui ne rapportent presque rien.

LendHub met ces deux publics en relation. Un emprunteur publie une demande de prêt, plusieurs prêteurs la financent chacun en partie, puis l'emprunteur rembourse chaque mois selon un échéancier calculé par la plateforme. Les remboursements sont répartis automatiquement entre les prêteurs, au prorata de leur participation.

Pour que les prêteurs n'aient pas à faire confiance aveuglément à la plateforme, les fonds transitent par un smart contract de séquestre déployé sur Hedera. Chaque opération est inscrite dans un registre public et infalsifiable.

> **Important.** LendHub est un prototype réalisé dans un cadre pédagogique. La monnaie utilisée, le **mMAD**, est un jeton fictif émis sur le réseau de test Hedera (1 mMAD représente 1 dirham, sans valeur réelle). Aucun argent réel n'est manipulé.

---

## 2. Valeur ajoutée

| Acteur | Problème actuel | Réponse de LendHub |
|---|---|---|
| Emprunteur | Les banques refusent les petits montants et les profils sans historique | Accès à des prêts de 1 000 à 50 000 MAD, demande en ligne en quelques minutes |
| Emprunteur | Taux identique quel que soit le sérieux du client | Taux calculé selon un score de fiabilité qui progresse avec les remboursements |
| Prêteur | Épargne peu rémunérée | Intérêts versés chaque mois |
| Prêteur | Aucune visibilité sur l'usage de son argent | Choix des projets financés, suivi en temps réel, preuves publiques sur la blockchain |
| Société | Crédit informel sans cadre | Règles claires, contrat, historique traçable |

Comparaison avec les solutions existantes :

```
                        Banque     Prêt informel     LendHub
Petits montants          non           oui             oui
Rapidité                 non           oui             oui
Règles écrites           oui           non             oui
Traçabilité publique     non           non             oui
Protection du prêteur    oui           non             oui
Rémunération épargnant  faible         non             oui
```

L'apport de la blockchain se résume ainsi : la confiance n'est plus promise par la plateforme, elle est vérifiable par chacun.

---

## 3. Acteurs et fonctionnalités

### 3.1 Acteurs

- **Emprunteur** : demande un prêt, dépose une garantie, rembourse ses échéances.
- **Prêteur** : consulte les demandes ouvertes, finance un ou plusieurs prêts, perçoit les remboursements.
- **Garant** : se porte caution pour un emprunteur et bloque une partie des fonds.
- **Administrateur** : vérifie les comptes, valide les demandes, supervise la plateforme.

Un même utilisateur peut être emprunteur et prêteur.

### 3.2 Fonctionnalités

**Communes**
- Inscription, connexion sécurisée (JWT), gestion du profil
- Portefeuille : solde en mMAD, historique des opérations, lien vers chaque transaction sur HashScan
- Notifications internes

**Emprunteur**
- Création d'une demande avec simulation immédiate de la mensualité
- Dépôt de la garantie et désignation d'un garant
- Tableau de bord : prêts en cours, prochaine échéance, paiement en un clic

**Prêteur**
- Marketplace des demandes avec filtres (montant, durée, taux, score)
- Financement partiel d'une demande
- Tableau de bord : capital prêté, intérêts perçus, répartition des placements

**Administrateur**
- Vérification des comptes (KYC simulé)
- Validation ou rejet des demandes
- Suivi du fonds de protection
- Journal d'audit
- Horloge de simulation : bouton « Avancer d'un mois » pour démontrer un cycle complet de prêt

---

## 4. Règles métier

### 4.1 Paramètres des prêts

| Paramètre | Valeur |
|---|---|
| Montant | 1 000 à 50 000 mMAD |
| Durée | 3 à 24 mois |
| Délai de financement | 15 jours, sinon la demande expire |
| Participation minimale d'un prêteur | 100 mMAD |
| Participation maximale d'un prêteur sur un même prêt | 60 % du montant |
| Commission de la plateforme | 2 % du montant, versée au fonds de protection |
| Garantie de l'emprunteur | 20 % du montant, bloquée dans le séquestre |
| Garant obligatoire | au-delà de 5 000 mMAD, il bloque 30 % du montant |
| Pénalité de retard | 1 % de la mensualité |
| Défaut | 3 échéances impayées |

### 4.2 Score de fiabilité

Chaque utilisateur commence avec un score de 30 sur 100. Le score détermine le montant maximal autorisé et le taux appliqué.

| Score | Plafond | Taux annuel |
|---|---|---|
| 0 à 19 | demande refusée | — |
| 20 à 39 | 2 000 mMAD | 12 % |
| 40 à 59 | 10 000 mMAD | 8 % |
| 60 à 79 | 25 000 mMAD | 7 % |
| 80 à 100 | 50 000 mMAD | 5 % |

Évolution du score : +2 par échéance payée à temps, -5 par retard, +10 lorsqu'un prêt est entièrement remboursé, remise à 0 en cas de défaut.

### 4.3 Cycle de vie d'un prêt

```
                 ┌────────────┐
                 │ EN_ATTENTE │
                 └─────┬──────┘
          validation   │   rejet
              ┌────────┴────────┐
              v                 v
         ┌─────────┐       ┌────────┐
         │ OUVERT  │       │ REJETE │
         └────┬────┘       └────────┘
  100 % atteint│   délai dépassé
        ┌─────┴──────────┐
        v                v
   ┌─────────┐      ┌─────────┐
   │  ACTIF  │      │ EXPIRE  │   (prêteurs remboursés)
   └────┬────┘      └─────────┘
        │  échéance impayée
        v
   ┌───────────┐  paiement   ┌─────────┐
   │ EN_RETARD │ ──────────> │  ACTIF  │
   └─────┬─────┘             └────┬────┘
         │ 3 impayés              │ dernière échéance payée
         v                        v
   ┌───────────┐            ┌───────────┐
   │ EN_DEFAUT │            │ REMBOURSE │
   └───────────┘            └───────────┘
```

### 4.4 Calcul de la mensualité

La mensualité est constante (amortissement classique) :

```
           C × t
M = ─────────────────
     1 − (1 + t)^(−n)

C : capital emprunté
t : taux mensuel (taux annuel / 12)
n : nombre de mois
```

Tous les montants sont manipulés avec `BigDecimal` et arrondis au centime, afin d'éviter les erreurs d'arrondi des nombres à virgule flottante.

---

## 5. Scénario illustré : le prêt d'Ali

Ali, petit commerçant, a déjà remboursé deux prêts sur la plateforme. Son score est de 55.

**Étape 1 : la demande**

```
Montant demandé          10 000 mMAD
Durée                    12 mois
Taux (score 55)          8 % par an
Mensualité               869,88 mMAD
Coût total des intérêts  438,56 mMAD
Garantie (20 %)          2 000 mMAD   -> bloqués par Ali
Garant (30 %)            3 000 mMAD   -> bloqués par son père
```

**Étape 2 : le financement**

```
Sara   ──── 6 000 mMAD ───┐
                          ├──>  [ LoanEscrow ]   10 000 / 10 000  (100 %)
Karim  ──── 4 000 mMAD ───┘
```

**Étape 3 : le versement automatique**

```
[ LoanEscrow ] ──── 9 800 mMAD ──>  Ali
               └───   200 mMAD ──>  Fonds de protection (2 %)
```

**Étape 4 : les remboursements mensuels**

```
Ali ── 869,88 ──> [ LoanEscrow ] ──┬── 521,93 ──> Sara  (60 %)
                                   └── 347,95 ──> Karim (40 %)
```

Première échéance : 66,67 mMAD d'intérêts et 803,21 mMAD de capital.

**Étape 5a : fin normale**

Ali paie ses douze échéances. Le contrat lui restitue sa garantie, le garant récupère ses fonds, le score d'Ali passe à 89.

```
Sara  : 6 000 prêtés -> 6 263,16 récupérés
Karim : 4 000 prêtés -> 4 175,40 récupérés
```

**Étape 5b : défaut de paiement**

Supposons qu'Ali paie quatre échéances puis s'arrête. Au troisième impayé, le prêt passe en défaut.

```
Capital restant dû                     6 755 mMAD
  - garantie d'Ali                    -2 000
  - fonds bloqués du garant           -3 000
  - fonds de protection (70 % du reste) -1 228
  = perte non couverte                   527 mMAD
```

| | Sara | Karim |
|---|---|---|
| Montant prêté | 6 000 | 4 000 |
| Quatre échéances reçues | 2 088 | 1 392 |
| Part de la garantie | 1 200 | 800 |
| Part du garant | 1 800 | 1 200 |
| Fonds de protection | 737 | 491 |
| **Total récupéré** | **5 825** | **3 883** |
| **Perte nette** | **175 (2,9 %)** | **117 (2,9 %)** |

Le compte d'Ali est ensuite bloqué et son score remis à 0. Le risque n'est pas supprimé, mais il est fortement réduit. C'est précisément ce risque résiduel que rémunèrent les intérêts.

---

## 6. Architecture

### 6.1 Vue d'ensemble

```
┌─────────────────────────────────────────────────────────────┐
│                       Navigateur                            │
│                 React + Vite (SPA responsive)               │
└──────────────────────────────┬──────────────────────────────┘
                               │ HTTPS / JSON (JWT)
┌──────────────────────────────v──────────────────────────────┐
│                     Spring Boot 3 (Java 21)                 │
│                                                             │
│   controller  ->  service  ->  repository                   │
│                      │                                      │
│                      ├── LoanService, FundingService, ...   │
│                      ├── ScheduleCalculator                 │
│                      ├── ScoringService                     │
│                      └── EscrowService  (interface)         │
│                             ├── DatabaseEscrowService       │
│                             └── HederaEscrowService         │
└───────────────┬─────────────────────────────┬───────────────┘
                │ JPA                         │ SDK Java Hedera
┌───────────────v─────────┐     ┌─────────────v───────────────┐
│       PostgreSQL        │     │      Réseau Hedera          │
│ utilisateurs, prêts,    │     │  - jeton mMAD (HTS)         │
│ échéancier, audit       │     │  - contrat LoanEscrow       │
└─────────────────────────┘     │  - journal d'audit (HCS)    │
                                └─────────────────────────────┘
```

Répartition des responsabilités :

- **Spring Boot** vérifie les règles métier, calcule et orchestre.
- **PostgreSQL** conserve les données nécessaires à l'application (profils, échéancier, recherche, statistiques).
- **LoanEscrow** détient les fonds et exécute les transferts selon des règles que personne ne peut modifier.
- **Hedera** fournit la monnaie (mMAD) et un registre public de toutes les opérations.

### 6.2 Technologies

| Couche | Choix | Justification |
|---|---|---|
| Front-end | React 18, Vite, React Router, Recharts | Écosystème mature, composants réutilisables |
| Back-end | Spring Boot 3, Spring Security, Spring Data JPA | Standard du marché, sécurité intégrée |
| Base de données | PostgreSQL 16 | Transactions ACID, contraintes d'intégrité |
| Blockchain | Hedera (testnet), SDK Java Hedera | Frais faibles, finalité rapide, SDK Java natif |
| Smart contract | Solidity, bibliothèque OpenZeppelin, Hardhat | Briques auditées, pas de code sensible écrit de zéro |
| Build | Maven, npm | Exigence du sujet, reproductibilité |
| Conteneurs | Docker, Docker Compose | Lancement en une commande |
| CI | GitHub Actions | Build et tests automatiques à chaque push |

### 6.3 Structure du dépôt

```
lendhub/
├── backend/                 application Spring Boot (Maven)
│   ├── pom.xml
│   └── src/
│       ├── main/java/ma/lendhub/
│       │   ├── controller/
│       │   ├── service/
│       │   ├── repository/
│       │   ├── domain/
│       │   ├── dto/
│       │   ├── escrow/      EscrowService et ses implémentations
│       │   └── security/
│       └── test/
├── frontend/                application React
├── blockchain/              contrat LoanEscrow (Hardhat)
│   ├── contracts/
│   ├── scripts/
│   └── test/
├── database/
│   ├── schema.sql
│   └── data.sql
├── docs/
│   ├── uml/                 sources PlantUML (.puml)
│   └── images/              diagrammes exportés
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── pull_request_template.md
│   └── workflows/ci.yml
├── docker-compose.yml
└── README.md
```

---

## 7. Intégration blockchain

### 7.1 Pourquoi Hedera

Hedera est un réseau public compatible avec la machine virtuelle Ethereum. Il offre des frais faibles et prévisibles, une confirmation des transactions en quelques secondes, et un SDK Java officiel qui s'intègre naturellement à Spring Boot. Le réseau de test est gratuit.

### 7.2 Les trois services utilisés

| Service Hedera | Utilisation dans LendHub |
|---|---|
| Token Service (HTS) | Émission du jeton **mMAD**, stable par construction (1 mMAD = 1 MAD fictif) |
| Smart Contract Service | Contrat **LoanEscrow** : séquestre, versement, remboursements, restitution |
| Consensus Service (HCS) | Journal d'audit horodaté et public de chaque événement important |

Le choix d'un jeton adossé au dirham plutôt que le HBAR évite la volatilité : un emprunteur doit rembourser une somme connue à l'avance. C'est aussi le modèle envisagé par le projet de loi marocain sur les crypto-actifs, qui réserve l'émission de stablecoins aux établissements agréés. Le HBAR ne sert ici qu'à payer les frais du réseau, pris en charge par la plateforme.

### 7.3 Le contrat LoanEscrow

Le contrat n'a pas été écrit de zéro. Il s'appuie sur des modules OpenZeppelin éprouvés (`Ownable`, `ReentrancyGuard`, `Pausable`) et se limite à quelques fonctions :

| Fonction | Rôle |
|---|---|
| `openLoan` | enregistre un prêt validé (montant cible, échéance de financement) |
| `depositCollateral` | bloque la garantie de l'emprunteur et celle du garant |
| `fund` | reçoit la participation d'un prêteur |
| `release` | verse les fonds à l'emprunteur dès que 100 % est atteint |
| `refund` | restitue les fonds si le délai est dépassé |
| `repay` | reçoit une échéance et la répartit entre les prêteurs |
| `liquidate` | distribue les garanties en cas de défaut |

### 7.4 Ce que la blockchain garantit, et ce qu'elle ne garantit pas

Elle garantit que les fonds bloqués ne peuvent pas être détournés, que les règles s'appliquent de la même façon pour tous et que l'historique ne peut pas être modifié.

Elle ne garantit pas le remboursement. Une fois l'argent versé et dépensé, aucun programme ne peut le récupérer. Ce risque est traité par la garantie, le garant, le fonds de protection, les plafonds progressifs et la limite de participation par prêteur.

### 7.5 Indépendance vis-à-vis du réseau

Toute la logique d'argent passe par l'interface `EscrowService`. Deux implémentations existent :

```java
public interface EscrowService {
    void depositCollateral(Loan loan, Account owner, BigDecimal amount);
    void fund(Loan loan, Account lender, BigDecimal amount);
    void release(Loan loan);
    void refund(Loan loan);
    void repay(Installment installment);
    void liquidate(Loan loan);
}
```

- `DatabaseEscrowService` : séquestre simulé en base, sans réseau
- `HederaEscrowService` : appels au contrat LoanEscrow via le SDK Java

Le choix se fait par configuration (`lendhub.escrow.mode=database` ou `hedera`). Si le réseau de test est indisponible ou réinitialisé, l'application continue de fonctionner.

---

## 8. Conception UML

Tous les diagrammes sont réalisés avec PlantUML. Les sources se trouvent dans `docs/uml/` et les images générées dans `docs/images/`.

| Diagramme | Fichier source |
|---|---|
| Cas d'utilisation | `docs/uml/use-case.puml` |
| Classes | `docs/uml/class-diagram.puml` |
| Séquence : financer un prêt | `docs/uml/sequence-fund-loan.puml` |
| Séquence : payer une échéance | `docs/uml/sequence-repay.puml` |
| Séquence : créer une demande | `docs/uml/sequence-create-loan.puml` |
| États d'un prêt | `docs/uml/state-loan.puml` |

### 8.1 Cas d'utilisation

![Diagramme de cas d'utilisation](docs/images/use-case.png)

Principaux cas : s'inscrire, créer une demande, déposer une garantie, se porter garant, financer un prêt, payer une échéance, consulter son portefeuille, vérifier un compte, valider une demande, consulter le journal d'audit.

### 8.2 Classes

![Diagramme de classes](docs/images/class-diagram.png)

Classes principales : `User`, `Wallet`, `Loan`, `Guarantee`, `Funding`, `Installment`, `Repayment`, `ProtectionFund`, `AuditLog`, ainsi que les services et l'interface `EscrowService`.

### 8.3 Séquence : financer un prêt

![Séquence financement](docs/images/sequence-fund-loan.png)

```
Prêteur     React      Spring Boot     PostgreSQL     LoanEscrow     HCS
   │  clic    │             │               │              │           │
   │─────────>│  POST /fund │               │              │           │
   │          │────────────>│ vérifie règles│              │           │
   │          │             │──────────────>│              │           │
   │          │             │        fund(loanId, montant) │           │
   │          │             │─────────────────────────────>│           │
   │          │             │          reçu de transaction │           │
   │          │             │<─────────────────────────────│           │
   │          │             │ enregistre le financement    │           │
   │          │             │──────────────>│              │           │
   │          │             │ publie l'événement d'audit   │           │
   │          │             │─────────────────────────────────────────>│
   │          │   200 OK    │               │              │           │
   │          │<────────────│               │              │           │
   │ confirmation           │               │              │           │
   │<─────────│             │               │              │           │
```

### 8.4 Séquence : payer une échéance

![Séquence remboursement](docs/images/sequence-repay.png)

---

## 9. Base de données

Les scripts se trouvent dans le dossier `database/` :

- `schema.sql` : création des tables, clés et contraintes
- `data.sql` : jeu de données de démonstration (utilisateurs Ali, Sara, Karim, un administrateur, des prêts à différents stades)

### 9.1 Schéma relationnel

```
users ─────────< wallets
  │
  ├──────────< loans >──────────── users (emprunteur)
  │              │
  │              ├────< guarantees >──── users (garant)
  │              ├────< fundings  >──── users (prêteur)
  │              └────< installments
  │                         │
  │                         └────< repayments
  │                                    │
  │                                    └────< repayment_shares >── fundings
  │
  ├──────────< notifications
  └──────────< audit_logs

protection_fund_movements >──── loans
```

### 9.2 Tables principales

| Table | Contenu | Clés |
|---|---|---|
| `users` | identité, rôle, statut KYC, score | PK `id`, unique `email` |
| `wallets` | compte Hedera, solde mMAD | PK `id`, FK `user_id` |
| `loans` | montant, durée, taux, statut, dates | PK `id`, FK `borrower_id` |
| `guarantees` | garanties de l'emprunteur et du garant | PK `id`, FK `loan_id`, `user_id` |
| `fundings` | participation de chaque prêteur | PK `id`, FK `loan_id`, `lender_id` |
| `installments` | échéancier : numéro, date, capital, intérêts | PK `id`, FK `loan_id`, unique (`loan_id`, `number`) |
| `repayments` | paiements effectués | PK `id`, FK `installment_id` |
| `repayment_shares` | part reversée à chaque prêteur | PK `id`, FK `repayment_id`, `funding_id` |
| `protection_fund_movements` | entrées et sorties du fonds | PK `id`, FK `loan_id` |
| `audit_logs` | qui, quoi, quand, identifiant de transaction Hedera | PK `id`, FK `user_id` |
| `notifications` | messages internes | PK `id`, FK `user_id` |

### 9.3 Choix de conception

- **Normalisation en troisième forme normale.** Chaque information n'est stockée qu'à un seul endroit. Le montant financé d'un prêt n'est pas stocké dans `loans` : il se calcule à partir de `fundings`.
- **Relation plusieurs-à-plusieurs** entre prêteurs et prêts, résolue par la table `fundings`, qui porte aussi le montant de chaque participation.
- **Montants en `NUMERIC(15,2)`**, jamais en type flottant.
- **Historique non modifiable.** Les opérations financières ne sont jamais supprimées ni modifiées. Une correction se fait par une opération inverse.
- **Contraintes `CHECK`** sur les montants (positifs), les durées (3 à 24) et les statuts.
- **Index** sur les colonnes de recherche fréquentes (`loans.status`, `fundings.lender_id`, `installments.due_date`).
- **Identifiants Hedera** (`hedera_tx_id`) conservés pour relier chaque ligne à sa preuve sur la blockchain.

---

## 10. Principes SOLID et Clean Code

| Principe | Application dans le projet |
|---|---|
| **S** – Responsabilité unique | `ScheduleCalculator` ne fait que calculer un échéancier, `ScoringService` ne fait que gérer le score, les contrôleurs ne contiennent aucune logique métier |
| **O** – Ouvert / fermé | Ajouter le séquestre Hedera n'a demandé aucune modification des services existants : une nouvelle implémentation de `EscrowService` suffit |
| **L** – Substitution de Liskov | `DatabaseEscrowService` et `HederaEscrowService` sont interchangeables, les tests passent avec l'une comme avec l'autre |
| **I** – Ségrégation des interfaces | Interfaces courtes et ciblées (`EscrowService`, `AuditPublisher`, `NotificationSender`) plutôt qu'une interface générale |
| **D** – Inversion des dépendances | Les services dépendent d'abstractions injectées par Spring, jamais d'une implémentation concrète |

Autres pratiques appliquées :

- noms explicites, méthodes courtes, pas de duplication
- DTO séparés des entités, validation des entrées avec Bean Validation
- gestion centralisée des erreurs (`@ControllerAdvice`) avec des messages compréhensibles
- `@Transactional` sur toute opération qui modifie plusieurs soldes
- mots de passe hachés avec BCrypt, accès contrôlé par rôle

---

## 11. Gestion de versions

Le projet est versionné avec Git et hébergé sur GitHub.

### 11.1 Branches

```
main       ──●────────────────────●──────────────●──   versions stables
              \                  /              /
develop        ●──●──●──●──●──●─●──●──●──●──●──●       intégration
                \    /    \    /     \     /
feature/...      ●──●      ●──●       ●───●            une fonctionnalité
fix/...                                                 une correction
```

- `main` : uniquement des versions stables, protégée
- `develop` : intégration continue du travail
- `feature/<nom>` : une branche par fonctionnalité
- `fix/<numéro-issue>` : une branche par bug

### 11.2 Commits

Les messages suivent la convention Conventional Commits :

```
feat(loan): ajouter le calcul de l'échéancier
fix(funding): refuser un financement supérieur au montant restant
docs(readme): documenter le schéma de base de données
test(scoring): couvrir les cas de défaut de paiement
```

### 11.3 Pull requests

Toute modification passe par une pull request vers `develop`. Elle doit être relue et approuvée par l'autre membre du binôme, et la CI doit être au vert avant la fusion.

---

## 12. Build, intégration continue et déploiement

- **Back-end** : Maven (`mvn clean verify` compile, exécute les tests et produit le JAR)
- **Front-end** : npm (`npm run build`)
- **Contrat** : Hardhat (`npx hardhat test`, puis script de déploiement)
- **Intégration continue** : à chaque push et pull request, GitHub Actions compile les trois parties et exécute tous les tests
- **Déploiement** : Docker Compose lance PostgreSQL, le back-end et le front-end en une commande

```
push / pull request
        │
        v
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│ backend       │   │ frontend      │   │ blockchain    │
│ mvn verify    │   │ npm test      │   │ hardhat test  │
│               │   │ npm run build │   │               │
└───────┬───────┘   └───────┬───────┘   └───────┬───────┘
        └───────────────────┼───────────────────┘
                            v
                 fusion autorisée si tout passe
```

---

## 13. Tests

| Niveau | Outil | Exemples |
|---|---|---|
| Unitaires back-end | JUnit 5, Mockito | calcul de la mensualité, répartition entre prêteurs, évolution du score, passage en défaut |
| Intégration back-end | Spring Boot Test, MockMvc | création d'une demande, financement jusqu'à 100 %, refus si solde insuffisant |
| Smart contract | Hardhat, Chai | versement à 100 %, restitution après expiration, refus d'un double versement |
| Front-end | Vitest, React Testing Library | formulaire de demande, affichage des erreurs |

Exemple de test de règle métier :

```java
@Test
void mensualite_pour_10000_sur_12_mois_a_8_pourcent() {
    BigDecimal mensualite = calculator.monthlyPayment(
            new BigDecimal("10000"), new BigDecimal("0.08"), 12);

    assertEquals(new BigDecimal("869.88"), mensualite);
}
```

Taux de couverture visé sur la couche service : 70 % au minimum.

---

## 14. Processus de correction des bugs

```
 1. Détection          test qui échoue, retour d'un utilisateur, revue de code
        │
        v
 2. Signalement        issue GitHub (modèle "Bug report") :
        │              étapes de reproduction, résultat attendu, résultat obtenu
        v
 3. Qualification      labels : bug, priorité (haute, moyenne, basse), module
        │
        v
 4. Correction         branche fix/<numéro>, test qui reproduit le bug d'abord
        │
        v
 5. Revue              pull request liée à l'issue ("Fixes #<numéro>")
        │
        v
 6. Validation         CI au vert, relecture par l'autre membre
        │
        v
 7. Clôture            fusion, fermeture automatique de l'issue
```

Chaque bug corrigé laisse derrière lui un test de non-régression. Les issues sont revues deux fois par semaine sur le tableau GitHub Projects (colonnes : À faire, En cours, En revue, Terminé).

Exemples de bugs traités pendant le projet :

| Issue | Description | Correction |
|---|---|---|
| #[n] | [à compléter] | [à compléter] |
| #[n] | [à compléter] | [à compléter] |

---

## 15. Installation et lancement

### 15.1 Prérequis

- Java 21
- Node.js 20 ou supérieur
- Docker et Docker Compose
- Un compte sur le portail développeur Hedera (testnet), uniquement pour le mode blockchain

### 15.2 Lancement rapide (mode simulé)

```bash
git clone [url-du-depot]
cd lendhub
docker compose up --build
```

- Application : http://localhost:5173
- API : http://localhost:8080/api

Comptes de démonstration :

| Rôle | E-mail | Mot de passe |
|---|---|---|
| Administrateur | admin@lendhub.test | défini dans `database/data.sql` |
| Emprunteur | ali@lendhub.test | défini dans `database/data.sql` |
| Prêteur | sara@lendhub.test | défini dans `database/data.sql` |
| Prêteur | karim@lendhub.test | défini dans `database/data.sql` |

### 15.3 Mode blockchain

1. Copier `.env.example` en `.env` et renseigner l'identifiant et la clé du compte opérateur Hedera testnet.
2. Créer le jeton et déployer le contrat :

```bash
cd blockchain
npm install
npx hardhat run scripts/deploy.ts --network hedera_testnet
```

3. Reporter les identifiants obtenus dans `.env`, puis passer `LENDHUB_ESCROW_MODE=hedera`.
4. Relancer `docker compose up`.

Le script de déploiement peut être relancé à tout moment, notamment après une réinitialisation du réseau de test.

---

## 16. Démonstration vidéo

Lien : [à compléter]

Déroulé de la vidéo :

1. Inscription et vérification d'un compte
2. Création de la demande d'Ali avec simulation de la mensualité
3. Financement par Sara et Karim, barre de progression
4. Versement automatique et vérification de la transaction sur HashScan
5. Paiement d'une échéance et répartition entre les prêteurs
6. Avance du temps, retard puis défaut, distribution des garanties
7. Journal d'audit et tableau de bord administrateur

---

## 17. Cadre légal et limites

LendHub est un prototype. Aucun argent réel n'est utilisé et aucune donnée personnelle réelle n'est collectée : les identités et numéros de CIN du jeu de données sont fictifs. Un bandeau le rappelle dans l'application.

Une mise en production au Maroc nécessiterait au minimum :

- un agrément de plateforme de financement collaboratif (loi n° 15-18) ;
- la conformité à la loi n° 09-08 sur la protection des données personnelles et une déclaration auprès de la CNDP ;
- des procédures de lutte contre le blanchiment et de vérification d'identité ;
- un cadre adapté aux crypto-actifs, aujourd'hui en préparation (projet de loi n° 42.25), et un stablecoin en dirhams émis par un établissement habilité.

Limites techniques connues :

- les clés des comptes Hedera des utilisateurs sont gérées par la plateforme, ce qui simplifie l'usage mais suppose de faire confiance à LendHub pour leur conservation ;
- le réseau de test Hedera est réinitialisé périodiquement, ce que compense le script de redéploiement ;
- la vérification d'identité est simulée par une validation manuelle de l'administrateur.

---

## 18. Améliorations futures

- Connexion d'un portefeuille personnel (HashPack) pour que chaque utilisateur garde ses propres clés
- Garantie en actifs variables avec un oracle de prix et une liquidation automatique
- Reconnaissance de dette sous forme de jeton non fongible, cessible entre prêteurs
- Score de fiabilité enrichi (historique, revenus déclarés, ancienneté)
- Application mobile
- Tests de bout en bout avec Playwright

---

## 19. Conclusion

Ce projet nous a permis de parcourir toutes les étapes d'un développement logiciel : analyse d'un besoin réel, conception UML, modélisation d'une base relationnelle, architecture en couches, intégration d'un service externe exigeant, tests et travail en équipe avec Git.

La principale difficulté a été de concilier deux mondes : la base de données, rapide et souple, et la blockchain, lente mais digne de confiance. L'interface `EscrowService` a été la clé de cette conciliation. Elle nous a aussi montré concrètement l'intérêt des principes SOLID, que nous connaissions surtout en théorie.

Nous retenons enfin qu'une technologie ne résout pas tout : la blockchain empêche la fraude sur les fonds, mais la confiance entre emprunteurs et prêteurs repose toujours sur de bonnes règles métier.
