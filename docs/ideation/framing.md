# Kipay — Framing Dossier

> **Projet :** Kipay (« Qui paie ? ») — Répartition équitable et ludique des charges du foyer selon la consommation réelle.  
> **Phase :** T7 — Idéation (**100 % Produit, Zéro Code**)  
> **Équipe fondatrice :** Trio MSc Epitech (2 profils IA, 1 profil Réseau / Infrastructure)

---

## 1. Le problème cœur (Core Problem)

Dans un logement partagé (colocation, couple, famille), les charges variables (eau, électricité, chauffage) et fixes (loyer, internet) sont presque systématiquement divisées **à parts égales**, malgré des écarts majeurs d'usage entre occupants : durée des douches, nombre de jours de télétravail, équipements personnels énergivores (PC fixe, chauffage d'appoint), ou encore différence de surface entre chambres.

Ce partage uniforme génère trois frictions concrètes :
1. **Sentiment d'injustice et tensions relationnelles :** les occupants sobres financent mécaniquement la surconsommation des autres, mais hésitent à aborder le sujet par crainte de créer un conflit ou de paraître mesquins *(à relier à vos preuves : `field-evidence/interview-01-colocation.md`, `interview-02-couple.md`)*.
2. **Charge mentale et opacité des factures :** une seule personne titulaire des contrats avance les frais, déchiffre les factures énergétiques (abonnements vs kWh/m³) et relance les autres chaque mois *(à relier : `field-evidence/interview-01-colocation.md`)*.
3. **Absence totale d'incitation aux économies :** lorsque la dépense est diluée à parts égales, aucun occupant n'est directement récompensé pour ses efforts de sobriété ; les factures restent élevées pour tout le foyer *(à relier : `field-evidence/interview-03-famille.md`)*.

---

## 2. Personas cibles (Target Personas)

### Segment prioritaire (Target First) : Colocations d'étudiants & jeunes actifs (18–30 ans)
- **Contexte & parcours quotidien :** 2 à 5 colocataires aux budgets contraints et aux emplois du temps hétérogènes (alternance, cours, télétravail, week-ends absents). Chaque fin de mois, le colocataire titulaire des contrats envoie une photo de facture sur WhatsApp et demande un virement divisé à parts égales.
- **Limites des workarounds actuels :** tableurs Excel abandonnés au bout de deux mois, paywalls agressifs sur les apps de partage existantes, et gêne sociale au moment de renégocier la clé de répartition.
- **Pourquoi cibler ce segment en premier :** douleur financière et relationnelle immédiate, forte adoption des applications mobiles gamifiées, et croissance organique intégrée (1 utilisateur invite 2 à 4 colocataires dès l'inscription).

### Segments secondaires (expansion naturelle)
- **Couples (25–40 ans) :** recherchent un partage transparent, équitable et apaisé (ex. un partenaire en télétravail intégral vs l'autre au bureau) sans transformer le budget du couple en comptabilité froide.
- **Familles avec adolescents (35–55 ans) :** les parents règlent les factures mais manquent d'un levier positif et ludique pour responsabiliser les enfants face à la consommation d'eau et d'électricité.

---

## 3. Proposition de valeur (Value Proposition)

**Concept fonctionnel :** Kipay est une application de partage des charges du foyer qui calcule automatiquement la part équitable de chaque occupant à partir de son profil d'usage, lit automatiquement les factures par IA sur simple photo et transforme les économies d'eau et d'énergie en défis collectifs animés par la mascotte **Kipy**.

### Capacités fonctionnelles clés
1. **Profils de consommation collaboratifs :** chaque membre renseigne ses habitudes (durée/fréquence des douches, jours de télétravail, équipements perso, surface de chambre pour le loyer). Pour répondre à l'absence de sous-compteurs individuels au démarrage, le profil est **validé par le groupe** et **réajusté chaque mois**.
2. **Lecture de factures par IA :** une simple photo de facture (électricité, eau, internet, loyer) extrait automatiquement les montants et génère la répartition instantanée.
3. **Défis d'économie gamifiés :** un membre propose un défi (ex. *« douches de 5 min max pendant 2 semaines »*), le groupe vote à la majorité, l'app estime l'économie réalisée sur la facture suivante et récompense les participants (points, badges, réactions de Kipy).
4. **Gouvernance adaptée à chaque type de foyer :**
   - **Mode Coloc :** droits égaux, décisions prises à la majorité.
   - **Mode Couple :** double validation obligatoire pour toute modification de règle.
   - **Mode Famille :** parents administrateurs payeurs, enfants participants actifs aux défis et badges sans payer.
5. **Socle essentiel gratuit sans limite :** factures récurrentes, simplification des dettes, lien d'invitation et photo de facture gratuits sans quota quotidien.
6. **Trajectoire de précision progressive :** connexion future aux données réelles de consommation électrique via **Enedis Data Connect (Linky)** avec consentement explicite, puis intégration optionnelle de **capteurs connectés** pour les foyers souhaitant une mesure automatisée.

### Bénéfices opérationnels mesurables
- **Apaisement du foyer :** une règle objective, co-validée dès le départ, qui remplace les non-dits.
- **Gain de temps mensuel :** fin de la saisie manuelle des factures et des relances de remboursement.
- **Réduction mesurable des charges :** baisse de la facture globale portée par la dynamique de jeu des défis collectifs.

---

## 4. Benchmark concurrentiel (Direct & Indirect)

| Alternative | Type | Où elle échoue pour nos personas | Ce qui fait qu'ils l'utilisent quand même |
| :--- | :--- | :--- | :--- |
| **Tricount** | Direct | Aucun calcul lié à la consommation ; plusieurs fonctionnalités passées payantes ; aucune dimension d'économie ou de gamification. | Habitude installée en France, simplicité extrême, partage facile par lien d'invitation. |
| **Splitwise** | Direct | Plafonné à 4 dépenses/jour en version gratuite ; interface comptable austère ; ne gère pas les profils d'habitudes. | Richesse des options de partage (pourcentages, parts, récurrence) et base utilisateurs massive. |
| **Colively** | Direct | Extraction IA des factures d'énergie, mais approche strictement utilitaire sans gamification ni profils d'usage multi-charges. | Automatise ponctuellement la découpe des factures d'énergie. |
| **Flatastic** | Direct (adjacent) | Centré sur les tâches ménagères ; ne répond pas au calcul équitable des charges d'eau et d'électricité. | Système de points ludique apprécié dans les colocations. |
| **WattShare / GridLite / DormShare** | Direct (US) | Conçus pour le marché américain (ex. GridLite limité à New York) et dépendants d'intégrations compteurs locales non transposables telles quelles en France. | Modèle factuel basé sur des relevés de compteur là où l'infrastructure locale le permet. |
| **Excel / Google Sheets + WhatsApp** | Indirect | Saisie manuelle chronophage, erreurs de formules, repose sur un seul colocataire motivé qui finit par lâcher. | Gratuit à 100 %, totalement flexible, aucun compte supplémentaire requis. |
| **Compte joint / 50-50 informel** | Indirect | Masque totalement les écarts réels d'usage et laisse s'accumuler la frustration. | Zéro effort de mise en place et évite la discussion délicate au moment de payer. |

### Créneau unique de Kipay
Sur le marché français, **aucune application** ne réunit un **cœur de partage gratuit sans limite**, une **répartition indexée sur la consommation réelle** et une **gamification sociale** incitant le foyer à réduire ensemble ses factures.
