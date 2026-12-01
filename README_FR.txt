NORTHSTAR TRAINING LAB — 737-800NG FMC & COCKPIT SIMULATOR
==========================================================

CONTENU
-------
- 737NG_Training_Lab.html : application complète, autonome, sans dépendance externe.
- README_FR.txt : ce guide.
- preview.png : aperçu du cockpit sur ordinateur.

OUVRIR L'APPLICATION
--------------------
1. Extraire l'archive ZIP.
2. Ouvrir 737NG_Training_Lab.html avec Chrome, Edge, Firefox ou Safari récent.
3. Aucune installation ni connexion Internet n'est nécessaire.
4. Sur téléphone, ouvrir le fichier HTML depuis l'application Fichiers et choisir un navigateur compatible.

DÉMARRAGE À FROID (COLD & DARK)
-------------------------------
1. Aller dans OVERHEAD.
2. Mettre BATTERY SWITCH sur ON.
3. Mettre APU START sur ON et attendre APU AVAIL / APU GEN.
4. Mettre APU BLEED sur ON.
5. Mettre une pompe carburant du réservoir gauche et une du réservoir droit sur ON.
6. Mettre le sélecteur START du moteur 1 sur GRD.
7. Attendre N2 supérieur à 20 %, puis mettre FUEL CONTROL sur IDLE.
8. Refaire la séquence pour le moteur 2.
9. Après stabilisation, configurer générateurs, pompes hydrauliques, packs, bleeds et éclairages selon l'exercice.

FMC / CDU
---------
- Utiliser les touches du clavier CDU pour alimenter le scratchpad.
- Utiliser les touches L1-L6 et R1-R6 pour transférer une donnée ou sélectionner une page.
- Dans RTE, renseigner l'origine, la destination et les points de route disponibles.
- Sélectionner ACTIVATE puis appuyer sur EXEC pour activer la route.
- Compléter PERF INIT, N1 LIMIT et TAKEOFF REF.
- DEP/ARR fournit des sélections de démonstration de pistes et de procédures.
- LEGS, VNAV, PROG, FIX, NAV RAD et HOLD sont accessibles depuis les touches de fonction.

COMMANDES DE VOL
----------------
- Les curseurs ROLL et PITCH commandent les entrées de pilotage.
- THRUST LEVERS règle la poussée.
- SPEED BRAKE, FLAP HANDLE, TRIM et GEAR commandent la configuration.
- Le MCP règle vitesse, cap, altitude, vitesse verticale, course, bank limit et baro.
- Les modes FD, A/T, CMD A, LNAV, VNAV, HDG SEL, LVL CHG, V/S, ALT HOLD et APP sont interactifs.
- Les scénarios READY FOR TAKEOFF et CRUISE permettent de commencer un exercice sans refaire le démarrage.

SYSTÈMES ET PANNES
------------------
Les onglets OVERHEAD et SYSTEMS permettent d'agir sur les circuits électriques, l'APU, les pompes carburant, l'hydraulique, le conditionnement d'air, les bleeds, l'antigivrage, le chauffage des sondes, les lumières, les signes cabine et l'IRS.
L'espace SYSTEMS contient des injections de panne pédagogiques : panne moteur, générateur, hydraulique et feu APU. Les pannes sont réinitialisables.

SAUVEGARDE
----------
Le bouton SAVE mémorise le scénario dans le stockage local du navigateur lorsque celui-ci l'autorise. Si le navigateur bloque le stockage local, l'application conserve la sauvegarde uniquement pendant la session courante.

LIMITES IMPORTANTES
-------------------
Cette application est un simulateur pédagogique 2D indépendant, non certifié et non approuvé par Boeing. Le modèle de vol, l'autopilot, le FMC, les systèmes, alarmes, vitesses, pistes, procédures et données de navigation sont simplifiés ou illustratifs. Il n'y a pas de base AIRAC réelle, de SID/STAR/approche validée, de logique avionique certifiée ni de modèle aérodynamique complet. Ne pas l'utiliser pour préparer, valider ou conduire un vol réel, ni comme substitut à un FCOM, QRH, AFM, SOP ou à une formation agréée.
