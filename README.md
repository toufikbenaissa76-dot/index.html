<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guide final</title>
    <style>
        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            background: #f5f8fc;
            color: #0b1f3a;
            margin: 0;
            padding: 20px;
        }
        .page {
            background: white;
            max-width: 1000px;
            margin: 30px auto;
            padding: 40px 50px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
            border-radius: 8px;
        }
        h1, h2, h3, h4 {
            color: #0b2b4f;
            margin-top: 1.2em;
            margin-bottom: 0.5em;
        }
        h1 { font-size: 2.2em; }
        h2 { font-size: 1.8em; border-bottom: 3px solid #f18f2e; display: inline-block; padding-bottom: 4px; }
        h3 { font-size: 1.4em; }
        h4 { font-size: 1.2em; }
        p, li { font-size: 1.05em; line-height: 1.6; }
        ul, ol { padding-left: 2em; }
        li { margin-bottom: 0.3em; }
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 1.5em 0;
            font-size: 1em;
        }
        th {
            background: #0b2b4f;
            color: white;
            padding: 10px 12px;
            text-align: left;
        }
        td {
            padding: 10px 12px;
            border-bottom: 1px solid #d9e4f0;
            background: #f9fcff;
        }
        tr:last-child td { border-bottom: none; }
        .icones {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
            margin: 20px 0;
            justify-content: center;
        }
        .icone {
            width: 80px;
            height: 80px;
            background: #e9f0f7;
            border: 3px solid #f18f2e;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.2em;
        }
        .sous-titre {
            font-size: 1.2em;
            color: #2a4a6e;
            margin-bottom: 1.5em;
        }
        .meta {
            background: #eef6fe;
            padding: 12px 20px;
            border-radius: 12px;
            margin: 1em 0;
            display: flex;
            flex-wrap: wrap;
            gap: 10px 30px;
        }
        .meta span { font-weight: 600; }
        .criteres {
            list-style: none;
            padding-left: 0;
        }
        .criteres li::before {
            content: "✓ ";
            color: #f18f2e;
            font-weight: bold;
        }
        .qr {
            display: inline-block;
            background: #f0f6fc;
            border: 2px dashed #9bb7d4;
            padding: 10px 20px;
            border-radius: 40px;
            margin: 15px 0;
            font-weight: 500;
        }
        .separateur {
            height: 4px;
            background: #f18f2e;
            width: 100%;
            margin: 30px 0;
        }
        .footer-icones {
            display: flex;
            gap: 20px;
            justify-content: center;
            margin-top: 30px;
        }
        .footer-icones .icone {
            width: 60px;
            height: 60px;
            font-size: 1.8em;
        }
    </style>
</head>
<body>

<!-- ================= PAGE 1 ================= -->
<div class="page">
    <p style="text-transform:uppercase; color:#f18f2e; font-weight:600; letter-spacing:1px;">Soutenance de doctorat</p>
    <h1>L'innovation technologique dans l'enseignement du français à l'université</h1>
    <p class="sous-titre">Impact des TICE dans l'approche par les tâches</p>
    <p style="font-size:1.3em; font-weight:500;">Livret pratique – cinq dispositifs pédagogiques</p>

    <div class="icones">
        <div class="icone">🏠</div>
        <div class="icone">🎙️</div>
        <div class="icone">🎥</div>
        <div class="icone">📖</div>
        <div class="icone">🔒</div>
    </div>

    <p><strong>DOCTORANT</strong><br>BENAISSA Toufik</p>
    <p><strong>SPÉCIALITÉ</strong><br>Didactique du français</p>
    <p><strong>DIRECTRICE DE THÈSE</strong><br>Pr DELLALOU Naouèle</p>

    <div class="qr">
        <span style="font-size:2em; margin-right:10px;">▦</span> Scannez pour accéder à la version numérique
    </div>
    <p style="font-size:0.9em; color:#5f7d9e;">QR CODE</p>
</div>

<!-- ================= PAGE 2 ================= -->
<div class="page">
    <h2>Table des matières</h2>
    <p>Votre parcours dans le livret</p>
    <ul style="list-style:none; padding-left:0;">
        <li>Introduction et objectifs  3</li>
        <li>Les outils numériques  4</li>
        <li>Dispositif 1 : Réserver un hébergement  5</li>
        <li>Dispositif 2 : Podcast universitaire  6</li>
        <li>Dispositif 3 : Vidéo argumentative  7</li>
        <li>Dispositif 4 : Guide numérique collaboratif  8</li>
        <li>Dispositif 5 : Escape game numérique  9</li>
        <li>Grille d’évaluation  10</li>
        <li>Conditions de réussite  11</li>
        <li>Conclusion, références et QR code  12</li>
    </ul>
</div>

<!-- ================= PAGE 3 ================= -->
<div class="page">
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

    <div class="icones">
        <div class="icone">💻</div>
        <div class="icone">👥</div>
        <div class="icone">🎓</div>
    </div>
</div>

<!-- ================= PAGE 4 ================= -->
<div class="page">
    <h2>Les outils numériques</h2>
    <h3>Des outils simples et accessibles</h3>
    <table>
        <tr><th>Outil</th><th>Usage pédagogique</th><th>Dispositif</th></tr>
        <tr><td>Canva</td><td>Affiches, fiches, montages visuels</td><td>1, 3, 4</td></tr>
        <tr><td>Audacity / enregistreur du téléphone</td><td>Enregistrement et montage audio</td><td>2</td></tr>
        <tr><td>CapCut / PowerPoint</td><td>Montage vidéo, diaporama</td><td>3</td></tr>
        <tr><td>Padlet / Google Docs</td><td>Production collaborative, partage</td><td>4</td></tr>
        <tr><td>Google Forms / Genially / Wordwall</td><td>Énigmes, quiz, parcours interactif</td><td>5</td></tr>
        <tr><td>QR codes</td><td>Accès rapide aux ressources</td><td>Tous</td></tr>
    </table>

    <h3>Rôle de l'enseignant</h3>
    <p>L'enseignant conçoit la tâche, guide les groupes, régule le travail et évalue les productions à l'aide de critères connus à l'avance. Les outils restent au service de la tâche, jamais l'inverse.</p>
</div>

<!-- ================= PAGE 5 ================= -->
<div class="page">
    <h2>Réserver un hébergement</h2>
    <p>Scénario multimédia</p>

    <h3>Tâche finale</h3>
    <p>Réserver un hébergement pour un séjour universitaire et produire une courte trace (dialogue enregistré ou fiche de réservation).</p>

    <div class="meta">
        <span>Niveau : A2 – B1</span>
        <span>Durée : 2 séances de 90 minutes</span>
    </div>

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
    <ul class="criteres">
        <li>Demande claire et polie</li>
        <li>Informations complètes (dates, prix, services)</li>
        <li>Correction de la langue</li>
    </ul>

    <div style="display:flex; gap:20px; font-size:2.5em; margin-top:20px; justify-content:center;">
        <span>⏰</span>
        <span>📱</span>
        <span>📋</span>
    </div>
</div>

<!-- ================= PAGE 6 ================= -->
<div class="page">
    <h2>Podcast universitaire</h2>
    <p>Production orale authentique</p>

    <h3>Tâche finale</h3>
    <p>Réaliser un épisode de podcast présentant un sujet de la vie universitaire à un public d'étudiants.</p>

    <div class="meta">
        <span>Niveau : B1 – B2</span>
        <span>Durée : 3 séances de 90 minutes</span>
    </div>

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
    <ul class="criteres">
        <li>Clarté de la prononciation</li>
        <li>Organisation des idées</li>
        <li>Qualité technique de l'enregistrement</li>
    </ul>

    <div style="font-size:3em; text-align:center; margin-top:20px;">🎚️</div>
</div>

<!-- ================= PAGE 7 ================= -->
<div class="page">
    <h2>Vidéo argumentative</h2>
    <p>Défendre un point de vue</p>

    <h3>Tâche finale</h3>
    <p>Produire une courte vidéo argumentative défendant un point de vue avec des exemples.</p>

    <div class="meta">
        <span>Niveau : B1 – B2</span>
        <span>Durée : 3 séances de 90 minutes</span>
    </div>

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
    <ul class="criteres">
        <li>Thèse clairement exprimée</li>
        <li>Arguments et exemples pertinents</li>
        <li>Connecteurs logiques variés</li>
        <li>Qualité de la réalisation</li>
    </ul>
</div>

<!-- ================= PAGE 8 ================= -->
<div class="page">
    <h2>Guide numérique collaboratif</h2>
    <p>Informer et orienter les nouveaux étudiants</p>

    <h3>Tâche finale</h3>
    <p>Créer un guide numérique pour les étudiants de l'établissement ([nom de l'université – à compléter]).</p>

    <div class="meta">
        <span>Niveau : B1 – B2</span>
        <span>Durée : 3 séances de 90 minutes</span>
    </div>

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
    <ul class="criteres">
        <li>Informations exactes et utiles</li>
        <li>Écriture claire et correcte</li>
        <li>Coopération au sein du groupe</li>
        <li>Présentation soignée</li>
    </ul>

    <div style="display:flex; gap:10px; flex-wrap:wrap; margin-top:20px; justify-content:center;">
        <div style="background:#f0f6fc; padding:15px 25px; border-radius:12px; text-align:center; border:2px solid #d9e4f0;">
            <div style="background:#f18f2e; height:10px; width:100%; border-radius:4px; margin-bottom:8px;"></div>
            <strong>Transport</strong>
        </div>
        <div style="background:#f0f6fc; padding:15px 25px; border-radius:12px; text-align:center; border:2px solid #d9e4f0;">
            <div style="background:#0b2b4f; height:10px; width:100%; border-radius:4px; margin-bottom:8px;"></div>
            <strong>Bibliothèque</strong>
        </div>
        <div style="background:#f0f6fc; padding:15px 25px; border-radius:12px; text-align:center; border:2px solid #d9e4f0;">
            <div style="background:#f18f2e; height:10px; width:100%; border-radius:4px; margin-bottom:8px;"></div>
            <strong>Restauration</strong>
        </div>
        <div style="background:#f0f6fc; padding:15px 25px; border-radius:12px; text-align:center; border:2px solid #d9e4f0;">
            <div style="background:#0b2b4f; height:10px; width:100%; border-radius:4px; margin-bottom:8px;"></div>
            <strong>Démarches</strong>
        </div>
    </div>
</div>

<!-- ================= PAGE 9 ================= -->
<div class="page">
    <h2>Escape game numérique</h2>
    <p>Apprendre en jouant</p>

    <h3>Tâche finale</h3>
    <p>Résoudre en équipe une série d'énigmes en français pour « ouvrir » le dernier cadenas numérique. Le thème culturel (ville, patrimoine) est à adapter à votre contexte.</p>

    <div class="meta">
        <span>Niveau : A2 – B2 (selon les énigmes)</span>
        <span>Durée : 2 séances de 90 minutes</span>
    </div>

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
    <ul class="criteres">
        <li>Compréhension des consignes</li>
        <li>Coopération et partage des rôles</li>
        <li>Réponses linguistiquement correctes</li>
    </ul>

    <div style="display:flex; gap:20px; font-size:3em; margin-top:20px; justify-content:center;">
        <span>🔲</span>
        <span>🔲</span>
        <span>🔲</span>
        <span>❓</span>
        <span>❓</span>
    </div>
</div>

<!-- ================= PAGE 10 ================= -->
<div class="page">
    <h2>Grille d'évaluation</h2>
    <p>Synthétique et réutilisable</p>
    <table>
        <tr><th>Critère</th><th>Excellent (3)</th><th>Satisfaisant (2)</th><th>À améliorer (1)</th></tr>
        <tr><td>Respect de la tâche</td><td>Complet et précis</td><td>Globalement respecté</td><td>Partiel</td></tr>
        <tr><td>Correction linguistique</td><td>Très peu d'erreurs</td><td>Quelques erreurs sans gêne</td><td>Erreurs gênantes</td></tr>
        <tr><td>Organisation</td><td>Très claire</td><td>Claire</td><td>Confuse</td></tr>
        <tr><td>Usage des outils TICE</td><td>Maîtrisé et pertinent</td><td>Correct</td><td>Limité</td></tr>
        <tr><td>Coopération</td><td>Équilibrée</td><td>Inégale</td><td>Insuffisante</td></tr>
    </table>

    <h3>Conseils d'utilisation</h3>
    <ul>
        <li>Présenter la grille aux étudiants avant la tâche.</li>
        <li>Associer auto-évaluation et évaluation par les pairs.</li>
        <li>Ajouter un commentaire qualitatif pour chaque critère.</li>
    </ul>

    <h3>Remarques</h3>
    <p>Auto-évaluation<br>Évaluation par les pairs<br>Évaluation enseignant</p>
</div>

<!-- ================= PAGE 11 ================= -->
<div class="page">
    <h2>Conditions de réussite</h2>
    <p>Avant, pendant, après</p>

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

    <div class="icones">
        <div class="icone">💻</div>
        <div class="icone">👥</div>
        <div class="icone">✅</div>
    </div>
    <div style="display:flex; justify-content:center; gap:40px; font-weight:600; color:#0b2b4f;">
        <span>Avant</span>
        <span>Pendant</span>
        <span>Après</span>
    </div>
</div>

<!-- ================= PAGE 12 ================= -->
<div class="page">
    <h2>Conclusion et ressources</h2>
    <p>Accès à la version numérique</p>
    <p>L'intégration des TICE dans une approche par les tâches favorise l'engagement des étudiants, l'authenticité des situations de communication et la production collaborative. Ces cinq dispositifs sont des pistes adaptables selon le niveau, le contexte et les équipements disponibles.</p>

    <div class="qr" style="margin:20px 0;">
        <span style="font-size:2em; margin-right:10px;">▦</span> QR CODE
    </div>

    <h3>Références essentielles</h3>
    <ul>
        <li>Conseil de l'Europe, Cadre européen commun de référence pour les langues (et Volume complémentaire).</li>
        <li>Ellis, R. (2003). Task-Based Language Learning and Teaching. Oxford University Press.</li>
        <li>Nunan, D. (2004). Task-Based Language Teaching. Cambridge University Press.</li>
    </ul>
    <p style="font-style:italic; color:#5f7d9e;">Références à vérifier et compléter selon la bibliographie de la thèse.</p>

    <div class="footer-icones">
        <div class="icone">🏠</div>
        <div class="icone">🎙️</div>
        <div class="icone">🎥</div>
        <div class="icone">📖</div>
        <div class="icone">🔒</div>
    </div>
</div>

</body>
</html>
