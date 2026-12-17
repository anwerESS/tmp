Tu as ce timeout parce que lorsque tu exécutes :

pip install uv

pip essaie de télécharger uv directement depuis le dépôt public pypi.org, dont l'accès direct semble bloqué sur ton poste CA-CIB.

On le voit dans les logs :

Connection to pypi.org timed out. (connect timeout=15)

Le problème est que pip ne récupère pas automatiquement la configuration [tool.uv] de ton fichier pyproject.toml.

1. Installer uv depuis Artifactory CAGIP

Essaie directement cette commande, sans proxy explicite :

python -m pip install uv --index-url https://registry.saas.cagip.group.gca/artifactory/api/pypi/pypi-remote/simple/ --retries 0 -vvv

2. Si ça fonctionne, configurer pip pour cet environnement

python -m pip config --site set global.index-url https://registry.saas.cagip.group.gca/artifactory/api/pypi/pypi-remote/simple/

Vérifie ensuite :

python -m pip config list

Désormais, dans cet environnement virtuel, tu pourras utiliser directement :

python -m pip install uv

3. Installer les dépendances du projet

Une fois uv installé :

uv --version
uv sync

uv utilisera la configuration de ton pyproject.toml, notamment le dépôt Artifactory et les deux fichiers .whl locaux.

4. Pour comprendre la différence

Commande	Configuration utilisée

pip install uv	Configuration pip, PyPI par défaut
pip install -r requirements.txt	Configuration pip et options du fichier requirements
uv sync	Configuration uv du projet et uv.lock s'il existe


Ton environnement virtuel est bien activé, comme l'indique (.venv) sur ta capture. Le blocage actuel concerne l'accès réseau au dépôt.

Commence par tester la commande de l'étape 1. Il reste à confirmer que ton poste dispose bien des accès au dépôt Artifactory CAGIP.