Place-toi dans le répertoire du projet qui contient le fichier `requirements.txt`.

### 1. Créer un environnement virtuel

```bash
python -m venv .venv
```

Sous Linux (Pop!_OS) :

```bash
python3 -m venv .venv
```

### 2. Activer l'environnement virtuel

**Windows – PowerShell**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Windows – CMD**

```cmd
.venv\Scripts\activate.bat
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

Une fois activé, tu verras `(.venv)` au début de ton terminal.

### 3. Installer les dépendances

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Vérifier les dépendances installées

```bash
pip list
```

### 5. Désactiver l'environnement virtuel

```bash
deactivate
```

### Résumé pour ton poste Windows (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
pip list
```

**Bonnes pratiques**

- Ajouter `.venv/` dans le `.gitignore`.
- Créer un environnement virtuel par projet.
- Réactiver l'environnement à chaque ouverture d'un nouveau terminal.
- Inutile de recréer l'environnement ou de réinstaller les dépendances à chaque lancement.

- ---


---

---

---


En regardant tes deux captures, je remarque **deux problèmes distincts : le chemin d'installation et la version de Python.**

| | Ta collègue | Toi |
|---|---|---|
| Version Python | 3.13.13 | Apparemment 3.14 |
| Installation | `My_IT_Applications\Python13.13` | `C:\Programmes\Python314` |
| Gestionnaire d'environnement | `uv` | `venv` initialement |

Je remarque également que ta collègue utilise **`uv`**, d'après son fichier `pyvenv.cfg`.

## 1. Est-ce possible de copier Python ?

Techniquement oui, mais je te déconseille de copier manuellement toute l'installation Python. Certains chemins peuvent être enregistrés dans le registre Windows ou dans les exécutables.

De plus, copier Python 3.14 dans un dossier appelé `Python13.13` ne résoudra pas les incompatibilités de versions.

## 2. Vérifie ton installation actuelle

Dans PowerShell, en dehors de l'environnement virtuel :

```powershell
python --version
```

```powershell
python -c "import sys; print(sys.executable)"
```

```powershell
py -0p
```

Vérifie également si tu disposes de `uv` :

```powershell
uv --version
```

## 3. Solution que je te recommande

Si ton entreprise autorise l'installation dans `My_IT_Applications`, installe directement Python 3.13.13 dans ce dossier avec l'installeur officiel ou celui fourni par ton équipe informatique.

Si tu disposes déjà de l'installeur `.exe` approuvé, tu peux lancer l'installation personnalisée depuis PowerShell :

```powershell
$destination = "$env:USERPROFILE\My_IT_Applications\Python13.13"

Start-Process -FilePath ".\python-3.13.13-amd64.exe" `
    -ArgumentList "/passive InstallAllUsers=0 TargetDir=`"$destination`" Include_pip=1 PrependPath=0" `
    -Wait
```

Puis vérifie :

```powershell
& "$env:USERPROFILE\My_IT_Applications\Python13.13\python.exe" --version
```

Tu pourras ainsi conserver Python 3.14 en parallèle.

## 4. Tester l'environnement récupéré

Ton fichier `pyvenv.cfg` pointe déjà vers ton propre utilisateur. Si Python est installé à cet emplacement, tu pourras tester :

```powershell
.\.venv\Scripts\Activate.ps1

python --version

python -c "import sys; print(sys.executable)"

python -c "import uvicorn; print(uvicorn.__version__)"
```

Cela pourrait fonctionner, même si certains exécutables de l'environnement copié restent susceptibles de référencer l'ancien poste.

**À ta place, je chercherais surtout à reproduire exactement l'environnement de ta collègue, avec Python 3.13.13 et `uv`.**

Attention également, l'erreur précédente indiquait un chemin introuvable. Elle ne démontre pas encore un problème de droits administrateur.


---

---

---


Oui, tu peux télécharger et installer directement **Python 3.13.13 depuis le site officiel**, exactement la même version que ta collègue.

### 1. Télécharger Python

- [Page officielle Python 3.13.13](https://www.python.org/downloads/release/python-31313/)
- [Téléchargement direct Windows 64 bits (.exe)](https://www.python.org/ftp/python/3.13.13/python-3.13.13-amd64.exe)

Il s'agit de l'installeur officiel Windows de 27,8 Mo. [Python.org](https://www.python.org/downloads/release/python-31313/?utm_source=chatgpt.com)

### 2. Installation graphique personnalisée

Lance l'exécutable puis :

1. Clique sur **Customize installation**.
2. Laisse `pip` coché.
3. Clique sur **Next**.
4. Décoche `Install for all users`.
5. Dans **Customize install location**, indique :

```text
C:\Users\ut488m\My_IT_Applications\Python13.13
```

6. Clique sur **Install**.

### 3. Ou directement depuis PowerShell

Si cette installation est autorisée sur ton poste professionnel, tu peux automatiser le téléchargement et l'installation avec ce script :

```powershell
$url = "https://www.python.org/ftp/python/3.13.13/python-3.13.13-amd64.exe"

$installer = "$env:TEMP\python-3.13.13-amd64.exe"

$destination = "$env:USERPROFILE\My_IT_Applications\Python13.13"

Invoke-WebRequest -Uri $url -OutFile $installer -ErrorAction Stop

$hash = (Get-FileHash $installer -Algorithm SHA256).Hash

if ($hash -ne "3c9c81d80f91c002ced86d645422d81432c68c7d9b6b0e974768ca2e449a4d00") {
    throw "Le fichier téléchargé est invalide."
}

Start-Process -FilePath $installer `
    -ArgumentList "/passive InstallAllUsers=0 TargetDir=`"$destination`" Include_pip=1 Include_launcher=0 PrependPath=0" `
    -Wait
```

Le script vérifie également l'intégrité du fichier avec son empreinte officielle SHA256. Les options d'installation personnalisée sont supportées par Python. [Python.org](https://www.python.org/downloads/release/python-31313/?utm_source=chatgpt.com)

### 4. Vérifier l'installation

```powershell
& "$env:USERPROFILE\My_IT_Applications\Python13.13\python.exe" --version
```

Résultat attendu :

```text
Python 3.13.13
```

### 5. Retester ton environnement virtuel

Depuis le dossier `SquidAPIGateway` :

```powershell
.\.venv\Scripts\Activate.ps1

python --version

python -c "import sys; print(sys.executable)"

python -c "import uvicorn; print(uvicorn.__version__)"
```

**Bonne nouvelle :** tu as déjà modifié le `home` de ton fichier `pyvenv.cfg` avec le bon chemin cible. Une fois Python installé à cet emplacement, tu pourras tester directement l'environnement récupéré de ta collègue.

Tu peux conserver ton Python 3.14 actuel en parallèle. Inutile de le désinstaller.
