# Cloud-AWS-ECS-EKS

Déploiement automatisé d'une application web conteneurisée sur AWS avec
Terraform, selon deux approches indépendantes :

- **`ECS/`** — Amazon ECS : cluster, service et task definition, derrière un
  Application Load Balancer (listener, target group, security groups), dans
  un VPC dédié avec ses sous-réseaux.
- **`EKS/`** — Amazon EKS : cluster Kubernetes managé (`ben-eks`), rôle IAM du
  cluster, load balancer, dans un VPC dédié avec ses sous-réseaux.
- **`deploy/`** — manifestes Kubernetes à appliquer sur le cluster EKS
  (déploiement nginx et service NodePort).

Chaque stack Terraform (`ECS/` et `EKS/`) est autonome : on choisit l'une ou
l'autre, elles ne se déploient pas ensemble. Les versions sont épinglées dans
`versions.tf` de chaque stack (Terraform >= 1.5.0, provider AWS ~> 5.0).

## Prérequis

- Un compte AWS avec des identifiants configurés localement
  ([configuration de l'AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html)) —
  ne jamais commiter de clé d'accès : les fichiers `.env`, `*.pem`, `*.key`
  et `*.tfvars` sont ignorés par Git.
- [Terraform](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli) >= 1.5.0.
- Pour EKS uniquement : `kubectl` et l'AWS CLI pour configurer l'accès au cluster.

## Utilisation

```shell
cd ECS   # ou : cd EKS
terraform init
terraform plan
terraform apply
```

Variables principales (voir `variables.tf` de chaque stack, valeurs par défaut
fournies) : `region` (défaut `eu-central-1`), `vpc_cidr_block`,
`subnet_cidr_block`, `nombre`. Pour surcharger une valeur, utiliser un fichier
`terraform.tfvars` local (ignoré par Git) ou `-var`.

### Accès au cluster EKS

Une fois la stack `EKS/` appliquée :

```shell
aws eks update-kubeconfig --name ben-eks --region eu-central-1
kubectl get nodes
kubectl apply -f ../deploy/
```

## Nettoyage

Après usage, détruire les ressources AWS créées (dans le dossier de la stack
déployée) :

```shell
terraform destroy
```
