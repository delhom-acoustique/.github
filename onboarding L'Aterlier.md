# Onboarding Atelier — créer ton repo et pousser ton code

**L'Atelier**, c'est l'espace commun où celles et ceux qui développent leurs propres outils chez Delhom déposent leurs projets : un endroit pour construire librement, garder la main sur son code, et — quand on le souhaite — s'appuyer sur la R&D pour le fiabiliser, le valider et le partager aux collègues. Chacun reste maître de son repo.

Ce guide te fait passer de zéro — pas de compte, pas de Git — à ton code versionné sur GitHub, en une vingtaine de minutes et quelques commandes simples. Tu peux dérouler les étapes seul ; si tu veux un coup de main, la R&D prend le temps de le faire avec toi. Ton code reste sur ton repo : c'est ton projet.

**Prérequis :** un PC Windows et ton code sur ta machine.


## Étape 1 — Compte GitHub *(~3 min)*

- Rends-toi sur **https://github.com/signup**
- Crée le compte (email pro de préférence) et note ton **nom d'utilisateur**.
- Gratuit, sans carte bancaire.

## Étape 2 — Envoie ton username à la R&D

- Transmets ton nom d'utilisateur à **Matteo Chapuy** pour qu'on t'ajoute à l'organisation **Delhom Acoustique — L'Atelier**.
- Tu recevras une invitation par mail — accepte-la.

## Étape 3 — Installe Git *(~5 min)*

- Télécharge **Git pour Windows** : **https://git-scm.com/download/win** (le téléchargement démarre seul).
- Lance l'installateur et **accepte les options par défaut** (Suivant jusqu'au bout).
- Ça installe **Git Bash** (le terminal qu'on utilisera) et de quoi te connecter à GitHub sans manipuler de jeton.

## Étape 4 — Présente-toi à Git *(une seule fois)*

Ouvre **Git Bash** (menu Démarrer) et colle ces deux lignes, avec ton nom et ton email :

```bash
git config --global user.name "Prénom Nom"
git config --global user.email "prenom.nom@delhom.com"
```

C'est ce qui signera tes versions. À ne faire qu'une fois sur ta machine.

## Étape 5 — Crée ton repo sur GitHub *(~2 min)*

- **Avec template** (`atelier-template`) : ouvre-le, **Use this template → Create a new repository**, organisation Atelier comme propriétaire, nomme ton appli.
- **Sans** : **New repository**, en **Private**, **Create**.
- Sur la page du repo, clique le bouton vert **Code** et copie l'URL **HTTPS**.

## Étape 6 — Récupère le repo sur ton PC

- Crée (ou choisis) un dossier où tu ranges tes projets.
- Ouvre-le dans l'explorateur Windows, **clic droit → Git Bash Here** : un terminal s'ouvre directement dans ce dossier.
- Clone ton repo (colle l'URL copiée) :

```bash
git clone <URL_DU_REPO>
```

- **La première fois**, une fenêtre s'ouvre pour te connecter à GitHub dans le navigateur (c'est un repo privé). Une fois fait, c'est mémorisé : tu n'y reviens plus.
- Entre dans le dossier créé :

```bash
cd <nom-du-repo>
```

## Étape 7 — Pousse ton code *(~5 min)*

- **Copie tes fichiers** dans le dossier du repo (la dernière version suffit).
- De retour dans Git Bash, les trois commandes qui enregistrent et envoient ta version :

```bash
git add .
git commit -m "version initiale"
git push
```

Ton code est en ligne et visible par la R&D.


> ### À chaque nouvelle version
> Tu modifies ton code, puis tu rejoues les trois mêmes commandes :
> ```bash
> git add .
> git commit -m "ce que j'ai changé"
> git push
> ```


> ### Les deux règles
> 1. **Pas de donnée client/perso stockée en dur** — ni dans le repo, ni dans une base montée à la main. On te donne accès aux données déjà sécurisées.
> 2. **Pas de donnée client/perso dans un compte IA / SaaS perso** — passe par les comptes entreprise.
>
> Le repo embarque un `.gitignore` contre les fuites accidentelles. Un doute sur ce qui est sensible : demande.


## Et après ?

La R&D passe sur ton code, propose des évolutions **sur des branches dédiées** — tu vois ce qui change, rien n'est imposé — et accompagne la mise en fiabilité, la validation et la distribution aux collègues. La branche principale reste la tienne : on intervient en accompagnement, pas en reprise.

## Un coup de main ?

Une étape qui coince — installation, clone, push — n'hésite pas à nous solliciter. On prend le temps de regarder avec toi, en partage d'écran si besoin. **m.chapuy@acoustique-delhom.com**.
