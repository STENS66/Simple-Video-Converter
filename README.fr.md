<div align="center">

[🇬🇧 English](README.md) • [🇫🇷 Français](README.fr.md)

# Simple Video Converter (v2.0)

**Copyright © Gaëtan Sencie 2025-2026**
**Tous droits réservés**

**Convertisseur vidéo gratuit, hors ligne et multiplateforme propulsé par FFmpeg pour Windows et Linux**

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9P990VQJTRTK)
[![Snap Store](https://img.shields.io/badge/Snap%20Store-Linux%20%2F%20Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://snapcraft.io/simple-video-converter)
[![GitHub Releases](https://img.shields.io/badge/GitHub-Releases-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/STENS66/Simple-Video-Converter/releases)

![Gratuit](https://img.shields.io/badge/Prix-Gratuit-2ea44f?style=flat-square)
![100% Offline](https://img.shields.io/badge/Traitement-100%25%20Offline%20et%20Local-2ea44f?style=flat-square)
![Sans compte](https://img.shields.io/badge/Compte-Aucun-2ea44f?style=flat-square)
![Aucune télémétrie](https://img.shields.io/badge/T%C3%A9l%C3%A9m%C3%A9trie-Aucune-2ea44f?style=flat-square)
![Langues interface](https://img.shields.io/badge/Langues%20interface-7-blue?style=flat-square)
![FFmpeg](https://img.shields.io/badge/Moteur-FFmpeg%20%26%20FFprobe-blue?style=flat-square)
![Accélération matérielle](https://img.shields.io/badge/Mat%C3%A9riel-NVIDIA%20%7C%20AMD%20%7C%20Intel-informational?style=flat-square)
![Security by design](https://img.shields.io/badge/S%C3%A9curit%C3%A9-Security%20by%20design-informational?style=flat-square)

</div>

---

## Description

**Simple Video Converter** est une application de bureau **gratuite**, **performante**, **sécurisée** et multiplateforme conçue pour simplifier le processus de conversion de fichiers vidéo. Utilisant la puissance de FFmpeg et FFprobe en arrière-plan, elle offre une solution efficace pour convertir vos vidéos entre différents formats, avec des options de qualité et de performance adaptées à vos besoins.

L'application offre l'avantage d'une compatibilité complète sur **Linux (Ubuntu)** et **Microsoft Windows**, offrant une grande flexibilité d'utilisation. Elle intègre plusieurs options avancées, notamment une **détection matérielle** et le **support natif du codec AV1 (pour les configurations compatibles)**, optimisant ainsi les performances selon votre configuration.

Elle fonctionne **100 % hors ligne et en local** sur l'ordinateur de l'utilisateur, sans compte requis ni télémétrie, offrant ainsi une **confidentialité renforcée**. Validée et publiée sur le **Microsoft Store** et le **Snap Store**, elle offre une architecture robuste, une interface moderne et des fonctionnalités avancées comme le **traitement par lots**.

## Prévisualisation

<div align="center">
  <img src="https://github.com/STENS66/Simple-Video-Converter/blob/main/images/window.png?raw=true" alt="Capture d'écran de Simple Video Converter (mode Clair)" width="800">
  <br><br>
  <img src="https://github.com/STENS66/Simple-Video-Converter/blob/main/images/darkmode.png?raw=true" alt="Capture d'écran de Simple Video Converter (mode Sombre)" width="800">
  <br><br>
  <img src="https://github.com/STENS66/Simple-Video-Converter/blob/main/images/neonmode.png?raw=true" alt="Capture d'écran de Simple Video Converter (mode Néon)" width="800">
</div>

## Compatibilité

Application de bureau conçue pour :

- **Windows :** 10 et 11 (64 bits).
- **Linux :** Disponible via paquet **Snap** sur Ubuntu et distributions compatibles.

## Fonctionnalités

L'application **Simple Video Converter** propose une interface utilisateur claire et des fonctionnalités robustes pour une expérience de conversion vidéo complète.

**Choix des langues de l'interface :**
- Choisissez entre le **Français**, l'**Anglais**, l'**Allemand**, l'**Espagnol**, le **Portugais (Brésil)**, l'**Italien** et le **Japonais** via l'onglet « Langues » dans la barre de menu.

**Ajout de fichiers flexible :**
- Glissez-déposez facilement vos fichiers vidéo directement dans la zone dédiée.
- Sélectionnez manuellement un ou plusieurs fichiers via une boîte de dialogue conviviale.

**Gestion de la liste de conversion :**
- Visualisez tous les fichiers ajoutés dans un tableau détaillé affichant le nom, la durée, la taille et le statut.
- **Ergonomie avancée :** Support complet des combinaisons `Ctrl + Clic` et `Maj + Clic` pour la sélection multiple.
- **Repositionnement éclair :** Déplacez un groupe de fichiers sélectionnés tout en haut ou tout en bas de la liste en un seul clic.
- **Glisser-déposer visuel :** Réorganisez l'ordre de passage des fichiers de manière fluide directement à la souris.
- **Bilan de stockage en temps réel :** Une colonne dédiée « Sortie / Gain » affiche l'espace disque gagné ou perdu en Mégaoctets (Mo) et en Pourcentages (%) dès la fin du traitement.
- **Contrôle multi-flux et par lot :** Faites un `clic droit` pour gérer les différentes pistes audio et sous-titres, ou activez/désactivez rapidement des langues et codecs spécifiques pour toute la file d'attente.
- Réorganisez l'ordre des fichiers dans la liste pour un traitement séquentiel précis.
- Supprimez les fichiers indésirables de la liste avant la conversion.
- **Détails techniques intégrés, estimation intelligente du bitrate et rapports HTML :** Visualisez instantanément les tags cruciaux (ex. `[1920x1080, 5000 kbps]`) dans la fenêtre de sélection, ou ouvrez un rapport d'informations HTML riche et défilant pour les gros fichiers MKV. Intègre un moteur de détection de bitrate en 4 étapes qui calcule et signale automatiquement les estimations mathématiques (ex. `~3480 kbps (estimé)`) lorsque les métadonnées natives sont absentes.

**Options de sortie personnalisables :**
- **Répertoire de sortie et accès rapide :** Choisissez facilement le dossier où vos vidéos converties seront sauvegardées, et ouvrez-le à tout moment dans votre explorateur de fichiers système en un seul clic grâce au bouton d'accès rapide dédié.
- **Formats de sortie :** Convertissez vos vidéos vers les formats populaires tels que MKV, MP4, AVI et WebM.
- **Mode intelligent « Conserver le format d'origine » :** Traitez des files d'attente hétérogènes (ex. un mix de `.mp4`, `.mkv`, `.webm` et `.avi`) en une seule passe tout en conservant dynamiquement l'extension native de chaque fichier source. Inclut une validation des codecs à la volée fichier par fichier, un repli automatique des sous-titres (`mov_text` / `webvtt`) et une pré-validation *Fail-Fast* en mode 2-passes pour éviter tout gaspillage CPU.

**Contrôle avancé de la vidéo et matériel :**
- **Ciblage de la taille (Target Size) avec encodage 2-passes :** Définissez le poids final exact souhaité pour votre vidéo (limite ajustable de 1 à 50 000 Mo).
  - **Avantages :** Idéal pour respecter les limites strictes de taille lors du partage sur des plateformes comme Discord, les réseaux sociaux, ou par e-mail, tout en visant la meilleure qualité visuelle possible pour ce poids.
  - **Précision et technologie :** Le système utilise le mode d'encodage en double passe (2-pass) de FFmpeg. Vous pouvez vous attendre à une précision de 92 % à 98 % par rapport à la cible demandée (ex. pour une demande de 100 Mo, le fichier final pèsera généralement entre 92 et 98 Mo). Cette marge vise à rester sous le plafond fixé en tenant compte des contraintes dynamiques des scènes, du conteneur et de l'audio (sur un clip très court, ou selon le poids de l'audio et du conteneur, la taille finale peut toutefois dépasser légèrement la cible).
- **Mode « Copie » universel (Passthrough) avec verrouillage UI intelligent :** Permet de réincorporer ou d'extraire instantanément des pistes audio et des sous-titres sans ré-encoder la piste vidéo. Désactive et grise automatiquement les options de redimensionnement lorsqu'il est actif (évitant tout conflit de filtres) et restaure vos paramètres de résolution précédents dès le retour à un encodeur.
- **Détection matérielle avancée :** L'application identifie automatiquement le matériel disponible (GPU NVIDIA, AMD, Intel) et adapte les options d'encodage en conséquence.
- **Codecs vidéo :** Support étendu incluant H.264, HEVC, VP9, Xvid et **AV1** (pour les matériels compatibles).
- **Gestion dynamique des codecs :** Détection intelligente des codecs disponibles selon la version de FFmpeg (embarquée ou GPL), appuyée par des règles de compatibilité alignées sur les standards ISO/FFmpeg actuels (support natif de l'Opus dans le MP4, et du VP9/Vorbis dans le MKV).
- **Qualité vidéo :** Ajustez la qualité avec le facteur de qualité constant (CRF) ou définissez un bitrate spécifique.
- **Presets d'encodage :** Appliquez des presets (ultrafast, medium, veryslow, etc.) pour équilibrer vitesse et taille.
- **Résolution :** Redimensionnez vos vidéos (1080p, 720p, etc.) ou définissez une résolution personnalisée.
- **Protection intelligente du ratio d'aspect :** Calcule dynamiquement les dimensions correctes lors du redimensionnement pour éviter toute déformation. Utilise un moteur de troncature Modulo 2 pour obtenir des résolutions paires et limiter les risques de plantage des encodeurs matériels.

**Options audio :**
- **Codecs audio :** Sélectionnez le codec désiré (AAC, MP3, Opus, Vorbis) ou copiez le flux original.
- **Bitrate audio :** Définissez un bitrate spécifique pour contrôler la qualité du son.

**Gestion des conflits de fichiers :**
- Choisissez l'action automatique : demander, écraser, ignorer ou renommer le nouveau fichier.
- **Protection anti-écrasement stricte :** Neutralise automatiquement la règle d'écrasement global (« Écraser ») et force l'ajout du suffixe `_converted` si le chemin de destination entre en collision exacte avec le fichier source (comparaison absolue insensible à la casse), afin d'éviter tout écrasement accidentel des fichiers originaux (hors panne matérielle, erreur système ou coupure de courant).

**Automatisation et commodité :**
- **Gestion automatisée de l'alimentation :** Programmez votre PC pour se mettre en Veille, Hibernation ou s'Éteindre à la fin d'une longue file d'attente. Inclut un compte à rebours de **sécurité de 60 secondes** annulable et une réinitialisation intelligente à chaque session pour éviter les accidents.
- **Persistance des réglages :** Vos préférences (sliders, positions, thèmes) sont sauvegardées et restaurées entre les sessions.
- Option de supprimer les fichiers originaux après succès.
- Option d'ouvrir le dossier de sortie à la fin.

**Suivi en temps réel :**
- Barre de progression et statuts en temps réel.
- **ETA global intelligent :** Calcul du temps restant basé sur le poids des fichiers (octets traités) plutôt que sur le simple nombre de fichiers, offrant généralement une estimation plus stable.
- **Rapport de fin de session :** Résumé complet affiché dans le journal des événements (bitrate moyen, vitesse globale, temps total passé et total d'espace disque récupéré).
- **Gestion des logs améliorée :** Journal des événements intégré pour un meilleur suivi des opérations et du débogage.

### Expérience utilisateur améliorée

- **Réglages intelligents :** Pour éviter les erreurs, l'application propose des réglages pré-configurés et des plages de valeurs adaptées à chaque codec.
- **Thèmes visuels :** Personnalisez votre expérience avec 4 thèmes : **Clair** (défaut), **Sombre**, **Neon** et **Cyberpunk**.
- **Guidage intuitif :** Info-bulles (tooltips) explicatives sur chaque option.
- **Restauration intelligente et centrage des boîtes de dialogue :** Restaure automatiquement l'état exact de la fenêtre principale (fenêtré ou maximisé) avant d'afficher le bilan de fin si l'application était réduite dans la barre des tâches, tout en respectant le silence complet des actions automatisées (comme l'extinction du PC).
- **Rapports d'erreurs épurés :** Boîtes de dialogue d'erreur claires et traduites qui séparent l'explication utilisateur des exceptions brutes du système (rangées proprement dans un volet déroulant « Détails ») et éliminent les problèmes d'entités de caractères HTML sur les chemins complexes.

## Licences et codecs FFmpeg

La gestion des licences et des binaires FFmpeg embarqués diffère selon le système d'exploitation :

- **Windows :** pour faciliter la distribution sur le Microsoft Store, la version Windows embarque un build **LGPL** de FFmpeg qui n'inclut pas par défaut certains codecs sous licence **GPL** (comme H.264 ou HEVC). L'application détecte les codecs manquants et permet de configurer manuellement un build GPL externe.
- **Linux (Snap) :** le paquet Snap est autonome et embarque directement des binaires précompilés de FFmpeg sous licence **GPL v3** (versions 8.1 et 7.1), prenant en charge ces codecs sans configuration supplémentaire.

### Sur Windows

1. Téléchargez une version de FFmpeg incluant les codecs GPL (ex. « ffmpeg-7.1.1-essentials_build » ou « full_build »). Nous recommandons [gyan.dev](https://www.gyan.dev/ffmpeg/builds/).
2. Décompressez l'archive.
3. Dans l'application, allez dans `Configuration > Configurer les chemins FFmpeg/FFprobe...`.
4. Indiquez l'emplacement de vos fichiers `ffmpeg.exe` et `ffprobe.exe`.
5. Redémarrez l'application.

### Sur Linux (Ubuntu/Snap)

**Expérience clé en main (Plug & Play) :** La version Linux (Snap) est un paquet « tout-en-un » **en confinement strict**. Contrairement à la version Windows, la configuration est entièrement automatique : le menu « Configuration » permettant de choisir les chemins FFmpeg est désactivé car l'application gère elle-même le moteur de conversion en interne.

**Moteur adaptatif intelligent :** La version Linux (Snap) est équipée d'un système de détection adaptative. Elle embarque deux moteurs de conversion distincts :

- **Moteur 8.1 (Haute Performance) :** Utilisé pour les matériels récents et les derniers pilotes.
- **Moteur 7.1 (Compatibilité Maximale) :** Utilisé comme solution de repli automatique pour favoriser la compatibilité de l'accélération matérielle NVIDIA, même sur des configurations plus anciennes.

L'application analyse votre système au démarrage et sélectionne le moteur le plus performant sans aucune intervention de votre part.

**Conformité Open Source (FFmpeg) :** Cette application inclut des binaires pré-compilés de FFmpeg (Versions 8.1 et 7.1).

- **Licence :** Ces binaires sont distribués sous la licence GNU General Public License (GPL) version 3.
- **Code source :** Le code source et les scripts de compilation sont disponibles sur le dépôt BtbN/FFmpeg-Builds ou sur le site officiel ffmpeg.org. Simple Video Converter agit comme une interface graphique propriétaire pour ces outils.

⚠️ **Note concernant les disques externes (USB/SD) :** L'application s'exécutant dans un environnement sécurisé (« Confinement strict »), elle ne peut pas accéder à vos disques externes par défaut. Si vos vidéos sont stockées sur une clé USB ou un second disque dur, vous devez autoriser l'accès en exécutant cette commande une seule fois dans votre terminal :

```bash
sudo snap connect simple-video-converter:removable-media
```

⚠️ **Note concernant la gestion de l'alimentation :** En raison du confinement strict, pour autoriser l'application à éteindre automatiquement votre PC Linux à la fin d'une conversion, vous devez accorder la permission en exécutant cette commande une seule fois dans votre terminal :

```bash
sudo snap connect simple-video-converter:shutdown
```

## Public cible

Ce programme est destiné à un large public, des utilisateurs occasionnels aux créateurs de contenu sur **Windows et Linux**. Il est idéal pour ceux qui recherchent une solution rapide pour adapter leurs fichiers vidéo sans paramètres complexes. La prise en charge de l'accélération matérielle et du codec **AV1** le rend particulièrement performant sur les systèmes modernes.

## 🔒 Sécurité et confidentialité

Simple Video Converter repose sur une approche orientée confidentialité (**Security by design**) visant à limiter l'exposition de vos fichiers lors des conversions :

- **Architecture 100 % hors ligne et locale, sans télémétrie :** Le traitement vidéo est conçu pour s'exécuter localement, sans compte requis, sans télémétrie et sans dépendance à un service cloud. L'application ne nécessite pas de connexion internet pour ses fonctionnalités de conversion. Consultez la [politique de confidentialité](https://github.com/STENS66/Simple-Video-Converter/blob/main/Privacy-Policy-Simple-Video-Converter.md).
- **Traitement local des données :** Vos vidéos restent sur votre stockage local et ne sont pas envoyées vers des serveurs distants.
- **Indépendance logicielle :** L'application fonctionne de façon autonome avec FFmpeg et FFprobe en local, sans recourir à des services tiers en ligne.

## Téléchargement

- [Microsoft Store (Windows 10/11)](https://apps.microsoft.com/detail/9P990VQJTRTK)
- [![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/simple-video-converter)
- Ou via le terminal :

```bash
sudo snap install simple-video-converter
```

- [Releases GitHub](https://github.com/STENS66/Simple-Video-Converter/releases)

## Licence et politique de confidentialité

- **Prix et licence :** Simple Video Converter est **gratuit** et distribué en tant que logiciel propriétaire (*Tous droits réservés* ; voir la section [Licences et codecs FFmpeg](#licences-et-codecs-ffmpeg) concernant les binaires tiers). Toute redistribution ou modification nécessite l'autorisation de l'auteur.
- **Politique de confidentialité :** [Privacy-Policy-Simple-Video-Converter.md](https://github.com/STENS66/Simple-Video-Converter/blob/main/Privacy-Policy-Simple-Video-Converter.md)

## Contact

- Signalement de bugs et retours : ouvrez un ticket sur [GitHub Issues](https://github.com/STENS66/Simple-Video-Converter/issues) ou contactez-moi par e-mail.
- Email : app.sencie@gmail.com
- LinkedIn : [Gaëtan Sencie](https://www.linkedin.com/in/ga%C3%ABtan-sencie-applications-python)
- GitHub : [STENS66](https://github.com/STENS66)

## À propos du développeur

**STENS66 | Simple, Private & Offline Software**

Développé par **Gaëtan Sencie**, développeur indépendant et autodidacte basé en Belgique.

STENS66 conçoit des applications de bureau pratiques et respectueuses de la confidentialité pour Windows et Linux. La philosophie de développement met l'accent sur la simplicité, le traitement local et l'indépendance de l'utilisateur, sans complexité superflue ni service cloud obligatoire.

Distribué officiellement sur le **Microsoft Store**, **GitHub** et le **Snap Store**. Découvrez d'autres projets sur [GitHub](https://github.com/STENS66).

Merci d'utiliser **Simple Video Converter**.
