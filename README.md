<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guide – L'innovation technologique dans l'enseignement du français à l'université</title>
    <style>
        /* ----- RESET & BASE ----- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', 'Roboto', system-ui, sans-serif;
            background-color: #f5f8fc;
            color: #0b1f3a;
            line-height: 1.5;
            padding: 1.5rem;
        }

        .guide {
            max-width: 1100px;
            margin: 0 auto;
            background: white;
            border-radius: 2rem;
            box-shadow: 0 20px 40px rgba(0, 20, 50, 0.08);
            padding: 2.5rem 2rem;
        }

        /* ----- TYPOGRAPHIE ----- */
        h1,
        h2,
        h3,
        h4 {
            font-weight: 600;
            letter-spacing: -0.01em;
        }

        h1 {
            font-size: 2.2rem;
            color: #0b2b4f;
            margin-bottom: 0.4rem;
            line-height: 1.2;
        }

        h2 {
            font-size: 1.8rem;
            color: #0b2b4f;
            margin-top: 2.5rem;
            margin-bottom: 1.2rem;
            padding-bottom: 0.4rem;
            border-bottom: 4px solid #f18f2e;
            display: inline-block;
        }

        h3 {
            font-size: 1.4rem;
            color: #123f6e;
            margin-top: 2rem;
            margin-bottom: 0.8rem;
        }

        h4 {
            font-size: 1.2rem;
            color: #1d4e7c;
            margin-top: 1.5rem;
            margin-bottom: 0.5rem;
        }

        p,
        li {
            font-size: 1.05rem;
            color: #1f2e44;
        }

        ul,
        ol {
            padding-left: 1.8rem;
            margin: 0.8rem 0 1.2rem;
        }

        li {
            margin-bottom: 0.4rem;
        }

        strong {
            color: #0b2b4f;
            font-weight: 600;
        }

        /* ----- COULEURS ET ÉLÉMENTS GRAPHIQUES ----- */
        .accent-orange {
            color: #f18f2e;
        }

        .accent-bleu-fonce {
            color: #0b2b4f;
        }

        .badge {
            display: inline-block;
            background: #f18f2e;
            color: white;
            padding: 0.2rem 0.9rem;
            border-radius: 30px;
            font-size: 0.85rem;
            font-weight: 600;
            letter-spacing: 0.02em;
            text-transform: uppercase;
        }

        .separateur {
            height: 4px;
            background: #f18f2e;
            width: 80px;
            margin: 1.5rem 0 2rem;
            border-radius: 4px;
        }

        /* ----- PAGE DE COUVERTURE ----- */
        .couverture {
            text-align: center;
            padding: 1rem 0 2rem;
        }

        .couverture .soutenance {
            font-size: 1.1rem;
            text-transform: uppercase;
            letter-spacing: 0.15em;
            color: #f18f2e;
            font-weight: 600;
            margin-bottom: 0.5rem;
        }

        .couverture h1 {
            font-size: 2.6rem;
            line-height: 1.2;
            max-width: 850px;
            margin: 0 auto 0.5rem;
        }

        .couverture .sous-titre {
            font-size: 1.3rem;
            color: #2a4a6e;
            margin-bottom: 1.8rem;
            font-weight: 400;
        }

        .icones-rangee {
            display: flex;
            justify-content: center;
            gap: 2rem;
            flex-wrap: wrap;
            margin: 2rem 0 2.5rem;
        }

        .icone-cercle {
            width: 80px;
            height: 80px;
            background: #e9f0f7;
            border: 3px solid #f18f2e;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            color: #0b2b4f;
            font-weight: 700;
            transition: all 0.2s ease;
        }

        .icone-cercle span {
            display: block;
            line-height: 1;
        }

        .couverture .infos-doctorant {
            margin: 2rem 0 1.5rem;
            display: flex;
            flex-direction: column;
            gap: 0.8rem;
            font-size: 1.1rem;
        }

        .couverture .infos-doctorant .label {
            font-weight: 600;
            color: #0b2b4f;
            text-transform: uppercase;
            letter-spacing: 0.03em;
            font-size: 0.9rem;
        }

        .couverture .infos-doctorant .valeur {
            font-weight: 400;
            color: #1d3c5c;
        }

        .qr-placeholder {
            display: inline-flex;
            align-items: center;
            gap: 0.8rem;
            background: #f0f6fc;
            padding: 0.8rem 1.8rem;
            border-radius: 60px;
            border: 2px dashed #9bb7d4;
            margin-top: 1rem;
            color: #3f5f7e;
            font-weight: 500;
        }

        .qr-placeholder .qrcode {
            font-size: 2.2rem;
            line-height: 1;
            letter-spacing: -2px;
            color: #0b2b4f;
        }

        /* ----- TABLE DES MATIÈRES ----- */
        .toc {
            background: #f0f6fc;
            padding: 1.8rem 2rem;
            border-radius: 24px;
            margin: 2rem 0;
        }

        .toc h2 {
            border-bottom: none;
            margin-top: 0;
            margin-bottom: 1rem;
            font-size: 1.6rem;
        }

        .toc ul {
            list-style: none;
            padding: 0;
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 0.6rem 2rem;
        }

        .toc li {
            font-size: 1.05rem;
            display: flex;
            align-items: baseline;
            gap: 0.4rem;
        }

        .toc li .num {
            font-weight: 700;
            color: #f18f2e;
            min-width: 1.8rem;
        }

        /* ----- TABLEAUX ----- */
        .tableau {
            width: 100%;
            border-collapse: collapse;
            margin: 1.5rem 0;
            font-size: 1rem;
            border-radius: 18px;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0, 20, 40, 0.06);
        }

        .tableau th {
            background: #0b2b4f;
            color: white;
            font-weight: 600;
            padding: 0.9rem 1.2rem;
            text-align: left;
            font-size: 0.95rem;
        }

        .tableau td {
            padding: 0.8rem 1.2rem;
            background: #f9fcff;
            border-bottom: 1px solid #d9e4f0;
        }

        .tableau tr:last-child td {
            border-bottom: none;
        }

        .tableau tr:hover td {
            background: #eff6fd;
        }

        /* ----- DISPOSITIFS / FICHES ----- */
        .dispositif-card {
            background: #ffffff;
            border: 2px solid #dce8f2;
            border-radius: 28px;
            padding: 1.8rem 2rem;
            margin: 2rem 0 2.5rem;
            transition: border-color 0.2s;
        }

        .dispositif-card:hover {
            border-color: #f18f2e;
        }

        .dispositif-card h2 {
            margin-top: 0;
            font-size: 1.9rem;
            border-bottom: 4px solid #f18f2e;
            display: inline-block;
        }

        .dispositif-card .sous-titre-fiche {
            font-size: 1.2rem;
            color: #2a4a6e;
            font-weight: 400;
            margin: 0.2rem 0 1rem;
        }

        .meta-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 1.5rem 2.5rem;
            background: #eef6fe;
            padding: 1rem 1.5rem;
            border-radius: 18px;
            margin: 1.2rem 0;
            font-size: 1rem;
        }

        .meta-grid .meta-item {
            display: flex;
            align-items: baseline;
            gap: 0.4rem;
        }

        .meta-grid .meta-label {
            font-weight: 600;
            color: #0b2b4f;
        }

        .outils-tice {
            margin: 0.8rem 0 0.2rem;
        }

        .outils-tice .outil-tag {
            display: inline-block;
            background: #e4eff9;
            color: #0b2b4f;
            padding: 0.2rem 0.9rem;
            border-radius: 40px;
            font-size: 0.9rem;
            font-weight: 500;
            margin-right: 0.5rem;
            margin-bottom: 0.4rem;
        }

        .criteres-reussite {
            list-style: none;
            padding-left: 0;
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem 1.8rem;
            margin-top: 0.8rem;
        }

        .criteres-reussite li {
            position: relative;
            padding-left: 1.6rem;
        }

        .criteres-reussite li::before {
            content: "✓";
            position: absolute;
            left: 0;
            color: #f18f2e;
            font-weight: 700;
        }

        /* ----- GRILLE D'ÉVALUATION ----- */
        .grille-eval th {
            background: #0b2b4f;
            color: white;
            font-weight: 600;
            padding: 0.9rem 1rem;
            font-size: 0.95rem;
            text-align: left;
        }

        .grille-eval td {
            padding: 0.8rem 1rem;
            background: #f9fcff;
            border-bottom: 1px solid #d9e4f0;
        }

        .grille-eval tr:last-child td {
            border-bottom: none;
        }

        .conseils-utilisation {
            background: #eef6fe;
            padding: 1.2rem 1.8rem;
            border-radius: 18px;
            margin: 1.5rem 0;
        }

        .conseils-utilisation ul {
            margin: 0.4rem 0;
        }

        /* ----- CONDITIONS DE RÉUSSITE ----- */
        .conditions-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.2rem;
            margin: 1.5rem 0;
        }

        .condition-carte {
            background: #f2f8ff;
            padding: 1.2rem 1.4rem;
            border-radius: 20px;
            border-left: 6px solid #f18f2e;
        }

        .condition-carte h4 {
            margin-top: 0;
            margin-bottom: 0.6rem;
            font-size: 1.15rem;
            color: #0b2b4f;
        }

        .condition-carte ul {
            padding-left: 1.2rem;
            margin: 0.4rem 0;
        }

        .condition-carte li {
            font-size: 0.98rem;
            margin-bottom: 0.3rem;
        }

        .precaution {
            background: #fff4e6;
            border-left: 6px solid #f18f2e;
            padding: 1rem 1.6rem;
            border-radius: 16px;
            margin-top: 1.8rem;
        }

        .precaution p {
            margin: 0;
            font-size: 1rem;
        }

        /* ----- CONCLUSION ET RÉFÉRENCES ----- */
        .conclusion-box {
            background: #0b2b4f;
            color: white;
            padding: 2rem 2.2rem;
            border-radius: 28px;
            margin: 2.5rem 0;
        }

        .conclusion-box h2 {
            color: white;
            border-bottom-color: #f18f2e;
            margin-top: 0;
        }

        .conclusion-box p {
            color: #e7eef8;
            font-size: 1.05rem;
        }

        .references {
            margin-top: 1.8rem;
        }

        .references ul {
            list-style: none;
            padding-left: 0;
        }

        .references li {
            padding: 0.5rem 0 0.5rem 1.6rem;
            border-bottom: 1px solid #d9e4f0;
            position: relative;
        }

        .references li::before {
            content: "📄";
            position: absolute;
            left: 0;
            font-size: 0.9rem;
        }

        .note-verif {
            font-style: italic;
            color: #5f7d9e;
            margin-top: 0.8rem;
            font-size: 0.95rem;
        }

        /* ----- ICONES DE FIN ----- */
        .icones-fin {
            display: flex;
            justify-content: center;
            gap: 1.8rem;
            flex-wrap: wrap;
            margin: 2.5rem 0 0.5rem;
        }

        .icone-fin {
            width: 70px;
            height: 70px;
            background: #e9f0f7;
            border: 3px solid #f18f2e;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            color: #0b2b4f;
        }

        /* ----- RESPONSIVE ----- */
        @media (max-width: 700px) {
            body {
                padding: 0.8rem;
            }

            .guide {
                padding: 1.5rem 1.2rem;
                border-radius: 1.5rem;
            }

            h1 {
                font-size: 1.8rem;
            }

            .couverture h1 {
                font-size: 2rem;
            }

            .icone-cercle {
                width: 60px;
                height: 60px;
                font-size: 1.6rem;
            }

            .tableau th,
            .tableau td {
                padding: 0.6rem 0.8rem;
                font-size: 0.85rem;
            }

            .dispositif-card {
                padding: 1.4rem 1.2rem;
            }

            .dispositif-card h2 {
                font-size: 1.5rem;
            }

            .meta-grid {
                flex-direction: column;
                gap: 0.5rem;
            }

            .conditions-grid {
                grid-template-columns: 1fr;
            }
        }

        /* ----- IMPRESSION ----- */
        @media print {
            body {
                background: white;
                padding: 0;
            }

            .guide {
                box-shadow: none;
                border-radius: 0;
                padding: 1.5rem;
            }

            .dispositif-card:hover {
                border-color: #dce8f2;
            }

            .icone-cercle,
            .icone-fin {
                border-color: #f18f2e;
                -webkit-print-color-adjust: exact;
                print-color-adjust: exact;
            }

            .conclusion-box {
                background: #0b2b4f !important;
                -webkit-print-color-adjust: exact;
                print-color-adjust: exact;
            }

            .tableau th {
                background: #0b2b4f !important;
                -webkit-print-color-adjust: exact;
                print-color-adjust: exact;
            }
        }
    </style>
</head>
<body>

    <div class="guide">

        <!-- ================= PAGE 1 : COUVERTURE ================= -->
        <section class="couverture">
            <div class="soutenance">Soutenance de doctorat</div>
            <h1>L'innovation technologique dans l'enseignement du français à l'université</h1>
            <div class="sous-titre">Impact des TICE dans l'approche par les tâches</div>
            <div style="font-size:1.3rem; font-weight:500; color:#0b2b4f; margin-bottom:1.8rem;">Livret pratique – cinq dispositifs pédagogiques</div>

            <!-- Rangée d'icônes -->
            <div class="icones-rangee">
                <div class="icone-cercle"><span>🏠</span></div>
                <div class="icone-cercle"><span>🎙️</span></div>
                <div class="icone-cercle"><span>🎥</span></div>
                <div class="icone-cercle"><span>📖</span></div>
                <div class="icone-cercle"><span>🔒</span></div>
            </div>

            <div class="infos-doctorant">
                <div><span class="label">Doctorant</span> <span class="valeur">BENAISSA Toufik</span></div>
                <div><span class="label">Spécialité</span> <span class="valeur">Didactique du français</span></div>
                <div><span class="label">Directrice de thèse</span> <span class="valeur">Pr DELLALOU Naouèle</span></div>
            </div>

            <div class="qr-placeholder">
                <span class="qrcode">▦</span>
                <span>Scannez pour accéder à la version numérique</span>
            </div>
            <div style="margin-top:0.4rem; font-size:0.85rem; color:#5f7d9e;">QR CODE</div>
        </section>

        <div class="separateur"></div>

        <!-- ================= PAGE 2 : TABLE DES MATIÈRES ================= -->
        <section class="toc">
            <h2>Table des matières</h2>
            <p style="margin-bottom:1.2rem; font-weight:500;">Votre parcours dans le livret</p>
            <ul>
                <li><span class="num">3</span> Introduction et objectifs</li>
                <li><span class="num">4</span> Les outils numériques</li>
                <li><span class="num">5</span> Dispositif 1 : Réserver un hébergement</li>
                <li><span class="num">6</span> Dispositif 2 : Podcast universitaire</li>
                <li><span class="num">7</span> Dispositif 3 : Vidéo argumentative</li>
                <li><span class="num">8</span> Dispositif 4 : Guide numérique collaboratif</li>
                <li><span class="num">9</span> Dispositif 5 : Escape game numérique</li>
                <li><span class="num">10</span> Grille d'évaluation</li>
                <li><span class="num">11</span> Conditions de réussite</li>
                <li><span class="num">12</span> Conclusion, références et QR code</li>
            </ul>
        </section>

        <!-- ================= PAGE 3 : INTRODUCTION ET OBJECTIFS ================= -->
        <section>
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
            <ol style="font-weight:500;">
                <li>Réserver un hébergement</li>
                <li>Réaliser un podcast universitaire</li>
                <li>Produire une vidéo argumentative</li>
                <li>Créer un guide numérique collaboratif</li>
                <li>Participer à un escape game numérique</li>
            </ol>

            <div class="icones-rangee" style="margin:1.5rem 0;">
                <div class="icone-cercle"><span>💻</span></div>
                <div class="icone-cercle"><span>👥</span></div>
                <div class="icone-cercle"><span>🎓</span></div>
            </div>
        </section>

        <!-- ================= PAGE 4 : LES OUTILS NUMÉRIQUES ================= -->
        <section>
            <h2>Les outils numériques</h2>
            <h3>Des outils simples et accessibles</h3>

            <table class="tableau">
                <thead>
                    <tr>
                        <th>Outil</th>
                        <th>Usage pédagogique</th>
                        <th>Dispositif</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td><strong>Canva</strong></td>
                        <td>Affiches, fiches, montages visuels</td>
                        <td>1, 3, 4</td>
                    </tr>
                    <tr>
                        <td><strong>Audacity / enregistreur du téléphone</strong></td>
                        <td>Enregistrement et montage audio</td>
                        <td>2</td>
                    </tr>
                    <tr>
                        <td><strong>CapCut / PowerPoint</strong></td>
                        <td>Montage vidéo, diaporama</td>
                        <td>3</td>
                    </tr>
                    <tr>
                        <td><strong>Padlet / Google Docs</strong></td>
                        <td>Production collaborative, partage</td>
                        <td>4</td>
                    </tr>
                    <tr>
                        <td><strong>Google Forms / Genially / Wordwall</strong></td>
                        <td>Énigmes, quiz, parcours interactif</td>
                        <td>5</td>
                    </tr>
                    <tr>
                        <td><strong>QR codes</strong></td>
                        <td>Accès rapide aux ressources</td>
                        <td>Tous</td>
                    </tr>
                </tbody>
            </table>

            <h3>Rôle de l'enseignant</h3>
            <p>L'enseignant conçoit la tâche, guide les groupes, régule le travail et évalue les productions à l'aide de critères connus à l'avance. Les outils restent au service de la tâche, jamais l'inverse.</p>
        </section>

        <!-- ================= PAGE 5 : DISPOSITIF 1 ================= -->
        <section class="dispositif-card">
            <h2>Réserver un hébergement</h2>
            <div class="sous-titre-fiche">Scénario multimédia</div>

            <h3>Tâche finale</h3>
            <p>Réserver un hébergement pour un séjour universitaire et produire une courte trace (dialogue enregistré ou fiche de réservation).</p>

            <div class="meta-grid">
                <div class="meta-item"><span class="meta-label">Niveau :</span> A2 – B1</div>
                <div class="meta-item"><span class="meta-label">Durée :</span> 2 séances de 90 minutes</div>
            </div>

            <div class="outils-tice">
                <span class="meta-label">Outils TICE :</span>
                <span class="outil-tag">Canva</span>
                <span class="outil-tag">Padlet</span>
                <span class="outil-tag">Téléphone (appel simulé ou vidéo de présentation)</span>
            </div>

            <h3>Déroulement</h3>
            <ol>
                <li>Découvrir des annonces d'hébergement et relever le vocabulaire utile.</li>
                <li>Préparer un échange de réservation (dates, prix, services).</li>
                <li>Jouer la situation en binômes et l'enregistrer.</li>
                <li>Présenter le résultat et en discuter.</li>
            </ol>

            <h3>Critères de réussite</h3>
            <ul class="criteres-reussite">
                <li>Demande claire et polie</li>
                <li>Informations complètes (dates, prix, services)</li>
                <li>Correction de la langue</li>
            </ul>

            <div style="margin-top:1.2rem; display:flex; gap:1rem; font-size:2rem; color:#0b2b4f;">
                <span>⏰</span>
                <span>📱</span>
                <span>📋</span>
            </div>
        </section>

        <!-- ================= PAGE 6 : DISPOSITIF 2 ================= -->
        <section class="dispositif-card">
            <h2>Podcast universitaire</h2>
            <div class="sous-titre-fiche">Production orale authentique</div>

            <h3>Tâche finale</h3>
            <p>Réaliser un épisode de podcast présentant un sujet de la vie universitaire à un public d'étudiants.</p>

            <div class="meta-grid">
                <div class="meta-item"><span class="meta-label">Niveau :</span> B1 – B2</div>
                <div class="meta-item"><span class="meta-label">Durée :</span> 3 séances de 90 minutes</div>
            </div>

            <div class="outils-tice">
                <span class="meta-label">Outils TICE :</span>
                <span class="outil-tag">Enregistreur du téléphone</span>
                <span class="outil-tag">Audacity</span>
                <span class="outil-tag">QR code pour l'écoute</span>
            </div>

            <h3>Déroulement</h3>
            <ol>
                <li>Choisir un thème lié à la vie universitaire.</li>
                <li>Rédiger un plan et un script court.</li>
                <li>Enregistrer l'épisode (3 à 5 minutes).</li>
                <li>Monter, écouter et s'auto-évaluer.</li>
            </ol>

            <h3>Critères de réussite</h3>
            <ul class="criteres-reussite">
                <li>Clarté de la prononciation</li>
                <li>Organisation des idées</li>
                <li>Qualité technique de l'enregistrement</li>
            </ul>

            <div style="margin-top:1.2rem; font-size:2rem; color:#0b2b4f;">
                <span>🎚️</span>
            </div>
        </section>

        <!-- ================= PAGE 7 : DISPOSITIF 3 ================= -->
        <section class="dispositif-card">
            <h2>Vidéo argumentative</h2>
            <div class="sous-titre-fiche">Défendre un point de vue</div>

            <h3>Tâche finale</h3>
            <p>Produire une courte vidéo argumentative défendant un point de vue avec des exemples.</p>

            <div class="meta-grid">
                <div class="meta-item"><span class="meta-label">Niveau :</span> B1 – B2</div>
                <div class="meta-item"><span class="meta-label">Durée :</span> 3 séances de 90 minutes</div>
            </div>

            <div class="outils-tice">
                <span class="meta-label">Outils TICE :</span>
                <span class="outil-tag">Canva</span>
                <span class="outil-tag">CapCut</span>
                <span class="outil-tag">PowerPoint</span>
            </div>

            <h3>Déroulement</h3>
            <ol>
                <li>Choisir un thème de société (ex. numérique et études).</li>
                <li>Construire une thèse et des arguments.</li>
                <li>Filmer et monter la vidéo (2 à 3 minutes).</li>
                <li>Visionner, commenter et améliorer.</li>
            </ol>

            <h3>Critères de réussite</h3>
            <ul class="criteres-reussite">
                <li>Thèse clairement exprimée</li>
                <li>Arguments et exemples pertinents</li>
                <li>Connecteurs logiques variés</li>
                <li>Qualité de la réalisation</li>
            </ul>
        </section>

        <!-- ================= PAGE 8 : DISPOSITIF 4 ================= -->
        <section class="dispositif-card">
            <h2>Guide numérique collaboratif</h2>
            <div class="sous-titre-fiche">Informer et orienter les nouveaux étudiants</div>

            <h3>Tâche finale</h3>
            <p>Créer un guide numérique pour les étudiants de l'établissement ([nom de l'université – à compléter]).</p>

            <div class="meta-grid">
                <div class="meta-item"><span class="meta-label">Niveau :</span> B1 – B2</div>
                <div class="meta-item"><span class="meta-label">Durée :</span> 3 séances de 90 minutes</div>
            </div>

            <div class="outils-tice">
                <span class="meta-label">Outils TICE :</span>
                <span class="outil-tag">Padlet ou Google Docs</span>
                <span class="outil-tag">Canva</span>
                <span class="outil-tag">QR codes</span>
            </div>

            <h3>Déroulement</h3>
            <ol>
                <li>Répartir les rubriques (transport, bibliothèque, restauration, démarches...).</li>
                <li>Recueillir informations, photos et témoignages.</li>
                <li>Rédiger et mettre en page collectivement.</li>
                <li>Relire, corriger et publier le guide.</li>
            </ol>

            <h3>Critères de réussite</h3>
            <ul class="criteres-reussite">
                <li>Informations exactes et utiles</li>
                <li>Écriture claire et correcte</li>
                <li>Coopération au sein du groupe</li>
                <li>Présentation soignée</li>
            </ul>

            <div style="margin-top:1.2rem; display:flex; gap:0.8rem; flex-wrap:wrap; font-size:0.9rem; font-weight:600; color:#0b2b4f;">
                <span style="background:#f0f6fc; padding:0.4rem 1rem; border-radius:40px;">Transport</span>
                <span style="background:#f0f6fc; padding:0.4rem 1rem; border-radius:40px;">Bibliothèque</span>
                <span style="background:#f0f6fc; padding:0.4rem 1rem; border-radius:40px;">Restauration</span>
                <span style="background:#f0f6fc; padding:0.4rem 1rem; border-radius:40px;">Démarches</span>
            </div>
        </section>

        <!-- ================= PAGE 9 : DISPOSITIF 5 ================= -->
        <section class="dispositif-card">
            <h2>Escape game numérique</h2>
            <div class="sous-titre-fiche">Apprendre en jouant</div>

            <h3>Tâche finale</h3>
            <p>Résoudre en équipe une série d'énigmes en français pour « ouvrir » le dernier cadenas numérique. Le thème culturel (ville, patrimoine) est à adapter à votre contexte.</p>

            <div class="meta-grid">
                <div class="meta-item"><span class="meta-label">Niveau :</span> A2 – B2 (selon les énigmes)</div>
                <div class="meta-item"><span class="meta-label">Durée :</span> 2 séances de 90 minutes</div>
            </div>

            <div class="outils-tice">
                <span class="meta-label">Outils TICE :</span>
                <span class="outil-tag">Genially</span>
                <span class="outil-tag">Google Forms</span>
                <span class="outil-tag">Wordwall</span>
                <span class="outil-tag">QR codes</span>
            </div>

            <h3>Déroulement</h3>
            <ol>
                <li>Découvrir le scénario et les règles.</li>
                <li>Résoudre en équipe des én
              
