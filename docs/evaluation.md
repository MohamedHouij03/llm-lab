# Évaluation — Déployer vos modèles par le pipeline, et personnaliser l'interface

**Durée** : 4 à 5 heures, en deux séances · **Prérequis** : voir ci-dessous · **Noté sur 20**, plus 2 points de bonus

## Ce que vous allez faire

Au Lab 6, le modèle affiné a été installé à la main : téléchargement, création dans Ollama, modification de `.env`. Dans un vrai projet, un modèle se déploie comme le code : par un commit, avec des vérifications, et avec la possibilité de revenir en arrière.

Vous allez :

1. créer un **registre de modèles** dans Amazon S3 (parties 1 et 2) ;
2. décrire le modèle à déployer dans un fichier du dépôt, et écrire le script qui le déploie (parties 3 et 4) ;
3. brancher ce script dans le **pipeline** (partie 5) ;
4. entraîner **votre propre assistant** dans Colab, le publier dans le registre et le déployer par un simple commit, puis revenir à l'ancien modèle (parties 6 et 7) ;
5. **personnaliser l'interface** de l'application (partie 8).

```
Colab (entraînement) ──URL d'envoi──▶ S3 : llm-lab-modeles-COMPTE/NOM/VERSION/model.gguf
                                         │
deploy/modele.env (dans le dépôt) ──git push──▶ pipeline, job deploy, sur l'instance :
                                         téléchargement ▶ vérification SHA-256 ▶ ollama create ▶ .env ▶ redémarrage ▶ contrôle
```

> **Connexion lente ?** Cette évaluation reste faisable : aucun gros fichier ne passe par votre connexion. Les modèles circulent entre Google, Hugging Face et AWS. Gardez l'onglet Colab ouvert pendant l'entraînement : en cas de coupure, le calcul continue et vous retrouvez vos variables en rouvrant l'onglet. Si un terminal CloudShell ou Session Manager se ferme, rouvrez-le et relancez la dernière commande.

Chaque étape donne l'action exacte, puis *le résultat attendu en italique*. `COMPTE` est votre numéro de compte AWS à 12 chiffres, `MON-CODE` votre code d'accès, `GITHUB` votre nom de compte GitHub.

## Prérequis

### Vous partez de zéro ?

Faites d'abord la **partie 0**, plus bas : elle reprend, étape par étape, les seules tâches indispensables des labs 0, 3, 4 et 5, en 1 h 30. Les labs 1, 2, 6, 7 et 8 ne sont pas nécessaires ; lisez quand même le Lab 6 si vous avez le temps, il aide à comprendre ce que la partie 5 automatise. Prévoyez alors trois séances au lieu de deux.

### Comptes et outils

- [ ] Un accès à **AWS Academy Learner Lab**, session démarrée (**Start Lab**), console en `us-east-1`.
- [ ] Un compte **GitHub**, et votre dépôt `llm-lab` créé à partir du dépôt du cours, **public**.
- [ ] Un compte **Google**, pour Colab (partie 6). Sans lui, voyez la variante de secours de la partie 6.
- [ ] Un navigateur récent. Aucune installation sur votre poste, et une connexion modeste suffit.

### Labs terminés

- [ ] **Labs 0 à 6** de la formation. Les labs 3 (dépôt ECR `llm-app`), 4 (pile `llm-lab`) et 5 (pipeline et exécuteur) sont indispensables ; le Lab 6 vous fait comprendre ce que la partie 5 automatise. Le Lab 7 (RAG) n'est pas demandé.

### Vérifications à faire avant de commencer

1. **Dans votre dépôt GitHub**, ces trois fichiers existent : `app/connaissances.md`, `finetune/creer_modele.sh` et `.github/workflows/ci-cd.yml`. Sur la page **Settings** > **Actions** > **Runners**, votre exécuteur est **Idle**. Dans l'onglet **Actions**, la dernière exécution est verte.
2. **Dans CloudShell** :

```bash
aws cloudformation describe-stacks --stack-name llm-lab --query "Stacks[0].StackStatus" --output text
aws ecr describe-repositories --query "repositories[].repositoryName" --output text
```

*Attendu : `CREATE_COMPLETE` (ou `UPDATE_COMPLETE`), puis `llm-app`.*

3. **Sur l'instance**, par Session Manager :

```bash
sudo -i
cd /opt/llm
docker compose exec ollama ollama list
df -h /
sudo -u ec2-user git remote get-url origin
```

*Attendu : une ligne `llama3.2:3b` ; au moins 6 Go dans la colonne `Avail` ; l'adresse de votre dépôt, `https://github.com/GITHUB/llm-lab.git`.*

### Si un point manque

| Point manquant | Que faire |
| --- | --- |
| `app/connaissances.md` absent | Votre dépôt date d'avant le 23 novembre 2026 : appliquez la procédure de mise à jour du Lab 7, tableau « Si ça bloque », première ligne |
| `finetune/creer_modele.sh` absent | Même procédure : elle récupère aussi le dossier `finetune` |
| Pas de pipeline, ou exécuteur absent | Refaites le Lab 5 |
| `describe-repositories` ne renvoie pas `llm-app` | `aws ecr create-repository --repository-name llm-app --region us-east-1` |
| Moins de 6 Go libres | `docker image prune -af`, puis vérifiez de nouveau |
| La pile n'existe plus | Refaites le Lab 4, puis le Lab 5 |

### Organisation conseillée

Une session Learner Lab dure 4 heures : prévoyez deux séances. Tout est conservé entre les deux (dépôt, registre S3, modèles sur l'instance) : en reprenant, faites **Start Lab**, redémarrez l'instance, et relevez sa nouvelle adresse dans la console EC2.

| Séance | Parties | Durée |
| --- | --- | --- |
| 0 (si vous partez de zéro) | Partie 0 | 1 h 30 |
| 1 | Prérequis, parties 1 à 5 | 1 h 30 à 2 h |
| 2 | Parties 6 à 9, puis la partie 10 en bonus | 2 h 30 à 3 h |

## Rendu

Créez à la racine de votre dépôt un fichier `RENDU.md`. Au fil des parties, ajoutez-y les captures et réponses demandées, signalées par **📸 Rendu**. Pour ajouter une capture dans l'éditeur web de GitHub, faites-la glisser dans le texte. À la fin, envoyez à l'enseignant l'adresse de votre dépôt.

| Partie | Ce qui est évalué | Points |
| --- | --- | --- |
| 1, 2 | Registre S3 versionné, modèle v1 publié | 3 |
| 3, 4, 5 | Fichiers `deploy/`, pipeline modifié, v1 déployé par le pipeline | 5 |
| 6 | Votre assistant : données, mesures avant et après, publication dans S3 (variante de secours : 1 point) | 4 |
| 7 | v2 déployé par un commit, retour à v1, puis retour à v2 | 3 |
| 8 | Interface personnalisée, test mis à jour | 3 |
| 9 | Questions de synthèse | 2 |
| 10 (bonus) | Bascule directe entre v1 et v2, et réponses de 10.5 | +2, note plafonnée à 20 |

---

## Partie 0 — Partir de zéro : préparer l'environnement

**Seulement si vous n'avez fait aucun lab.** Si vous avez fait les labs 3, 4 et 5, passez directement aux vérifications des prérequis, puis à la partie 1.

Cette partie reprend, étape par étape, les seules tâches indispensables des labs 0, 3, 4 et 5. Comptez 1 h 30. Elle n'est pas notée.

### 0.1 — Ouvrir la console AWS

1. Connectez-vous à AWS Academy et ouvrez le cours **AWS Academy Learner Lab**.
2. Cliquez **Modules**, puis **Launch AWS Academy Learner Lab**. À la première ouverture, acceptez les conditions d'utilisation.
3. Cliquez **Start Lab**, en haut à droite. *Attendu : le point à côté de « AWS » passe du rouge au vert en 1 à 3 minutes.*
4. Notez le budget affiché en haut de la page (« Used $0 of $50 ») et le temps de session restant (4 heures).
5. Cliquez sur **AWS**, à côté du point vert. *Attendu : la console AWS s'ouvre dans un nouvel onglet. Si rien ne s'ouvre, autorisez les fenêtres surgissantes pour ce site.*
6. En haut à droite de la console, vérifiez que la région est **United States (N. Virginia)**, c'est-à-dire `us-east-1`. Sinon, sélectionnez-la dans la liste.

### 0.2 — Créer votre dépôt GitHub

1. Ouvrez le dépôt modèle indiqué par l'enseignant.
2. Cliquez **Use this template**, puis **Create a new repository**.
3. Dans **Repository name**, saisissez `llm-lab`. Choisissez **Public**. Cliquez **Create repository**. *Attendu : votre dépôt `GITHUB/llm-lab` contient les dossiers `app`, `infra`, `pipeline` et `tests`.*
4. Cliquez le bouton vert **Code** et copiez l'adresse HTTPS dans un fichier de notes : `https://github.com/GITHUB/llm-lab.git`.

Le dépôt doit être **public** : l'instance le clonera sans mot de passe à l'étape 0.5.

### 0.3 — Ouvrir CloudShell

1. Dans la console AWS, cliquez l'icône **CloudShell** (un terminal, dans la barre du haut). *Attendu : un terminal s'ouvre en bas de page en moins d'une minute.*
2. Tapez la commande suivante.

```bash
aws sts get-caller-identity
```

*Attendu : un bloc de ce type. Le champ `Arn` contient `voclabs`.*

```json
{
    "UserId": "AROA...:user1234567=Votre_Nom",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/voclabs/user1234567=Votre_Nom"
}
```

3. Notez le numéro `Account` à 12 chiffres.

### 0.4 — Créer le dépôt d'images ECR

Le pipeline range dans ce dépôt d'images chaque version de l'application. Dans CloudShell :

```bash
aws ecr create-repository --repository-name llm-app --region us-east-1
```

*Attendu : un JSON contenant `"repositoryUri": "COMPTE.dkr.ecr.us-east-1.amazonaws.com/llm-app"`.*

### 0.5 — Déployer la pile

1. Ouvrez **CloudShell** et clonez votre dépôt. Remplacez `GITHUB`.

```bash
git clone https://github.com/GITHUB/llm-lab.git && cd llm-lab
```

2. Déployez la pile. Remplacez `GITHUB` et `MON-CODE`.

```bash
aws cloudformation deploy --stack-name llm-lab \
  --template-file infra/stack.yaml \
  --parameter-overrides AccessCode=MON-CODE \
      RepoUrl=https://github.com/GITHUB/llm-lab.git
```

*Attendu après 40 secondes environ : `Successfully created/updated stack - llm-lab`.*

3. Affichez l'adresse du service.

```bash
aws cloudformation describe-stacks --stack-name llm-lab \
  --query "Stacks[0].Outputs" --output table
```

*Attendu : deux lignes, `InstanceId` et `Url`.*

### 0.6 — Suivre l'installation automatique

La pile est « créée » dès que l'instance démarre, mais le script de démarrage travaille encore : Docker, clonage du dépôt, construction de l'image, téléchargement d'Ollama et du modèle. Pendant le test, le service était prêt **4 minutes 30** après la création de la pile.

1. Console EC2 > instance `llm-lab` > **Connect** > **Session Manager** > **Connect**.
2. Suivez le journal.

```bash
sudo tail -f /var/log/llm-lab-setup.log
```

*Attendu : le journal défile, puis se termine par les lignes `verifying sha256 digest`, `writing manifest` et `success`. Quittez avec Ctrl+C.*

3. Ouvrez l'`Url` de l'étape 0.5 dans le navigateur, en `http://`. Saisissez votre code d'accès en haut à droite, puis posez une question. *Attendu : la page de discussion répond, sans que vous ayez tapé une seule commande d'installation.*

### 0.7 — Installer l'exécuteur GitHub sur l'instance

1. GitHub > votre dépôt `llm-lab` > **Settings** > **Actions** > **Runners** > **New self-hosted runner**. Choisissez **Linux** et **x64**. Gardez la page ouverte.
2. Connectez-vous à l'instance `llm-lab` par Session Manager, puis prenez l'identité `ec2-user`.

```bash
sudo -iu ec2-user
```

*Attendu : l'invite devient `[ec2-user@ip-... ~]$`.*

3. Copiez-collez, une par une, les commandes du bloc **Download** de la page GitHub. La commande de vérification qui contient `shasum -a 256 -c` répond `shasum: command not found` : ce programme n'existe pas sur Amazon Linux 2023. Ignorez cette erreur, ou remplacez `shasum -a 256 -c` par `sha256sum -c` pour obtenir `OK`.
4. Copiez-collez la commande `./config.sh --url ... --token ...` du bloc **Configure**. Validez chaque question par Entrée pour garder les valeurs par défaut. *Attendu : `Connected to GitHub`, `Runner successfully added` et `Settings Saved`.*
5. Installez l'exécuteur comme service, pour qu'il redémarre avec l'instance.

```bash
sudo ./svc.sh install ec2-user
sudo ./svc.sh start
```

*Attendu : une ligne `Active: active (running)`. Sur la page **Runners** de GitHub, l'exécuteur apparaît avec l'état **Idle**.*

N'exécutez pas la commande `./run.sh` proposée par GitHub : le service la remplace.

### 0.8 — Activer le pipeline

1. GitHub > ouvrez `pipeline/ci-cd.yml` > bouton **Copy raw file**.
2. Revenez à la racine du dépôt > **Add file** > **Create new file**. Dans le nom, tapez `.github/workflows/ci-cd.yml` : chaque `/` crée un dossier. Collez le contenu.
3. Cliquez **Commit changes...**, puis **Commit changes**, directement sur `main`.
4. Onglet **Actions** : ouvrez l'exécution en cours. *Attendu : la tâche `test` passe au vert en 25 à 35 secondes, puis `deploy` en 15 secondes environ. Dépliez sa dernière étape : elle affiche « Version abc1234 en service », où `abc1234` est l'identifiant de votre commit.*
5. Rechargez l'interface web. *Attendu : l'en-tête affiche la même version à 7 caractères que le pipeline.*

### Point de contrôle de la partie 0

- [ ] La pile `llm-lab` est à l'état `CREATE_COMPLETE`.
- [ ] L'interface web répond à une question, avec votre code d'accès.
- [ ] Votre exécuteur GitHub est **Idle**, et le pipeline est vert.

Faites maintenant les vérifications de la section « Prérequis », puis passez à la partie 1.

---

## Partie 1 — Créer le registre de modèles dans S3

Un **bucket** S3 est un espace de stockage. Son nom doit être unique dans tout AWS : on y met votre numéro de compte. Le **versionnage** conserve chaque version d'un fichier, même remplacé.

1. Ouvrez **CloudShell** (console AWS, icône en haut).
2. Créez le bucket et activez le versionnage.

```bash
REGISTRE=llm-lab-modeles-$(aws sts get-caller-identity --query Account --output text)
aws s3api create-bucket --bucket $REGISTRE --region us-east-1
aws s3api put-bucket-versioning --bucket $REGISTRE --versioning-configuration Status=Enabled
aws s3api get-bucket-versioning --bucket $REGISTRE
```

*Attendu : un bloc avec `"Location": "/llm-lab-modeles-COMPTE"` et `"BucketArn": "arn:aws:s3:::llm-lab-modeles-COMPTE"` après la création, puis `"Status": "Enabled"`.*

3. Console AWS > **S3** > **Buckets**. *Attendu : le bucket `llm-lab-modeles-COMPTE`, en `us-east-1`, avec le versionnage activé dans l'onglet **Properties**.*

**📸 Rendu** : la sortie de `get-bucket-versioning`.

## Partie 2 — Publier la version v1 dans le registre

La version v1 est le modèle de l'école du Lab 6. On le copie dans le registre depuis l'instance, qui a les droits d'écrire dans S3 grâce à son rôle `LabRole`.

1. Connectez-vous à l'instance `llm-lab` par **Session Manager**.

```bash
sudo -i
REGISTRE=llm-lab-modeles-$(aws sts get-caller-identity --query Account --output text)
curl -L -o /opt/llm/v1.gguf "https://drive.usercontent.google.com/download?id=1kQEEPJPb_2AB_degK7UmEkbb0wXiBhPh&export=download&confirm=t"
sha256sum /opt/llm/v1.gguf
```

*Attendu, après une vingtaine de secondes : l'empreinte `08cf3dd18ab37ae4392fb490059ac1f1e30cf8935749f8a8d4a341b1cbf86d36  /opt/llm/v1.gguf`.*

2. Publiez le fichier dans le registre, puis supprimez la copie locale.

```bash
aws s3 cp /opt/llm/v1.gguf s3://$REGISTRE/eps-assistant/v1/model.gguf
rm /opt/llm/v1.gguf
aws s3 ls --recursive --human-readable s3://$REGISTRE/
```

*Attendu, après une vingtaine de secondes : une ligne `upload: …`, puis `1.9 GiB eps-assistant/v1/model.gguf`.*

Le fichier est rangé selon le schéma `NOM/VERSION/model.gguf`. Gardez ce schéma pour toutes vos versions.

**📸 Rendu** : la sortie de `aws s3 ls`.

## Partie 3 — Décrire le modèle dans le dépôt

Le fichier du modèle (2 Go) ne va pas dans Git. Le dépôt contient seulement sa **description** : nom, version, emplacement, empreinte et prompt système.

1. GitHub > votre dépôt > **Add file** > **Create new file**. Nom : `deploy/modele.env`.
2. Collez ce contenu, en remplaçant `COMPTE` par votre numéro de compte :

```
# Modèle déployé par le pipeline. Pour en changer : modifiez ce fichier, puis faites un commit.
MODEL_NOM=eps-assistant
MODEL_VERSION=v1
MODEL_S3=s3://llm-lab-modeles-COMPTE/eps-assistant/v1/model.gguf
MODEL_SHA256=08cf3dd18ab37ae4392fb490059ac1f1e30cf8935749f8a8d4a341b1cbf86d36
SYSTEM_PROMPT="Tu es l'assistant de Polytechnique Sousse (École Polytechnique de Sousse, Tunisie). Réponds en français, de façon concise et exacte. Si tu ne connais pas une information, dis-le et renvoie vers le service admission."
```

3. **Commit changes**. Le pipeline se lance et doit rester vert : il ne lit pas encore ce fichier.

## Partie 4 — Écrire le script de déploiement

1. **Add file** > **Create new file**. Nom : `deploy/deployer_modele.sh`. Collez :

```bash
#!/bin/bash
# Déploie le modèle décrit dans deploy/modele.env.
# Lancé par le pipeline (job deploy), depuis la racine du dépôt, sur l'instance.
set -euo pipefail

source deploy/modele.env
LLM_DIR=${LLM_DIR:-/opt/llm}                  # dossier de l'application sur l'instance
DEPOT=$(pwd)                                  # copie du dépôt préparée par le pipeline
NOM="$MODEL_NOM:$MODEL_VERSION"               # ex. eps-assistant:v1
FICHIER="$LLM_DIR/.modele-en-cours.gguf"      # sur le disque : /tmp est en mémoire vive sur Amazon Linux 2023
trap 'rm -f "$FICHIER"' EXIT                  # en cas d'échec, ne pas laisser 2 Go sur le disque

ollama() { (cd "$LLM_DIR" && docker compose exec -T ollama ollama "$@"); }

echo "== Modèle demandé : $NOM"
if ollama list | grep -q "^$NOM "; then
  echo "Déjà présent dans Ollama : rien à télécharger"
else
  echo "== 1/3 Téléchargement depuis le registre : $MODEL_S3"
  aws s3 cp "$MODEL_S3" "$FICHIER" --no-progress

  echo "== 2/3 Vérification de l'empreinte SHA-256"
  if ! echo "$MODEL_SHA256  $FICHIER" | sha256sum -c -; then
    rm -f "$FICHIER"
    echo "Empreinte différente : fichier corrompu, ou MODEL_SHA256 faux. Déploiement annulé."
    exit 1
  fi

  echo "== 3/3 Création dans Ollama"
  (cd "$LLM_DIR" && docker compose cp "$FICHIER" ollama:/tmp/modele.gguf \
                 && docker compose cp "$DEPOT/finetune/creer_modele.sh" ollama:/tmp/creer_modele.sh \
                 && docker compose exec -T ollama sh /tmp/creer_modele.sh /tmp/modele.gguf "$NOM")
  rm -f "$FICHIER"
fi

echo "== Bascule de l'application sur $NOM"
case "$SYSTEM_PROMPT" in *'"'*) echo "SYSTEM_PROMPT ne doit pas contenir de guillemet double"; exit 1;; esac
sed -i "s|^MODEL=.*|MODEL=$NOM|" "$LLM_DIR/.env"
sed -i '/^SYSTEM_PROMPT=/d' "$LLM_DIR/.env"
printf 'SYSTEM_PROMPT="%s"\n' "$SYSTEM_PROMPT" >> "$LLM_DIR/.env"
echo "Fichier .env mis à jour : l'étape suivante du pipeline redémarre l'application"
```

2. **Commit changes**.
3. Lisez le script et répondez dans `RENDU.md` :
   - Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ? Qu'est-ce que cela apporte pour un retour en arrière ?
   - Que se passe-t-il si `MODEL_SHA256` ne correspond pas au fichier téléchargé ? Le `.env` est-il modifié ?
   - Le modèle est créé sous le nom `eps-assistant:v1`, et non `eps-assistant`. Pourquoi est-ce utile ?

## Partie 5 — Brancher le script dans le pipeline

1. GitHub > ouvrez `.github/workflows/ci-cd.yml` > crayon **Edit**.
2. Remplacez **tout** le contenu par celui-ci. Deux changements par rapport au Lab 5 : une étape « Déployer le modèle », et une vérification qui contrôle aussi le modèle en service.

```yaml
name: ci-cd
on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  test:                       # CI : machine fournie par GitHub, aucun accès à AWS
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - run: pip install -r app/requirements.txt pytest
      - run: pytest -q

  deploy:                     # CD : exécuteur installé sur l'instance EC2, droits = rôle de l'instance
    needs: test
    runs-on: self-hosted
    env:
      AWS_DEFAULT_REGION: us-east-1
    steps:
      - uses: actions/checkout@v5
      - name: Construire l'image et la pousser dans ECR
        run: |
          COMPTE=$(aws sts get-caller-identity --query Account --output text)
          REGISTRE=$COMPTE.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com
          IMAGE=$REGISTRE/llm-app:${GITHUB_SHA::7}
          aws ecr get-login-password | docker login --username AWS --password-stdin $REGISTRE
          docker build -t $IMAGE --build-arg APP_VERSION=${GITHUB_SHA::7} app
          docker push $IMAGE
          echo "IMAGE=$IMAGE" >> $GITHUB_ENV
      - name: Déployer le modèle décrit dans deploy/modele.env
        run: bash deploy/deployer_modele.sh
      - name: Déployer la nouvelle version
        run: |
          cp docker-compose.yml /opt/llm/docker-compose.yml
          sed -i "s|^APP_IMAGE=.*|APP_IMAGE=$IMAGE|" /opt/llm/.env
          cd /opt/llm && docker compose up -d --no-build
      - name: Vérifier que le service répond avec la bonne version et le bon modèle
        run: |
          source deploy/modele.env
          ATTENDU="\"version\":\"${GITHUB_SHA::7}\",\"modele\":\"$MODEL_NOM:$MODEL_VERSION\",\"modele_pret\":true"
          for i in $(seq 1 20); do
            if curl -fs localhost/api/health | grep -q "$ATTENDU"; then
              echo "Version ${GITHUB_SHA::7}, modèle $MODEL_NOM:$MODEL_VERSION en service"; exit 0
            fi
            sleep 3
          done
          echo "Le service ne répond pas avec la version et le modèle attendus :"; curl -s localhost/api/health; exit 1
```

3. **Commit changes**, puis onglet **Actions**. Ouvrez le job `deploy` et dépliez l'étape « Déployer le modèle ». *Attendu, après 2 à 3 minutes pour ce premier déploiement, dont une minute pour cette étape :*

```
== Modèle demandé : eps-assistant:v1
== 1/3 Téléchargement depuis le registre : s3://llm-lab-modeles-COMPTE/eps-assistant/v1/model.gguf
== 2/3 Vérification de l'empreinte SHA-256
/opt/llm/.modele-en-cours.gguf: OK
== 3/3 Création dans Ollama
success
== Bascule de l'application sur eps-assistant:v1
```

*La dernière étape affiche `Version abc1234, modèle eps-assistant:v1 en service`.*

4. Rechargez l'interface web. *Attendu : l'en-tête affiche « eps-assistant:v1 · modèle prêt ». Posez une question sur l'école pour vérifier.*

**📸 Rendu** : l'étape « Déployer le modèle » dépliée, et l'en-tête de l'interface.

## Partie 6 — Entraîner et publier votre propre assistant (v2)

1. Choisissez un sujet qui vous est propre : un club, une association, un métier, un lieu, un loisir. Les informations doivent être exactes et publiques.
2. Ouvrez le notebook Colab depuis le bouton « Open in Colab » de la page d'accueil du dépôt du cours.
3. Suivez les étapes 0 à 6, avec :
   - `SOURCE = "perso"` et un `NOM_MODELE` à vous, par exemple `assistant-robotique` (minuscules, sans espace ni accent) ;
   - **au moins 20 faits** dans `MES_FAITS`, avec leurs 4 formulations et leur question de test, et au moins 3 refus dans `MES_REFUS`.
4. Faites l'étape 7 (fusion, conversion, compression). L'étape 8 est facultative. Sautez l'étape 9 : votre registre remplace Google Drive.
5. Faites l'**étape 10** du notebook, « Publier le modèle dans votre registre S3 », avec la version `v2`. Elle vous fait générer une URL d'envoi dans CloudShell, puis affiche le contenu de `deploy/modele.env` pour votre modèle : copiez-le.

*Attendu : `Envoi : 1.9 Go en … s vers s3://llm-lab-modeles-COMPTE/NOM/v2/model.gguf`.*

6. Dans CloudShell, vérifiez que le registre contient vos deux versions.

```bash
aws s3 ls --recursive --human-readable s3://llm-lab-modeles-$(aws sts get-caller-identity --query Account --output text)/
```

**📸 Rendu** : votre liste `MES_FAITS` (ou un extrait de 10 faits), les rappels avant et après de l'étape 6, et la sortie de `aws s3 ls`.

### Variante de secours, si vous ne pouvez pas utiliser Colab

Si Colab vous refuse la carte graphique, ou si votre compte Google pose problème, demandez l'accord de l'enseignant pour cette variante. Vous publiez comme v2 le modèle de l'école, sous un autre nom. Vous n'entraînez rien : la partie 6 est alors notée sur 1 point au lieu de 4. Les parties 7 à 9 restent notées normalement.

1. Sur l'instance (Session Manager), publiez le fichier sous le nom `assistant-secours`, version `v2` :

```bash
sudo -i
REGISTRE=llm-lab-modeles-$(aws sts get-caller-identity --query Account --output text)
curl -L -o /opt/llm/secours.gguf "https://drive.usercontent.google.com/download?id=1kQEEPJPb_2AB_degK7UmEkbb0wXiBhPh&export=download&confirm=t"
sha256sum /opt/llm/secours.gguf
aws s3 cp /opt/llm/secours.gguf s3://$REGISTRE/assistant-secours/v2/model.gguf
rm /opt/llm/secours.gguf
```

*Attendu, en une trentaine de secondes : la même empreinte qu'en partie 2, `08cf3dd1…`, puis une ligne `upload: …`.*

2. Pour la partie 7, écrivez vous-même `deploy/modele.env`, en remplaçant `COMPTE` :

```
# Modèle déployé par le pipeline. Pour en changer : modifiez ce fichier, puis faites un commit.
MODEL_NOM=assistant-secours
MODEL_VERSION=v2
MODEL_S3=s3://llm-lab-modeles-COMPTE/assistant-secours/v2/model.gguf
MODEL_SHA256=08cf3dd18ab37ae4392fb490059ac1f1e30cf8935749f8a8d4a341b1cbf86d36
SYSTEM_PROMPT="Tu es l'assistant de Polytechnique Sousse (École Polytechnique de Sousse, Tunisie). Réponds en français, de façon concise et exacte. Si tu ne connais pas une information, dis-le et renvoie vers le service admission."
```

Le fichier étant identique à v1, les réponses ne changent pas : la bascule se voit dans l'en-tête, qui passe de « eps-assistant:v1 » à « assistant-secours:v2 », et dans les journaux du pipeline. Sur l'instance, `ollama list` affiche le même identifiant pour les deux modèles : répondez à la question 6 de la partie 9.

## Partie 7 — Déployer v2 par un commit, puis revenir en arrière

1. GitHub > `deploy/modele.env` > **Edit**. Remplacez tout le contenu par celui affiché par l'étape 10 du notebook, puis **Commit changes**. Vérifiez que la dernière ligne se termine bien par un guillemet `"` : il manque souvent à la copie.
2. Onglet **Actions**. *Attendu, après 3 minutes environ : l'étape « Déployer le modèle » télécharge, vérifie (`OK`) et crée `NOM:v2` ; la dernière étape affiche `modèle NOM:v2 en service`.*
3. Rechargez l'interface et posez des questions sur votre sujet. *Attendu : l'en-tête affiche « NOM:v2 », et l'assistant répond selon vos données.*
4. **Retour arrière** : onglet **Actions** > l'exécution du commit de la partie 5 > **Re-run all jobs**. *Attendu : l'étape « Déployer le modèle » affiche `Déjà présent dans Ollama : rien à télécharger`, et l'interface revient à « eps-assistant:v1 » en moins d'une minute.*
5. Relancez de la même façon l'exécution la plus récente pour revenir à v2.

**📸 Rendu** : les deux journaux de « Déployer le modèle » (premier déploiement de v2, puis retour à v1 sans téléchargement), et l'interface avec votre assistant.

## Partie 8 — Personnaliser l'interface

Toutes les modifications se font dans `app/static/index.html`, sur GitHub (crayon **Edit**). Regroupez-les si vous voulez : chaque **Commit changes** redéploie l'application. Après chaque déploiement, rechargez la page avec **Ctrl + F5**.

**Ne modifiez pas** les identifiants `id="…"` (`fil`, `saisie`, `question`, `envoyer`, `code`, `etat`) : le code JavaScript en a besoin.

### 8.1 — La couleur principale

Dans `<style>`, la première ligne définit des **variables CSS**. `--accent` colore vos messages et le bouton. Remplacez `--accent: #2563eb;` par une couleur de votre choix, par exemple `#0f766e` (vert canard), `#7c3aed` (violet), `#b91c1c` (rouge) ou `#ea580c` (orange).

*Attendu : vos messages et le bouton « Envoyer » prennent la nouvelle couleur.*

### 8.2 — Un bandeau coloré avec un sous-titre

1. Remplacez la ligne qui commence par `header {` par :

```css
  header { padding: 12px 16px; border-bottom: 1px solid var(--bord); display: flex; gap: 12px; align-items: center; flex-wrap: wrap; background: var(--accent); color: #fff; }
```

2. Juste sous la ligne `header h1 { … }`, ajoutez :

```css
  header h1 small { font-size: 13px; font-weight: 400; opacity: .8; margin-left: 8px; }
  header input { background: #fff; color: #111; border: 0; }
```

3. Dans le `<h1>` de la page, juste avant `</h1>`, ajoutez un sous-titre : ` <small>l'assistant de l'école</small>`.

*Attendu : un bandeau de la couleur principale, avec le titre, le sous-titre et le champ du code sur fond blanc.*

### 8.3 — Des bulles de discussion

Remplacez les trois lignes `.msg`, `.user` et `.assistant` par :

```css
  .msg { padding: 10px 14px; border-radius: 18px; margin: 8px 0; white-space: pre-wrap; overflow-wrap: anywhere; box-shadow: 0 1px 3px #0002; }
  .user { background: var(--accent); color: #fff; margin-left: 15%; border-bottom-right-radius: 4px; }
  .assistant { border: 1px solid var(--bord); margin-right: 15%; background: #8881; border-bottom-left-radius: 4px; }
```

*Attendu : des bulles plus arrondies, ombrées, avec un coin pointu du côté de leur auteur.*

### 8.4 — Un message d'accueil

Tout en bas du fichier, juste avant la ligne `etat(); setInterval(etat, 15000);`, ajoutez :

```js
bulle('assistant', "Bonjour ! Je réponds à vos questions sur l'école. Saisissez votre code d'accès en haut à droite, puis posez votre question.");
```

Adaptez le texte à votre assistant. *Attendu : ce message s'affiche à l'ouverture de la page. Il n'est pas envoyé au modèle.*

### 8.5 — Le titre de l'onglet, et un test qui casse

1. Remplacez le texte entre `<title>` et `</title>` par `Assistant de PRÉNOM`, puis **Commit changes**.
2. Onglet **Actions**. *Attendu : le job `test` échoue sur `test_page_accueil`, et `deploy` est ignoré : le test vérifiait que la page contient « LLM Lab ».*
3. Corrigez le test : dans `tests/test_api.py`, remplacez `"LLM Lab" in r.text` par `"Assistant de" in r.text`, puis **Commit changes**. *Attendu : le pipeline repasse au vert et déploie votre nouveau titre.*

Un changement voulu de l'application doit s'accompagner de la mise à jour des tests qui le concernent : c'est le rôle de l'intégration continue de vous le rappeler.

### 8.6 — Une modification de votre choix

Faites au moins une modification personnelle. Quelques pistes :

- **la police** : dans `body { … }`, remplacez `system-ui, sans-serif` par `Georgia, serif` ou `"Trebuchet MS", sans-serif` ;
- **le fond** : ajoutez `background: #f8fafc;` dans `body { … }`, et vérifiez le résultat en mode sombre ;
- **le mode sombre** : ajoutez, à la fin du `<style>`, `@media (prefers-color-scheme: dark) { :root { --accent: #14b8a6; } }` ;
- **la largeur** : changez `max-width: 800px` dans `main` et `form` ;
- **un pied de page** : ajoutez une ligne sous le formulaire, avec votre nom et celui de votre assistant.

**📸 Rendu** : une capture de l'interface avant la partie 8 et une après, et le journal du test en échec de 8.5.

## Partie 9 — Questions de synthèse

Répondez dans `RENDU.md`, en quelques lignes chacune.

1. Pourquoi le fichier du modèle n'est-il pas dans le dépôt Git ? Qu'est-ce qui y est à la place ?
2. À quoi sert l'empreinte SHA-256 ? Que se passerait-il si quelqu'un remplaçait le fichier dans S3 sans changer `deploy/modele.env` ?
3. Pourquoi générer une URL d'envoi dans CloudShell, plutôt que de coller des identifiants AWS dans Colab ?
4. Le chemin S3 contient déjà la version (`v1`, `v2`). À quoi sert alors le versionnage du bucket ?
5. Pourquoi le retour à v1 a-t-il été si rapide ? Que faudrait-il prévoir si l'on déployait 20 versions successives ?
6. Variante de secours seulement : pourquoi `ollama list` affiche-t-il le même identifiant pour `eps-assistant:v1` et `assistant-secours:v2` ? Combien de place le second occupe-t-il sur le disque ?

---

## Partie 10 (bonus) — Basculer en direct entre v1 et v2

**Pour ceux qui ont réussi les parties 5 et 7**, avec v1 et v2 déployées. Au lieu de passer par un commit et le pipeline, on bascule l'application d'un modèle à l'autre depuis l'instance, en quelques secondes, et on regarde l'interface changer sans la recharger.

### 10.1 — Afficher sous chaque réponse le modèle qui l'a écrite

1. GitHub > `app/main.py` > **Edit**. Tout en bas, remplacez `headers={"X-Sources": entete})` par :

```python
headers={"X-Sources": entete, "X-Modele": MODEL})
```

2. GitHub > `app/static/index.html` > **Edit**. Remplacez la ligne qui commence par ``m.textContent = `${s.toFixed(1)} s`` par :

```js
    m.textContent = `${s.toFixed(1)} s · ${(reponse.length / s).toFixed(0)} caractères/s · ${r.headers.get('x-modele') || ''}`;
```

3. **Commit changes** après chaque fichier, puis attendez le pipeline vert. *Attendu : sous chaque réponse, la ligne de mesure se termine par le nom du modèle, par exemple `· mon-assistant:v2`.*

### 10.2 — Deux profils de modèle

1. **Add file** > **Create new file** > `deploy/v1.env`. Collez le contenu de `deploy/modele.env` de la partie 3 (celui de `eps-assistant`, version `v1`).
2. **Add file** > **Create new file** > `deploy/v2.env`. Collez le contenu actuel de `deploy/modele.env` (votre v2).
3. **Commit changes**. Le pipeline ne lit que `deploy/modele.env` : rien ne change dans l'application.

### 10.3 — Le script accepte un profil

GitHub > `deploy/deployer_modele.sh` > **Edit**. Remplacez la ligne `source deploy/modele.env` par :

```bash
source "${1:-deploy/modele.env}"              # profil à déployer : deploy/modele.env par défaut
```

**Commit changes**. Sans argument, le script lit toujours `deploy/modele.env` : le pipeline fonctionne comme avant.

### 10.4 — Basculer en direct

1. Ouvrez l'interface web dans un onglet, et gardez-le visible.
2. Dans un autre onglet, connectez-vous à l'instance par **Session Manager**, puis récupérez la dernière version du dossier `deploy` dans `/opt/llm` :

```bash
sudo -i
cd /opt/llm
sudo -u ec2-user git fetch -q
sudo -u ec2-user git checkout -q origin/main -- deploy
ls deploy
```

*Attendu : `deployer_modele.sh  modele.env  v1.env  v2.env`.*

3. Basculez sur v1 :

```bash
bash deploy/deployer_modele.sh deploy/v1.env && docker compose up -d --no-build
```

*Attendu, en 2 à 3 secondes : `Déjà présent dans Ollama : rien à télécharger`, puis `Container llm-app-1 Started`. Sans recharger la page, l'en-tête passe à « eps-assistant:v1 » dans les 15 secondes : la page interroge `/api/health` toutes les 15 secondes.*

4. Posez une question. *Attendu : la réponse se termine par `· eps-assistant:v1`.*
5. Attendez une minute, puis rebasculez sur v2 et reposez la même question :

```bash
bash deploy/deployer_modele.sh deploy/v2.env && docker compose up -d --no-build
```

*Attendu : l'en-tête et la ligne sous la réponse indiquent votre v2.*

Pourquoi attendre une minute ? À chaque redémarrage, l'application recalcule l'index du RAG (environ 40 secondes sur une `t3.large`). Pendant ce calcul, Ollama est occupé, et une nouvelle bascule attend qu'il ait fini : elle peut alors prendre plus d'une minute.

### 10.5 — Bascule directe ou bascule par commit ?

Faites un commit quelconque, par exemple une phrase ajoutée à `RENDU.md`, sans toucher à `deploy/modele.env`, puis regardez le modèle en service après le pipeline.

**📸 Rendu** : deux réponses à la même question, l'une signée v1, l'autre signée v2, et votre réponse à ces questions : quel modèle était en service après ce dernier commit, et pourquoi ? Pourquoi préfère-t-on, en production, la bascule par commit à la bascule directe ?

---

## Si ça bloque

| Symptôme | Remède |
| --- | --- |
| `create-bucket` : `AccessDenied` | Le Learner Lab refuse la création : prévenez l'enseignant |
| `create-bucket` : `BucketAlreadyExists` | Le nom est pris : ajoutez un suffixe, par exemple `llm-lab-modeles-COMPTE-2`, et gardez-le partout |
| CloudShell : `No module named 'boto3'` | `pip3 install --user boto3`, puis relancez la commande |
| Colab : `Échec de l'envoi`, avec `AccessDenied` ou `Request has expired` | L'URL a expiré (une heure) ou a été mal copiée : régénérez-la dans CloudShell |
| « Déployer le modèle » : `fatal error: An error occurred (404)` ou `(403)` | Le chemin `MODEL_S3` est faux, ou le fichier n'est pas dans le registre : comparez avec `aws s3 ls` |
| « Déployer le modèle » : `FAILED` et « Empreinte différente » | `MODEL_SHA256` ne correspond pas : recopiez exactement celle affichée par le notebook ou par `sha256sum` |
| « Déployer le modèle » : `deploy/modele.env: line 6: unexpected EOF while looking for matching` | Le guillemet fermant de `SYSTEM_PROMPT` manque : ajoutez `"` à la fin de la dernière ligne |
| « Déployer le modèle » : `no such file or directory: deploy/modele.env` | Le fichier n'est pas à cet emplacement exact : vérifiez le nom du dossier `deploy` |
| Dernière étape : « Le service ne répond pas avec la version et le modèle attendus » | Lisez le JSON affiché : si `modele_pret` vaut `false`, le modèle n'existe pas dans Ollama (`docker compose exec ollama ollama list` sur l'instance) |
| `No space left on device` | Chaque version occupe 2 Go : supprimez les anciennes avec `docker compose exec ollama ollama rm NOM:VERSION`, et les vieilles images avec `docker image prune -af` |
| Interface inchangée après une modification de style | Le pipeline n'a pas fini, ou le navigateur garde l'ancienne page : **Ctrl + F5** |

## Nettoyage, à la fin du cours

Le registre coûte quelques centimes par mois. Pour le supprimer, avec toutes ses versions, dans CloudShell :

```bash
python3 - llm-lab-modeles-$(aws sts get-caller-identity --query Account --output text) <<'FIN'
import sys, boto3
registre = boto3.resource("s3").Bucket(sys.argv[1])
registre.object_versions.delete()
registre.delete()
print("Registre supprimé")
FIN
```

Un bucket versionné ne peut pas être supprimé par `aws s3 rb --force` : les anciennes versions l'en empêchent.
