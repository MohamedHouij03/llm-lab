# État final, aide et nettoyage

[Sommaire](README.md) · [← Bonus](bonus.md)

## État final attendu de votre dépôt

À la fin, votre dépôt a la même structure que le dépôt de référence de l'enseignant. Par rapport au dépôt du cours, il contient :

| Fichier | Ce qui a changé | Où |
| --- | --- | --- |
| `.github/workflows/ci-cd.yml` | Le pipeline, avec l'étape « Déployer le modèle » et la vérification de la version et du modèle | Étape 3, puis partie 5 |
| `deploy/modele.env` | La description de la version v2 en service | Parties 3 et 7 |
| `deploy/deployer_modele.sh` | Le script de déploiement, qui accepte un profil | Partie 4, puis partie 10 |
| `deploy/v1.env`, `deploy/v2.env` | Les deux profils de modèle | Partie 10 |
| `app/main.py` | L'en-tête `X-Modele` | Partie 10 |
| `app/static/index.html` | Le style, le message d'accueil, le titre `Assistant de PRÉNOM`, le modèle sous chaque réponse | Parties 8 et 10 |
| `tests/test_api.py` | Le test du titre, mis à jour | Partie 8 |
| `app/connaissances.md` | Le paragraphe « Événements » | Étape 5 |
| `RENDU.md` | Vos captures et réponses | Tout au long |
| `rendu/` | Le notebook Colab exécuté | Bonus B seulement |

Les autres fichiers sont identiques à ceux du dépôt du cours. Sur l'instance, `docker compose exec ollama ollama list` affiche notamment `eps-assistant:v1`, votre v2, `eps-assistant` (étape 4), `bge-m3` (étape 5) et `llama3.2:3b`.

## Si ça bloque

| Symptôme | Remède |
| --- | --- |
| Étape 1.2 : `DELETE_FAILED`, ou la commande ne rend pas la main après 10 minutes | Console **CloudFormation** > pile `llm-lab` > **Delete**, puis relancez le bloc |
| Étape 1.3 : le nom `llm-lab` est déjà pris sur votre compte GitHub | Supprimez l'ancien dépôt, ou choisissez un autre nom et utilisez-le partout à la place de `llm-lab` |
| Voie B : le fichier téléchargé fait quelques Ko | Le lien Drive de l'enseignant n'est pas encore partagé, ou Google limite les téléchargements : prévenez l'enseignant |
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

---

[Sommaire](README.md) · [← Bonus](bonus.md)
