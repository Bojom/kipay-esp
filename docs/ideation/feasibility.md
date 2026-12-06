# Kipay — Étude de Faisabilité Tripartite (Feasibility Study)

> **Phase :** T7 — Idéation (Analyse des contraintes et options — **sans verrouiller la stack technique**, réservée à la Phase 2).  
> Les trois axes ci-dessous (Technique, Légal/Réglementaire, Économique) sont conçus comme un ensemble cohérent : chaque contrainte juridique ou dépendance externe se traduit par un impact produit et financier explicite.

---

## 1. Faisabilité Technique (Contraintes, Dépendances & Options ouvertes)

### 1.1 Besoins fonctionnels et dépendances externes
| Brique fonctionnelle | Données / Services requis | Options ouvertes (à trancher en Phase 2) | Points de vigilance / Blocages potentiels |
| :--- | :--- | :--- | :--- |
| **Extraction IA de factures (OCR + structuration)** | Photos / PDF de factures françaises multi-fournisseurs (EDF, Engie, Veolia, Suez, Free, Orange, quittances de loyer). | (A) API d'extraction documentaire / modèles multimodaux managés ; (B) Pipeline OCR open-source auto-hébergé + modèle léger spécialisé. | Variété des mises en page, photos floues ou froissées, coût variable par scan si forte volumétrie. **Mitigation :** écran de validation rapide par l'utilisateur avant validation des parts. |
| **Moteur de répartition & Gouvernance multi-foyers** | Profils déclaratifs d'habitudes (eau, télétravail, appareils, m²), votes majoritaires / doubles validations, historique mensuel. | Algorithme de pondération transparent et paramétrable par le foyer, avec journal d'audit des modifications. | Risque d'effet « boîte noire » : si l'utilisateur ne comprend pas *pourquoi* il paie 38 %, il rejette l'app. **Mitigation :** décomposition visuelle lisible poste par poste. |
| **Relevés réels d'électricité (Phase 2 / Vision)** | API **Enedis Data Connect** (données de consommation des compteurs Linky). | Intégration directe Enedis Data Connect (après obtention SIRET) ou passage via un agrégateur énergétique agréé. | **Dépendance critique :** accès conditionné à une entité juridique immatriculée (numéro SIRET), validation sécurité par Enedis et consentement explicite du titulaire du contrat. Ne peut pas être bloquant pour le MVP. |
| **Capteurs connectés / Eau (Vision long terme)** | Prises connectées (électricité) et débitmètres / pommeaux connectés (eau). | Intégration via standards ouverts domotiques (ex. Matter / API constructeurs grand public) plutôt que fabrication de matériel propriétaire. | Fragmentation des constructeurs, coût matériel pour les étudiants (30–80 €/capteur). Maintenu strictement **optionnel**. |
| **Expérience mobile & Notifications** | Smartphones iOS et Android, appareil photo, notifications push (rappels factures, votes de défis, réactions Kipy). | Application mobile multiplateforme ou PWA mobile-first (décision reportée en Phase 2). | Fluidité des animations de la mascotte et mode hors-ligne partiel pour la saisie rapide. |

### 1.2 Limite matérielle structurelle identifiée
Contrairement à l'électricité (compteur Linky général par logement), **l'eau n'est quasiment jamais sous-comptée individuellement** dans les logements partagés français, et même Linky mesure le logement global plutôt que chaque personne. La précision au lancement repose donc obligatoirement sur un **modèle hybride** : facture réelle globale + profils d'habitudes co-validés mensuellement.

---

## 2. Faisabilité Légale & Réglementaire

### 2.1 Protection des données personnelles (RGPD)
- **Données traitées :** identité de compte (e-mail, prénom/pseudo), composition du foyer, habitudes de consommation déclarées (douches, présence/télétravail), images de factures (contenant adresse postale, nom du titulaire, numéro de point de livraison PDL/PRM, montants).
- **Données sensibles / à risque :** bien que non « sensibles » au sens strict de l'art. 9 RGPD, les courbes de charge fines (Linky) et les horaires de présence au domicile relèvent de la vie privée protégée par la CNIL (risque d'inférence d'absence du logement).
- **Base légale :** exécution du contrat (CGU) pour la gestion du foyer et le calcul des parts ; **consentement explicite et révocable** (art. 6.1.a RGPD) pour la connexion Enedis Data Connect, l'analyse marketing/affiliation sur factures et la participation des mineurs (consentement parental vérifié en mode *Famille*, conformément à la majorité numérique fixée à 15 ans en France).
- **Minimisation & conservation :** suppression automatique des images brutes de factures après extraction et validation (ou conservation chiffrée limitée à la demande), anonymisation des données agrégées, hébergement au sein de l'Union européenne.

### 2.2 Réglementations sectorielles & produit
- **IA & Factures (EU AI Act) :** l'extraction OCR/IA de factures et la suggestion de défis relèvent du **risque minimal** (obligation de transparence envers l'utilisateur sur l'utilisation de l'IA et supervision humaine systématique des montants extraits).
- **Services de paiement (DSP2 / ACPR) :** **point crucial** — Kipay **ne manipule aucun fonds** et n'exécute pas de virements bancaires pour éviter le statut réglementé d'établissement de paiement. L'application calcule les soldes simplifiés et renvoie vers les moyens externes habituels (virement bancaire, Wero/Paylib, Lydia/Sumeria).
- **Données Enedis / Linky :** respect strict des conditions Enedis Data Connect (SIRET obligatoire, interdiction de revente des données brutes, durée de consentement limitée et tableau de bord de révocation).
- **Propriété intellectuelle & Marque (« Kipay ») :** des usages homonymes existent (ancienne app suisse fermée, application de laverie, portefeuille crypto `kipay.eu`). Une recherche d'antériorité formelle auprès de l'**INPI** (`data.inpi.fr`) et de l'**EUIPO** (classes 9 et 42) est obligatoire avant toute commercialisation publique, avec un nom de repli prévu si une opposition apparaît.
- **Objets connectés (Phase 3) :** en s'appuyant sur des appareils tiers déjà certifiés CE / conformes au Cyber Resilience Act européen, Kipay évite la responsabilité réglementaire de fabricant matériel.

---

## 3. Viabilité Économique (Ordres de grandeur & Hypothèses explicites)

### 3.1 Hypothèses de dimensionnement (Horizon Année 1 post-lancement)
- **Base active cible :** 10 000 utilisateurs actifs mensuels, soit **~3 300 foyers actifs** (moyenne de 3 membres/foyer).
- **Volume de factures scannées :** 4 factures / foyer / mois = **13 200 scans IA / mois**.
- **Promesse produit non négociable :** le cœur de l'application (partage illimité, profils, scan de base, défis) reste **100 % gratuit** pour surclasser Splitwise et Tricount.

### 3.2 Ordres de grandeur des coûts mensuels (Hors salaires fondateurs durant l'EIP)
| Poste de coût | Hypothèse retenue | Estimation mensuelle (3 300 foyers) |
| :--- | :--- | :--- |
| **Infrastructure & hébergement UE** | Serveurs applicatifs, base de données chiffrée, stockage temporaire UE, sauvegardes | **80 € – 180 € / mois** |
| **Extraction IA des factures** | 13 200 scans/mois × ~0,005 € à 0,015 €/scan (selon option API vs auto-hébergé) | **70 € – 200 € / mois** |
| **Services tiers (e-mail, push, monitoring)** | Offres startup / paliers faible volume | **30 € – 70 € / mois** |
| **Conformité, légal & marque (lissé)** | Dépôt marque INPI (~200–300 €), CGU/Politique RGPD, nom de domaine, comptes stores (Apple 99 $/an, Google 25 $) | **60 € – 120 € / mois** (lissé sur 12 mois) |
| **Acquisition & marketing organique** | Campagnes étudiantes / réseaux sociaux / partenariats BDE | **150 € – 300 € / mois** |
| **Total coûts d'exploitation estimés** | — | **~390 € – 870 € / mois** |

### 3.3 Modèle de revenus (Compatible avec la gratuité du cœur)
1. **Affiliation contrats du foyer (Revenu principal — 100 % aligné économies) :**
   - L'IA lit déjà les tarifs sur les factures (électricité, gaz, box internet, assurance habitation). Avec le consentement explicite de l'utilisateur, Kipy propose un contrat moins cher en 2 clics.
   - *Hypothèse prudente :* 1,5 % des foyers changent 1 contrat par mois (~50 contrats/mois) × 35 € de commission moyenne (fourchette marché 20 €–80 €) = **~1 750 € / mois**.
2. **Abonnement optionnel « Kipay+ » par foyer (2,99 €/mois pour tout le logement) :**
   - Cosmétiques et tenues pour Kipy, thèmes visuels, historique analytique sur 12 mois, alertes d'anomalies de facture, export PDF/CSV.
   - *Hypothèse prudente :* 4 % de conversion foyer (~132 foyers) × 2,99 € (net après ~15–30 % commissions stores ≈ 2,25 €) = **~300 € / mois**.
3. **Relais moyen terme (Année 2+) :** défis sponsorisés par des marques d'équipements économes (pommeaux basse conso, prises connectées) et licences B2B pour résidences étudiantes / opérateurs de coliving.

### 3.4 Cohérence inter-axes (Comment Tech, Légal et Éco se tiennent)
- **Légal → Économique :** Ne pas gérer de flux financiers (hors DSP2) supprime les coûts d'agrément bancaire et de conformité KYC, maintenant un coût d'exploitation inférieur à 900 €/mois.
- **Légal → Produit & Revenus :** Les licences de données Enedis interdisant la revente de données brutes, l'affiliation s'appuie sur le **consentement explicite de l'utilisateur** autour de l'analyse de ses propres factures pour lui faire économiser de l'argent.
- **Technique → Économique :** Le coût marginal d'un scan IA (~0,01 €) reste négligeable face à la valeur d'un foyer converti en affiliation ou en Kipay+, garantissant la pérennité du cœur gratuit sans limite.

---

## 4. Conclusion : L'hypothèse la plus risquée (Riskiest Assumption)

### L'hypothèse la plus risquée du projet
> **« Les membres d'un foyer accepteront d'ajuster leurs parts financières à partir de profils de consommation déclaratifs (estimés et co-validés) avant même l'existence de mesures automatiques individuelles, sans que cela ne génère plus de conflits que le 50/50 actuel. »**

### Pourquoi c'est le risque n°1
Si le calcul basé sur les déclarations est perçu comme intrusif (« flicage » des douches), injuste ou trop pénible à négocier chaque mois, les foyers reviendront au 50/50 sur Tricount — ce qui invaliderait le cœur différenciant de Kipay (et rendrait secondaires les briques IA et gamification).

### Plan de mitigation & de validation dès la fin de T7 / début Phase 2
1. **Confrontation terrain immédiate (`field-evidence/`) :** tester auprès de colocataires et couples si le blocage porte sur le *principe* de payer selon son usage ou sur la *manière* de l'aborder (ton ludique vs ton accusateur).
2. **Design « zéro flicage » :** proposer des **paliers simples et bienveillants** (ex. *Éco / Standard / Grand confort*) plutôt qu'un chronométrage punitif, avec un **réajustement mensuel consensuel** (vote majoritaire en coloc, double accord en couple).
3. **Mode progressif :** permettre à un foyer de commencer sur un partage simple (loyer au m² + défis d'économie gratuits pour baisser la facture globale), puis d'activer la pondération par profil d'usage une fois la confiance installée.
4. **Validation avant industrialisation (Phase 2) :** tester des maquettes cliquables et simulations réelles de factures auprès de 10 foyers pilotes pour vérifier l'acceptation sociale de la clé de répartition avant d'investir dans les intégrations Enedis / IoT.
