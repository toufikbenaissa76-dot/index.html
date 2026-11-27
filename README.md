<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
  <title>Guide pratique – L'innovation technologique dans l'enseignement du français</title>
  <style>
    /* ===== RESET & PROTECTIONS ===== */
    *,
    *::before,
    *::after {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      font-size: 16px;
      -webkit-text-size-adjust: 100%;
      text-size-adjust: 100%;
    }

    body {
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      background-color: #f5f7fa;
      color: #1e2b3c;
      line-height: 1.7;
      padding: 2rem 1rem;
      word-spacing: normal;
      letter-spacing: normal;
      white-space: normal;
      overflow-wrap: break-word;
    }

    /* ===== CONTENEUR ===== */
    .guide {
      max-width: 1100px;
      margin: 0 auto;
      background: #ffffff;
      border-radius: 24px;
      box-shadow: 0 12px 30px rgba(0, 20, 40, 0.08);
      padding: 2.5rem 2.5rem;
    }

    /* ===== VARIABLES ===== */
    :root {
      --bleu-fonce: #1a2e4a;
      --bleu-moyen: #2c4a6e;
      --orange: #e67e22;
      --orange-clair: #f39c12;
      --gris-clair: #ecf0f3;
      --blanc: #ffffff;
      --texte: #1e2b3c;
    }

    /* ===== TYPOGRAPHIE ===== */
    h1 {
      font-size: 2rem;
      color: var(--bleu-fonce);
      border-bottom: 4px solid var(--orange);
      padding-bottom: 0.6rem;
      margin-bottom: 1.8rem;
      font-weight: 700;
      letter-spacing: normal;
      word-spacing: normal;
    }

    h2 {
      font-size: 1.5rem;
      color: var(--bleu-moyen);
      margin-top: 2.2rem;
      margin-bottom: 0.8rem;
      font-weight: 600;
      border-left: 6px solid var(--orange);
      padding-left: 1rem;
      letter-spacing: normal;
    }

    h3 {
      font-size: 1.2rem;
      color: var(--bleu-fonce);
      margin-top: 1.4rem;
      margin-bottom: 0.4rem;
      font-weight: 600;
      letter-spacing: normal;
    }

    p {
      margin-bottom: 0.8rem;
      white-space: normal;
      word-spacing: normal;
      letter-spacing: normal;
      overflow-wrap: break-word;
    }

    ul,
    ol {
      margin: 0.4rem 0 1rem 1.8rem;
      padding-left: 0.5rem;
    }

    li {
      margin-bottom: 0.3rem;
      white-space: normal;
      word-spacing: normal;
    }

    /* ===== TABLEAUX ===== */
    table {
      width: 100%;
      border-collapse: collapse;
      border-spacing: 0;
      margin: 1.2rem 0 1.8rem;
      font-size: 0.95rem;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.03);
      table-layout: auto;
    }

    th {
      background-color: var(--bleu-fonce);
      color: var(--blanc);
      font-weight: 600;
      padding: 0.8rem 0.6rem;
      text-align: left;
      border: 1px solid #2c4a6e;
      white-space: normal;
      word-spacing: normal;
    }

    td {
      padding: 0.7rem 0.6rem;
      border: 1px solid #d0dae6;
      background-color: var(--blanc);
      vertical-align: top;
      white-space: normal;
      word-spacing: normal;
      overflow-wrap: break-word;
    }

    tr:nth-child(even) td {
      background-color: #f8fafc;
    }

    /* ===== DISPOSITIFS ===== */
    .dispositif {
      background: #f9fbfd;
      border-left: 6px solid var(--orange);
      border-radius: 0 16px 16px 0;
      padding: 1.2rem 1.5rem;
      margin: 1.6rem 0;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.02);
    }

    .dispositif h2 {
      margin-top: 0;
      border-left: none;
      padding-left: 0;
      color: var(--bleu-fonce);
    }

    .badge {
      display: inline-block;
      background: var(--orange);
      color: #fff;
      font-weight: 600;
      font-size: 0.75rem;
      padding: 0.2rem 0.8rem;
      border-radius: 20px;
      letter-spacing: normal;
      text-transform: uppercase;
      margin-bottom: 0.4rem;
    }

    .meta {
      font-size: 0.9rem;
      color: #4a5b6e;
      background: var(--gris-clair);
      padding: 0.4rem 1rem;
      border-radius: 30px;
      display: inline-block;
      margin: 0.3rem 0.3rem 0.3rem 0;
    }

    /* ===== GRILLE D'ÉVALUATION ===== */
    .grille-eval th {
      background-color: var(--bleu-moyen);
    }

    .grille-eval td:first-child {
      font-weight: 600;
      background-color: #eef3f8;
    }

    /* ===== CONSEILS ===== */
    .conseils {
      background: #fef9e7;
      border-left: 6px solid var(--orange-clair);
      padding: 1rem 1.5rem;
      border-radius: 0 12px 12px 0;
      margin: 1.2rem 0;
    }

    .conseils ul {
      margin-bottom: 0;
    }

    .footer-note {
      font-size: 0.85rem;
      color: #6b7a8a;
      font-style: italic;
      margin-top: 0.4rem;
    }

    hr {
      border: none;
      border-top: 2px dashed #d0dae6;
      margin: 2rem 0;
    }

    /* ===== RESPONSIVE ===== */
    @media (max-width: 700px) {
      .guide {
        padding: 1.5rem;
      }
      h1 {
        font-size: 1.6rem;
      }
      h2 {
        font-size: 1.3rem;
      }
      table {
        font-size: 0.85rem;
      }
      th,
      td {
        padding: 0.5rem 0.4rem;
      }
    }
  </style>
</head>
<body>
  <div class="guide">

    <!-- ===== COUVERTURE ===== -->
    <header>
      <div class="badge">Soutenance de doctorat</div>
      <h1>L'innovation technologique dans l'enseignement du français à l'université</h1>
      <p style="font-size:1.2rem; font-weight:600; color:var(--bleu-moyen);">Impact des TICE dans l'approche par les tâches</p>
      <p style="font-size:1rem; margin-bottom:1.5rem;">Livret pratique – cinq dispositifs pédagogiques</p>

      <div style="display:flex; flex-wrap:wrap; gap:1.5rem; margin:1.5rem 0 1rem; background:var(--gris-clair); padding:1.2rem 1.8rem; border-radius:16px;">
        <div><strong>DOCTORANT</strong><br>BENAISSA Toufik</div>
        <div><strong>SPÉCIALITÉ</strong><br>Didactique du français</div>
        <div><strong>DIRECTRICE DE THÈSE</strong><br>Pr DELLALOU Naouèle</div>
      </div>
      <p style="font-size:0.9rem; color:#4a5b6e;">Scannez pour accéder à la version numérique – QR CODE</p>
    </header>

    <hr>

    <!-- ===== TABLE DES MATIÈRES ===== -->
    <h2>Table des matières</h2>
    <ul style="list-style:none; margin-left:0; columns:2; column-gap:2rem;">
      <li>Introduction et objectifs — 3</li>
      <li>Les outils numériques — 4</li>
      <li>Dispositif 1 : Réserver un hébergement — 5</li>
      <li>Dispositif 2 : Podcast universitaire — 6</li>
      <li>Dispositif 3 : Vidéo argumentative — 7</li>
      <li>Dispositif 4 : Guide numérique collaboratif — 8</li>
      <li>Dispositif 5 : Escape game numérique — 9</li>
      <li>Grille d'évaluation — 10</li>
      <li>Conditions de réussite — 11</li>
      <li>Conclusion, références et QR code — 12</li>
    </ul>

    <hr>

    <!-- ===== INTRODUCTION ET OBJECTIFS ===== -->
    <h2>Introduction et objectifs</h2>
    <h3>Pourquoi ce livret ?</h3>
    <p>Ce livret présente cinq dispositifs pédagogiques qui articulent les technologies de l'information et de la communication pour l'enseignement (TICE) et l'approche par les tâches dans l'enseignement du français à l'université.</p>
    <p>Chaque dispositif place l'étudiant dans une situation de communication authentique, avec une tâche finale concrète et une production partagée.</p>

    <h3>Objectifs</h3>
    <ul>
      <li>Rendre l'apprentissage du français actif et motivant.</li>
      <li>Développer les compétences langagières à travers des tâches réalistes.</li>
      <li>Intégrer des outils numériques accessibles et gratuits.</li>
      <li>Évaluer les productions de manière claire et transparente.</li>
    </ul>

    <h3>Les cinq dispositifs</h3>
    <ol>
      <li>Réserver un hébergement</li>
      <li>Réaliser un podcast universitaire</li>
      <li>Produire une vidéo argumentative</li>
      <li>Créer un guide numérique collaboratif</li>
      <li>Participer à un escape game numérique</li>
    </ol>

    <hr>

    <!-- ===== OUTILS NUMÉRIQUES ===== -->
    <h2>Les outils numériques</h2>
    <p><strong>Des outils simples et accessibles</strong></p>
    <table>
      <thead>
        <tr><th>Outil</th><th>Usage pédagogique</th><th>Dispositif</th></tr>
      </thead>
      <tbody>
        <tr><td>Canva</td><td>Affiches, fiches, montages visuels</td><td>1, 3, 4</td></tr>
        <tr><td>Audacity / enregistreur du téléphone</td><td>Enregistrement et montage audio</td><td>2</td></tr>
        <tr><td>CapCut / PowerPoint</td><td>Montage vidéo, diaporama</td><td>3</td></tr>
        <tr><td>Padlet / Google Docs</td><td>Production collaborative, partage</td><td>4</td></tr>
        <tr><td>Google Forms / Genially / Wordwall</td><td>Énigmes, quiz, parcours interactif</td><td>5</td></tr>
        <tr><td>QR codes</td><td>Accès rapide aux ressources</td><td>Tous</td></tr>
      </tbody>
    </table>

    <h3>Rôle de l'enseignant</h3>
    <p>L'enseignant conçoit la tâche, guide les groupes, régule le travail et évalue les productions à l'aide de critères connus à l'avance. Les outils restent au service de la tâche, jamais l'inverse.</p>

    <hr>

    <!-- ===== DISPOSITIF 1 ===== -->
    <div class="dispositif">
      <h2>Réserver un hébergement</h2>
      <p><em>Scénario multimédia</em></p>
      <h3>Tâche finale</h3>
      <p>Réserver un hébergement pour un séjour universitaire et produire une courte trace (dialogue enregistré ou fiche de réservation).</p>
      <h3>Niveau et durée</h3>
      <ul>
        <li>Niveau : A2 – B1</li>
        <li>Durée : 2 séances de 90 minutes</li>
      </ul>
      <h3>Outils TICE</h3>
      <p>Canva, Padlet, téléphone (appel simulé ou vidéo de présentation).</p>
      <h3>Déroulement</h3>
      <ol>
        <li>Découvrir des annonces d'hébergement et relever le vocabulaire utile.</li>
        <li>Préparer un échange de réservation (dates, prix, services).</li>
        <li>Jouer la situation en binômes et l'enregistrer.</li>
        <li>Présenter le résultat et en discuter.</li>
      </ol>
      <h3>Critères de réussite</h3>
      <ul>
        <li>Demande claire et polie</li>
        <li>Informations complètes (dates, prix, services)</li>
        <li>Correction de la langue</li>
      </ul>
      <p><strong>Réservation</strong> dates - prix</p>
    </div>

    <hr>

    <!-- ===== DISPOSITIF 2 ===== -->
    <div class="dispositif">
      <h2>Podcast universitaire</h2>
      <p><em>Production orale authentique</em></p>
      <h3>Tâche finale</h3>
      <p>Réaliser un épisode de podcast présentant un sujet de la vie universitaire à un public d'étudiants.</p>
      <h3>Niveau et durée</h3>
      <ul>
        <li>Niveau : B1 – B2</li>
        <li>Durée : 3 séances de 90 minutes</li>
      </ul>
      <h3>Outils TICE</h3>
      <p>Enregistreur du téléphone, Audacity, QR code pour l'écoute.</p>
      <h3>Déroulement</h3>
      <ol>
        <li>Choisir un thème lié à la vie universitaire.</li>
        <li>Rédiger un plan et un script court.</li>
        <li>Enregistrer l'épisode (3 à 5 minutes).</li>
        <li>Monter, écouter et s'auto-évaluer.</li>
      </ol>
      <h3>Critères de réussite</h3>
      <ul>
        <li>Clarté de la prononciation</li>
        <li>Organisation des idées</li>
        <li>Qualité technique de l'enregistrement</li>
      </ul>
    </div>

    <hr>

    <!-- ===== DISPOSITIF 3 ===== -->
    <div class="dispositif">
      <h2>Vidéo argumentative</h2>
      <p><em>Défendre un point de vue</em></p>
      <h3>Tâche finale</h3>
      <p>Produire une courte vidéo argumentative défendant un point de vue avec des exemples.</p>
      <h3>Niveau et durée</h3>
      <ul>
        <li>Niveau : B1 – B2</li>
        <li>Durée : 3 séances de 90 minutes</li>
      </ul>
      <h3>Outils TICE</h3>
      <p>Canva, CapCut, PowerPoint.</p>
      <h3>Déroulement</h3>
      <ol>
        <li>Choisir un thème de société (ex. numérique et études).</li>
        <li>Construire une thèse et des arguments.</li>
        <li>Filmer et monter la vidéo (2 à 3 minutes).</li>
        <li>Visionner, commenter et améliorer.</li>
      </ol>
      <h3>Critères de réussite</h3>
      <ul>
        <li>Thèse clairement exprimée</li>
        <li>Arguments et exemples pertinents</li>
        <li>Connecteurs logiques variés</li>
        <li>Qualité de la réalisation</li>
      </ul>
    </div>

    <hr>

    <!-- ===== DISPOSITIF 4 ===== -->
    <div class="dispositif">
      <h2>Guide numérique collaboratif</h2>
      <p><em>Informer et orienter les nouveaux étudiants</em></p>
      <h3>Tâche finale</h3>
      <p>Créer un guide numérique pour les étudiants de l'établissement ([nom de l'université – à compléter]).</p>
      <h3>Niveau et durée</h3>
      <ul>
        <li>Niveau : B1 – B2</li>
        <li>Durée : 3 séances de 90 minutes</li>
      </ul>
      <h3>Outils TICE</h3>
      <p>Padlet ou Google Docs, Canva, QR codes.</p>
      <h3>Déroulement</h3>
      <ol>
        <li>Répartir les rubriques (transport, bibliothèque, restauration, démarches...).</li>
        <li>Recueillir informations, photos et témoignages.</li>
        <li>Rédiger et mettre en page collectivement.</li>
        <li>Relire, corriger et publier le guide.</li>
      </ol>
      <h3>Critères de réussite</h3>
      <ul>
        <li>Informations exactes et utiles</li>
        <li>Écriture claire et correcte</li>
        <li>Coopération au sein du groupe</li>
        <li>Présentation soignée</li>
      </ul>
    </div>

    <hr>

    <!-- ===== DISPOSITIF 5 ===== -->
    <div class="dispositif">
      <h2>Escape game numérique</h2>
      <p><em>Apprendre en jouant</em></p>
      <h3>Tâche finale</h3>
      <p>Résoudre en équipe une série d'énigmes en français pour « ouvrir » le dernier cadenas numérique. Le thème culturel (ville, patrimoine) est à adapter à votre contexte.</p>
      <h3>Niveau et durée</h3>
      <ul>
        <li>Niveau : A2 – B2 (selon les énigmes)</li>
        <li>Durée : 2 séances de 90 minutes</li>
      </ul>
      <h3>Outils TICE</h3>
      <p>Genially, Google Forms, Wordwall, QR codes.</p>
      <h3>Déroulement</h3>
      <ol>
        <li>Découvrir le scénario et les règles.</li>
        <li>Résoudre en équipe des énigmes de compréhension et de grammaire.</li>
        <li>Utiliser des indices cachés dans des QR codes.</li>
        <li>Débriefer : stratégies et notions apprises.</li>
      </ol>
      <h3>Critères de réussite</h3>
      <ul>
        <li>Compréhension des consignes</li>
        <li>Coopération et partage des rôles</li>
        <li>Réponses linguistiquement correctes</li>
      </ul>
    </div>

    <hr>

    <!-- ===== GRILLE D'ÉVALUATION ===== -->
    <h2>Grille d'évaluation</h2>
    <p><em>Synthétique et réutilisable</em></p>
    <table class="grille-eval">
      <thead>
        <tr>
          <th>Critère</th>
          <th>Excellent (3)</th>
          <th>Satisfaisant (2)</th>
          <th>À améliorer (1)</th>
        </tr>
      </thead>
      <tbody>
        <tr><td>Respect de la tâche</td><td>Complet et précis</td><td>Globalement respecté</td><td>Partiel</td></tr>
        <tr><td>Correction linguistique</td><td>Très peu d'erreurs</td><td>Quelques erreurs sans gêne</td><td>Erreurs gênantes</td></tr>
        <tr><td>Organisation</td><td>Très claire</td><td>Claire</td><td>Confuse</td></tr>
        <tr><td>Usage des outils TICE</td><td>Maîtrisé et pertinent</td><td>Correct</td><td>Limité</td></tr>
        <tr><td>Coopération</td><td>Équilibrée</td><td>Inégale</td><td>Insuffisante</td></tr>
      </tbody>
    </table>

    <h3>Conseils d'utilisation</h3>
    <div class="conseils">
      <ul>
        <li>Présenter la grille aux étudiants avant la tâche.</li>
        <li>Associer auto-évaluation et évaluation par les pairs.</li>
        <li>Ajouter un commentaire qualitatif pour chaque critère.</li>
      </ul>
    </div>
    <p><strong>Remarques</strong> : Auto-évaluation – Évaluation par les pairs – Évaluation enseignant</p>

    <hr>

    <!-- ===== CONDITIONS DE RÉUSSITE ===== -->
    <h2>Conditions de réussite</h2>
    <p><em>Avant, pendant, après</em></p>

    <h3>Avant la séance</h3>
    <ul>
      <li>Vérifier la connexion, les appareils et les comptes.</li>
      <li>Préparer consignes, modèles et grille.</li>
      <li>Prévoir une solution de secours hors ligne.</li>
    </ul>

    <h3>Pendant la séance</h3>
    <ul>
      <li>Constituer des groupes équilibrés.</li>
      <li>Accompagner sans faire à la place des étudiants.</li>
      <li>Veiller au respect du temps.</li>
    </ul>

    <h3>Après la séance</h3>
    <ul>
      <li>Organiser un retour collectif sur les productions.</li>
      <li>Conserver les productions pour le portfolio.</li>
      <li>Ajuster le dispositif.</li>
    </ul>

    <p><strong>Précautions :</strong> respecter la vie privée et le droit à l'image, demander l'accord des participants avant tout enregistrement, et privilégier des outils gratuits.</p>

    <hr>

    <!-- ===== CONCLUSION ET RÉFÉRENCES ===== -->
    <h2>Conclusion et ressources</h2>
    <p><em>Accès à la version numérique</em></p>
    <p>L'intégration des TICE dans une approche par les tâches favorise l'engagement des étudiants, l'authenticité des situations de communication et la production collaborative. Ces cinq dispositifs sont des pistes adaptables selon le niveau, le contexte et les équipements disponibles.</p>

    <h3>Références essentielles</h3>
    <ul>
      <li>Conseil de l'Europe, Cadre européen commun de référence pour les langues (et Volume complémentaire).</li>
      <li>Ellis, R. (2003). Task-Based Language Learning and Teaching. Oxford University Press.</li>
      <li>Nunan, D. (2004). Task-Based Language Teaching. Cambridge University Press.</li>
    </ul>
    <p class="footer-note">Références à vérifier et compléter selon la bibliographie de la thèse.</p>

  </div>
</body>
</html>
