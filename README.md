<p align="center"><img src="icones/mascotte.svg" width="150" alt="Root, la mascotte de ArchiDep Quest"></p>
<h1 align="center">ArchiDep Quest</h1>
<p align="center"><b>Tout le cours ArchiDep (HEIG-VD) en jeu : ligne de commande, SSH, Git, Unix, réseau, systemd, DNS, nginx, TLS, Docker, PaaS. Terminal simulé, schémas animés, défis et révisions espacées.</b></p>
<p align="center">Architecture & Déploiement d'applications web (ArchiDep), HEIG-VD, 2026 — https://archidep.ch</p>
<p align="center"><a href="https://wdonze.github.io/archidep/"><b>Ouvrir l'appli →</b></a></p>

Une appli façon Duolingo pour réviser le cours : leçons de cinq minutes, exercices interactifs, XP, séries de jours, badges, défi du jour et révisions espacées (les notions ratées reviennent vite, les autres de plus en plus rarement). Elle s'installe sur le téléphone et marche hors connexion ; la progression reste dans le navigateur.

**20 unités · 100 leçons · 701 questions · 118 fiches de théorie · 18 boss** (les exercices du cours).

## Les unités

| | Unité | Ce que tu sauras faire | Boss |
|---|---|---|---|
| 1 | **Le terminal**<br><sub>Command Line · Hello Shell</sub> | Ouvrir un terminal, écrire une commande, te déplacer, manipuler fichiers et dossiers, éditer sans fenêtre et comprendre le PATH. | Exercice « Hello Shell » (102) : Prepare the hunt, Go on the hunt<br>Exercice « Hello Shell » (102) : Take the treasure home, Troubleshooting, Make your own hunt |
| 2 | **SSH**<br><sub>Secure Shell · Hello SSH</sub> | Te connecter à un serveur avec SSH, vérifier qu'il est bien le bon, passer à l'authentification par clé, gérer tes clés et copier des fichiers avec scp. | Exercice « Hello SSH » (104) : Connect to the exercise server, Spot the difference, Set up public key authentication, Which key is where?<br>Exercice « Hello SSH » (104) : Copy a file with the scp command, The remote land of Avalon, A message on the shore |
| 3 | **Git : les bases**<br><sub>Version Control with Git · Hello Git</sub> | Versionner un projet avec Git : les trois zones, add, commit, status, diff, log, branches, fusions, et annuler sans paniquer. | Exercice « Hello Git » (202) : Set up Git, Create a repository, Your first commit, Staged and modified, Ignore a secret, A secret committed too late<br>Exercice « Hello Git » (202) : Branch and switch, Two merges, Merge in the reverse order, Delete an unmerged branch |
| 4 | **Git : collaborer avec GitHub**<br><sub>Collaborating with Git · Hello GitHub · Guess It</sub> | Travailler à plusieurs : remotes, push, fetch, pull, branches de suivi, conflits ; forks et collaborateurs sur GitHub ; récupérer et lancer un projet (Guess It). | Exercice « Hello GitHub » (204) : fork, invitation, configure git pull, clone the fork, Share a change, Conflicting changes<br>Exercice « Guess It » (205) : Install Node.js, Run PostgreSQL with Docker Desktop, Check what you already have, Start your server, Create the database, Configure and start the application, Implement the missing queries, Troubleshooting |
| 5 | **Le cloud et ton serveur**<br><sub>Cloud Computing · Run a virtual server · Meet your server · Security</sub> | Comprendre le modèle client-serveur et les modèles de service du cloud, lancer un serveur virtuel, faire connaissance avec lui, et garder la sécurité en tête (OWASP). | Exercices « Run your own virtual server on Microsoft Azure » (404) et « Meet your server » (405)<br>Démonstration « The Image Gallery » (302) : Get your public SSH key, Launch a virtual server, Set up the image gallery application |
| 6 | **Unix : fichiers, utilisateurs et permissions**<br><sub>Unix Basics · Unix Permissions</sub> | Se repérer dans l'arborescence Unix, comprendre utilisateurs, groupes et root, utiliser sudo, lire et changer les permissions. | Exercice « Unix Permissions » (403) : Read and write your own file, Directories, Execute a script, Where you are “other”, Decide what others can read |
| 7 | **Réseau Unix et TCP**<br><sub>Unix Networking · Make TCP connections</sub> | Lire une adresse IP, savoir quel programme écoute sur quel port, utiliser ip, ping, ss et nc, ouvrir une connexion TCP et parler HTTP à la main. | Exercice « Make TCP connections » (407) : Establish a bi-directional TCP connection, Talk HTTP to Google |
| 8 | **Processus et tuyauterie Unix**<br><sub>Unix Processes · Unix plumbing · Watch your processes</sub> | Distinguer programme et processus, remonter l'arbre des processus avec ps, lire un code de sortie, rediriger stdin, stdout et stderr, et enchaîner des commandes avec des tuyaux. | Exercice « Unix plumbing » (409) : Where does each line go?, Did it work?, Pipe the song, Pipe your server's users, Who is knocking at your door?, Discard the errors<br>Exercice « Watch your processes » (412) : Watch a process start and die, Climb the process tree, Two shells, two memories, Which computer runs this? |
| 9 | **Comment marche un ordinateur**<br><sub>How a computer works · Watch your processes</sub> | Comprendre ce que fait physiquement une machine qui exécute un programme : le binaire, la mémoire, l'horloge, les instructions, le démarrage, le système d'exploitation ; et ce que sont les processus de ton déploiement. | Support « How a computer works » (411) : The machine, A particular place at a particular time, Your deployment on the machine<br>Exercice « Watch your processes » (412) : Describe your server, Where does the time go?, Take turns on the processor |
| 10 | **Premiers déploiements : SFTP puis Git**<br><sub>SFTP deployment · How to improve · Git clone deployment</sub> | Déployer une appli Node.js + PostgreSQL à la main par SFTP, comprendre ce qui cloche dans ce déploiement, puis la déployer avec git clone et la mettre à jour avec git pull. | Exercice « SFTP deployment » (410)<br>Exercice « Git clone deployment » (501) |
| 11 | **Configuration par l'environnement** |  | — |
| 12 | **Gérer les processus : signaux et systemd** |  | — |
| 13 | **DNS** |  | — |
| 14 | **nginx et reverse proxy** |  | — |
| 15 | **HTTPS et TLS** |  | — |
| 16 | **Déploiement automatisé : les hooks Git** |  | — |
| 17 | **Docker** |  | — |
| 18 | **Isolation des conteneurs : réseaux et stockage** |  | — |
| 19 | **Docker Compose** |  | — |
| 20 | **PaaS : déployer sans serveur à gérer** |  | — |

## Sur ton téléphone

Ouvre [l'appli](https://wdonze.github.io/archidep/) sur ton téléphone : après la première leçon, Root te montre comment l'ajouter à l'écran d'accueil (iPhone : Partager → « Sur l'écran d'accueil » ; Android : « Installer »). Le mode d'emploi est aussi dans Profil.

## Compléter le cours

- **Nouveaux supports** (slides, énoncés, PDF) : dépose-les dans `supports/` (sur GitHub : *Add file → Upload files*), puis, dans une session Claude Code sur ce dépôt, tape **`/ajouter-supports`**. Claude propose les nouvelles unités, tu valides, il les écrit et les teste.
- **Améliorations du moteur** : **`/mettre-a-jour-moteur`** reprend la dernière version du modèle sans toucher au contenu.

## Pour développer

```bash
python3 -m http.server 8765        # puis http://localhost:8765/
python3 tools/valider-contenu.py && python3 tools/tester-exercices.py && python3 tools/test-parcours.py
```

Pour les corrections locales : `python3 tools/tester-exercices.py --unite uNN --question ID` (id exact), ou `--modifies HEAD` pour les unités modifiées. Avant publication, relancer les tests complets ci-dessus.

Le contenu est en JSON dans `content/` (une unité par fichier), le format dans `docs/format-contenu.md`, le programme dans `docs/programme.md`.

---

<p align="center"><sub>Créé à partir du <a href="https://github.com/williamdonze/cours-duolingo-template">modèle de cours façon Duolingo</a> de <a href="https://github.com/williamdonze">William Donzé</a>.</sub></p>
