# Programme d'ArchiDep Quest

Source : le cours **ArchiDep — Architecture & Déploiement d'applications web** (HEIG-VD, édition 2026), https://archidep.ch, récupéré le 18 décembre 2026. Chaque chapitre du site est recopié dans `docs/cours/NNN-nom.md` (en anglais, mot pour mot) ; les cheatsheets dans `docs/cours/cheatsheet-*.md`.

Langue de l'appli : **français**, tutoiement. Les commandes, options, fichiers de configuration et messages des outils restent **tels quels** (en anglais). Termes techniques : on donne le terme anglais du cours entre parenthèses la première fois (« dépôt (*repository*) »).

## Principe : un jeu, pas un manuel

L'élève a demandé un cours **complètement interactif**, « le plus ludique possible », qui **évite à tout prix de juste afficher du texte**. Donc, dans CHAQUE unité :
- chaque leçon a au moins **une carte interactive** (schéma animé pas à pas, terminal bac à sable avec suggestions, widget permissions/binaire) ; les cartes de texte seul sont courtes (≤ 3 phrases) ;
- chaque leçon a au moins **deux exercices interactifs** (`terminal`, `schema-pointer`, `schema-completer`, `permissions`, `binaire`, `ordre`, `tri`, `assoc`, `parsons`) en plus des QCM / vrai-faux ;
- chaque notion qui se pratique en ligne de commande se pratique dans le **terminal simulé** (objectifs qui se cochent en direct) ; ce que le terminal ne simule pas (dig, curl, docker, nginx -t, certbot, journalctl…) se scénarise avec `sorties` ;
- chaque notion qui a un trajet, un flux ou une architecture (réseau, DNS, SSH, TLS, reverse proxy, git push, Docker…) a un **schéma animé** dans sa carte ou sa fiche, et un exercice `schema-pointer` ou `schema-completer` ;
- les fichiers de configuration (unit systemd, config nginx, Dockerfile, compose.yml) se travaillent en `parsons` (reconstituer), `bug` (trouver la ligne fautive), `pointer-code` (toucher la directive), `predire` avec `choix` ou `reponse`. Les types qui exécutent du code (`trous`, `corriger`, `ecrire`, boss de code) sont **interdits** : ce cours n'exécute pas de langage (langage `bash`, aucun module).
- Le format : `docs/format-memo.md` (section « Module interactif » en particulier) et la référence vivante `tools/exemples/interactif/unite.json`.

## Analogies récurrentes (toujours les mêmes)

1. **L'immeuble Linux** : le système de fichiers est un immeuble ; `/` est le hall d'entrée, chaque dossier une pièce, `/home/alice` l'appartement d'Alice ; `root` est le **concierge** avec le passe-partout ; les permissions sont les **serrures** (r = regarder par la vitre, w = déplacer les meubles, x = entrer / faire fonctionner).
2. **La poste** : une adresse IP est l'adresse d'un immeuble, le **port** le numéro de la boîte aux lettres ; le **DNS** est l'**annuaire** qui traduit un nom en adresse ; TCP est un **recommandé avec accusé de réception**.
3. **Le cadenas et la clé** (SSH, TLS) : la clé publique est un **cadenas ouvert** que tu distribues à qui tu veux ; la clé privée est la **seule clé** qui l'ouvre, elle ne quitte jamais ta poche. Un certificat est une **carte d'identité** signée par une autorité de confiance.
4. **L'album photo** (Git) : un commit est une **photo** de tout le projet ; une branche est un **marque-page** qui avance avec chaque nouvelle photo ; `HEAD` est le **« vous êtes ici »** ; un remote est l'**album d'un ami** qu'on synchronise.
5. **Le restaurant** (déploiement) : nginx est le **maître d'hôtel** à l'entrée qui accueille les clients (requêtes) et les conduit en cuisine (l'application) ; systemd est le **gérant** qui ouvre le restaurant le matin et remplace un cuisinier qui s'effondre ; les variables d'environnement sont la **fiche du jour** affichée en cuisine.
6. **Le conteneur de fret** (Docker) : l'image est le **moule** (ou la recette, le Dockerfile), le conteneur est la **boîte standard** sortie du moule ; on l'embarque n'importe où, elle fonctionne pareil.
7. **La tuyauterie** (processus Unix) : chaque programme a un robinet d'entrée (stdin) et deux sorties (stdout, stderr) ; le `|` est un **tuyau** qui raccorde une sortie à l'entrée suivante.

## Difficultés attendues (à confirmer avec l'élève) et où elles sont travaillées

| difficulté | où |
|---|---|
| chemins absolus / relatifs, `.`, `..`, `~` | u01 (terminal), u06 |
| clé publique vs clé privée : qui garde quoi, où va quoi | u02 (schéma + terminal ssh-keygen / ssh-copy-id), u15 |
| les trois zones de Git (copie de travail, index, dépôt) | u03 (schéma + terminal) |
| conflits de fusion, push refusé | u04 |
| permissions en octal, x sur un dossier | u06 (widget + terminal) |
| ports, qui écoute où, reverse proxy | u07, u14 |
| stdout / stderr / redirections / pipes | u08 |
| variables d'environnement (toujours des chaînes, héritées par les processus fils) | u11 |
| fichier unit systemd, enable vs start | u12 |
| enregistrements DNS A / CNAME, sous-domaines | u13 |
| où se termine TLS ; certbot modifie la config nginx | u15 |
| image vs conteneur, couches, ports publiés, volumes | u17, u18 |

## Exercices et travaux du cours (deviennent les boss)

Chaque fichier `docs/cours/NNN-*.md` qui n'est pas une page de théorie est un exercice pas à pas du cours (« Hello Shell », « Hello SSH », « Hello Git », « Hello GitHub », « Guess It », « Image gallery », « Run a virtual server », « Meet your server », « TCP », « Unix plumbing », « SFTP deployment », « Watch your processes », « Git clone deployment », « Config through environment », « Systemd deployment », « DNS config », « nginx static / reverse proxy deployment », « Brewscale », « Certbot », « RevProd », « Git automated deployment », **« Graded deployment » (travail noté)**, « Docker Brewscale », « Container isolation », « Docker Compose deployment », « GitHub Pages », « Netlify », « Render »). Les boss sont des **études de cas** (cours sans exécution de code) qui reproduisent ces exercices : scénario fidèle à l'énoncé, puis 4 à 8 questions dont **au moins 2 en `terminal`** qui font refaire les étapes clés (avec `sorties` pour ce qui n'est pas simulé).

---

## u01 — Le terminal
- Objectif : ouvrir un terminal, écrire une commande (options, arguments), se déplacer et manipuler fichiers et dossiers, éditer un fichier sans fenêtre, comprendre le `PATH`.
- Supports : docs/cours/101-command-line.md, docs/cours/102-hello-shell.md, docs/cours/cheatsheet-command-line.md
- Fiches : cli (le terminal et le shell), syntaxe-commande (commande, options, arguments), chemins (absolus, relatifs, `.`, `..`, `~`), navigation (pwd, ls, cd), manipuler-fichiers (mkdir, touch, echo, cat, cp, mv, rm), editeur-terminal (nano, vim), variable-path (le PATH, which)
- Notions des unités précédentes à revoir : —
- Leçons : 1. Le terminal, ton nouveau super-pouvoir 2. Lire et écrire une commande 3. Se repérer : chemins et navigation 4. Créer, copier, déplacer, supprimer 5. Éditeurs et PATH
- Boss : « Hello Shell » (102), la chasse au trésor en ligne de commande, en étude de cas avec terminaux
- État : écrite

## u02 — SSH
- Objectif : se connecter à un serveur distant avec SSH, comprendre les known hosts, l'authentification par mot de passe puis par clé publique, gérer ses clés.
- Supports : docs/cours/103-ssh.md, docs/cours/104-hello-ssh.md
- Fiches : ssh (le protocole et la commande ssh), known-hosts (empreinte du serveur, fichier known_hosts), auth-mot-de-passe, cle-publique (authentification par clé : principe), gestion-cles (ssh-keygen, authorized_keys, plusieurs clés, protection par phrase de passe), cryptographie (symétrique, asymétrique, signature), ssh-autres-services (scp, sftp, git sur SSH)
- Notions des unités précédentes à revoir : chemins, navigation, manipuler-fichiers
- Leçons : 1. Se connecter à distance 2. Es-tu bien le serveur que je cherche ? 3. Les clés : cadenas et clé 4. Gérer ses clés 5. Cryptographie en coulisses
- Boss : « Hello SSH » (104)
- État : écrite

## u03 — Git : les bases
- Objectif : versionner un projet avec Git : les trois zones, add, commit, status, diff, log, branches et fusion, annuler.
- Supports : docs/cours/201-git.md, docs/cours/202-hello-git.md, docs/cours/cheatsheet-git.md
- Fiches : versionnement (pourquoi un système de gestion de versions), git-zones (copie de travail, index/staging area, dépôt ; comment Git stocke le projet), git-commit (git config, init, add, commit), git-inspecter (status, diff, log), git-branches (branch, switch), git-merge (fusion, avance rapide), git-annuler (restore, restore --staged, commit --amend, branch -D), git-bonnes-pratiques
- Notions des unités précédentes à revoir : navigation, manipuler-fichiers, editeur-terminal
- Leçons : 1. Pourquoi versionner 2. Les trois zones 3. Commit après commit 4. Branches et fusion 5. Annuler sans paniquer
- Boss : « Hello Git » (202)
- État : écrite

## u04 — Git : collaborer avec GitHub
- Objectif : travailler à plusieurs : remotes, push, fetch, pull, branches de suivi, conflits ; forks et pull requests sur GitHub ; récupérer et lancer un projet (Guess It).
- Supports : docs/cours/203-git-collaborating.md, docs/cours/204-hello-github.md, docs/cours/205-guessit.md
- Fiches : git-remote (remote, origin, clone), git-push, git-fetch-pull, branches-suivi (origin/main), conflit-fusion (marqueurs, résolution), github-collaboration (fork, collaborateurs, pull request), projet-local (installer et lancer une application en local : Node.js, PostgreSQL, Guess It)
- Notions des unités précédentes à revoir : git-commit, git-branches, git-merge, ssh, gestion-cles
- Leçons : 1. L'album de ton ami : les remotes 2. Envoyer et recevoir 3. Quand deux personnes changent la même ligne 4. GitHub : forks et pull requests 5. Faire tourner Guess It chez soi
- Boss : « Hello GitHub » (204, scénario Alice/Bob) ; « Guess It » (205)
- État : écrite

## u05 — Le cloud et ton serveur
- Objectif : comprendre le modèle client-serveur et les modèles de service du cloud, lancer un serveur virtuel, faire connaissance avec lui, et garder la sécurité en tête (OWASP).
- Supports : docs/cours/401-cloud-computing.md, docs/cours/301-security.md, docs/cours/302-image-gallery.md, docs/cours/404-run-virtual-server.md, docs/cours/405-meet-your-server.md
- Fiches : client-serveur, modeles-service (IaaS, PaaS, SaaS), modeles-deploiement-cloud (public, privé, hybride, distribué), owasp (OWASP et son Top 10), serveur-virtuel (machine virtuelle dans le cloud : création, clé SSH, IP publique, pare-feu / ports ouverts), decouvrir-serveur (qui suis-je, que puis-je faire, fichiers de root : whoami, id, sudo, hostname…)
- Notions des unités précédentes à revoir : ssh, cle-publique, gestion-cles
- Leçons : 1. Client, serveur : qui demande, qui répond 2. Le cloud à la carte : IaaS, PaaS, SaaS 3. Lancer ton serveur virtuel 4. Faire connaissance avec ton serveur 5. Sécurité : l'OWASP
- Boss : « Run a virtual server » (404) + « Meet your server » (405) ; « Image gallery » (302)
- État : écrite

## u06 — Unix : fichiers, utilisateurs et permissions
- Objectif : se repérer dans l'arborescence Unix, comprendre utilisateurs, groupes et root, utiliser sudo, lire et changer les permissions.
- Supports : docs/cours/402-unix-basics.md, docs/cours/403-permissions.md, docs/cours/cheatsheet-sysadmin.md (sections utilisateurs et permissions)
- Fiches : arborescence-unix (hiérarchie : /etc, /home, /var, /usr, /tmp… ; sensibilité à la casse ; types de fichiers), utilisateurs-unix (utilisateurs de connexion et système, groupes, /etc/passwd, /etc/group, shadow), sudo-su, permissions (r, w, x pour propriétaire, groupe, autres ; lecture de ls -l ; sens de x sur un dossier), chmod (symbolique et octal), chown
- Notions des unités précédentes à revoir : chemins, navigation, decouvrir-serveur
- Leçons : 1. L'immeuble Linux 2. Locataires et concierge : utilisateurs, groupes, root 3. sudo et su 4. Lire les serrures : rwx 5. Changer les serrures : chmod et chown
- Boss : « Permissions » (403)
- État : écrite

## u07 — Réseau Unix et TCP
- Objectif : adresses IP, ports, outils réseau (ip, ping, ss, nc), établir une connexion TCP et parler HTTP à la main.
- Supports : docs/cours/406-unix-networking.md, docs/cours/407-tcp.md (+ liens théoriques du chapitre : adresses IP, ports)
- Fiches : adresse-ip (IPv4, IPv6, localhost, IP publique / privée), ports (ports bien connus, un processus écoute sur un port), commandes-reseau (ip, ping, ss, nc), tcp (connexion bidirectionnelle fiable), http-brut (une requête HTTP est du texte : méthode, chemin, en-têtes, réponse)
- Notions des unités précédentes à revoir : client-serveur, ssh, decouvrir-serveur
- Leçons : 1. Adresses et boîtes aux lettres 2. Les outils réseau du serveur 3. TCP, le recommandé 4. Parler HTTP à la main 5. Pourquoi ça ne répond pas ?
- Boss : « TCP » (407)
- État : écrite

## u08 — Processus et tuyauterie Unix
- Objectif : processus, PID, parents, code de sortie, flux standard, redirections, pipelines ; observer les processus.
- Supports : docs/cours/408-unix-processes.md, docs/cours/409-unix-plumbing.md, docs/cours/412-watch-your-processes.md, docs/cours/cheatsheet-shell-scripting.md (redirections)
- Fiches : processus (programme en cours d'exécution, PID, processus parent, arbre), ps-surveillance (ps, top/htop, pstree), code-sortie ($?, 0 = succès, &&, ||), flux-standard (stdin, stdout, stderr), redirections (>, >>, 2>, 2>&1, <, /dev/null, here documents), pipelines (|, philosophie Unix)
- Notions des unités précédentes à revoir : syntaxe-commande, manipuler-fichiers, permissions
- Leçons : 1. Qu'est-ce qu'un processus ? 2. Parents, enfants et PID 3. Ça a marché ? Le code de sortie 4. Trois robinets : stdin, stdout, stderr 5. Les tuyaux
- Boss : « Unix plumbing » (409) ; « Watch your processes » (412)
- État : écrite (les parties « Describe your server » et « Where does the time go? » du 412 vont au boss d'u09)

## u09 — Comment marche un ordinateur
- Objectif : ce que fait physiquement une machine qui exécute un programme : binaire, mémoire, horloge, instructions, démarrage, système d'exploitation, processus ; et ce que sont les processus d'un déploiement.
- Supports : docs/cours/411-how-a-computer-works.md
- Fiches : binaire (compter en binaire, bits et octets), octet-interpretations (le même octet lu comme nombre, caractère, couleur…), arithmetique-binaire (traiter des données = calculer ; addition binaire), memoire-horloge (mémoire adressée, horloge), processeur-instructions (le processeur exécute des instructions ; du programme aux instructions), os-processus (démarrage, programme vs processus, rôle du système d'exploitation, isolation et canaux de communication), deploiement-machine (ton déploiement, sur la machine)
- Notions des unités précédentes à revoir : processus, flux-standard, ports
- Leçons : 1. Tout est nombre 2. Calculer avec des interrupteurs 3. Mémoire et horloge 4. Le processeur obéit 5. Le système d'exploitation et tes processus
- Boss : étude de cas « Ton déploiement, sur la machine » (section du 411) ; reprendre aussi « Describe your server » et « Where does the time go? » (412 : lscpu, free -h, df -h, time), pas faits dans u08
- État : écrite

## u10 — Premiers déploiements : SFTP puis Git
- Objectif : déployer Guess It à la main par SFTP, voir ses défauts, puis déployer avec git clone sur le serveur.
- Supports : docs/cours/410-sftp-deployment.md, docs/cours/413-how-to-improve.md, docs/cours/501-git-clone-deployment.md
- Fiches : deploiement-sftp (transférer des fichiers par SFTP, installer les dépendances, lancer à la main), defauts-deploiement-basique (les défauts listés dans 413 et leurs remèdes du cours), deploiement-git-clone (cloner le dépôt sur le serveur, git pull pour mettre à jour, dépendances installées sur le serveur), mode-dev-vs-prod (npm run dev vs production)
- Notions des unités précédentes à revoir : ssh-autres-services, git-remote, projet-local, serveur-virtuel
- Leçons : 1. Déployer à la main par SFTP 2. Ce qui cloche 3. Déployer avec git clone 4. Mettre à jour par git pull 5. Développement ou production
- Boss : « SFTP deployment » (410, avec la mise à jour du fork par `upstream`) ; « Git clone deployment » (501)
- État : écrite

## u11 — Configuration par l'environnement
- Objectif : la méthodologie Twelve-Factor, les variables d'environnement (lire, définir, lister, supprimer, depuis le code), configurer une application par l'environnement.
- Supports : docs/cours/502-twelve-factor.md, docs/cours/503-environment-variables.md, docs/cours/504-config-through-environment.md
- Fiches : twelve-factor, variables-environnement (définition, usages, toujours des chaînes, héritage par les processus fils), gerer-variables (echo $X, env, export, unset, VAR=x commande), env-dans-le-code (process.env…), config-par-environnement (ne pas coder la config en dur ; l'appliquer à Guess It)
- Notions des unités précédentes à revoir : processus, deploiement-git-clone, defauts-deploiement-basique
- Leçons : 1. L'appli aux douze facteurs 2. La fiche du jour : variables d'environnement 3. Les manipuler dans le shell 4. Les lire depuis le code 5. Configurer Guess It par l'environnement
- Boss : « Config through environment » (504)
- État : à écrire

## u12 — Gérer les processus : signaux et systemd
- Objectif : gestionnaires de processus, signaux et kill, systemd : fichier unit, systemctl, journalctl ; déployer une application comme service.
- Supports : docs/cours/505-linux-process-management.md, docs/cours/506-systemd-deployment.md, docs/cours/cheatsheet-sysadmin.md (sections systemd)
- Fiches : gestionnaire-processus, signaux (SIGTERM, SIGKILL, SIGINT, SIGHUP… et kill), systemd, fichier-unit (sections [Unit], [Service], [Install] ; ExecStart, WorkingDirectory, User, Environment, Restart ; emplacement), systemctl (start, stop, restart, status, enable, daemon-reload), journalctl
- Notions des unités précédentes à revoir : processus, code-sortie, variables-environnement, config-par-environnement
- Leçons : 1. Qui relance ton appli ? 2. Les signaux 3. systemd, le gérant 4. Écrire un fichier unit 5. systemctl et journalctl
- Boss : « Systemd deployment » (506)
- État : à écrire

## u13 — DNS
- Objectif : le système de noms de domaine : zones, enregistrements, résolution, configurer un sous-domaine.
- Supports : docs/cours/507-dns.md, docs/cours/508-dns-config.md
- Fiches : dns (à quoi sert le DNS, noms de domaine), zone-dns (zone, fichier de zone, TTL), enregistrements-dns (A, AAAA, CNAME, MX, TXT, NS…), resolution-dns (résolveur, serveurs racine, TLD, faisant autorité, cache), sous-domaine-wildcard (sous-domaines, enregistrements génériques), registrar (acheter et configurer un domaine)
- Notions des unités précédentes à revoir : adresse-ip, client-serveur, serveur-virtuel
- Leçons : 1. L'annuaire d'Internet 2. Zones et enregistrements 3. Résoudre un nom, étape par étape 4. Configurer ton sous-domaine
- Boss : « DNS config » (508)
- État : à écrire

## u14 — nginx et reverse proxy
- Objectif : configurer nginx pour servir un site statique et comme reverse proxy devant une application ; déployer Brewscale.
- Supports : docs/cours/509-reverse-proxy.md, docs/cours/510-nginx-static-deployment.md, docs/cours/511-nginx-reverse-proxy-deployment.md, docs/cours/512-brewscale-deployment.md
- Fiches : reverse-proxy (rôle, avantages, équilibrage de charge), nginx-config (fichier principal, include, blocs http/server/location, directives courantes), sites-available-enabled (lien symbolique, nginx -t, reload), choix-server (comment nginx choisit : listen, server_name), nginx-statique (root, index, try_files), nginx-proxy-pass (proxy_pass, en-têtes transmis, ce que voit l'application), load-balancing (upstream)
- Notions des unités précédentes à revoir : ports, systemctl, sous-domaine-wildcard, permissions
- Leçons : 1. Le maître d'hôtel 2. Lire une config nginx 3. Activer un site 4. Servir un site statique 5. Mettre nginx devant ton appli
- Boss : « nginx static deployment » (510) ; « nginx reverse proxy deployment » (511) ; « Brewscale » (512)
- État : à écrire

## u15 — HTTPS et TLS
- Objectif : le problème que résout TLS, les certificats, la chaîne de confiance, Let's Encrypt et Certbot, où se termine TLS ; déployer RevProd.
- Supports : docs/cours/513-tls.md, docs/cours/514-certbot-deployment.md, docs/cours/515-revprod-deployment.md
- Fiches : probleme-tls (interception, ce que TLS garantit), certificat (contenu, clé publique, signature), poignee-tls (comment un navigateur se connecte en HTTPS), chaine-confiance (autorités, intermédiaires, racines, autosigné), validation-domaine (obtenir un certificat, gratuit/payant, durée de vie), lets-encrypt-certbot (Let's Encrypt, Certificate Transparency, Certbot et nginx, renouvellement), fin-tls (où se termine TLS : nginx, HTTP derrière)
- Notions des unités précédentes à revoir : cle-publique, cryptographie, nginx-config, nginx-proxy-pass, dns
- Leçons : 1. Le facteur indiscret 2. La carte d'identité du serveur 3. La poignée de main HTTPS 4. Qui se porte garant ? 5. Certbot en pratique
- Boss : « Certbot deployment » (514) ; « RevProd deployment » (515)
- État : à écrire

## u16 — Déploiement automatisé : les hooks Git
- Objectif : comprendre les hooks Git (où, quand, non clonés) et déployer automatiquement par un simple git push ; le travail noté.
- Supports : docs/cours/601-git-hooks.md, docs/cours/602-git-automated-deployment.md, docs/cours/603-graded-deployment.md
- Fiches : git-hook (définition, création, types), hook-ou-quand (côté client / côté serveur, avant / après l'action, hooks non clonés), depot-nu (dépôt bare sur le serveur), post-receive (déployer à chaque push : checkout, dépendances, redémarrage du service), webhook (déployer depuis GitHub par webhook ; comparaison)
- Notions des unités précédentes à revoir : git-push, git-remote, systemctl, deploiement-git-clone, permissions
- Leçons : 1. Un crochet sur chaque action 2. Où et quand tourne un hook 3. Le dépôt nu du serveur 4. git push = déployé ! 5. Webhooks
- Boss : « Git automated deployment » (602) ; **« Graded deployment » (603)** : étude de cas qui reprend toutes les étapes attendues (sans organisation de projet)
- État : à écrire

## u17 — Docker
- Objectif : images, conteneurs, couches, Dockerfile, build et cache, débogage ; conteneuriser Brewscale.
- Supports : docs/cours/701-docker.md, docs/cours/702-docker-brewscale.md, docs/cours/cheatsheet-docker.md
- Fiches : conteneur (conteneur vs machine virtuelle, isolation), image-docker (image, registre, docker run, docker pull), cycle-conteneur (run -d, logs, stop, start, rm, ps, exec), couches-image (couches, couche inscriptible, taille), dockerfile (FROM, RUN, COPY, WORKDIR, ENV, EXPOSE, CMD…), docker-build (build, cache, ordre des instructions, multi-stage)
- Notions des unités précédentes à revoir : processus, variables-environnement, ports, serveur-virtuel
- Leçons : 1. La boîte standard 2. Lancer des conteneurs 3. Vie et mort d'un conteneur 4. Les couches d'une image 5. Écrire un Dockerfile
- Boss : « Docker Brewscale » (702)
- État : à écrire

## u18 — Isolation des conteneurs : réseaux et stockage
- Objectif : réseaux Docker (bridge, réseaux isolés, résolution par nom, ports publiés), stockage persistant (bind mounts, volumes).
- Supports : docs/cours/703-docker-isolation.md, docs/cours/704-container-isolation.md
- Fiches : reseau-docker (bridge par défaut, réseaux créés, résolution par nom), publier-port (-p hôte:conteneur), stockage-conteneur (système de fichiers isolé et éphémère), bind-mount, volume-docker (volume, bind mount ou volume ?)
- Notions des unités précédentes à revoir : conteneur, cycle-conteneur, ports, adresse-ip
- Leçons : 1. Deux conteneurs, un port 2. Les réseaux Docker 3. Appelle-moi par mon nom 4. Ce qui survit au conteneur
- Boss : « Container isolation » (704)
- État : à écrire

## u19 — Docker Compose
- Objectif : décrire une application multi-conteneurs dans un fichier compose, la piloter, attendre la base de données, la déployer.
- Supports : docs/cours/705-docker-compose.md, docs/cours/706-docker-compose-deployment.md
- Fiches : compose-fichier (services, image/build, ports, environment, volumes, networks), compose-commandes (up, down, ps, logs, build…), healthcheck (démarré n'est pas prêt : healthcheck et depends_on condition), compose-deploiement (déployer une application Compose sur le serveur, derrière nginx)
- Notions des unités précédentes à revoir : dockerfile, reseau-docker, volume-docker, nginx-proxy-pass, variables-environnement
- Leçons : 1. Toute l'appli dans un fichier 2. Piloter avec docker compose 3. Démarré n'est pas prêt 4. Déployer avec Compose
- Boss : « Docker Compose deployment » (706)
- État : à écrire

## u20 — PaaS : déployer sans serveur à gérer
- Objectif : ce qu'est un PaaS et comment il fonctionne ; déployer sur GitHub Pages, Netlify et Render.
- Supports : docs/cours/801-paas.md, docs/cours/802-github-pages-deployment.md, docs/cours/803-netlify-static-deployment.md, docs/cours/804-render-deployment.md
- Fiches : paas (IaaS vs PaaS, comment fonctionne une plateforme, est-ce magique ?), github-pages, netlify (site statique, CLI, build), render (service web + base PostgreSQL, variables d'environnement)
- Notions des unités précédentes à revoir : modeles-service, twelve-factor, variables-environnement, git-push, conteneur
- Leçons : 1. La plateforme fait le reste 2. GitHub Pages 3. Netlify 4. Render, avec une base de données
- Boss : « GitHub Pages » (802), « Netlify » (803), « Render » (804)
- État : à écrire
