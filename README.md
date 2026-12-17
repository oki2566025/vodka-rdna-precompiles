vodka-rdna-precompiles

![Discord](https://img.shields.io/badge/Discord-rejoindre-5865F2?logo=discord&logoColor=white) (https://discord.gg/UbvZsSkxz)

Français

VODKA adapté pour fonctionner sur les cartes graphiques AMD Radeon.

VODKA est une version optimisée de LARP créée par skuza, une couche de compatibilité Xbox Series. La version originale prend uniquement en charge NVIDIA : sur AMD, elle plante pendant la compilation des shaders.

Cette version corrige ce problème. Elle permet d'exécuter la version Xbox Series du jeu sur un ordinateur Windows à partir de votre propre copie du jeu.

Ce dépôt ne contient aucun fichier du jeu, code du jeu, élément graphique, sauvegarde, cache ou binaire propriétaire du kit de développement. Vous devez posséder votre propre copie du jeu. Ce projet est indépendant du développeur et de l'éditeur du jeu, ainsi que de l'auteur de VODKA.

État du projet

Version préliminaire, testée sur une seule carte graphique.

Sur une RX 7900 XTX (architecture RDNA 3), le jeu démarre, compile tous ses shaders, charge le monde et affiche correctement les graphismes. Il a fonctionné pendant sept minutes sans erreur.

- Aucun test n'a été effectué sur d'autres cartes. Les cartes RX 6000 et RX 9000 peuvent nécessiter des adaptations supplémentaires.
- Lors du tout premier démarrage, pendant la création des pipelines à l'apparition du monde, le pilote a une fois réinitialisé la carte graphique (0x887A0006). Les démarrages suivants se sont déroulés normalement. Si cela vous arrive, relancez le jeu.
- La version publiée comprend le lanceur VODKA (vodka-launcher.exe), configuré pour récupérer les mises à jour uniquement depuis les versions de ce dépôt, ainsi que play.ps1 pour le démarrage en ligne de commande. Voir la section Démarrage rapide.
- Basé sur VODKA v0.6.1.

Démarrage rapide

Extension expérimentale : Vodka RDNA – XeFG ×4 / ×6
Présentation

Il s'agit d'un utilitaire indépendant conçu pour modifier une installation existante de Vodka RDNA afin d'y ajouter un profil OptiScaler avec MFG Unlocker et XeFG.

Il automatise l'installation des fichiers nécessaires, configure les paramètres du jeu et d'OptiScaler, sauvegarde les fichiers originaux et permet de restaurer l'installation initiale.

## Installation

### 1. Vodka RDNA – Sources et intégration

Le code source de Vodka RDNA est disponible sur le dépôt officiel :

https://github.com/VGLALALA/vodka-rdna/

**Important :** ce dépôt contient les sources du projet et non un programme Windows compilé prêt à installer. Il n'est pas nécessaire de télécharger ou d'installer ce dépôt séparément pour utiliser cette extension.

La version compilée de Vodka RDNA est directement intégrée à la distribution de ce projet. L'utilisateur n'a donc aucune manipulation supplémentaire à effectuer pour récupérer Vodka RDNA.

### 2. Configurer Vodka RDNA

Lancez Vodka RDNA et configurez votre jeu.

Vérifiez que les composants AMD FidelityFX sont installés.

Fermez ensuite complètement Vodka RDNA.

### 3. Télécharger l'outil XeFG

Rendez-vous sur la page des versions :

https://github.com/franforloic93-code/Vodka-RDNA-XeFG-x4x6/releases/tag/v1.1.0

Téléchargez l'archive :

`Vodka-RDNA-XeFG-x4-FR-EN.zip`

Extrayez-la dans un dossier indépendant, en dehors du dossier du jeu et de celui de Vodka RDNA.

### 4. Installer le profil

Lancez :

`Vodka-RDNA-x4.exe`

L'utilitaire recherche automatiquement l'installation existante de Vodka RDNA.

Vérifiez que le bon dossier est sélectionné, puis cliquez sur **Installer ×4**.

L'utilitaire installe et configure automatiquement les fichiers nécessaires au profil XeFG.

### 5. Utilisation

Conservez le Frame Generation AMD FSR en ×2 dans Vodka RDNA.

OptiScaler transmet ensuite la demande de génération d'images à XeFG.

Après avoir lancé une partie, revenez dans l'utilitaire et cliquez sur **Vérifier** pour consulter les journaux et contrôler si XeFG ×4 a bien été activé.

### Restauration

L'installation effectue des sauvegardes des fichiers concernés.

Pour revenir à la configuration précédente :

1. Fermez le jeu et Vodka RDNA.
2. Ouvrez l'utilitaire.
3. Cliquez sur **Restaurer**.

Les fichiers originaux sont restaurés lorsque leur état correspond aux contrôles de sauvegarde.

Informations importantes
Windows 10/11 x64.
DirectX 12.
GPU AMD Radeon.
OptiScaler 10.0.0-pre1.
MFG Unlocker 1.7.3.
Profil expérimental non signé.
Utilisation réservée au solo hors ligne.

En cas de plantage du jeu ou de réinitialisation du pilote graphique, désactivez la génération d'images dans Vodka RDNA.

Important : ce projet ne distribue pas un nouveau launcher. Il complète une installation existante de Vodka RDNA à l'aide d'un utilitaire indépendant d'installation et de configuration.

Téléchargements et projet
Vodka RDNA : https://github.com/VGLALALA/vodka-rdna/
Vodka RDNA XeFG ×4 / ×6 : https://github.com/franforloic93-code/Vodka-RDNA-XeFG-x4x6/releases/tag/v1.1.0

Cette extension est indépendante du lanceur principal et conserve le fonctionnement normal de Vodka RDNA en dehors du profil expérimental installé.

https://github.com/franforloic93-code/Vodka-RDNA-XeFG-x4x6/releases/tag/v1.1.0

releases) et extraire son contenu dans un dossier dédié, situé en dehors du dossier du jeu.Pour vérifier le téléchargement, comparer le résultat de la commande suivante avec le fichier SHA256SUMS.txt de la même version :
   powershell
Get-FileHash -Algorithm SHA256 .\vodka-rdna-win64.zip

 Mettre à jour le pilote AMD avec Adrenalin si celui-ci est ancien.
Lancer vodka-launcher.exe, indiquer le dossier du jeu, laisser télécharger les composants nécessaires, puis cliquer sur Play.Utiliser FSR et non les options DLSS.
   Pour démarrer depuis la ligne de commande, ouvrir PowerShell dans le dossier extrait, puis exécuter :
   powershell
powershell -ExecutionPolicy Bypass -File .\play.ps1 -Game 'D:\Games\VotreDossierDeJeu'

   Le dossier du jeu est celui qui contient MicrosoftGame.config et le fichier exécutable indiqué dans cette configuration.
   Le chemin est mémorisé : les démarrages suivants nécessitent uniquement :
   powershell
.\play.ps1

4. Premier démarrage
   - Le programme télécharge les shaders de remplacement de VODKA depuis la version officielle VODKA v0.6.1 (https://github.com/skuza-oss/vodka/releases/tag/v0.6.1), ainsi que le moteur Direct3D 12 de Microsoft et AMD FidelityFX depuis leurs éditeurs respectifs.
   - Le script get-runtimes.ps1 vérifie chaque fichier à partir d'une empreinte SHA-256 prédéfinie. Le lanceur effectue les mêmes vérifications dans sa page des composants.
   - Ce dépôt et ses versions publiées ne contiennent aucun shader.
   - play.ps1 et le lanceur conservent les shaders dans le dossier shader-replace, à côté de vodka.exe.
   - La fenêtre du jeu s'ouvre ensuite et compile les shaders et les pipelines sur l'écran de démarrage.
   - Cette opération a pris environ 10 minutes sur un Ryzen 7 9800X3D. Prévoir jusqu'à 25 minutes.
   - Appuyer sur A ou Entrée sur l'écran de démarrage. Le jeu continue lorsque la compilation est terminée.
   - Si le jeu se ferme pendant cette première opération, relancer play.ps1. Les éléments déjà compilés sont conservés. Les démarrages suivants prennent moins d'une minute.

Options de démarrage

Option | Description
-Console series-s | Profil Series S : utilise moins de mémoire graphique, adapté aux cartes de 8 Go. Profil par défaut : series-x.
-Resolution 2560x1440 | Définition de sortie. Par défaut : définition native du jeu, soit 4K sur Series X.
-FrameRate 60 | Limite de fréquence d'images. Valeur par défaut : 60.

La mise à l'échelle, la génération d'images et les autres paramètres sont accessibles dans le menu du jeu avec F10 et dans settings.ini.

Sur AMD, utiliser FSR. Les options DLSS nécessitent une carte NVIDIA.

Le lanceur et play.ps1 partagent les mêmes emplacements pour les sauvegardes et les paramètres :

text

%APPDATA%\app.vglalala.vodka-rdna\data


Ou un dossier data à côté du fichier exécutable du jeu, s'il existe.

Les caches sont stockés ici :

text

%APPDATA%\app.vglalala.vodka-rdna\cache


En cas de problème, ouvrir un ticket (https://github.com/VGLALALA/vodka-rdna/issues) en indiquant le modèle de la carte graphique, la version du pilote et le fichier crashes.log présent dans le dossier du jeu, sous le répertoire data.

Communauté

- Discord : https://discord.gg/UbvZsSkxz
- Groupe QQ : 1137057759

Performances sur AMD

Configuration de test :

- Carte graphique : RX 7900 XTX.
- Processeur : Ryzen 7 9800X3D.
- Mémoire vive : 32 Go.
- Profil : Series X.
- Définition de sortie : 1920 × 1080.
- Mise à l'échelle : aucune.
- Ray tracing : activé.
- Limite : 60 images par seconde.
- Génération d'images : désactivée.
- Caches préchauffés.

Chaque série dure 120 secondes dans la scène d'ouverture, avec rotation de la caméra, après une période de stabilisation de 30 secondes.

Chaque temps d'affichage d'image est enregistré avec LARP_FRAMETIMES.

Mesures effectuées le 11 décembre 2026.

Série | Moyenne FPS | Minimum 1 % | Minimum 0,1 % | Image la plus longue
1 | 41,1 | 36,5 | 34,9 | 29,0 ms
2 | 41,1 | 36,3 | 34,2 | 29,8 ms
3 | 42,5 | 37,7 | 36,1 | 28,8 ms
Moyenne | 41,6 | 36,9 | 35,1 |

Aucune image n'a dépassé 30 ms pendant les différentes séries.

Ces résultats ne sont pas directement comparables aux mesures NVIDIA de VODKA présentées plus bas ni aux résultats publiés par d'autres versions dérivées : les cartes graphiques, les scènes et les paramètres sont différents.

Problèmes AMD corrigés et modifications effectuées

VODKA ne détectait pas les cartes AMD. Les correctifs présents dans les versions AMD de LARP n'étaient donc pas intégrés, et une modification propre à VODKA provoquait un plantage du pilote AMD.

Correction du plantage pendant la compilation des shaders

Erreur :

text

amdxc64.dll+0xe8f875


Le plantage se produisait à chaque démarrage.

VODKA v0.4.7 attribuait à chaque requête de taille d'une vue chargée son propre identifiant.

Le compilateur AMD plantait sur trois shaders de résolution du ray tracing construits de cette manière.

Désormais, seul le calcul de taille d'un tampon reçoit cet identifiant, comme dans LARP.

Correctifs spécifiques aux cartes AMD

Les correctifs proviennent des versions AMD de LARP et de ReVictory-RDNA3 (https://github.com/VGLALALA/ReVictory-RDNA3).

- Synchronisation des barrières avant les opérations atomiques du constructeur de structures de ray tracing (LARP_BVH_FENCES).
- Lecture des indices de descripteurs uniformes depuis la première voie dans les shaders de pixels (LARP_HEAP_FIRST_LANE).
- Utilisation de vues UAV cohérentes entre les barrières de groupes (LARP_COHERENT_VIEWS).
- Les pixels supprimés quittent le traitement au moment de leur suppression (LARP_NO_LIVE_QUADS).
- Tous les pixels continuent après la suppression et les pixels concernés sont éliminés à la fin. Cela évite les contours irréguliers du feuillage sur le ciel (LARP_KILLS_GO_ON, LARP #3535).Désactivé par défaut sur RX 6000. La valeur all permet de l'activer. Une liste d'empreintes de shaders peut également être utilisée.
- Remplacement des opérations sur les champs de bits et multiplications larges par des opérations entières classiques (LARP_PLAIN_INTS).
- Utilisation de variantes à 32 voies pour les programmes qui ne sont pas traduits correctement en 64 voies.
- Limitation à huit travailleurs de pipelines maximum.
- Désactivation de la pré-passe des vitres cassables. La variable LARP_AMD_GLASS_PREPASS=1 permet de l'activer.

Chaque option accepte 0 ou 1.

Aucune de ces modifications ne change le comportement sur une carte NVIDIA.

Gestion des vues

Le projet prend en charge des tas de vues de 1 000 000 d'éléments.

La variable suivante active le grand tas :

powershell

$env:LARP_UNCAPPED_VIEWS = '1'


Les shaders de remplacement intègrent les emplacements nécessaires à ce grand tas.

Sur AMD, les versions AMD de LARP affichaient un monde noir lorsque le grand tas était activé.

Outils de diagnostic

- LARP_FRAMETIMES : enregistre chaque temps entre les présentations d'images.
- LARP_PIPELINE_TRACE : permet d'examiner les pipelines.
- LARP_PREPARE_ONLY : permet d'identifier les shaders problématiques.
- LARP_PREPARE_SAVE : permet d'enregistrer les éléments préparés.

Tests des distributions d'éclairage indirect

Pour les blocages du processeur graphique liés au traitement de l'éclairage indirect, définir la variable suivante avant le lancement :

powershell

$env:LARP_GUARD_RT_DISPATCH = '1'


Cette option fait passer 21 programmes de calcul sélectionnés par le mécanisme de limitation des arguments du processeur graphique déjà existant.

Elle ajoute une passe de calcul et peut supprimer les opérations invalides ou dépassant les limites autorisées.

Vérifier dans le journal la présence du message :

text

RT lighting dispatch guard recorded


Comparer ensuite la même sauvegarde avec la variable activée et désactivée.

Cette option de diagnostic est désactivée par défaut. Elle ne corrige pas les références mémoire invalides.

Pour les blocages pendant les dessins indirects de maillages, observés sur RX 7900 XT, utiliser :

powershell

$env:LARP_GUARD_MESH_INDIRECT = '1'


Les dessins indirects passent alors par le même mécanisme de limitation.

Un enregistrement dépassant 65 535 groupes est exécuté à vide. Les dimensions Y et Z sont limitées à 1.

Vérifier dans le journal :

text

indirect mesh guard recorded


Cette option est désactivée par défaut.

Configuration requise

- Une carte graphique AMD Radeon compatible Direct3D 12, Shader Model 6.6 et ray tracing matériel.
- Tests effectués uniquement sur RX 7900 XTX.
- Pour NVIDIA, utiliser directement VODKA (https://github.com/skuza-oss/vodka).
- Windows 10 ou Windows 11 en 64 bits.
- Processeur x86-64-v3 compatible AVX2.
- Microsoft Direct3D 12 Agility SDK 1.620.2 à côté du fichier exécutable.
- AMD FidelityFX pour FSR.
- Votre propre copie de la version Xbox Series du jeu.

Utilisation du programme

Cette section reprend le guide original de VODKA.

Pour démarrer le jeu, consulter la section Démarrage rapide.

Les noms de fichiers comme vodka-win64.zip correspondent aux versions originales de VODKA. Dans ce projet, le fichier à télécharger est vodka-rdna-win64.zip.

Le lanceur effectue les mises à jour depuis les versions de vodka-rdna et non depuis celles de VODKA.

Les fonctions NVIDIA DLSS, Streamline, MFG-Unlocker et Reflex ne fonctionnent pas sur une carte AMD. Utiliser FSR.

Installation Windows pour un utilisateur

Télécharger les fichiers suivants depuis une même version :

- VODKA-Setup.exe
- SHA256SUMS.txt

Avant l'exécution, vérifier l'empreinte de l'installateur :

powershell

Get-FileHash -Algorithm SHA256 .\VODKA-Setup.exe


Choisir un dossier VODKA dédié.

Installation portable

Télécharger :

- vodka-win64.zip
- SHA256SUMS.txt

Comparer l'empreinte indiquée avec le résultat de :

powershell

Get-FileHash -Algorithm SHA256 .\vodka-win64.zip


Extraire ensuite le fichier ZIP dans un dossier accessible en écriture, situé en dehors du répertoire du jeu.

Lanceur graphique

Conserver vodka-launcher.exe à côté de vodka.exe, puis l'ouvrir.

Indiquer le dossier du jeu et installer les composants vérifiés.

Le lanceur permet notamment :

- D'installer les composants nécessaires.
- D'installer NVIDIA Streamline.
- D'utiliser MFG-Unlocker intégré pour la génération d'images DLSS sur RTX 20, 30 et 40.
- De personnaliser le thème dans Paramètres → Jeu et chemins.
- De synchroniser le thème avec l'affichage des performances F9, le menu F10 et la bannière de compilation des pipelines grâce à LARP_OVERLAY_THEME.
- De modifier les commandes dans Paramètres → Raccourcis clavier.
- De modifier rapidement les paramètres graphiques depuis l'écran de démarrage.
- De lancer le jeu avec Play.

Les paramètres sont automatiquement enregistrés dans settings.ini et dans la configuration du lanceur.

Le lanceur vérifie automatiquement les mises à jour sur GitHub et valide leurs empreintes SHA-256.

Il utilise Microsoft Edge WebView2.

Ligne de commande

Ouvrir PowerShell dans le dossier extrait.

L'exemple suivant télécharge les shaders de remplacement de VODKA dans shader-replace, le moteur Direct3D, DLSS, Streamline, MFG-Unlocker, FidelityFX et SDL3.

Les shaders sont nécessaires à vodka.exe.

Pour installer uniquement le moteur Direct3D, utiliser -Components D3D12.

Le programme de téléchargement vérifie les empreintes SHA-256 prédéfinies et enregistre les licences des composants téléchargés à côté de ceux-ci.

powershell

.\scripts\get-runtimes.ps1 -Components Shaders,D3D12,DLSS,Streamline,MFG,FSR,SDL3

$env:LARP_DLSS_PATH = Join-Path $PWD.Path 'dlss'
$env:LARP_STREAMLINE_DIR = Join-Path $PWD.Path 'streamline'
$env:LARP_MFG_UNLOCKER = Join-Path $PWD.Path 'mfg\MFGUnlocker.dll'
$env:LARP_FSR_PATH = Join-Path $PWD.Path 'fsr'
$env:LARP_RESOLUTION = '1920x1080'
$env:LARP_FRAME_RATE = '60'

.\vodka.exe run 'F:\Games\Xbox Series Title\title.exe' --execute --console series-s


Exécuter la commande suivante pour afficher les chemins actifs des données et des caches :

powershell

.\vodka.exe config


Sous Windows, les emplacements par défaut sont :

text

%LOCALAPPDATA%\larp\data
%LOCALAPPDATA%\larp\cache


Pour utiliser d'autres emplacements en dehors du dossier source, définir :

powershell

$env:LARP_DATA_DIR
$env:LARP_CACHE_DIR


Sélection du fournisseur de génération d'images FSR

Définir la variable suivante avant le démarrage pour essayer un autre fournisseur d'interpolation sans modifier le moteur de mise à l'échelle FSR :

powershell

$env:LARP_FSR_FG_VERSION = '3.1'


La première version correspondante dans la liste FidelityFX est sélectionnée.

Il est également possible de préciser une version exacte, par exemple :

powershell

$env:LARP_FSR_FG_VERSION = '3.1.6'


Vérifier dans le journal la ligne indiquant la version du contexte de génération d'images effectivement utilisée.

Cette option n'active pas la génération d'images.

Pour la tester, activer FSR 2× dans le menu F10.

Si le fournisseur demandé n'est pas disponible ou refuse sa création, le programme affiche un avertissement et utilise la configuration par défaut du kit de développement.

Pour rétablir la sélection automatique :

powershell

Remove-Item Env:LARP_FSR_FG_VERSION


Ou définir :

powershell

$env:LARP_FSR_FG_VERSION = 'default'


Séparer l'interface à 4K avec la génération d'images FSR

Si la mini-carte ou les textes se déforment lorsque la caméra bouge en 3840 × 2160, essayer :

powershell

$env:LARP_4K_UI_PLANE = '1'


Activer ensuite FSR 2× normalement.

Le jeu effectue un rendu séparé de l'interface afin que le système de présentation puisse l'afficher au-dessus de la scène interpolée et de la scène originale.

Le journal indique lors de la première présentation réussie :

text

FSR 4K: submitted generated scene with UI composited after interpolation


Si le plan attendu est absent, FSR ignore l'interpolation pour cette image.

Cette option réserve 64 Mio supplémentaires pour les tampons d'affichage du jeu en 3840 × 2160, ainsi qu'une copie de l'interface pour le système de présentation.

Elle reste active pendant toute la session, même si la génération d'images est désactivée.

Pour rétablir la configuration d'origine, supprimer la variable et redémarrer.

Les autres définitions conservent leur organisation habituelle.

Génération native d'images DLSS sur RTX 20, 30, 40 et 50

Sur les cartes NVIDIA RTX, notamment les séries RTX 20, 30 et 40, le lanceur intègre Universal MFG-Unlocker v1.7.3 (https://github.com/dashdogy/MFG-Unlocker) directement avec NVIDIA Streamline.

Cela permet d'utiliser la génération native d'images DLSS de 2× à 4× et NVIDIA Reflex, avec une qualité visuelle supérieure à la génération d'images FSR.

Configuration :

ini

upscaler = dlss
upscaler_mode = quality
frame_generator = dlss
frame_generation = 2x
reflex = on


Les modes de mise à l'échelle disponibles sont :

- native : DLAA, définition native, Series X uniquement.
- ultra quality : qualité ultra.
- quality : qualité.
- balanced : équilibré.
- performance : performances.
- ultra performance : performances maximales.

FSR est également disponible pour la mise à l'échelle et la génération d'images :

ini

frame_generator = fsr
frame_generation = 2x


Les résultats des tests de performances présentés ci-dessous comptabilisent les images réellement rendues, avec la génération d'images désactivée.

Régularisation facultative de l'affichage des images

Définir cette variable avant le démarrage :

powershell

$env:LARP_EVEN_PACING = '1'


Elle permet de tester une présentation plus régulière des images après un retard de synchronisation.

La limite sélectionnée reste inchangée.

Avec FSR 2×, le fil de présentation vérifie également la première image générée par rapport au signal de synchronisation du processeur graphique avant de programmer l'image originale.

Un signal tardif peut retarder la deuxième présentation.

Comparer la latence et les temps d'affichage, ainsi que le nombre d'images par seconde.

Cette option est désactivée par défaut.

Pour revenir au comportement initial, supprimer la variable et redémarrer.

Configuration du PC

La page Configuration du PC du lanceur s'ouvre une fois au premier démarrage.

Elle vérifie les causes habituelles des plantages et des faibles performances :

- Fichier d'échange Windows.
- Profil du cache de shaders NVIDIA.
- Carte graphique utilisée par vodka.exe sur les ordinateurs équipés de deux cartes.
- Planification matérielle du processeur graphique.
- Version du pilote.
- Fichiers du jeu.
- Logiciels de remappage des manettes.
- Superpositions graphiques.
- Mémoire vive.
- Espace disque.
- Paramètres adaptés à la mémoire vidéo de la carte.

Le bouton Tout appliquer permet de corriger les problèmes recommandés en une seule opération.

Le fichier d'échange et la planification du processeur graphique nécessitent une autorisation administrateur et un redémarrage.

Pour les utilisateurs venant de LarpCity, cette page détecte les sauvegardes LarpCity et permet de les importer. Les sauvegardes VODKA existantes sont d'abord sauvegardées.

Modifications

Les modifications .dll et .asi présentes dans un dossier mods à côté de vodka.exe sont chargées avant le démarrage du jeu.

Cette fonctionnalité provient de LarpCity.

Les fichiers .asi placés à côté de ViceHook (vicehook.dll) sont laissés à sa gestion.

La variable suivante ajoute un autre dossier de modifications :

powershell

$env:LARP_MODS_DIR


Pour désactiver le chargement :

powershell

$env:LARP_NO_MODS = '1'


Les modifications disposent d'un accès complet à votre ordinateur. Utiliser uniquement des fichiers provenant de sources fiables.

Écrans ultralarges

La prise en charge ultralarge VI-Ultrawide est intégrée.

Activer Ultralarge dans la page Graphismes du lanceur ou utiliser :

powershell

$env:LARP_ULTRAWIDE = '1'


Le jeu utilise alors la définition native de votre écran :

- 21:9.
- 32:9.
- Tout autre format.

L'interface, les menus et les illustrations de chargement sont adaptés.

Cette fonctionnalité utilise VI-Ultrawide (https://github.com/outcome/VI-Ultrawide) d'outcome, intégré directement dans vodka.exe.

Aucun fichier dxgi.dll supplémentaire n'est nécessaire.

Les options suivantes sont disponibles dans :

text

ultrawide\uw-options.ini


Ce fichier se trouve à côté de vodka.exe et est créé au premier démarrage avec la fonction activée.

Options disponibles :

- res_x et res_y : définition fixe au lieu de celle de l'écran.
- fov_scale : échelle du champ de vision.
- hud_scale : échelle de l'interface.
- disable_upscaling : désactivation de la mise à l'échelle.

La fonction est désactivée par défaut.

Les joueurs utilisant un écran 16:9 n'ont rien à modifier.

Écrans 16:10

Choisir une définition 16:10 dans la liste du lanceur :

- 3840 × 2400.
- 2560 × 1600.
- 1920 × 1200.
- 1680 × 1050.
- 1280 × 800.

Il est également possible d'utiliser la variable :

powershell

$env:LARP_RESOLUTION


La liste de définitions native du jeu est limitée au format 16:9.

Ces définitions 16:10 activent donc les correctifs de résolution, de format d'image et d'interface de VI-Ultrawide, que l'option Ultrawide soit activée ou non.

Le fichier uw-options.ini n'est pas utilisé avec une définition 16:10.

VODKA adapte directement les tampons d'affichage et les réserves mémoire à la sortie 16:10.

Il est possible de revenir ensuite à une définition 16:9 ou au mode automatique.

Lorsqu'une définition 16:10 est enregistrée par le jeu, elle est remplacée par une définition 16:9 interne lorsque les correctifs ne sont plus actifs.

Commandes natives PC : clavier et souris

VODKA intègre :

- Visée à la souris native avec correspondance 1:1.
- Commandes adaptées au contexte pour la conduite, les bateaux et les avions.
- Actions natives RAGE :
  - H : phares.
  - G : lancer ou faire exploser rapidement.
  - X : changer le côté de la caméra.
  - Ctrl : plonger sous l'eau.
  - RMB : viser depuis un véhicule sans freiner.
  - Molette : changer d'arme.
- Détection du joystick droit dans les mini-jeux sans délai.
- Icônes de touches PC et boutons PlayStation.
- Éditeur de commandes intégré accessible dans F10 → Commandes.

Ces fonctionnalités proviennent de :

- CNF-Mouse-Keyboard.
- Night6767/NativeKeyboardandMouse.
- Darner.
- larpcity/larp.

Elles sont distribuées sous licence GPL-3.0 ou ultérieure.

Préréglage recommandé dans le jeu : choisir le schéma de commandes Classic dans Pause → Paramètres → Commandes.

Ce préréglage correspond au comportement initial du jeu sur les nouvelles sauvegardes.

Correspondance des commandes :

Touche | Action
Shift | Courir
Ctrl | S'accroupir
Space | Sauter / frein à main
R | Recharger
Q | Se mettre à couvert

Les icônes de touches PC correspondent alors directement aux commandes.

Raccourcis disponibles

- F5 : activer ou désactiver le mode à pied.
- F6 : verrouiller ou déverrouiller le curseur.
- F7 : vue à la première personne.
- F8 : changer le recentrage automatique de la caméra du véhicule :
  - auto : 1,5 seconde.
  - off : désactivé.
  - on : activé.
- [ et ] : modifier directement la sensibilité de visée.
- F9 : affichage des performances.
- F10 : paramètres et commandes.
- Alt + Entrée : activer ou désactiver le plein écran sans bordure.

Reporter les changements de mise à l'échelle

Si la modification du moteur de mise à l'échelle ou de la résolution de rendu dans F10 provoque une réinitialisation du périphérique pendant le jeu, essayer :

powershell

$env:LARP_DEFER_UPSCALER_RESET = '1'


Le menu F10 continue d'enregistrer les deux choix, mais les applique au prochain démarrage.

Redémarrer le jeu pour les prendre en compte.

La génération d'images et les autres paramètres modifiables en direct conservent leur fonctionnement habituel.

Ne pas définir cette variable pour conserver la modification immédiate lorsque la configuration la prend en charge.

Ce correctif évite uniquement le redimensionnement pendant la session. Il ne peut pas empêcher une perte du périphérique pendant d'autres opérations graphiques.

Post-traitement et effets visuels

Dans Paramètres → Graphismes → Post-traitement et effets visuels, ainsi que dans settings.ini et le menu F10, il est possible d'activer ou de désactiver les options suivantes.

Flou de mouvement

Paramètre :

ini

motion_blur


Contrôle le flou lié aux mouvements de la caméra et des objets.

Profondeur de champ

Paramètre :

ini

depth_of_field


Variable :

powershell

$env:LARP_DEPTH_OF_FIELD = '0'


Fonction expérimentale.

Désactive le flou de profondeur de champ afin de conserver une image nette sur l'ensemble de la scène.

Vignettage

Paramètre :

ini

vignette


Variable :

powershell

$env:LARP_VIGNETTE = '0'


Fonction expérimentale.

Désactive l'assombrissement des coins lors de la passe finale.

Seuls les quelque 13 shaders de composition sont retraduits au prochain démarrage.

Vignettage de visée et de vitesse

Paramètre :

ini

aim_vignette


Variable :

powershell

$env:LARP_AIM_VIGNETTE = '0'


Fonction expérimentale, version 1.0.2.1.

Désactive l'assombrissement supplémentaire et le changement d'exposition pendant la visée ou la conduite rapide.

Bords sombres de l'écran

Paramètre :

ini

dark_edges


Variable :

powershell

$env:LARP_DARK_EDGES = '0'


Fonction expérimentale partielle.

Désactive les dégradés sombres situés en haut, en bas et sur les côtés de l'écran, dans la composition et la grille d'exposition locale.

Ondulation thermique

Paramètre :

ini

heat_haze


Variable :

powershell

$env:LARP_HEAT_HAZE = '0'


Fonction expérimentale.

Utilise le mécanisme intégré de désactivation des effets de chaleur dans :

text

PS_EarlyComposite_HeatHaze_*
CS_*ApplyDiffusionInScattering_HeatHaze


Supprime les déformations provoquées par les ondulations thermiques tout en conservant le ciel et la diffusion atmosphérique.

Les cinq options de shaders et de correctifs sont activées par défaut.

Le rendu d'origine du jeu et le cache complet des shaders restent inchangés tant que ces options ne sont pas désactivées.

Mesures originales de VODKA sur NVIDIA

Ces mesures correspondent à VODKA sur RTX 3070 et sont conservées à titre de référence.

Pour AMD, consulter la section Performances sur AMD.

Configuration de test :

- Carte graphique : RTX 3070 8 Go.
- Processeur : Ryzen 5 7600, 6 cœurs et 12 fils.
- Profil : Xbox Series S.
- Définition : 1920 × 1080.
- DLSS : Qualité, préréglage K.
- Ray tracing matériel : activé.
- Rendu natif.
- Génération d'images : désactivée.
- Huit travailleurs de sous-rendu.
- Caches préchauffés.

Comparaison VODKA v0.4.0 et LarpCity v1.2.6-rc.2

Mesures successives avec caches préchauffés, option -NoCardTimes.

Test | VODKA v0.4.0 | LarpCity v1.2.6-rc.2 (06c7b857) | Gain
Ville — Médiane (120 s monde ouvert) | 30,4 FPS (33,0 ms) | 25,4 FPS (39,4 ms) | +19,7 %
Ville — Dessins comparables (8,4k à 9,1k) | 29,8 FPS | 26,0 FPS | +14,6 %
Ville — Minimum 1 % | 23,4 FPS (42,8 ms) | 20,4 FPS (49,1 ms) | +14,7 %
Ville — Préparation processeur | 3,9 ms | 6,3 ms | -38,1 %
Prologue — Médiane | 47,0 FPS | 43,2 FPS | +8,8 %
Prologue — Minimum 1 % | 36,2 FPS | 33,0 FPS | +9,7 %
Prologue — Mémoire vidéo maximale | 6 122 Mo | 6 414 Mo | -292 Mo

Cinématique du prologue : progression historique

Option -NoCardTimes.

Mesure | CNF v2 original (ce75e9b) | VODKA v0.2.2 | VODKA v0.3.0 (LTO complet + PGO) | Gain par rapport à CNF v2
FPS médian global | 40,20 FPS | 49,70 FPS | 49,70 FPS | +23,6 %
FPS moyen global | 36,34 FPS | 45,59 FPS | 47,11 FPS | +29,6 %
500 à 2 000 dessins | 43,80 FPS | 52,50 FPS | 55,20 FPS | +26,0 %
3 000 à 4 500 dessins | 27,60 FPS | 35,90 FPS | 38,60 FPS | +39,9 %
4 500 à 7 000 dessins | 31,50 FPS | 35,90 FPS | 36,90 FPS | +17,1 %
Temps avant l'entrée dans le monde | 60,5 s | 52,4 s | 42,4 s | -29,9 %
Mémoire vidéo maximale | 7 511 Mo | 7 428 Mo | 6 415 Mo | -1 096 Mo

Comparaison directe v0.2.2 et v0.3.0

Même chemin binaire et cache préchauffé.

Options LARP_CARD_TIMES=1 et -Fast.

Version | Médiane globale | Moyenne | Minimum 1 % | Préparation processeur | 500 à 2 000 dessins | 3 000 à 4 500 dessins
VODKA v0.2.2 | 38,70 FPS | 39,67 FPS | 25,40 FPS | 6,20 ms | 49,50 FPS | 30,20 FPS
VODKA v0.3.0 | 50,00 FPS | 47,14 FPS | 33,40 FPS | 3,00 ms | 55,70 FPS | 37,60 FPS
Gain v0.3.0 | +29,2 % | +7,47 FPS | +31,5 % | -3,20 ms | +6,20 FPS | +24,5 %

Test intensif en ville en monde ouvert

Version v0.3.0.

- Stabilisation : 15 secondes.
- Mesure : 120 secondes.
- Option : -NoCardTimes.
- Plus de 7 000 dessins.

Résultats :

- Médiane globale : 33,00 FPS.
- Moyenne : 32,96 FPS.
- Temps avant entrée dans le monde : 48,4 secondes.
- Mémoire vidéo maximale : 5 867 Mo.
- Le mécanisme NVIDIA DXCache a récupéré jusqu'à environ 3 Go de mémoire vive utilisée.
- Le traitement sendprep a amélioré le chevauchement processeur et processeur graphique jusqu'à 1,29 ms par image.

Résultats par catégorie de dessins :

- 3 000 à 4 500 : 37,70 FPS.
- 4 500 à 7 000 : 33,10 FPS.
- Plus de 7 000 : 32,00 FPS, soit 31,30 ms.

En plus des sprints 1 à 8, qui ont réduit les soumissions de listes de commandes Direct3D 12 de 152,5 à 78 listes par image et supprimé plus de 28 000 instructions DXIL statiques tout en conservant l'invariance exacte de SV_Position, la version v0.3.0 ajoute :

- LTO complet et optimisation PGO du prologue et de la ville pour x86-64-v3.
- Suppression du compteur de libération RaytraceVBuffer.
- Utilisation de RAY_FLAG_SKIP_PROCEDURAL_PRIMITIVES dans 81 shaders de calcul de ray tracing.
- Gestion mémoire vidéo LiveSlab.
- Accélération des structures DXR avec PREFER_FAST_TRACE.
- Chemins rapides sans verrouillage pour les descripteurs et les régions.
- Tas mémoire séparés par taille pour les cartes de 8 Go.
- ownedslab et placeline.
- Soumissions sendprep séparées.
- Ensemble complet de corrections audio, mémoire vive et mémoire vidéo de Gimzzy v3.0.0.
- Comptage exact des sorties de maillages et corrections natives f16 et interpolation de larp-shader.

Consulter le journal des modifications pour la liste complète.

Préparation préalable des shaders hors ligne

Pour traduire les shaders dans le cache actif LARP_CACHE_DIR\shaders avant le démarrage du jeu, utiliser :

powershell

.\vodka.exe prepare-shaders 'F:\Games\Xbox Series Title' --pipelines


Cette fonction est également intégrée au lanceur graphique.

Diagnostic des longues images

Conserver le cache des shaders lors des mises à jour.

Le premier démarrage peut être plus long pendant que VODKA actualise le manifeste des pipelines.

Le programme charge les pipelines et les éléments d'ombre précédemment utilisés lorsque la mémoire vive et l'espace de validation Windows disponibles le permettent.

Le journal indique les intervalles d'image de 65 ms ou plus après le démarrage.

Rechercher les messages :

text

hitch: frame interval
DLSS frame generation: paused


Les temps sont exprimés en millisecondes.

Les compteurs de préparation, d'attente et de présentation peuvent se chevaucher. Leur addition peut donc surestimer le retard.

Les variables facultatives suivantes permettent d'effectuer des diagnostics.

Redémarrer le jeu après chaque modification.

Variable | Fonction
LARP_HITCH_MS=100 | Enregistre les images durant 100 ms ou plus. La valeur 0 désactive ces rapports.
LARP_THIN_PRIORITY=demand | Valeur par défaut. Les fils de traduction restent en priorité normale et ne sont augmentés que lorsque le jeu les attend.
LARP_THIN_PRIORITY=above | Maintient une priorité élevée en permanence.
LARP_THIN_PRIORITY=normal | N'augmente jamais la priorité et restaure la politique d'alimentation Windows.
LARP_THIN_BOOST=highest | Place un traducteur attendu au-dessus des fils du jeu.
LARP_DSTORAGE_YIELD_MS=4 | Pendant l'attente des traducteurs, les travailleurs de décompression interrompent leurs lectures jusqu'à la durée indiquée, avec un maximum de 20 ms.
LARP_HEAP_PASS_HELPERS=0 | Recrée les vues des tampons du tas uniquement sur le fil de la passe.
LARP_VIEW_STRIPES=0 | Utilise un seul verrou pour toutes les vues de tampons.
LARP_BG_ECORES=0 | Désactive le placement des tâches en arrière-plan sur les cœurs économes des processeurs hybrides.
LARP_IN_WORLD_PIPELINE_WORKERS=2 | Limite à deux les travailleurs de pipelines après le démarrage.
LARP_LAZY_PIPELINES=1 | Ignore la relecture de la liste complète des pipelines.
LARP_PIPELINE_BANNER=startup | Affiche la progression de compilation uniquement au démarrage.
LARP_KEEP_GRAPHICS_PIPELINES=base | Conserve des pipelines supplémentaires en mémoire vive.
LARP_KEEP_GRAPHICS_PIPELINES=all | Ajoute les variantes quad.
LARP_RR_PREWARM_SR=0 | Ignore la création anticipée du moteur de mise à l'échelle de secours sur les cartes disposant de beaucoup de mémoire.
LARP_DLSS_KEEP_SR=0 | Libère Super Resolution lorsque Ray Reconstruction est actif afin d'économiser la mémoire vidéo.

Les mécanismes de planification, de conservation des pipelines et de diagnostic des longues images intègrent des travaux issus de recompdev/Tequila v0.1.0 (https://github.com/recompdev/tequila/tree/b1bafc74a939a183e36f98b175cb277c15a50b1f), sous licence GNU GPL.

Compilation depuis les sources

Installer :

- Rust avec rustup.
- Visual Studio Build Tools avec la charge de travail C++ x64.
- Le kit de développement Windows.
- Un compilateur DirectX Shader Compiler x64.

La version de Rust utilisée par ce dépôt est définie dans rust-toolchain.toml.

Le script de création des paquets recherche DXC dans l'ordre suivant :

1. Variable DXC.
2. Kits Windows.
3. Kit de développement Vulkan sous C:\VulkanSDK.
4. Variable PATH.

Définir explicitement DXC pour utiliser une version particulière du compilateur.

Exécuter :

powershell

.\scripts\build-release.ps1


Le script compile vodka.exe avec :

text

-C target-cpu=x86-64-v3


Il crée ensuite :

text

dist\vodka-rdna-win64
dist\vodka-rdna-win64.zip
dist\SHA256SUMS.txt


Les shaders de remplacement ne sont pas intégrés au paquet.

Le fichier scripts\shader-pack.sha256 répertorie ceux de VODKA v0.6.1.

Le lanceur et play.ps1 les téléchargent.

Options disponibles :

- -TargetDir : choisir l'emplacement de sortie Cargo.
- -SkipBuild : recréer le paquet à partir d'une compilation compatible déjà existante.

Pour exécuter une compilation issue des sources, extraire le ZIP obtenu en dehors du dépôt et suivre les instructions de démarrage rapide.

Compilation du lanceur

Installer Node.js, pnpm et WebView2.

Dans le dossier launcher, exécuter :

powershell

pnpm install
pnpm tauri build


Le système de création des paquets intègre le lanceur sous le nom vodka-launcher.exe lorsqu'il est disponible.

Licence et remerciements

vodka-rdna est distribué sous licence GPL-3.0 ou ultérieure, comme VODKA.

Les sources tierces conservent leurs mentions de licence d'origine.

Chaque version binaire publiée doit être accompagnée d'un accès équivalent au code source complet correspondant exactement à cette version, sans frais supplémentaires.

Cela comprend :

- Les scripts de compilation.
- Les sources des shaders.
- Les sources du lanceur, le cas échéant.

Consulter :

- Licence.
- Section 6 de la GPLv3 (https://www.gnu.org/licenses/gpl-3.0.html#section6).

Remerciements aux contributeurs

- VODKA, créé par skuza et ses contributeurs, constitue la base de cette version. Tout ce qui figure ici, à l'exception des modifications AMD décrites précédemment, provient de leur travail.https://github.com/skuza-oss/vodka
- larpcity/larp, ses versions AMD, iceboerg00/larp-amd et ReVictory-RDNA3 ont fourni les correctifs AMD intégrés dans ce projet.https://github.com/larpcity/larp
  https://github.com/VGLALALA/ReVictory-RDNA3
- VIctory, créé par Marvisak et ses contributeurs, fournit la couche originale de compatibilité Xbox Series.https://github.com/Marvisak/VIctory
- XCL, créé par ivall et ses contributeurs, a servi de référence pour le comportement des jeux. Les corrections résultantes ont été écrites dans le code VIctory.https://github.com/ivall/xcl
- Darner, créé par TrustNo1 et ses contributeurs, a fourni les commandes de souris et de clavier, la visée 1:1, les mécanismes de carte et de menus ainsi que les modifications de shaders et de correctifs de post-traitement.Les effets concernés comprennent :
  Ces éléments proviennent initialement de VIda et ZiZc3 dans VI-Patch et ont été intégrés depuis v2026.12.04.01.
  Darner a également fourni la base de référence des mesures de performances.
  - depth_of_field
  - vignette
  - aim_vignette
  - dark_edges
- larp, version CNF, et ses contributeurs ont fourni la base directe du code source de cette version dérivée.
- Community Enhanced larp, créé par gamingwithhomie/larp et ses contributeurs, a fourni plusieurs corrections de fiabilité, de stabilité, de performances et des options d'effets visuels.Les modifications comprennent :
  https://github.com/gamingwithhomie/larp
  - Récupération des sauvegardes.
  - Validation des enregistrements indirects.
  - Décodage du dictionnaire BC7.
  - Synchronisation et lecture des tampons graphiques.
  - Correction du masque Wait32BitValueX.
  - Correction du blocage du chapitre 1.
  - Suppression des transferts en double.
  - Optimisations de mémoire vidéo, ray tracing et requêtes.
  - Intégration des effets visuels de la demande de fusion #591.
- VI-Ultrawide, créé par outcome, fournit la prise en charge des écrans ultralarges et des définitions personnalisées avec interface adaptée.Version v0.1.9, intégrée dans crates/larp-ultrawide.
  https://github.com/outcome/VI-Ultrawide
- Universal MFG-Unlocker, créé par dashdogy/MFG-Unlocker, est téléchargé à la demande avec vérification SHA-256 par le lanceur et scripts/get-runtimes.ps1.Il permet de débloquer la génération native d'images DLSS via Streamline sur les cartes RTX 20, 30 et 40.
  https://github.com/dashdogy/MFG-Unlocker
- OceanDrive, créé par SpaYco et ses contributeurs sous licence GPL-3.0, a fourni :https://oceanport.site/SpaYco/OceanDrive
  - La compilation asynchrone des géométries avec vérification de profondeur.
  - La compilation des géométries de profondeur uniquement.
  - La compilation des ombres.
  - La compilation des masques quad.
  - Les diagnostics des blocages de pipelines lents.
  - Le moteur de mise à l'échelle TAAU natif de secours pour Series S.
  - La configuration automatique du profil de tas de shaders NVIDIA.
- Contributeurs de larpcity/larp, sous licence GPL-3.0 ou ultérieure, ont fourni des dizaines d'améliorations du processeur, du processeur graphique, du ray tracing, des shaders et de la fiabilité, intégrées entre v0.3.0 et v0.4.0.Demandes de fusion concernées :
  #930, #1017, #1092, #1127, #1140, #1400, #1403, #1418, #1432, #1436, #1437, #1444, #1447, #1459, #1465, #1477, #1526, #1549, #1585, #1640, #1679, #1684, #1700, #1712, #1713, #1716, #1717, #1719, #1735, #1755, #1769, #1774, #1818, #1820, #1837, #1860, #1864, #1874, #1965, #2458, #3096, #3121, #3145, #3251 et #3531.
  https://github.com/larpcity/larp
- GIMZZY, version GimzzyLarpSrcV3.0.0, sous licence GPL-3.0 ou ultérieure, a fourni :
  - L'ensemble des corrections des crépitements audio.
  - La configuration MMCSS « Pro Audio » et THREAD_PRIORITY_TIME_CRITICAL.
  - La suppression des nombres dénormalisés avec MXCSR FTZ et DAZ sur x86_64.
  - Un tampon d'avance de décodage XMA de 60 ms.
  - Des tampons XMA et Opus mutualisés.
  - Un remplissage non bloquant.
  - Un maintien du signal audio sans données de 50 ms.
  - Les corrections des fuites de mémoire vive et de mémoire vidéo.
  - Le mécanisme de réduction de l'espace mémoire utilisé par le cache DXCache NVIDIA.
  - sweepfree et cardwait.
  - La gestion circulaire des formes de vues placées et la normalisation des descripteurs.
  - Les améliorations du chevauchement graphique et du ray tracing.
  - sendprep, placeline, cullfirst et LARP_RT_FAST_TRACE.
  - Les améliorations de larp-shader : meshexact, interphigh et f16native.
- DropItLikeItsHot, créé par RicerBoy/DropItLikeItsHot, sous licence GPL-3.0 ou ultérieure, MiniXS, créé par Androtim/MiniXS, sous licence GPL-3.0 ou ultérieure, et Boxon, créé par CaullenOmdahl/Boxon, sous licence GPL-3.0 ou ultérieure, ont fourni :
  - LARP_FILLED_LEVELS (#764).
  - Les corrections descriptor::remake et with_host_or_pending (#469 et #471).
  - Le système watch.rs avec répartition des adresses sur 64 voies.
  - Le suivi des modifications par blocs de 4 Kio.
  - cold_skip de 2 Mio.
  - La combinaison de rotation et de mise en veille dans frame.rs.
  - L'augmentation dynamique de priorité MMCSS « Games » des travailleurs, issue de MiniXS #482.