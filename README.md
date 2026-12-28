# GitOps with Argo CD and k3s

Projet portfolio Junior DevOps.

Mise en place d'un flux **GitOps** complet :
- cluster Kubernetes léger (**k3s**)
- **Argo CD** pour le déploiement continu
- application synchronisée automatiquement depuis GitHub

## Architecture

```text
GitHub (gitops-demo)
        ↓
     Argo CD
        ↓
   Cluster k3s
        ↓
   App Nginx (Deployment + Service)

   ObjectifMontrer la capacité à :
installer et utiliser Kubernetes (k3s)
déployer Argo CD
gérer une application via GitOps
synchroniser automatiquement l'état du cluster avec Git
Stack
Vagrant + VirtualBox
Ubuntu 22.04
k3s
Argo CD
GitHub
Déploiement du clusterBashvagrant up
vagrant ssh
curl -sfL https://get.k3s.io | sh -Configurer kubectl :Bashmkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
export KUBECONFIG=~/.kube/configInstallation d'Argo CDBashkubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl patch svc argocd-server -n argocd -p '{"spec":{"type":"NodePort"}}'Mot de passe admin :Bashkubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
echoApplication GitOpsLes manifests sont stockés dans le dépôt :

https://github.com/jouva6/gitops-demoFichiers :
deployment.yaml
service.yaml
Application Argo CD :YAMLapiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx-demo
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/jouva6/gitops-demo.git
    targetRevision: HEAD
    path: .
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: trueTest GitOps
Modifier replicas dans deployment.yaml sur GitHub
Push sur main
Argo CD synchronise automatiquement
Vérifier avec :
Bashkubectl get podsCompétences démontrées
Kubernetes / k3s
Argo CD
GitOps
CI/CD déclaratif
Observabilité de l'état désiré vs état réel
Documentation technique
