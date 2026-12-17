# Installation et configuration de LARP — VODKA-RDNA

## Configuration Windows — PowerShell pour le lancement, CMD pour les profils

## 1. Présentation du fonctionnement

Cette installation utilise LARP pour compiler le programme VODKA-RDNA, puis utilise des scripts Windows pour lancer le jeu avec l'un des deux profils disponibles :

- Series S
- Series X

Le dossier du jeu utilisé dans cette configuration est :

```text
C:\Grand Theft Auto VI\game
```

Voici les programmes et fichiers utilisés :

| Nom exact | Type | Fonction |
|---|---|---|
| `cargo.exe` | Programme Cargo de Rust | Compile le projet LARP. |
| `vodka.exe` | Programme Windows | Exécute les commandes VODKA et reçoit les paramètres de lancement du jeu. |
| `powershell.exe` | Programme Windows | Exécute le script PowerShell du lanceur. |
| `launch.ps1` | Script PowerShell | Lit la configuration et lance `vodka.exe`. |
| `series-s.cmd` | Script CMD | Démarre le lanceur avec le profil Series S. |
| `series-x.cmd` | Script CMD | Démarre le lanceur avec le profil Series X. |
| `launcher.conf` | Fichier de configuration | Indique où se trouve l'exécutable du jeu. |

### Comment fonctionne l'ensemble ?

Il y a deux façons de démarrer le jeu :

- Pour Series S, on lance `series-s.cmd`.
- Pour Series X, on lance `series-x.cmd`.

Le fichier CMD correspondant démarre `powershell.exe`, qui exécute ensuite `launch.ps1`.

Le script `launch.ps1` lit le fichier `launcher.conf` pour connaître le chemin du jeu. Il appelle ensuite `vodka.exe` en lui transmettant ce chemin et le profil sélectionné.

**Les fichiers CMD choisissent le profil. Le script PowerShell organise le lancement. Le programme VODKA reçoit la commande.**

---

## 2. Organisation des dossiers

Voici l'organisation des fichiers à obtenir :

```text
vodka-rdna-main/
│
├── series-s.cmd
├── series-x.cmd
├── launch.ps1
│
├── bin/
│   └── launcher.conf
│
├── target/
│   └── release/
│       └── vodka.exe
│
└── crates/
```

Chaque fichier a une fonction précise :

| Fichier | Emplacement | Fonction |
|---|---|---|
| `series-s.cmd` | Racine du projet | Démarre le profil Series S. |
| `series-x.cmd` | Racine du projet | Démarre le profil Series X. |
| `launch.ps1` | Racine du projet | Effectue le lancement avec VODKA. |
| `launcher.conf` | `bin` | Contient le chemin de l'exécutable du jeu. |
| `vodka.exe` | `target\release` | Programme utilisé pour exécuter les commandes VODKA. |

Les trois scripts de lancement sont donc placés à la racine du projet. Le programme `vodka.exe`, lui, reste dans `target\release`.

Il n'y a pas de fichier `launch.cmd` dans cette organisation.

---

## 3. Dossier de travail : `target\release`

Pour cette procédure, les commandes de compilation et les commandes directes VODKA sont exécutées depuis le dossier :

Exemple d'emplacement complet :

```text
vodka-rdna-main\target\release
```

Ouvrez PowerShell directement dans ce dossier.

C'est dans ce dossier que se trouve le programme compilé :

```text
vodka.exe
```

Lorsque les commandes suivantes indiquent qu'elles doivent être exécutées depuis `target\release`, cela signifie simplement que vous devez ouvrir PowerShell dans ce dossier avant de les saisir.

Il n'est pas nécessaire de revenir à la racine du projet pour exécuter les commandes indiquées dans cette procédure.

---

## 4. Compilation du projet LARP

La première opération consiste à compiler le projet LARP afin d'obtenir le programme `vodka.exe`.

### Programme utilisé

`cargo.exe` est le programme de compilation fourni par Rust. Il reçoit les instructions de compilation du projet et produit les fichiers exécutables.

### Où exécuter la commande ?

Ouvrez PowerShell directement dans :

```text
target\release
```

Exécutez :

```powershell
cargo build --release -p larp
```

### Que fait cette commande ?

- `cargo build` : demande à Cargo de compiler le projet.
- `--release` : demande une compilation optimisée pour l'utilisation normale du programme.
- `-p larp` : indique le package LARP à compiler.

Laissez la compilation se terminer.

Le programme attendu est :

```text
vodka.exe
```

Il doit être présent dans le dossier :

```text
target\release
```

Si Cargo affiche une erreur de compilation, il faut la résoudre avant de continuer.

---

## 5. Dossier du jeu

Le dossier du jeu utilisé pour cette configuration est :

```text
C:\Grand Theft Auto VI\game
```

Le lanceur doit également connaître le nom exact de l'exécutable du jeu.

Ce chemin sera renseigné dans le fichier `launcher.conf`, à l'étape 9.

Il n'est pas nécessaire de renseigner le même chemin à plusieurs endroits : le fichier de configuration sera la référence utilisée par le lanceur PowerShell.

---

## 6. Emplacement des données et des caches VODKA

Lorsque VODKA est démarré directement avec `vodka.exe`, les données et les fichiers temporaires sont enregistrés dans les dossiers Windows suivants.

| Contenu | Emplacement |
|---|---|
| Données et réglages | `%LOCALAPPDATA%\larp\data` |
| Fichier de réglages | `%LOCALAPPDATA%\larp\data\settings.ini` |
| Cache général | `%LOCALAPPDATA%\larp\cache` |
| Shaders | `%LOCALAPPDATA%\larp\cache\shaders` |

### À quoi servent ces dossiers ?

- `data` contient les données et réglages enregistrés par VODKA.
- `settings.ini` est le fichier dans lequel sont conservés les paramètres.
- `cache` contient les fichiers temporaires utilisés par le programme.
- `shaders` contient les fichiers de shaders préparés par VODKA.

Ces dossiers sont utilisés par VODKA. Il n'est pas nécessaire de les créer manuellement pour cette installation.

Les chemins indiqués correspondent au lancement direct de `vodka.exe`, et non à l'ancien système de lancement utilisant l'application VODKA-RDNA.

Nous conservons ici les emplacements par défaut.

---

## 7. Vérification de la configuration VODKA

Avant de préparer les shaders, vérifiez que le programme VODKA démarre correctement et affiche sa configuration.

### Programme utilisé

`vodka.exe` est le programme exécuté. PowerShell sert uniquement à lui transmettre la commande.

### Où exécuter la commande ?

Depuis PowerShell, dans :

```text
target\release
```

Exécutez :

```powershell
.\vodka.exe config
```

### Que fait cette commande ?

Elle demande à VODKA d'afficher les chemins de configuration utilisés par le programme.

Les informations à examiner sont notamment :

- `game_dir` : emplacement du dossier du jeu.
- `cache_dir` : emplacement des fichiers temporaires.
- `data_dir` : emplacement des données et réglages.

Vérifiez les chemins affichés avant de continuer.

---

## 8. Préparation des shaders et des pipelines

Cette étape utilise directement `vodka.exe` pour demander la préparation des shaders et des pipelines.

### Où exécuter la commande ?

Toujours depuis PowerShell, dans :

```text
target\release
```

Exécutez :

```powershell
.\vodka.exe prepare-shaders "C:\Grand Theft Auto VI\game" --pipelines --jobs 4
```

### Explication de la commande

- `.\vodka.exe` désigne le programme VODKA situé dans le dossier actuel.
- `prepare-shaders` demande la préparation des shaders.
- `"C:\Grand Theft Auto VI\game"` indique le dossier du jeu concerné.
- `--pipelines` demande également la préparation des pipelines.
- `--jobs 4` indique quatre tâches de travail.

Laissez le programme terminer son opération avant de passer à la suite.

---

## 9. Création du fichier de configuration `launcher.conf`

Le fichier `launcher.conf` sert à indiquer au lanceur PowerShell où se trouve l'exécutable du jeu.

Il évite d'avoir à écrire le chemin du jeu directement dans les scripts Series S et Series X.

### Emplacement du fichier

Dans le dossier :

```text
bin
```

Créez un fichier nommé :

```text
launcher.conf
```

### Contenu du fichier

```ini
# Configuration du lanceur LARP - VODKA-RDNA

GAME_EXE=C:\Grand Theft Auto VI\game\game_scarlett_master.exe
```

### Explication

La ligne `GAME_EXE` contient le chemin complet de l'exécutable du jeu.

Le lanceur PowerShell lit cette ligne pour savoir quel fichier transmettre à VODKA.

**Important :** le nom `game_scarlett_master.exe` est celui repris dans la configuration initiale. Il faut vérifier que ce fichier existe réellement dans le dossier du jeu. Si son nom est différent, remplacez-le par le nom exact de l'exécutable présent sur votre installation.

Le fichier `launcher.conf` ne démarre aucun programme. Il sert uniquement à fournir le chemin du jeu à `launch.ps1`.

---

## 10. Création du lanceur principal `launch.ps1`

Le fichier `launch.ps1` est le programme central de cette organisation.

Il est utilisé aussi bien pour Series S que pour Series X.

Son rôle est de recevoir le profil choisi, de lire `launcher.conf`, de vérifier les fichiers nécessaires et d'appeler `vodka.exe`.

### Emplacement

À la racine du projet, créez :

```text
launch.ps1
```

### Fonctionnement du script

Lorsque le script est démarré, il effectue les opérations suivantes :

1. Il reçoit le profil Series S ou Series X.
2. Il retrouve le dossier du projet.
3. Il ouvre le fichier `bin\launcher.conf`.
4. Il lit le chemin indiqué par `GAME_EXE`.
5. Il vérifie que `vodka.exe` existe dans `target\release`.
6. Il vérifie que l'exécutable du jeu existe.
7. Il se place dans `target\release`.
8. Il exécute `vodka.exe` avec les paramètres reçus.

### Code complet de `launch.ps1`

```powershell
param(
    [Parameter(Mandatory = $true)]
    [ValidateSet("series-s", "series-x")]
    [string]$Console
)

$ErrorActionPreference = "Stop"

# ==================================================
# 1. CHEMINS DU PROJET
# ==================================================

# Dossier dans lequel se trouve launch.ps1.
$ProjectRoot = $PSScriptRoot

# Fichier contenant le chemin du jeu.
$ConfigFile = Join-Path $ProjectRoot "bin\launcher.conf"

# Dossier contenant vodka.exe.
$VodkaDirectory = Join-Path $ProjectRoot "target\release"

# Chemin complet du programme VODKA.
$VodkaExe = Join-Path $VodkaDirectory "vodka.exe"


# ==================================================
# 2. VERIFICATION DE LA CONFIGURATION
# ==================================================

if (-not (Test-Path -LiteralPath $ConfigFile -PathType Leaf)) {

    Write-Host "ERREUR : launcher.conf est introuvable."
    Write-Host "Chemin : $ConfigFile"

    exit 1
}


# ==================================================
# 3. LECTURE DE launcher.conf
# ==================================================

$Config = @{}

Get-Content -LiteralPath $ConfigFile | ForEach-Object {

    $Line = $_.Trim()

    if ($Line -and -not $Line.StartsWith("#")) {

        $Separator = $Line.IndexOf("=")

        if ($Separator -gt 0) {

            $Key = $Line.Substring(0, $Separator).Trim()

            $Value = $Line.Substring($Separator + 1).Trim()

            $Config[$Key] = $Value
        }
    }
}


# ==================================================
# 4. RECUPERATION DU CHEMIN DU JEU
# ==================================================

$GameExe = $Config["GAME_EXE"]

if ([string]::IsNullOrWhiteSpace($GameExe)) {

    Write-Host "ERREUR : GAME_EXE n'est pas renseigne."

    exit 1
}


# ==================================================
# 5. VERIFICATION DE vodka.exe
# ==================================================

if (-not (Test-Path -LiteralPath $VodkaExe -PathType Leaf)) {

    Write-Host "ERREUR : vodka.exe est introuvable."
    Write-Host "Chemin : $VodkaExe"

    exit 1
}


# ==================================================
# 6. VERIFICATION DE L'EXECUTABLE DU JEU
# ==================================================

if (-not (Test-Path -LiteralPath $GameExe -PathType Leaf)) {

    Write-Host "ERREUR : executable du jeu introuvable."
    Write-Host "Chemin : $GameExe"

    exit 1
}


# ==================================================
# 7. AFFICHAGE DU PROFIL
# ==================================================

Write-Host ""
Write-Host "Configuration chargee."
Write-Host "Profil selectionne : $Console"
Write-Host "Executable du jeu : $GameExe"
Write-Host ""


# ==================================================
# 8. DOSSIER DE TRAVAIL DE VODKA
# ==================================================

Set-Location -LiteralPath $VodkaDirectory


# ==================================================
# 9. LANCEMENT DE VODKA
# ==================================================

& $VodkaExe run $GameExe --execute --console $Console


# ==================================================
# 10. RECUPERATION DU RESULTAT
# ==================================================

$Result = $LASTEXITCODE

if ($Result -ne 0) {

    Write-Host ""
    Write-Host "VODKA a retourne une erreur : $Result"
}

exit $Result
```

### Pourquoi un seul fichier PowerShell ?

Il n'est pas nécessaire de créer un lanceur différent pour chaque profil.

`launch.ps1` reçoit simplement le nom du profil choisi :

- `series-s` pour Series S.
- `series-x` pour Series X.

Il effectue ensuite les mêmes opérations dans les deux cas. Seul le paramètre transmis à `vodka.exe` change.

---

## 11. Création du script CMD `series-s.cmd`

Ce fichier est le point d'entrée pour le profil Series S.

Il ne réalise pas lui-même la configuration et ne lance pas directement le jeu. Il démarre PowerShell et lui demande d'exécuter `launch.ps1` avec le paramètre Series S.

### Emplacement

À la racine du projet, créez :

```text
series-s.cmd
```

### Code complet

```bat
@echo off
powershell -NoProfile -ExecutionPolicy Bypass -File "%~dp0\bin\launch.ps1" -Console series-s
```

### Explication

- `series-s.cmd` est le fichier que l'utilisateur démarre.
- `%~dp0` permet de retrouver le dossier dans lequel se trouve le script CMD.
- `powershell.exe` démarre Windows PowerShell.
- `-File` indique le script PowerShell à exécuter.
- `-Console series-s` transmet le profil Series S à `launch.ps1`.
- `exit /b %ERRORLEVEL%` transmet le résultat du lancement.

**Ce fichier ne démarre pas directement `vodka.exe`. Il transmet simplement la demande au lanceur PowerShell.**

---

## 12. Création du script CMD `series-x.cmd`

Ce fichier fonctionne de la même manière que `series-s.cmd`, mais il transmet le profil Series X.

### Emplacement

À la racine du projet, créez :

```text
series-x.cmd
```

### Code complet

```bat
@echo off
powershell -NoProfile -ExecutionPolicy Bypass -File "%~dp0\bin\launch.ps1" -Console series-x
```

### Explication

- `series-x.cmd` est le fichier que l'utilisateur démarre.
- `%~dp0` permet de retrouver le dossier du projet.
- `powershell.exe` démarre Windows PowerShell.
- `-File` indique le script PowerShell à exécuter.
- `-Console series-x` transmet le profil Series X à `launch.ps1`.
- `exit /b %ERRORLEVEL%` transmet le résultat du lancement.

**Comme le script Series S, ce fichier ne démarre pas directement le jeu. Il demande au lanceur PowerShell d'effectuer l'opération avec le profil Series X.**

---

## 13. Fonctionnement complet : qui lance quoi ?

Cette partie résume le rôle de chaque fichier et l'ordre dans lequel les programmes sont exécutés.

### Lancement du profil Series S

```text
series-s.cmd
    |
    | démarre
    v
powershell.exe
    |
    | exécute le script
    v
launch.ps1
    |
    | lit le fichier
    v
bin\launcher.conf
    |
    | récupère le chemin GAME_EXE
    v
launch.ps1
    |
    | appelle le programme
    v
target\release\vodka.exe
    |
    | reçoit le chemin du jeu
    | et le profil series-s
    v
Commande de lancement VODKA
```

### Lancement du profil Series X

```text
series-x.cmd
    |
    | démarre
    v
powershell.exe
    |
    | exécute le script
    v
launch.ps1
    |
    | lit le fichier
    v
bin\launcher.conf
    |
    | récupère le chemin GAME_EXE
    v
launch.ps1
    |
    | appelle le programme
    v
target\release\vodka.exe
    |
    | reçoit le chemin du jeu
    | et le profil series-x
    v
Commande de lancement VODKA
```

### Différence entre les deux lancements

Les deux profils utilisent exactement les mêmes programmes et le même fichier de configuration.

La différence est uniquement le profil transmis à `launch.ps1`, puis à `vodka.exe`.

| Fichier démarré | Script PowerShell utilisé | Profil transmis |
|---|---|---|
| `series-s.cmd` | `launch.ps1` | `series-s` |
| `series-x.cmd` | `launch.ps1` | `series-x` |

Il n'y a donc pas deux lanceurs PowerShell différents. Les deux fichiers CMD utilisent le même `launch.ps1`.

---

## 14. Démarrage depuis Windows

Une fois les fichiers créés et les chemins vérifiés, le lancement s'effectue depuis la racine du projet.

### Pour Series S

Démarrez :

```text
series-s.cmd
```

Le script CMD démarre PowerShell, qui exécute `launch.ps1` avec le profil `series-s`.

### Pour Series X

Démarrez :

```text
series-x.cmd
```

Le script CMD démarre PowerShell, qui exécute `launch.ps1` avec le profil `series-x`.

L'utilisateur n'a donc pas besoin de saisir manuellement la commande VODKA à chaque lancement.

Il lui suffit de démarrer le fichier CMD correspondant au profil souhaité.

---

## 15. Récapitulatif des programmes et de leurs fonctions

| Nom exact | Type | Fonction dans l'installation |
|---|---|---|
| `cargo.exe` | Programme de compilation | Compile le projet LARP. |
| `vodka.exe` | Programme VODKA | Reçoit les commandes et paramètres de lancement. |
| `powershell.exe` | Programme Windows | Exécute `launch.ps1`. |
| `launch.ps1` | Script PowerShell | Lit la configuration et appelle VODKA. |
| `series-s.cmd` | Script CMD | Démarre le profil Series S. |
| `series-x.cmd` | Script CMD | Démarre le profil Series X. |
| `launcher.conf` | Fichier de configuration | Indique le chemin de l'exécutable du jeu. |
| `game_scarlett_master.exe` | Nom d'exécutable indiqué dans la configuration initiale | Fichier du jeu dont l'existence doit être vérifiée. |

---

## 16. Récapitulatif des commandes

Toutes les commandes de cette section sont à exécuter depuis PowerShell, dans le dossier :

```text
target\release
```

### 1. Compiler LARP

```powershell
cargo build --release -p larp
```

Cette commande compile le package LARP.

### 2. Vérifier la configuration VODKA

```powershell
.\vodka.exe config
```

Cette commande affiche les chemins de configuration utilisés par VODKA.

### 3. Préparer les shaders et les pipelines

```powershell
.\vodka.exe prepare-shaders "C:\Grand Theft Auto VI\game" --pipelines --jobs 4
```

Cette commande demande la préparation des shaders et des pipelines du jeu.

### 4. Programme utilisé pour les lancements

```text
vodka.exe
```

Ce programme est appelé automatiquement par `launch.ps1` lorsque l'utilisateur démarre l'un des deux scripts CMD.

### 5. Dossier de travail

```text
target\release
```

C'est le dossier dans lequel se trouvent `vodka.exe` et depuis lequel sont exécutées les commandes de compilation et de configuration indiquées dans cette procédure.

---

## 17. Conclusion : fonctionnement de l'installation

L'installation repose sur trois éléments principaux.

**Premier élément : les scripts CMD**

- `series-s.cmd` sélectionne Series S.
- `series-x.cmd` sélectionne Series X.

Ils servent de points d'entrée pour l'utilisateur.

**Deuxième élément : le lanceur PowerShell**

- `launch.ps1` reçoit le profil choisi.
- Il lit `launcher.conf`.
- Il récupère le chemin du jeu.
- Il vérifie les fichiers nécessaires.
- Il appelle `vodka.exe`.

**Troisième élément : le programme VODKA**

- `vodka.exe` est le programme utilisé pour les commandes VODKA.
- Il reçoit le chemin de l'exécutable du jeu.
- Il reçoit également le profil demandé.

Le fichier `launcher.conf` permet de modifier le chemin du jeu sans devoir modifier les scripts CMD ou PowerShell.

Au final, les deux profils partagent la même configuration et le même lanceur PowerShell. Seul le fichier CMD démarré par l'utilisateur change.

### Vérifications nécessaires avant utilisation

Les commandes et paramètres VODKA repris dans cette procédure (`run`, `--execute`, `--console`, `prepare-shaders`, `series-s` et `series-x`) proviennent de la configuration fournie. Leur prise en charge par la version installée de VODKA doit être confirmée.

Le nom `game_scarlett_master.exe` doit également être vérifié dans le dossier du jeu avant le lancement.