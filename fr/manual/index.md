---
title: Mode d’emploi
lang: fr
---

[日本語](../../manual/) · [English](../../en/manual/) · [Deutsch](../../de/manual/) · **Français** · [Español](../../es/manual/) · [Italiano](../../it/manual/) · [Português](../../pt/manual/)

# ReusePhotoFrame Mode d’emploi
{: id="reusephotoframe-mode-demploi"}

- Concerne : appli 0.3.0 (en développement)
- Last Update: 2026-12-10
- Captures d’écran : prises sur une tablette Android 9 (une sur une tablette Android 4.3), langue de l’appareil réglée sur le français. Les couleurs et les formes varient légèrement selon la version d’Android et le modèle. Les photos et dossiers montrés (« Samples », « Mountains », « Sea », « Flowers », `nas/photos`, `frame`) sont inventés pour ce mode d’emploi. Dans les lignes dont le nom de dossier est vide, les noms des dossiers du propriétaire de l’appareil ont été effacés
- Ceci est une traduction du mode d’emploi japonais. En cas de différence, la version japonaise fait foi

Comment utiliser l’appli qui **transforme en cadre photo une tablette Android dont vous ne vous servez plus**.
Il s’adresse au propriétaire de l’appareil (la personne qui choisit où se trouvent les photos et où placer l’appareil).

> **L’appli est encore en développement : elle ne fait qu’une partie de ce qui est prévu.** Pour l’instant, vous choisissez les emplacements des photos (les dossiers à afficher dans le diaporama ; autant que vous voulez), l’ordre, la durée d’affichage et la transition des photos, et l’appli affiche ces photos et vidéos en diaporama.
> Les photos et vidéos des dossiers partagés d’un NAS peuvent aussi être affichées dans le diaporama (§4, §5).
> La minuterie arrête le diaporama à heures fixes et, à l’heure de début, allume l’écran et l’affiche de nouveau. Si l’appareil est allumé pendant une plage de début, le diaporama apparaît aussi (§5).
> Les événements du jour (événements et anniversaires de Google Agenda) peuvent être affichés en haut à droite des photos (« Événements du jour » au §5).

## Sommaire
{: id="sommaire"}

1. [Appareils compatibles](#1-appareils-compatibles)
2. [Installer l’appli](#2-installer-lappli)
3. [Ouvrir l’appli et l’écran des paramètres](#3-ouvrir-lappli-et-lécran-des-paramètres)
4. [Choisir les emplacements des photos](#4-choisir-les-emplacements-des-photos)
5. [Diaporama](#5-diaporama)
6. [Dépannage](#6-dépannage)
7. [Photos et informations personnelles](#7-photos-et-informations-personnelles)

## 1. Appareils compatibles
{: id="1-appareils-compatibles"}

- Tablettes et smartphones sous **Android 4.3 ou version ultérieure**. Les appareils récents fonctionnent aussi
- La version de l’appareil se trouve dans « Paramètres » → « À propos du téléphone » (le nom varie selon le modèle, par exemple « À propos de la tablette » ou « À propos de l’appareil ») → « Version d’Android »
- **La façon de choisir les dossiers diffère un peu selon la version d’Android** (§4). Jusqu’à Android 10, tous les dossiers de l’appareil sont listés d’emblée. À partir d’Android 11, ajoutez d’abord un dossier principal avec « Ajouter un dossier »
- **Les écrans suivent la langue de l’appareil** (japonais, anglais, allemand, français, espagnol, italien, portugais ; pour toute autre langue, l’anglais). La langue se change dans les « Paramètres » de l’appareil

### Photos et vidéos que le diaporama peut afficher
{: id="photos-et-vidéos-que-le-diaporama-peut-afficher"}

| Type | Formats de fichier |
|---|---|
| Photos | jpg, jpeg, png, webp, bmp, gif (seule la première image d’un gif) |
| Vidéos | mp4, m4v, 3gp, webm |

- Le HEIC (format photo de l’iPhone) ne peut pas être affiché pour l’instant. Convertissez-le d’abord en jpg
- Même en mp4, les vidéos filmées avec des smartphones récents (H.265, etc.) peuvent ne pas être lues sur les anciens appareils. Elles sont ignorées et l’élément suivant s’affiche
- Les photos abîmées ou illisibles sont ignorées et l’élément suivant s’affiche

## 2. Installer l’appli
{: id="2-installer-lappli"}

L’appli n’est pas encore sur le store. Copiez sur l’appareil le fichier APK reçu du développeur (`ReusePhotoFrame-<version>.apk`) et ouvrez-le pour l’installer (copie depuis un ordinateur en USB, réception par e-mail, etc.).

1. Dans les « Paramètres » de l’appareil, autorisez l’installation d’applis hors du store
   - Jusqu’à Android 7 : « Paramètres » → « Sécurité » → activez « Sources inconnues »
   - À partir d’Android 8 : pour l’appli qui ouvre l’APK (un gestionnaire de fichiers, par exemple), activez « Autoriser cette source »
2. Ouvrez le fichier APK et touchez « Installer »
3. « **ReusePhotoFrame** » apparaît sur l’écran d’accueil ou dans la liste des applis

Après l’installation, vous pouvez désactiver de nouveau le réglage de l’étape 1.

**Quand une nouvelle version sort**, ouvrez le nouvel APK de la même façon et touchez « Installer ». Elle s’installe par-dessus la version précédente et vos réglages (dossiers choisis, NAS, minuterie, etc.) sont conservés.

- Si « Application non installée » ou un message similaire s’affiche : une version de test reçue du développeur est installée. Désinstallez d’abord l’appli, puis installez (les réglages sont perdus ; choisissez-les à nouveau)
- **Une appli installée depuis le Google Play Store et une appli installée depuis un fichier APK ne peuvent pas se remplacer l’une l’autre** (elles sont signées avec des clés différentes). Pour passer à la version du store ou revenir à la version APK, désinstallez d’abord l’appli, puis installez (les réglages sont perdus ; choisissez-les à nouveau)

## 3. Ouvrir l’appli et l’écran des paramètres
{: id="3-ouvrir-lappli-et-lécran-des-paramètres"}

- **À la première ouverture de l’appli** (tant qu’aucun emplacement de photos n’est choisi), l’**écran des paramètres** s’ouvre. Choisissez les emplacements et touchez « Lancer le diaporama »
- **À partir de la deuxième fois, le diaporama démarre dès l’ouverture de l’appli** (§5). Pour aller à l’écran des paramètres, touchez l’écran du diaporama et choisissez « **Paramètres** » dans le menu qui apparaît

L’écran des paramètres ressemble à ceci (une fois les emplacements des photos choisis).

<img src="images/settings.png" width="300" alt="L’écran des paramètres. Le nombre et le nom des dossiers du diaporama, le nombre de photos et de vidéos, et 8 boutons">

- L’affichage des noms de dossiers dépend de la version d’Android. **Jusqu’à Android 10, ils sont affichés depuis le début du stockage, comme `/storage/emulated/0/Pictures/Samples`.** À partir d’Android 11, ils sont affichés depuis le dossier ajouté, comme `Pictures/Samples`. Un NAS est affiché sous la forme `\\nas\photos`
- Sur les appareils Android 4.3, les boutons et la couleur de fond sont un peu différents (image ci-dessous, à la première ouverture)

<img src="images/settings-android43.png" width="400" alt="L’écran des paramètres sur un appareil Android 4.3, à la première ouverture de l’appli">

| Affichage | Signification |
|---|---|
| Aucun emplacement de photos n’a encore été choisi | L’appli est ouverte pour la première fois. Touchez « Choisir les emplacements des photos » (§4) |
| Dossiers du diaporama : N | Le nombre de dossiers cochés au §4. En dessous, les noms des 3 premiers (les autres sous la forme « N de plus »). Les dossiers situés sous un dossier coché ne sont pas comptés ici |
| Comptage des photos et vidéos… | L’appli lit les dossiers. Sur les anciens appareils avec beaucoup de photos, cela prend un peu de temps |
| Photos : N · Vidéos : N | Le nombre de photos et de vidéos du diaporama (y compris celles des dossiers situés sous les dossiers cochés) |
| Aucune photo ni vidéo trouvée. Veuillez choisir à nouveau les emplacements | Les dossiers cochés ne contiennent aucune photo ni vidéo affichable. Voir §6 |
| « Ordre : Aléatoire » | L’ordre d’affichage des photos et vidéos. Touchez-le pour ouvrir la liste « Ordre » et choisissez-en un (tableau ci-dessous) |
| « Durée d’affichage : 10 s » | La durée d’affichage de chaque photo. Touchez-la pour ouvrir la liste « Durée d’affichage » et choisissez 5 s, 10 s, 30 s, 1 min, 5 min ou 10 min. Par défaut : 10 s. Les vidéos sont toujours lues jusqu’au bout, quelle que soit la durée d’affichage (§5) |
| « Transition : Fondu » | La façon dont une photo laisse place à la suivante. Touchez-la pour ouvrir la liste « Transition des photos » et choisissez-en une (tableau ci-dessous). Par défaut : Fondu |
| « Minuterie : Désactivée » | Touchez-la pour ouvrir l’**écran de la minuterie**. Pour chaque jour de la semaine, choisissez les plages horaires d’affichage du diaporama (une heure de début et une heure de fin ; jusqu’à 4 par jour) (« Minuterie » au §5). Quand la minuterie est utilisée, il affiche « Minuterie : Activée » |
| « Événements : Désactivés » | Touchez-le pour voir « Afficher les événements du jour sur les photos ? » et choisissez « Ne pas afficher » ou « Afficher les événements du jour ». Pour les afficher, choisissez aussi de quel compte Google ils proviennent (« Événements du jour » au §5). Quand ils sont affichés, il affiche « Événements : Activés (nom du compte) » |
| « Lancer le diaporama » | Touchez-le pour lancer le diaporama (§5). Possible seulement une fois le comptage terminé et s’il y a au moins une photo ou une vidéo |
| « À propos de cette appli » | Touchez-le pour voir le nom et la version de l’appli (par exemple « ReusePhotoFrame 0.3.0 ») et une liste avec « Mode d’emploi » et « Politique de confidentialité ». Un choix ouvre la page de ce document (sur Internet) dans le navigateur de l’appareil, dans la même langue que les écrans de l’appli. Sur les appareils sans appli capable d’ouvrir la page, il affiche « Aucune appli ne peut ouvrir la page. Veuillez ouvrir l’adresse suivante dans le navigateur d’un autre appareil » avec l’adresse de la page. **Sur les appareils antérieurs à Android 7.1, avant l’ouverture, il affiche « Le navigateur de cet appareil risque de ne pas pouvoir ouvrir la page (il peut afficher « Votre connexion n’est pas privée »). Les anciennes versions d’Android ne peuvent pas vérifier le certificat de la page ; ce n’est pas un problème de cette appli. Si la page ne s’ouvre pas, ouvrez l’adresse suivante dans le navigateur d’un smartphone ou d’un ordinateur » avec l’adresse. « Ouvrir » ouvre le navigateur** (§6) |

<img src="images/about.png" width="300" alt="Après avoir touché À propos de cette appli. Le titre affiche ReusePhotoFrame 0.3.0, la liste affiche Mode d’emploi et Politique de confidentialité">

Choisissez l’ordre parmi ces 3. Par défaut : Aléatoire.

| Ordre | Disposition |
|---|---|
| Aléatoire | Un ordre au hasard. Rien ne se répète tant que chaque élément n’a pas été affiché une fois (un tour). Après chaque tour, l’ordre est de nouveau mélangé |
| Par date de prise de vue | Du plus ancien au plus récent selon la date de prise de vue. Si la photo n’a pas de date de prise de vue, la date du fichier est utilisée. Les vidéos utilisent la date du fichier |
| Par nom | Regroupé par dossier, dans l’ordre des noms de dossiers. Dans un dossier, dans l’ordre des noms de fichiers. Les nombres sont triés comme des nombres (IMG_2 avant IMG_10). Les dossiers contenus dans un dossier viennent après les photos de ce dossier. Les photos du NAS viennent après celles de l’appareil. L’ordre entre stockages (interne et carte SD), et entre dossiers ajoutés avec « Ajouter un dossier » sous Android 11 et versions ultérieures, peut ne pas suivre les noms (chacun reste regroupé par dossier) |

Choisissez la transition des photos parmi ces 6. Par défaut : Fondu.

| Transition | Comment la photo change |
|---|---|
| Aucune | La photo suivante apparaît aussitôt |
| Fondu | La photo suivante apparaît en douceur par-dessus la précédente |
| Glissement | La photo suivante arrive par la droite et pousse la précédente vers la gauche |
| Zoom | Change par un fondu, puis grossit lentement pendant l’affichage (les bords de la photo sont un peu rognés) |
| Rotation | La photo précédente se retourne et disparaît, et la suivante arrive en tournant depuis l’arrière |
| Au hasard | Choisit à chaque changement Fondu, Glissement, Zoom ou Rotation |

- Le mouvement dure moins d’une seconde. **Il n’y a pas de mouvement en passant à une vidéo ou en la quittant** (la photo qui suit une vidéo arrive depuis un écran noir). Il n’y en a pas non plus si une seule photo est affichée
- Si vous choisissez Par date de prise de vue, il affiche « Pour trier par date de prise de vue, les dates sont d’abord lues dans les photos ; le diaporama peut donc mettre un moment à démarrer ». Comme chaque photo est ouverte pour lire sa date de prise de vue, sur les anciens appareils avec beaucoup de photos, « Lecture des photos… » peut rester affiché longtemps
- L’ordre, la durée d’affichage et la transition choisis s’appliquent aussitôt (il n’y a pas de bouton « OK »). Ils s’appliquent au diaporama dès que vous y revenez
- L’écran ne s’éteint pas tant que cet écran est ouvert (pour que l’appareil puisse rester en place comme cadre photo)
- Les emplacements, l’ordre, la durée d’affichage, la transition, la minuterie et l’agenda choisis sont conservés après la fermeture de l’appli

## 4. Choisir les emplacements des photos
{: id="4-choisir-les-emplacements-des-photos"}

Touchez « **Choisir les emplacements des photos** » dans l’écran des paramètres (« **Modifier les emplacements des photos** » à partir de la deuxième fois) pour ouvrir l’**écran de l’arborescence des dossiers**.
Comme dans l’écran où l’on choisit les fonctions à installer lors de l’installation d’un logiciel sur un ordinateur, **cochez les dossiers à afficher dans le diaporama. Vous pouvez en choisir autant que vous voulez.**

En haut de l’écran, on lit « Cochez les dossiers à afficher dans le diaporama. Les dossiers situés sous un dossier coché sont aussi affichés (y compris ceux créés plus tard). Touchez un nom pour l’ouvrir ».

```
  Choisir les emplacements des photos
  ──────────────────────────
  − [▪] Stockage de l’appareil
      ＋ [ ] Alarms
      − [▪] DCIM
          ＋ [✓] Camera
          ＋ [ ] Screenshots
      ＋ [✓] Pictures
      ＋ [✓] \\nas\photos
  [ Ajouter un dossier ] [ Ajouter un NAS ] [ Valider ]
```

(« Ajouter un dossier » n’apparaît que sous Android 11 et versions ultérieures. « Ajouter un NAS » apparaît dans toutes les versions)

Sur un appareil Android 9, « Samples » sous « Pictures » a été coché. « Mountains », « Sea » et « Flowers » sous « Samples » sont aussi cochés, et « Pictures » au-dessus est partiellement coché (un petit carré à l’intérieur).

<img src="images/tree.png" width="300" alt="L’écran de l’arborescence des dossiers avec Samples coché">

### Comment cocher les dossiers
{: id="comment-cocher-les-dossiers"}

| Action | Résultat |
|---|---|
| Toucher le carré (case à cocher) | Ce dossier et tous les dossiers situés dessous sont cochés. Toucher de nouveau les décoche tous |
| Toucher un nom de dossier | Ouvre ou ferme les dossiers situés dessous (« ＋ » : peut être ouvert, « − » : ouvert) |
| Toucher « **Valider** » | Conserve les dossiers choisis et revient à l’écran des paramètres |
| Bouton Retour | Revient à l’écran des paramètres sans rien changer |

Il existe 3 sortes de coches.

| Aspect | Signification |
|---|---|
| [✓] Coche | Ce dossier et tous les dossiers situés dessous sont affichés dans le diaporama |
| [ ] Vide | Ni ce dossier ni les dossiers situés dessous ne sont affichés |
| [▪] Petit carré à l’intérieur | Seuls certains des dossiers situés dessous sont affichés |

- **Les dossiers que vous créez plus tard sous un dossier coché sont aussi affichés.** Par exemple, si « Voyages » est coché et que vous créez plus tard « 2027 » à l’intérieur avec des photos, elles sont aussi affichées. Décochez les dossiers situés dessous que vous ne voulez pas afficher (les dossiers créés plus tard sont affichés tant que vous ne les décochez pas)
- Les dossiers dont le nom commence par « . » (comme `.thumbnails`, où sont rangées les miniatures) n’apparaissent pas dans l’arborescence ni dans le diaporama
- Les dossiers peuvent être ouverts jusqu’à 8 niveaux sous le sommet

### Sous Android 4.3 à 10
{: id="sous-android-43-à-10"}

1. Sous Android 6.0 à 10, avant l’ouverture de l’arborescence, il vous est demandé « **Autoriser l’accès aux photos et contenus multimédias ?** » (la formulation varie selon le modèle). **Touchez « Autoriser »**

   <img src="images/permission.png" width="400" alt="L’écran demandant s’il faut autoriser l’accès aux photos (Android 9)">

   - Si vous ne l’autorisez pas, il affiche « Sans autorisation de lire les photos, les dossiers de cet appareil ne peuvent pas être lus. Vous pouvez quand même ajouter des dossiers partagés d’un NAS » et l’arborescence s’ouvre sans les dossiers de l’appareil. Si vous n’utilisez qu’un NAS, inutile de l’autoriser. Pour utiliser les dossiers de l’appareil, voir §6
   - Sous Android 4.3 à 5.1, la question n’est pas posée (cela a été décidé à l’installation)
2. « **Stockage de l’appareil** » apparaît en haut de l’arborescence. S’il y a une carte SD, « **Carte SD, etc. (/storage/…)** » apparaît aussi
3. Cochez les dossiers à afficher dans le diaporama et touchez « **Valider** »

### Sous Android 11 et versions ultérieures
{: id="sous-android-11-et-versions-ultérieures"}

À partir d’Android 11, les applis ne peuvent pas regarder librement dans l’appareil. Il faut donc **d’abord ajouter un dossier principal, puis choisir les dossiers situés dessous dans l’arborescence.**

1. Au début, il affiche « Ajoutez un dossier contenant des photos avec « Ajouter un dossier » ou « Ajouter un NAS » ». Touchez « **Ajouter un dossier** » (pour un NAS, voir « Ajouter un dossier partagé d’un NAS » ci-dessous)
2. L’écran des fichiers d’Android s’ouvre (son aspect varie selon le modèle et la version). Dans le menu en haut à gauche (≡), choisissez le stockage interne ou la carte SD
3. Ouvrez le dossier qui servira de dossier principal (comme `DCIM` ou `Pictures`) et touchez « **Utiliser ce dossier** » en bas
4. À la question « Autoriser ReusePhotoFrame à accéder aux fichiers de ○○ ? », touchez « **Autoriser** »
5. De retour dans l’arborescence, le dossier ajouté apparaît **déjà coché**. Ouvrez les dossiers situés dessous et décochez ceux que vous ne voulez pas afficher
6. Vous pouvez ajouter d’autres dossiers principaux avec « Ajouter un dossier » de la même façon (par exemple `DCIM` et `Pictures`)
7. Touchez « **Valider** »

- **Impossible d’ajouter un dossier situé au-dessus ou en dessous d’un dossier déjà ajouté** (pour éviter que les mêmes photos s’affichent deux fois, ou restent affichées une fois décochées). Si vous essayez, l’un des messages suivants s’affiche
  - Le même dossier : « « Pictures » a déjà été ajouté »
  - Un dossier situé dans un dossier ajouté : « « Pictures/Trip » se trouve dans le dossier « Pictures », déjà ajouté. Cochez-le plutôt sous « Pictures » » → ouvrez « Pictures » dans l’arborescence et cochez « Trip »
  - Un dossier qui contient un dossier ajouté : « « Pictures » contient le dossier « Pictures/Trip », déjà ajouté. Retirez d’abord « Pictures/Trip » par un appui long, puis ajoutez celui-ci »
- **Pour retirer un dossier principal**, appuyez longuement sur son nom. À la question « Retirer « ○○ » de la liste ? », touchez « **Retirer** »
- Sous Android 11 et versions ultérieures, **la racine du stockage interne et le dossier « Download » ne peuvent pas servir de dossiers principaux** (une règle d’Android). Ajoutez plutôt un dossier situé dessous
- Cette appli ne peut lire **que les dossiers principaux ajoutés (et les dossiers situés dessous)**. Elle ne lit pas les photos des autres dossiers

### Ajouter un dossier partagé d’un NAS
{: id="ajouter-un-dossier-partagé-dun-nas"}

Les photos d’un **dossier partagé** sur un NAS (ou un ordinateur) de la maison peuvent aussi être ajoutées comme emplacement. Cela fonctionne de la même façon sur toutes les versions d’Android. L’appareil et le NAS doivent être connectés au **même Wi-Fi (réseau local domestique)**.

1. Touchez « **Ajouter un NAS** » dans l’écran de l’arborescence
2. Dans l’écran « **Dossier partagé du NAS** », saisissez 3 éléments (si vous ne connaissez pas le nom du NAS, voir « Rechercher un NAS sur le réseau local » ci-dessous)

   <img src="images/nas.png" width="300" alt="L’écran Dossier partagé du NAS, avec le dossier partagé saisi après smb:// et un nom d’utilisateur saisi. En dessous, Rechercher un NAS sur le réseau local">

   - Le champ après « smb:// » (affichant « ex. : nas/photos ») : le nom du NAS (ou son adresse IP) et le nom du dossier partagé. **`smb://` est affiché devant le champ, inutile donc de le saisir** (il est lu même si vous le saisissez. L’écriture Windows `\\nas\photos` fonctionne aussi). Pour commencer à un dossier situé dans le dossier partagé, continuez, par exemple `nas/photos/2024`
   - « Nom d’utilisateur (vide pour invité) » : le nom d’utilisateur du NAS. Pour un invité (un dossier partagé que tout le monde peut lire), laissez-le vide. S’il existe un domaine Windows, `domaine\utilisateur`
   - « Mot de passe » : le mot de passe de cet utilisateur
   - Claviers japonais : si un « ／ », « ＼ », « ￥ » ou « ・ » pleine chasse se retrouve comme séparateur, il affiche sous le champ « Contient un « ／ », « ＼ », « ￥ » ou « ・ » pleine chasse. S’il s’agit d’un séparateur, utilisez un « / » normal (s’il fait partie du nom d’un dossier, laissez-le) ». L’appli ne le modifie pas (ces caractères peuvent figurer dans les noms de dossiers). S’il s’agit d’un séparateur, remplacez-le par le « / » normal

   **Si vous ne connaissez pas le nom du NAS**, saisissez d’abord le nom d’utilisateur et le mot de passe, puis touchez « **Rechercher un NAS sur le réseau local** ».

   1. Il affiche « Recherche de NAS sur le réseau local… » et cherche les NAS du même Wi-Fi (environ 5 secondes)
   2. Choisissez le NAS dans la liste « **NAS trouvés** » (un NAS qui annonce son nom est affiché par son nom, les autres par leur adresse IP, comme `192.168.1.20`)
   3. Il affiche « Lecture des dossiers partagés… », puis la liste « **Dossiers partagés de « nas »** ». Choisissez le dossier partagé contenant les photos ; il est saisi dans le champ du haut sous la forme `nas/photos`
   4. Passez à « **Se connecter** »

   - S’il affiche « Aucun NAS trouvé. Vérifiez que le NAS est allumé et que cet appareil est connecté au même Wi-Fi. Vous pouvez quand même vous connecter à un NAS introuvable en saisissant son nom ou son adresse », vérifiez l’alimentation du NAS et le Wi-Fi puis touchez de nouveau. Si le NAS n’apparaît toujours pas, saisissez son nom ou son adresse IP à la main
   - S’il affiche « Impossible de lire la liste des dossiers partagés de « nas ». Saisissez le nom d’utilisateur et le mot de passe puis relancez la recherche, ou saisissez le nom du dossier partagé dans le champ après le nom », le champ contient déjà `nas/`. Beaucoup de NAS exigent un nom d’utilisateur et un mot de passe pour lister leurs dossiers partagés : saisissez-les et relancez la recherche, ou tapez le nom du dossier partagé après `nas/` dans le champ
   - S’il affiche « « nas » n’a aucun dossier partagé à choisir. Si vous connaissez le nom du dossier partagé, saisissez-le dans le champ après le nom », cet appareil n’a aucun dossier partagé à montrer (ce n’est peut-être pas un NAS, mais une imprimante ou un ordinateur). Choisissez un autre NAS, ou tapez le nom du dossier partagé après `nas/` dans le champ
3. Touchez « **Se connecter** ». Il affiche « Connexion au NAS… » et lit une fois le NAS pour vérifier (cela peut prendre environ 15 secondes)
4. S’il peut être lu, il apparaît dans l’arborescence sous la forme `\\nas\photos`, **déjà coché**. Ouvrez les dossiers situés dessous et décochez ceux que vous ne voulez pas afficher (comme pour les dossiers de l’appareil)
5. Touchez « **Valider** »

- L’ouverture des dossiers du NAS prend un instant, car ils sont lus sur le NAS (« … » remplace « ＋ » pendant la lecture)
- Si le NAS est injoignable, « (injoignable) » s’affiche après son nom. Allumez le NAS, puis touchez le nom pour le relire
- **Si vous changez le nom d’utilisateur ou le mot de passe**, appuyez longuement sur le nom du NAS et choisissez « **Modifier le nom d’utilisateur et le mot de passe** ». L’emplacement du dossier partagé ne peut pas être modifié ; pour le changer, touchez « **Retirer** », puis ajoutez-le de nouveau
- Impossible d’ajouter un dossier partagé situé au-dessus ou en dessous d’un NAS ajouté (comme `nas/photos/2024` après `nas/photos`). Les messages sont les mêmes que pour les dossiers de l’appareil (par exemple « « `\\nas\photos` » a déjà été ajouté »)
- Un NAS est lisible s’il parle SMB1, SMB 2.0.2 ou 2.1 (NAS domestiques courants, dossiers partagés Windows, Samba). Un NAS réglé pour n’accepter que SMB3 ne peut pas être lu

Messages affichés en cas de problème.

| Affichage | Que faire |
|---|---|
| Impossible de lire l’adresse du dossier partagé. Saisissez-la sous la forme nom de l’appareil/dossier partagé (ex. : nas/photos) | Seul le nom du NAS a été saisi, sans le nom du dossier partagé (comme `nas`). Saisissez aussi le nom du dossier partagé. « **Modifier** » revient avec votre saisie |
| Impossible de se connecter à « `\\nas\photos` ». Vérifiez le nom du dossier partagé, le nom d’utilisateur et le mot de passe, ainsi que l’alimentation du NAS et le Wi-Fi | Une faute de frappe dans le nom, un mauvais mot de passe, le NAS est éteint, ou l’appareil est sur un autre Wi-Fi. Vérifiez qu’un ordinateur peut ouvrir le même nom, puis touchez « Modifier » |

**À propos du mot de passe** : le mot de passe saisi est conservé dans cette appli (à un endroit que les autres applis ne peuvent pas lire). Il n’est toutefois pas chiffré (les anciennes versions d’Android n’ont pas d’emplacement sûr pour les clés). **Nous recommandons de créer sur le NAS un utilisateur qui peut seulement lire le dossier partagé des photos, et de se connecter avec cet utilisateur** (§7).

## 5. Diaporama
{: id="5-diaporama"}

Quand vous ouvrez l’appli (la première fois, quand vous touchez « **Lancer le diaporama** » dans l’écran des paramètres), les photos occupent l’écran et passent à la suivante à chaque durée d’affichage (10 s par défaut ; pour le mouvement au changement, voir « Transition » au §3. Par défaut : Fondu). Quand vient le tour d’une vidéo, elle est lue sur place.

- Le tour de la photo est noir. Les proportions de la photo sont conservées (affichée aussi grande que l’écran le permet). Les photos prises en tenant l’appareil à la verticale s’affichent à la verticale
- L’ordre est celui choisi dans l’écran des paramètres (Aléatoire par défaut ; §3). Après un tour (chaque photo affichée une fois), il recommence depuis le début (en Aléatoire, dans un nouvel ordre)
- **Les photos ajoutées plus tard aux emplacements s’affichent à partir du tour suivant** (les emplacements sont relus après chaque tour)
- L’écran ne s’éteint pas pendant le diaporama. Les barres en haut et en bas de l’écran (l’horloge et le bouton « Retour ») sont masquées. Balayez depuis le bord vers l’intérieur pour les afficher un instant
  - Sous Android 4.3, toucher l’écran affiche les barres. Elles se masquent de nouveau après environ 3 secondes
- **Touchez l’écran pour afficher le menu en bas** (il disparaît après environ 5 secondes, ou si vous touchez de nouveau). Sous Android 4.3, le premier toucher n’affiche que les barres : touchez de nouveau

<img src="images/slideshow-menu.png" width="480" alt="Le menu affiché après avoir touché l’écran pendant le diaporama (appareil posé à l’horizontale)">

| Menu | Résultat |
|---|---|
| « **Paramètres** » | Ouvre l’écran des paramètres. Après avoir modifié les emplacements, l’ordre, la durée d’affichage ou la transition, touchez « Lancer le diaporama » (ou « Retour ») pour revenir au diaporama |
| « **Quitter le diaporama** » | Arrête le diaporama et ferme l’appli |

- Appuyer sur « Retour » ferme aussi l’appli (si les barres sont masquées, balayez d’abord depuis le bord pour les afficher)
- Si vous éteignez puis rallumez l’écran avec le bouton marche/arrêt, **le diaporama reprend là où il en était**. Si vous fermez puis rouvrez l’appli, il recommence depuis le début (en Aléatoire, dans un nouvel ordre). Il recommence aussi depuis le début si vous changez les emplacements ou l’ordre dans l’écran des paramètres. Si vous ne changez que la durée d’affichage, il reprend là où il en était

### Vidéos
{: id="vidéos"}

- Les vidéos **sont lues jusqu’au bout** avant de passer à la suite (la durée d’affichage ne les coupe pas). À la fin d’une vidéo, sa dernière image reste figée jusqu’à la photo suivante
- **Il n’y a pas de son**
  - Sous Android 8.0 et versions ultérieures, la musique d’une autre appli continue. Jusqu’à Android 7.1, la musique s’arrête quand une vidéo démarre
- **Les vidéos illisibles sont ignorées** (comme les vidéos H.265 de smartphones récents sur d’anciens appareils ; §1). Les vidéos qui ne démarrent pas, ou restent bloquées 20 secondes, sont aussi ignorées
- Les proportions sont conservées (aussi grande que l’écran le permet, avec du noir autour)
- S’il n’y a qu’une vidéo dans les emplacements, elle est répétée

### Photos et vidéos du NAS
{: id="photos-et-vidéos-du-nas"}

- Les photos d’un NAS ajouté au §4 s’affichent comme celles des dossiers de l’appareil (même ordre et même durée d’affichage). Comme elles sont lues sur le NAS, leur lecture est plus longue que celle des photos de l’appareil. La photo suivante est lue à l’avance : en général, on n’attend pas
- **Les vidéos du NAS sont lues comme celles de l’appareil** (sans son ; à la fin, l’élément suivant). Elles sont lues au fur et à mesure depuis le NAS, sans être copiées sur l’appareil (aucun stockage de l’appareil n’est utilisé). Sur un Wi-Fi lent, le démarrage peut prendre un instant. Si la lecture n’avance pas pendant 20 secondes, la vidéo est ignorée
- **Si le NAS devient injoignable** (NAS éteint ou en veille, Wi-Fi coupé), **les photos et vidéos de ce NAS sont ignorées et le diaporama continue avec les seules photos des dossiers de l’appareil**. Après chaque tour, l’appli se reconnecte au NAS ; dès qu’il est joignable, ses photos et vidéos s’affichent de nouveau
- Si les photos ne sont que sur un NAS et que le NAS est injoignable, il affiche « Le NAS est injoignable. Veuillez vérifier l’alimentation du NAS et le Wi-Fi. Les photos apparaîtront dès qu’il sera joignable ». L’appli se reconnecte chaque minute : dès que vous allumez le NAS, le diaporama démarre de lui-même

Messages affichés.

| Affichage | Signification |
|---|---|
| Lecture des photos… | Le diaporama vient de démarrer et les emplacements sont en cours de lecture. Sur les anciens appareils avec beaucoup de photos, cela prend un peu de temps |
| Aucune photo ni vidéo à afficher. Touchez l’écran et choisissez à nouveau les emplacements depuis « Paramètres » | Les emplacements ne contiennent ni photos ni vidéos, ou aucune ne peut être lue. L’appli les relit chaque minute : si les photos reviennent (par exemple après avoir réinséré la carte SD), le diaporama démarre de lui-même. Voir §6 |
| Le NAS est injoignable. Veuillez vérifier l’alimentation du NAS et le Wi-Fi. Les photos apparaîtront dès qu’il sera joignable | Les dossiers de l’appareil ne contiennent aucune photo ni vidéo affichable, et les emplacements du NAS ne peuvent pas être lus non plus (NAS injoignable, dossier du NAS renommé ou supprimé, ou mot de passe du NAS modifié). L’appli se reconnecte chaque minute. Voir §6 |
| Impossible d’ouvrir les dossiers, car l’autorisation de lire les photos manque | Sous Android 6.0 à 10, l’autorisation a été retirée dans les « Paramètres » de l’appareil. Voir §6 |
| Arrêté par la minuterie. Les photos reviendront à l’heure de début | C’est la plage d’arrêt de la minuterie, et l’écran est noir. Affiché avec le menu uniquement quand vous touchez l’écran (« Minuterie » ci-dessous) |

### Minuterie (arrêter et démarrer à heures fixes)
{: id="minuterie-arrêter-et-démarrer-à-heures-fixes"}

Vous pouvez arrêter le diaporama la nuit ou pendant votre absence. Touchez « **Minuterie : Désactivée** » dans l’écran des paramètres pour ouvrir l’**écran de la minuterie**.

<img src="images/timer.png" width="300" alt="L’écran de la minuterie avec Utiliser la minuterie coché et les jours de semaine réglés sur deux plages, 6:30–8:00 et 18:00–22:00. Comme c’est un appareil HUAWEI, le bouton d’ouverture des réglages de lancement automatique est affiché">

En haut de l’écran, on lit « Pour chaque jour de la semaine, choisissez les plages horaires d’affichage du diaporama. Touchez une plage pour choisir ses heures de début et de fin (jusqu’à 4 par jour). À l’heure de fin, l’écran devient noir, puis s’éteint après le délai de mise en veille de l’appareil. À l’heure de début, l’écran se rallume et les photos reviennent. Si l’heure de fin est antérieure à l’heure de début, le diaporama continue jusqu’à cette heure le lendemain ».

| Action | Résultat |
|---|---|
| Cocher « **Utiliser la minuterie** » | La minuterie s’applique. Décochée, le diaporama s’affiche à tout moment (décochée par défaut) |
| Cocher un jour de la semaine (Dimanche, Lundi, Mardi, Mercredi, Jeudi, Vendredi, Samedi) | Le diaporama ne démarre à l’heure de début que les jours cochés. Les jours décochés, il reste arrêté toute la journée |
| Les plages à droite du jour (« **7:00–22:00** », ou avec deux plages « **6:30–8:00, 18:00–22:00** ») | Touchez pour ouvrir l’**écran des plages horaires** de ce jour (par exemple « Plages horaires : Lundi ») (ci-dessous). Par défaut, chaque jour démarre à 7:00 et s’arrête à 22:00 |

Dans l’**écran des plages horaires**, choisissez les plages d’affichage du diaporama ce jour-là, et appliquez les mêmes plages à d’autres jours.

<img src="images/timer-day.png" width="300" alt="L’écran des plages horaires. Deux plages, 6:30–8:00 et 18:00–22:00, choisies pour le lundi, et En semaine touché pour cocher du mardi au vendredi">

En haut de l’écran, on lit « Touchez les heures de début et de fin pour les choisir. Avec « Ajouter une plage », vous pouvez en avoir jusqu’à 4 par jour ».

| Action | Résultat |
|---|---|
| « **Début 6:30** », « **Fin 8:00** » | Touchez pour ouvrir le sélecteur d’heure. Réglez l’heure (format 24 heures) et touchez « OK » pour changer l’heure sur cet écran. Le fermer avec « Retour » ou en touchant à l’extérieur laisse l’heure inchangée |
| « **Supprimer** » | Supprime cette plage. Impossible s’il n’y a qu’une plage (pour ne pas afficher le diaporama ce jour-là, décochez le jour dans l’écran de la minuterie) |
| « **Ajouter une plage** » | Ajoute une plage (une heure à partir de l’heure de fin de la plage qui se termine le plus tard). Choisissez ensuite ses heures. **Jusqu’à 4 par jour** ; impossible une fois à 4 |
| Cocher des jours sous « **Mêmes plages pour** » | Les mêmes plages s’appliquent aussi aux jours cochés (leurs plages précédentes sont remplacées. Les jours décochés deviennent des jours utilisés) |
| « **En semaine** », « **Week-end** » | Coche ensemble les jours de semaine (lundi à vendredi) ou le week-end (samedi et dimanche). Toucher quand ils sont tous cochés les décoche ensemble |
| « **Enregistrer** » | Applique les plages à ce jour et aux jours cochés, et revient à l’écran de la minuterie |
| « **Annuler** », « Retour » | Revient à l’écran de la minuterie sans rien changer |

Les plages sont triées par heure de début. Choisir deux fois la même plage les fusionne. Les plages peuvent se chevaucher (le diaporama s’affiche tant que l’une d’elles s’applique).

Tant que l’écran des plages horaires est ouvert, l’appli ne passe pas au diaporama, même à l’heure de début (pour ne pas perdre les plages en cours de choix). Quand vous revenez avec « Enregistrer » ou « Annuler », le diaporama s’affiche si l’on est dans une plage de début. Si vous laissez l’écran ouvert, le diaporama ne démarre pas entre-temps : revenez quand vous avez fini.

Le sélecteur d’heure (Android 9. Sous Android 4.3, on fait défiler les chiffres vers le haut et le bas).

<img src="images/timer-picker.png" width="300" alt="Le sélecteur d’heure">

- **Par exemple, pour l’afficher seulement le matin et le soir** (image ci-dessus) : dans l’écran des plages horaires du lundi, réglez « Début 6:30 » et « Fin 8:00 », touchez « Ajouter une plage » et réglez la plage ajoutée sur « Début 18:00 » et « Fin 22:00 ». Touchez « En semaine » puis « Enregistrer » pour appliquer la même chose du lundi au vendredi. Il reste arrêté de 8:00 à 18:00 et de 22:00 à 6:30 le lendemain matin
- **Si l’heure de fin est antérieure à l’heure de début, la plage passe minuit.** Par exemple, régler le vendredi sur « Début 18:00 » et « Fin 1:00 » affiche le diaporama jusqu’à 1:00 le samedi. Si l’heure de début et l’heure de fin sont identiques, il s’affiche 24 heures à partir de cette heure
- Les plages choisies s’appliquent dès que vous revenez au diaporama
- **À l’heure de fin, le diaporama s’arrête et l’écran devient noir.** Ensuite, l’écran s’éteint une fois écoulé le **délai de mise en veille de l’écran** réglé dans « Paramètres » → « Affichage » de l’appareil (le nom varie selon le modèle). Si ce délai est réglé sur « Jamais », l’écran noir reste allumé. Réglez-le entre 1 et 30 minutes
- Si vous touchez l’écran pendant l’arrêt, le menu et « Arrêté par la minuterie. Les photos reviendront à l’heure de début » s’affichent
- **À l’heure de début (avec deux plages ou plus, à chaque heure de début), l’écran s’allume même s’il était éteint, et le diaporama s’affiche.** Même si vous avez fermé l’appli avec « Quitter le diaporama » ou utilisez une autre appli, l’écran du diaporama apparaît à l’heure de début. Si l’écran est allumé, il reprend là où il en était
- **Il s’affiche par-dessus l’écran de verrouillage.** On voit les photos sans déverrouiller (même avec un code). Si vous touchez l’écran et choisissez « Paramètres » dans le menu, il vous est demandé de déverrouiller
- **À l’allumage de l’appareil (y compris après une coupure de courant), le diaporama s’affiche si l’on est dans une plage de début** (par-dessus l’écran de verrouillage). Si l’on est dans une plage d’arrêt, il ne s’affiche pas ; l’écran s’allume et l’affiche à la prochaine heure de début. Si la minuterie n’est pas utilisée, il ne s’affiche pas à l’allumage (ouvrez-le depuis la liste des applis)
  - Sous Android 7.0 et versions ultérieures, sur les appareils avec un code sur l’écran de verrouillage, il ne s’affiche après l’allumage qu’une fois l’appareil déverrouillé une première fois
  - Sous Android 10 et versions ultérieures, il ne s’affiche pas tant que « Superposition sur d’autres applis » ci-dessous n’est pas autorisé (si c’est autorisé, l’écran s’allume à la prochaine heure de début)
  - **Sur certains modèles comme HUAWEI, la fonction d’économie de batterie de l’appareil empêche les applis de s’ouvrir à l’allumage.** Dans ce cas, le diaporama n’apparaît pas à l’allumage, et **l’écran ne s’allume pas non plus à la prochaine heure de début** (tant que l’appli n’a pas été ouverte une fois). Sur HUAWEI (Android 9), dans « Paramètres » → « Batterie » → « Lancement d’application » de l’appareil, désactivez l’interrupteur de « ReusePhotoFrame » (il passe en « Gérer manuellement »), laissez « Lancement automatique » activé dans la fenêtre qui apparaît et touchez « OK ». Sur d’autres modèles aussi, s’il existe un réglage nommé « Lancement automatique », « Démarrage en arrière-plan » ou similaire, autorisez cette appli
  - Selon le modèle, il peut falloir environ 2 minutes après l’allumage pour que le diaporama apparaisse (environ 1 minute 40 secondes sur un HUAWEI sous Android 9)
- **Pour allumer l’écran à l’heure de début, certaines choses doivent être autorisées dans les paramètres de l’appareil** (Android 10 et versions ultérieures). S’il manque quelque chose, l’écran de la minuterie affiche « Pour allumer l’écran à l’heure de début, veuillez autoriser ce qui suit dans les paramètres de l’appareil (touchez pour ouvrir les paramètres) » avec les boutons ci-dessous. Touchez un bouton, autorisez cette appli dans l’écran qui s’ouvre et revenez à l’écran de la minuterie avec « Retour » ; le message disparaît

  | Bouton | Ce qu’il autorise |
  |---|---|
  | « Superposition sur d’autres applis » | Android 10 et versions ultérieures. Sans cela, l’écran ne s’ouvre pas à l’heure de début (même si l’appli était restée ouverte et que l’écran s’est éteint). Il ne s’ouvre pas non plus à l’allumage de l’appareil |
  | « Alarmes et rappels » | Android 12 et versions ultérieures. Le diaporama démarre sans, mais peut avoir quelques minutes de retard |

- **Sur les appareils HUAWEI, HONOR, Xiaomi, OPPO, realme, OnePlus et vivo, quand la minuterie est utilisée, l’écran de la minuterie affiche « Sur ce modèle, les réglages d’économie de batterie peuvent empêcher le diaporama d’apparaître après un redémarrage et l’écran de s’allumer à l’heure de début. Sur l’écran qui s’ouvre, autorisez le lancement automatique de cette appli (sur HUAWEI, dans « Lancement d’application », désactivez l’interrupteur de cette appli, laissez « Lancement automatique » activé et touchez « OK »). Si c’est déjà autorisé, vous pouvez laisser tel quel » avec le bouton « Ouvrir les réglages de lancement automatique »** (voir « Lancement d’application » de HUAWEI ci-dessus). Le bouton ouvre l’écran des réglages de lancement automatique de l’appareil (« Lancement d’application » sur HUAWEI). Autorisez cette appli et revenez à l’écran de la minuterie avec « Retour ». Si l’écran ne peut pas s’ouvrir sur votre modèle, l’écran « Infos sur l’appli » de cette appli s’ouvre à la place ; cherchez-y un élément comme « Batterie »
  - L’appli ne peut pas savoir si vous l’avez autorisé : **le message reste affiché même après l’autorisation**. Si c’est autorisé, vous pouvez laisser tel quel
  - Sur HUAWEI (Android 9), dans la liste « Lancement d’application » qui s’ouvre, désactivez l’interrupteur de « ReusePhotoFrame » (il passe en « Gérer manuellement »), laissez « Lancement automatique » activé dans la fenêtre qui apparaît et touchez « OK »

- Sous Android 5.0 et versions ultérieures, quand la minuterie est utilisée, une icône de réveil s’affiche dans la barre d’état (la prochaine heure de début)
- La minuterie suit l’horloge de l’appareil. Vérifiez que la date, l’heure et le fuseau horaire de l’appareil sont corrects
- **L’appli n’éteint ni n’allume l’appareil lui-même** (les applis ne le peuvent pas). L’appareil peut rester branché pendant l’arrêt

### Événements du jour (Google Agenda)
{: id="événements-du-jour-google-agenda"}

**Les événements, anniversaires et autres dates à fêter du jour de Google Agenda peuvent être affichés dans un cadre semi-transparent en haut à droite des photos.** Par défaut, ils ne sont pas affichés.

1. Touchez « **Événements : Désactivés** » dans l’écran des paramètres et choisissez « **Afficher les événements du jour** »
2. Sous Android 6.0 et versions ultérieures, l’autorisation de lire l’agenda est demandée. Touchez « Autoriser »
3. « **De quel compte Google afficher les événements ?** » apparaît avec la liste des comptes Google de cet appareil. **Touchez simplement le compte contenant les événements à afficher**
4. Pour afficher les événements d’un compte absent de la liste, touchez « **Ajouter un compte Google (se connecter)** » à la fin de la liste. L’écran « Ajouter un compte » d’Android s’ouvre ; connectez-vous à Google. En revenant à cet écran avec « Retour », la liste s’affiche de nouveau

- S’il n’y a aucun compte Google sur l’appareil, il affiche « Aucun compte Google ne synchronise d’agenda sur cet appareil. Connectez-vous avec un compte Google. Juste après la connexion, attendez un peu que l’agenda se synchronise, puis choisissez à nouveau ». Touchez « Ajouter un compte Google (se connecter) » et connectez-vous
- **Juste après la connexion, il peut falloir quelques minutes pour que les événements arrivent sur l’appareil (synchronisation).** Si le compte n’apparaît pas dans la liste, attendez un peu, puis touchez « Événements : Désactivés » et choisissez à nouveau
- Les événements lus sont ceux arrivés sur l’appareil par **la synchronisation du compte Google de l’appareil**. Cette appli ne va pas les lire sur Internet. Dans « Paramètres » → « Comptes » de l’appareil, vérifiez que la synchronisation de « Agenda » est activée pour ce compte
- **Les événements ajoutés dans Google Agenda peuvent ne pas arriver d’eux-mêmes sur l’appareil.** Sur les anciennes tablettes, la synchronisation automatique peut être désactivée ou arrêtée depuis longtemps (sur les appareils Android 4.3 et 9 testés, les événements ne sont arrivés qu’après une synchronisation manuelle). Ouvrez « Paramètres » → « Comptes » → « Google » → ce compte, et touchez « Synchroniser maintenant ». Si l’appareil sert de cadre photo, **activez la synchronisation automatique** dans « Paramètres » → « Comptes »
- Seuls les agendas du compte choisi qui sont « affichés » dans l’appli Google Agenda sont affichés. Pour masquer un agenda, désactivez son affichage dans l’appli d’agenda

Le cadre en haut à droite affiche des éléments comme ceux-ci.

| Affichage | Signification |
|---|---|
| Toute la journée Anniversaire | Un événement sur toute la journée (anniversaires, dates de naissance, etc. ; les répétitions annuelles sont aussi affichées). En haut de la liste |
| 10:00 Dentiste | Un événement qui commence aujourd’hui à 10:00. Classé par heure de début. **Les événements terminés disparaissent** |
| Jusqu’à 6:00 Garde de nuit | Un événement commencé hier qui se termine aujourd’hui à 6:00 |
| (Sans titre) | Un événement sans titre |
| 2 de plus | S’il y a beaucoup d’événements, 5 au maximum sont affichés et le reste seulement sous forme de nombre |
| Impossible d’afficher les événements, car l’autorisation de lire l’agenda manque | Sous Android 6.0 et versions ultérieures, l’autorisation a été refusée ou retirée dans les « Paramètres » de l’appareil. Voir §6 |

- **Seuls les événements du jour** sont affichés. Quand le jour change (après minuit), ils sont remplacés par ceux du lendemain. L’appli les relit chaque minute : les événements ajoutés à l’agenda s’affichent dès qu’ils arrivent sur l’appareil par synchronisation
- S’il n’y a aucun événement aujourd’hui, le cadre n’est pas affiché
- Ils ne sont pas affichés pendant que la minuterie a arrêté le diaporama (écran noir)
- **Quand le diaporama s’affiche par-dessus l’écran de verrouillage à l’heure de début de la minuterie (« Minuterie » au §5), les événements du jour s’affichent aussi par-dessus l’écran de verrouillage.** Même avec un code, toute personne devant l’appareil peut voir les événements du jour. S’il y a des événements que vous ne voulez pas montrer, masquez cet agenda dans l’appli Google Agenda, ou choisissez de ne pas afficher les événements
- Sur les modèles sans système d’agenda (applis Google) qui ne peuvent pas ouvrir l’écran « Ajouter un compte », il affiche « Cet appareil ne peut pas ouvrir l’écran d’ajout de compte Google »

## 6. Dépannage
{: id="6-dépannage"}

| Ce qui s’est passé | Que faire |
|---|---|
| « Aucune photo ni vidéo trouvée. Veuillez choisir à nouveau les emplacements » s’affiche | Vérifiez que les dossiers cochés contiennent des photos et vidéos dans un format affichable (§1). Cochez les dossiers qui en contiennent |
| « Introuvable » après la mise à jour de l’appareil vers Android 11 | La façon de choisir les dossiers jusqu’à Android 10 ne fonctionne plus à partir de la 11. Touchez « Modifier les emplacements des photos », ajoutez de nouveau les dossiers avec « Ajouter un dossier » et touchez « Valider ». Les dossiers choisis jusqu’à Android 10 disparaissent alors de la liste |
| « Impossible d’ouvrir les dossiers, car l’autorisation de lire les photos manque » s’affiche dans l’écran des paramètres ou le diaporama (Android 6.0 à 10) | L’autorisation « Stockage » de cette appli a été retirée dans les « Paramètres » de l’appareil. Autorisez-la de nouveau comme à la ligne suivante |
| « Impossible d’ouvrir les dossiers, car l’autorisation de lire les photos manque » ou « Sans autorisation de lire les photos, les dossiers de cet appareil ne peuvent pas être lus. Vous pouvez quand même ajouter des dossiers partagés d’un NAS » s’affiche (Android 6.0 à 10) | Touchez de nouveau « Choisir les emplacements des photos » puis « Autoriser ». Si vous aviez choisi « Ne plus demander », autorisez « Stockage » dans « Paramètres » → « Applications » → « ReusePhotoFrame » → « Autorisations » |
| L’arborescence affiche « Stockage de l’appareil introuvable » (Android 4.3 à 10) | Le stockage de l’appareil ne peut pas être lu. Si l’appareil est connecté à un ordinateur en « stockage USB », déconnectez-le. Redémarrez l’appareil |
| La carte SD n’apparaît pas (Android 4.3 à 10) | Sur certains modèles, l’emplacement de la carte SD est introuvable. Elle ne peut pas être choisie pour l’instant ; indiquez le nom du modèle au développeur |
| Toucher un nom de dossier fait seulement disparaître « ＋ » et rien n’apparaît | Ce dossier ne contient plus de dossiers (ou les règles de l’appareil ne permettent pas d’y regarder). S’il contient des photos, cochez simplement ce dossier |
| Après avoir choisi Par date de prise de vue, « Lecture des photos… » reste affiché longtemps | Chaque photo est ouverte pour lire sa date de prise de vue. Avec beaucoup de photos, cela prend du temps sur les anciens appareils. Patientez, ou choisissez l’ordre Aléatoire ou Par nom dans l’écran des paramètres |
| Le comptage est long | Avec beaucoup de photos, il est long sur les anciens appareils. Décocher les dossiers non affichés accélère (les dossiers non cochés ne sont pas lus) |
| « Lancer le diaporama » ne peut pas être touché | Attendez la fin du comptage des photos. Si c’est toujours impossible ensuite, les emplacements ne contiennent ni photos ni vidéos |
| Le diaporama affiche « Aucune photo ni vidéo à afficher. Touchez l’écran et choisissez à nouveau les emplacements depuis « Paramètres » » | Les photos et vidéos ont été supprimées, la carte SD a été retirée, ou aucune ne peut être lue. Touchez l’écran, choisissez « Paramètres » dans le menu et vérifiez le nombre de photos |
| L’écran des paramètres affiche « Comptage impossible, car le NAS est injoignable. Veuillez vérifier l’alimentation du NAS et le Wi-Fi » | Les photos et vidéos ne sont que sur un NAS, et le NAS est injoignable. Vérifiez l’alimentation du NAS et le Wi-Fi, puis rouvrez l’écran des paramètres pour compter (inutile de choisir à nouveau les emplacements) |
| « (injoignable) » s’affiche après le nom du NAS | Le NAS est éteint, l’appareil n’est pas sur le Wi-Fi de la maison, ou le mot de passe du NAS a été changé. Vérifiez l’alimentation et le Wi-Fi et touchez le nom (pour relire). Si vous avez changé le mot de passe, appuyez longuement sur le nom et choisissez « Modifier le nom d’utilisateur et le mot de passe » |
| Le diaporama affiche « Le NAS est injoignable. Veuillez vérifier l’alimentation du NAS et le Wi-Fi. Les photos apparaîtront dès qu’il sera joignable » | Le NAS est éteint ou en veille, ou l’appareil n’est pas sur le Wi-Fi de la maison. Une fois l’alimentation et le Wi-Fi rétablis, il démarre en moins d’une minute. **S’il s’affiche alors que l’alimentation et le Wi-Fi vont bien**, un dossier d’emplacement sur le NAS a été renommé ou supprimé, ou le mot de passe du NAS a été changé. Touchez l’écran, choisissez « Paramètres » et choisissez à nouveau les emplacements dans l’arborescence (pour le mot de passe, appuyez longuement sur le nom du NAS et choisissez « Modifier le nom d’utilisateur et le mot de passe » ; pour un dossier, touchez « Retirer » sur le NAS, puis ajoutez-le de nouveau) |
| Les photos du NAS n’apparaissent plus dans le diaporama (seules celles de l’appareil) | Le NAS est injoignable (comme à la ligne précédente). Dès qu’il est joignable, ses photos s’affichent à partir du tour suivant |
| L’écran devient noir environ 20 secondes sur une vidéo du NAS, puis passe à la suite | La lecture depuis le NAS est trop lente et la vidéo ne démarre pas. Sur d’anciens appareils en Wi-Fi, les grosses vidéos (4K, etc.) peuvent ne pas être lues à temps. Réduisez-les (mp4 H.264 en Full HD ou moins), ou retirez-les des emplacements. Si les vidéos de l’appareil sont lues mais pas celles du NAS, vérifiez aussi que le NAS est joignable (lignes précédentes) |
| Certaines photos ne s’affichent pas | Les photos abîmées et celles dans d’autres formats (§1) sont ignorées. Vérifiez qu’elles s’ouvrent sur un ordinateur |
| L’écran devient noir environ 20 secondes sur une vidéo, puis passe à la suite | Une vidéo ne démarre pas (ou se fige). L’appli attend 20 secondes et l’ignore. Elle réessaie à chaque tour, d’où l’écran noir à chaque fois. Convertissez-la en mp4 H.264 ou retirez-la des emplacements (§1) |
| L’écran ne s’éteint pas la nuit (après l’heure de fin de la minuterie) | Vérifiez si l’écran est noir. S’il l’est, le délai de mise en veille de l’écran de l’appareil est réglé sur « Jamais ». Réglez-le entre 1 et 30 minutes dans « Paramètres » → « Affichage » (« Minuterie » au §5). S’il n’est pas noir, vérifiez dans l’écran de la minuterie que « Utiliser la minuterie » et ce jour sont cochés, et que l’heure de l’appareil est correcte |
| Le diaporama n’apparaît pas à l’allumage de l’appareil, alors qu’on est dans une plage de début | Patientez environ 2 minutes. S’il n’apparaît toujours pas, la fonction d’économie de batterie de l’appareil le bloque (HUAWEI, etc.). Touchez « Ouvrir les réglages de lancement automatique » dans l’écran de la minuterie, ou autorisez le « Lancement automatique » de cette appli dans « Paramètres » → « Batterie » → « Lancement d’application » ou similaire (« Minuterie » au §5). En attendant, ouvrez l’appli une fois après l’allumage : l’écran s’allumera à partir de la prochaine heure de début |
| Le diaporama n’apparaît pas le matin (à l’heure de début) | Sous Android 10 et versions ultérieures, vérifiez si l’écran de la minuterie affiche « Pour allumer l’écran à l’heure de début… » et, si oui, touchez le bouton pour l’autoriser. Vérifiez aussi dans l’écran de la minuterie que « Utiliser la minuterie » et ce jour sont cochés, et que l’heure de l’appareil est correcte |
| Après avoir choisi « Afficher les événements du jour », la liste des comptes ou les événements n’apparaissent pas | Dans « Paramètres » → « Comptes » → « Google », vérifiez que la synchronisation de « Agenda » est activée pour ce compte. Juste après la connexion, attendez quelques minutes et choisissez à nouveau. Si les événements du jour n’apparaissent pas non plus dans l’appli d’agenda, la synchronisation de l’appareil est arrêtée : ouvrez ce compte et touchez « Synchroniser maintenant » (« Événements du jour » au §5). Si les événements apparaissent dans l’appli d’agenda mais pas ici, vérifiez que l’agenda est « affiché » dans l’appli d’agenda |
| « Impossible d’afficher les événements, car l’autorisation de lire l’agenda manque » s’affiche (Android 6.0 et versions ultérieures) | Touchez de nouveau « Événements : Désactivés », choisissez « Afficher les événements du jour » et touchez « Autoriser ». Si vous aviez choisi « Ne plus demander », autorisez « Agenda » dans « Paramètres » → « Applications » → « ReusePhotoFrame » → « Autorisations » |
| Les événements n’apparaissent pas sur un ancien appareil (Android 4.x) | La synchronisation de l’agenda du compte Google a fonctionné même sur un appareil Android 4.3 (2026-12-08). Mais si la synchronisation automatique est désactivée, les événements n’arrivent pas. Activez-la dans « Paramètres » → « Comptes », ou touchez « Actualiser » dans le menu de l’appli d’agenda. Vérifiez que les événements du jour sont visibles dans l’appli d’agenda |
| Le mode d’emploi ou la politique de confidentialité de « À propos de cette appli » ne s’ouvre pas et affiche par exemple « Votre connexion n’est pas privée » (appareils antérieurs à Android 7.1) | Les anciens appareils ne peuvent pas vérifier le certificat du site qui héberge les pages (GitHub Pages) (vérifié avec Chrome sur un appareil Android 4.3 le 2026-12-09. Ce n’est pas un problème de l’appli ; voir l’avertissement affiché avant l’ouverture). Ouvrez les mêmes pages ([Mode d’emploi](https://publicappssuu.github.io/ReusePhotoFrame-Docs/fr/manual/), [Politique de confidentialité](https://publicappssuu.github.io/ReusePhotoFrame-Docs/fr/privacy-policy/)) dans le navigateur d’un smartphone ou d’un ordinateur |
| Certaines vidéos ne s’affichent pas | Les vidéos que l’appareil ne peut pas lire sont ignorées (§1, §5). Les anciens appareils peuvent ne pas lire les vidéos de smartphones récents (H.265, etc.). Convertissez-les en mp4 H.264 sur un ordinateur, par exemple |

## 7. Photos et informations personnelles
{: id="7-photos-et-informations-personnelles"}

Pour plus de détails, voir la [Politique de confidentialité](https://publicappssuu.github.io/ReusePhotoFrame-Docs/fr/privacy-policy/) (elle s’ouvre aussi depuis « À propos de cette appli » dans l’écran des paramètres).

- Cette appli **lit seulement** les photos et vidéos. Elle ne les modifie ni ne les supprime jamais
- Les photos et vidéos ne sont pas envoyées hors de l’appareil (sur Internet)
- Les réglages comme les emplacements choisis ne sont pas inclus dans les sauvegardes Android (cloud ou transfert vers un nouvel appareil). Choisissez-les à nouveau sur un nouvel appareil
- Le nom d’utilisateur et le mot de passe du NAS sont conservés dans cette appli (non chiffrés ; §4). Si vous vous connectez avec **un utilisateur du NAS qui peut seulement lire les photos**, les photos du NAS ne peuvent être ni supprimées ni modifiées, même si les identifiants fuient depuis l’appareil
- L’appli ne dialogue avec le NAS qu’à l’intérieur du réseau local domestique. Rien n’est envoyé sur Internet
- Les événements du jour sont **seulement lus** dans l’agenda de l’appareil (aucun événement n’est jamais ajouté ni supprimé). Les événements et les noms de compte ne sont pas envoyés hors de l’appareil. La connexion à Google se fait dans les écrans d’Android, et cette appli ne voit jamais le mot de passe
- Les vidéos du NAS sont lues via un relais interne à l’appli. Ce relais **n’est joignable que depuis l’intérieur de cet appareil**, si bien que les autres applis ne peuvent pas lire le contenu du NAS
