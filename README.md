# CRM SOAGA — Prototype

Prototype de CRM (gestion de la relation client) aux couleurs de la charte SOAGA, construit à partir du *Cahier de besoins — Acquisition et déploiement d'une solution de Gestion de la Relation Client (CRM)* (SOAGA, août 2026).

Identité visuelle (couleurs, logo, typographie) conforme à `BRAND.md`, extrait du *SOAGA Brand Guideline 2026 — charte digitale* officiel.

## Périmètre de cette v1 ("cœur commercial")

Le cahier de besoins couvre un périmètre très large (leads, pipeline, marketing automation, réseaux sociaux, chatbot, WhatsApp Business, service client avec SLA, vision 360°, reporting, intégrations SI, sécurité…). Cette première version se concentre sur le cœur commercial :

- **Leads** — capture, qualification, scoring (froid / tiède / chaud). Champs du cahier des charges (M1.2, M1.3) : civilité, téléphone ou e-mail (au moins l'un des deux), type de lead (particulier, entreprise / épargne salariale, institutionnel, diaspora), source, canal d'entrée, campagne.
- **Fiche de qualification** (M1.7) — objectif d'épargne, horizon de placement, montant envisagé, tolérance au risque, tranche de revenus, préférence de contact, avec un compteur « x/6 ». Un lead ne peut passer en « Qualifié » (ou plus loin) que si la fiche est complète.
- **Parcours prospect FCP** — vue Kanban glisser-déposer sur les étapes du cahier des charges (§5) : Nouveau lead → À qualifier → Qualifié → RDV planifié → RDV réalisé → Proposition FCP → Souscription → Client, plus Perdu (motif obligatoire) et À réactiver. Chaque fiche affiche depuis quand elle est dans son étape et l'historique du temps passé par étape. Les fiches enregistrées avec les anciennes étapes « Prospect » et « Opportunité » s'affichent en « RDV planifié » et « Proposition FCP ».
- **Rendez-vous** (M4, §10.3) — calendrier semaine (lundi–vendredi, 8 h – 17 h 30) de toute l'équipe ou « Mes RDV » ; clic sur un créneau libre pour planifier. Types découverte (30 min), présentation FCP (45 min), entreprise (60 min) ; lieux agence Cotonou, succursale Abidjan, visio Teams, téléphone. Contrôles : horaires d'ouverture, 15 min de temps tampon, 6 RDV maximum par commercial et par jour. Statuts programmé, confirmé, réalisé, reporté, non honoré ; compte rendu obligatoire (alerte et compteur tant qu'il manque). Planifier fait passer le prospect en « RDV planifié » (et vaut 1re prise en charge), « Réalisé » en « RDV réalisé » ; « Non honoré » crée une tâche de reprogrammation, « Reporté » ouvre la planification d'un nouveau créneau. RDV visibles dans la fiche du prospect et son journal. Pas encore : synchronisation Outlook, page publique de réservation, envoi des rappels J-1 / H-2.
- **Opportunités & propositions** (M3, M2.4, M2.5) — une opportunité relie un prospect ou un client à un FCP du catalogue, un montant visé, une échéance, une probabilité et un horizon ; 4 pipelines (particuliers, entreprises / épargne salariale, institutionnels, versements additionnels clients), proposé automatiquement selon le type de lead. Avertissement si le FCP dépasse la tolérance au risque du prospect. Suivi de la proposition (à préparer, envoyée, ouverte, acceptée, refusée) avec canal d'envoi ; « Envoyée » fait passer le prospect en « Proposition FCP ». Aperçu imprimable / PDF de la proposition aux couleurs SOAGA. Gagnée → tâche « demande de souscription à saisir dans VALORIX » et passage du prospect en « Souscription » ; perdue → motif obligatoire. Alertes : sans activité depuis 10 jours, échéance dépassée. Montant visé, prévision pondérée (montant × probabilité), filtres. Les opportunités apparaissent aussi dans la fiche du prospect et dans son journal.
- **Catalogue FCP** (M2.3) — une fiche par fonds SOAGA (10 fonds) : VL, performance depuis le 1er janvier et depuis l'origine, indicateur de risque SRRI 1 à 7 et profil (1–2 Prudent, 3–4 Équilibré, 5–7 Dynamique), horizon conseillé, souscription minimale, objectif, indice de référence, frais, encours, agrément, lien vers la fiche soaga.net (DICI et prospectus). Filtres par catégorie et par profil de risque, recherche. Visible par tous les rôles.
- **FCP adaptés au profil** — dans la fiche d'un lead, dès que la tolérance au risque est renseignée, liste des fonds dont le risque et l'horizon conviennent au prospect (suggestion de FCP prévue à l'étape « Qualifié »).
- **Clients & partenaires** — fiche 360° : informations, historique des échanges, activités liées, tickets liés.
- **Activités & tâches** — appels, rendez-vous, relances, avec repérage des échéances en retard.
- **Tickets & réclamations** — catégorie, priorité, statut, et calcul automatique du respect du SLA (4h / 24h / 72h / 5j selon la priorité).
- **Tableaux de bord** (§8) — par rôle. *Commercial* : mes leads actifs, mes leads pris en charge à temps, mon pipeline pondéré, ma collecte du mois, puis **« Ma journée »** (RDV du jour, leads à traiter avec compte à rebours, relances en retard, propositions sans réponse depuis 3 jours, comptes rendus à saisir), mon entonnoir de conversion, mes leads sans suivi. *Direction / administrateur* : leads actifs, % pris en charge à temps, pipeline pondéré, collecte gagnée du mois ; **entonnoir de conversion** (volume ayant atteint chaque étape, taux de passage, durée moyenne par étape) ; **motifs de perte** ; **activité commerciale** par commercial sur 30 jours (RDV, réalisés, non honorés, propositions, gagnées, collecte ; taux de RDV non honorés et de transformation RDV → souscription avec leurs cibles) ; la journée de l'équipe. *Service client* et *Marketing* : inchangés (+ % de leads pris en charge à temps pour le marketing). La collecte affichée est celle des opportunités gagnées, avant validation dans VALORIX.
- **Paramètres** (§10, réservé à l'administrateur et à la direction) — aucun délai codé en dur : horaires ouvrés ; délais de 1re prise en charge (lead chaud / standard) et seuil d'alerte ; temps tampon et nombre max de RDV par jour ; relance d'une proposition sans réponse ; alerte d'opportunité sans activité ; objectifs de collecte mensuels (équipe et par commercial, qui colorent la tuile « Collecte » en vert / orange / rouge). Chaque valeur a ses bornes, sa valeur par défaut et un bouton « défaut » ; chaque modification est journalisée (historique en bas de page). **Jours fériés** du Bénin et de la Côte d'Ivoire (fin 2026 – 2027), modifiables : exclus du calcul des délais (calendrier de Cotonou) et bloqués pour les RDV selon l'agence ; les fêtes musulmanes sont des dates estimées, à corriger à chaque communiqué officiel. Avec Supabase, seuls les administrateurs peuvent écrire les paramètres (règle serveur, collection « settings »).
- **Journal d'audit** — qui a créé, modifié (valeur avant → après) ou supprimé chaque fiche/tâche/ticket/campagne, avec auteur et date ; visible par fiche (onglet « Journal ») et dans le flux d'activité global du tableau de bord.
- **Rôles et accès** — le rôle est **attribué par un administrateur** (page « Équipe ») et détermine les modules visibles et le tableau de bord :
  - *Commercial* : tableau de bord de son portefeuille (mes leads, mon pipeline, mes tâches, mes leads sans suivi), Leads, Pipeline, Clients, Activités, Base de connaissances ;
  - *Service client* : tableau de bord tickets / SLA / satisfaction, Clients, Activités, Tickets, Base de connaissances ;
  - *Marketing* : tableau de bord sources / campagnes / consentements, Leads, Campagnes, Base de connaissances, Rapports ;
  - *Direction* et *Administrateur* : tous les modules et la vue d'ensemble.
  L'attribution des rôles est vérifiée par le stockage (personne ne peut se donner un rôle lui-même). Les restrictions de modules sont appliquées par l'application ; un cloisonnement des données par rôle côté serveur reste à faire.
- **Import de leads (CSV)** — import d'un fichier Excel enregistré en CSV, avec aperçu, reconnaissance automatique des colonnes (Nom ou Prénom + Nom, Civilité, E-mail, Téléphone, Société, Type, Source, Canal, Campagne, Notes) ; les valeurs sont reconnues même écrites autrement (« Madame » → Mme, « Facebook » → Facebook / Instagram, « Société » → Entreprise…), et une valeur inconnue est signalée puis remplacée par la valeur par défaut choisie, détection des doublons et modèle téléchargeable.
- **Doublons** — alerte à la création d'une fiche et badge « Doublon ? » (même e-mail, même téléphone ou même nom + société).
- **Consentements** — e-mail / SMS / WhatsApp par fiche, avec date et origine ; les campagnes e-mail / SMS / WhatsApp ne ciblent que les contacts ayant consenti.
- **Prise en charge des leads** (M1.6, §10.1–10.2) — délai cible de 1re prise en charge en minutes **ouvrées** (lundi–vendredi, 8 h – 17 h 30, heure de Cotonou) : 30 min pour un lead chaud (RDV demandé, WhatsApp, simulateur), 2 h sinon. Compte à rebours sur chaque nouveau lead, alerte à 50 % du délai, « hors délai — escaladé au responsable » au dépassement. La 1re prise en charge est enregistrée automatiquement au premier échange journalisé (ou en sortant le lead de « Nouveau ») et le lead passe en « À qualifier ». Un lead « sans suivi » = sans propriétaire ou hors délai. Tableau de bord : % de leads pris en charge dans le délai (30 j, cible > 90 %) et délai moyen. Jours fériés et escalade par notification : à venir (onglet Paramètres).
- **Service client enrichi** — base de connaissances (FAQ), escalade d'un ticket (passe en urgence + crée une tâche de suivi automatique), note de satisfaction (CSAT) à la clôture.
- **Campagnes marketing (simulées)** — création d'une campagne ciblée (étape/source), lancement générant des statistiques d'envoi/ouverture/clic/conversion simulées pour la démonstration (aucun message n'est réellement envoyé).
- **Rapports** — filtres par période et par propriétaire, délai moyen de résolution des tickets, CSAT moyen, prévisions de collecte par commercial (opportunités ouvertes, montant visé et prévision pondérée), et export CSV des fiches.

## Fichiers

- `landing.html` — page vitrine publique (façon zoho.com/soaga.net) : présentation du produit, captures d'écran réelles, bouton « Se connecter » vers l'application. C'est la page qu'on verrait avant de se connecter.
- `index.html` — l'application CRM elle-même (HTML/CSS/JS, un seul fichier, sans dépendance de build). C'est la page « après connexion ».
- `fonds.json` — fiches des fonds SOAGA (relevées sur soaga.net au 25/11/2026) : VL, variation, YTD, SRRI, horizon, minimum, frais, indice, objectif, encours, agrément, lien. Utilisé par la bande déroulante de la vitrine et par le Catalogue FCP du CRM. Pour mettre à jour les VL : modifier ce fichier et l'envoyer sur GitHub. La version Artefact Claude ne peut pas lire ce fichier : elle utilise la copie placée dans `index.html` entre `/*FONDS_JSON*/` et `/*FIN_FONDS_JSON*/`, à recopier après chaque mise à jour.
- `config.js` — adresse et clé publique du projet Supabase (à renseigner).
- `supabase-adapter.js` — connecteur Supabase : connexion, base de données, temps réel.
- `supabase-schema.sql` — tables et règles d'accès à exécuter une fois dans Supabase.
- `dashboard.png`, `pipeline.png` — captures d'écran réelles de l'application, utilisées par `landing.html`.
- `persona-*.jpg`, `photo-*.jpg`, `campagne-1.jpg` — photos issues du Brand Guideline SOAGA 2026, utilisées par `landing.html` (personas clients, visuels d'équipe et de campagne).

## Comment l'ouvrir

### Option 1 — Artefact Claude (version actuelle, avec données partagées en direct)
Les deux pages sont publiées comme Artefacts Claude, avec stockage partagé en temps réel pour le CRM (toute personne ayant le lien voit et modifie les mêmes données) :
- Page vitrine : https://claude.ai/artifact/3n1sVxCeQsRGNmcovbduhn
- Application CRM : https://claude.ai/artifact/WhV6Y9FvREwGAj2Nu6rtaA

### Option 2 — Mise en ligne avec Supabase (vraie base + vrais comptes)
Hors Artefact Claude (Vercel, serveur…), l'application se branche sur **Supabase** (offre gratuite) grâce à `supabase-adapter.js` : vrais comptes e-mail / mot de passe, données partagées en temps réel entre collègues, journal d'audit conservé en base et **non modifiable** (règle appliquée côté serveur).

1. Créez un compte gratuit sur https://supabase.com puis un projet (région la plus proche, ex. *West EU*).
2. Dans **SQL Editor → New query**, collez tout le contenu de `supabase-schema.sql` et cliquez **Run**.
3. Dans **Authentication → Sign In / Providers → Email**, pour le prototype vous pouvez désactiver *Confirm email* (sinon chaque nouveau compte doit cliquer le lien reçu par e-mail).
4. Dans **Project Settings → API**, copiez l'**URL du projet** et la clé **publishable** (ou *anon*), et collez-les dans `config.js`.
5. Envoyez sur GitHub : Vercel redéploie tout seul.

Adresses sur Vercel :
- `/landing` — la vitrine ; « Se connecter » y fait une vraie connexion puis ouvre l'application.
- `/app` — l'application CRM (écran de connexion / création de compte si besoin).

Règles d'accès (définies dans `supabase-schema.sql`) :
- Il faut être connecté pour lire ou écrire quoi que ce soit.
- Le **premier compte créé devient administrateur** (accès à la page « Équipe »). Pour nommer un autre administrateur : `update profiles set is_admin = true where email = 'prenom.nom@soaga.net';` dans le SQL Editor.
- Chaque membre ne peut modifier que son propre rôle ; seul un administrateur gère l'équipe.
- Le journal d'audit ne peut être ni modifié ni supprimé par personne depuis l'application.

Si `config.js` est vide, l'application s'ouvre mais affiche « Base de données non configurée » et n'enregistre rien. Dans l'Artefact Claude, `config.js` est ignoré et le stockage intégré est utilisé.

## Prochaines étapes possibles

- Couleurs exactes de la charte SOAGA (logo/charte officielle à confirmer).
- Modules supplémentaires du cahier des besoins : marketing automation, réseaux sociaux, chatbot, WhatsApp Business, intégrations SI (Atlantis SGO, VALORIX, GESSICAV, Active Directory / Entra ID, Microsoft 365), sécurité et conformité avancées.

---
*Document de travail — prototype, non destiné à un usage en production tel quel.*
