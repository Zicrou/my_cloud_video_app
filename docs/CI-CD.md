# CI/CD du backend

Le workflow `.github/workflows/ci.yml` vérifie chaque pull request et chaque push vers `main`. Il exécute les tests existants et Pint. Un push validé vers `main` déploie ensuite Laravel sur EC2 avec AWS Systems Manager (SSM) et GitHub OIDC, sans clé AWS longue durée ni clé SSH dans GitHub.

## Préparer l’instance EC2

1. Dans IAM, garde `CloudVideoLaravelEC2Role` et ajoute-lui la politique gérée AWS `AmazonSSMManagedInstanceCore` en plus de l’accès S3 déjà configuré.
2. Vérifie que l’instance est visible comme **Managed node** dans Systems Manager → Fleet Manager. L’agent SSM doit être actif et l’instance doit avoir une sortie réseau vers les services AWS.
3. Sur EC2, confirme que le dépôt se trouve dans `/var/www/cloudvideo`, que `git pull` depuis `origin main` fonctionne, et que l’utilisateur de l’agent SSM peut exécuter Composer, Artisan et `sudo systemctl reload` pour PHP-FPM et Nginx.

## Créer l’accès GitHub → AWS

Dans IAM, crée le fournisseur d’identité OIDC `https://token.actions.githubusercontent.com` avec l’audience `sts.amazonaws.com`, puis crée un rôle pour GitHub Actions. La relation de confiance doit limiter l’accès au dépôt `Zicrou/my_cloud_video_app` et à la branche `main` :

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::506813471246:oidc-provider/token.actions.githubusercontent.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:Zicrou/my_cloud_video_app:ref:refs/heads/main"
      }
    }
  }]
}
```

Attache au rôle une politique de permissions comme celle-ci. Remplace `INSTANCE_ID` par l’ID de l’instance EC2; aucun accès ECR n’est requis pour ce déploiement PHP/Nginx.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RunDeployOnSelectedInstance",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ec2:eu-north-1:506813471246:instance/INSTANCE_ID",
        "arn:aws:ssm:eu-north-1::document/AWS-RunShellScript"
      ]
    },
    {
      "Sid": "ReadDeployResult",
      "Effect": "Allow",
      "Action": "ssm:GetCommandInvocation",
      "Resource": "*"
    }
  ]
}
```

## Variables du dépôt GitHub

Dans **Settings → Secrets and variables → Actions → Variables**, ajoute :

| Nom | Valeur |
|---|---|
| `AWS_ROLE_ARN` | ARN du rôle IAM GitHub Actions créé ci-dessus |
| `AWS_REGION` | `eu-north-1` |
| `EC2_INSTANCE_ID` | ID de la nouvelle instance EC2 |
| `DEPLOY_PATH` | `/var/www/cloudvideo` |

Après ces réglages, un push sur `main` lance les vérifications, puis le déploiement. Les migrations sont exécutées avec `--force`.
