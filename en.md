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
