# Kubernetes — Orchestrer et déployer des conteneurs

> **Support de formation · 3 jours / 21 h · 11 stagiaires · niveau débutant**
> Programme 1.2 — des fondamentaux Docker jusqu'au déploiement et à la supervision sur Kubernetes.

---

## 📚 Comment utiliser ce support

Ce dépôt contient **19 labs** et **un atelier**, une **application fil rouge** (TaskFlow) et les **évaluations**.
Chaque lab suit la même structure :

| Section | Contenu |
|---|---|
| 🎯 **Objectifs** | ce que vous saurez faire à la fin du lab |
| **1. Mise en situation** | le besoin ou l'incident de l'équipe TaskFlow, et l'environnement du lab |
| **2. Notions théoriques** | chaque notion expliquée, avec tableaux comparatifs et figures |
| **3. Énoncé** | la liste des tâches à réaliser |
| **4. Réalisation pas à pas** | les étapes : explication du concept → prédiction → fichiers et commandes → résultat attendu → lecture du résultat |
| **5. Exercice** | une mission de diagnostic et un défi en autonomie, avec des questions |
| **6. Nettoyage** | remettre le cluster en état pour la suite |
| 📌 **À retenir** | la synthèse en tableaux |

### Les repères visuels

| Repère | Signification |
|---|---|
| 🖥️ **Commandes** | commandes à taper (copier-coller autorisé, mais lisez-les) |
| 📄 **Fichier** | fichier à créer ; il existe aussi dans le dossier `manifestes/` du lab |
| ✅ **Résultat attendu** | ce que vous devez observer |
| ❌ **Résultat attendu (voulu)** | une erreur provoquée volontairement, pour apprendre à la reconnaître |
| 🔍 **Lecture du résultat** | l'interprétation : ✅ attendu · ❌ échec · ⚠️ point de vigilance · ℹ️ information |
| `[!IMPORTANT]` 🔮 **Prédiction** | écrivez votre réponse **avant** d'exécuter, puis comparez |
| `[!NOTE]` | un complément pour comprendre |
| `[!TIP]` | un raccourci, une bonne pratique |
| `[!WARNING]` | un piège classique |
| `[!CAUTION]` | une action destructrice (suppression de données) |
| ⭐ **Bonus** | partie facultative si le temps manque |

> [!NOTE]
> **Deux éditions** : l'édition **formateur** contient en plus, dans chaque lab, un fichier `CORRIGE-FORMATEUR.md`
> (réponses aux prédictions, résolution des missions, solutions des défis), le `guide-formateur/` et les outils de
> génération (`tools/`). L'édition **participant** n'en contient aucun.

---

## 🗂️ Organisation du dépôt

```text
Kub_participant/
├── README.md                  ← vous êtes ici
├── Vagrantfile                ← VM de formation prête à l'emploi (vagrant up)
├── setup/                     ← scripts d'installation du poste
│   ├── 01-install-docker.sh
│   ├── 02-install-k8s-tools.sh
│   ├── 03-start-cluster.sh
│   ├── check-env.sh
│   └── cleanup.sh
├── app-fil-rouge/             ← application TaskFlow (API Python + frontend Nginx)
├── jour-1/                    ← LAB-01 à LAB-05 : Docker
├── jour-2/                    ← LAB-06 à LAB-10 : Compose, orchestrateurs, premiers pas Kubernetes
├── jour-3/                    ← LAB-11 à LAB-19 : Kubernetes en pratique
├── evaluations/               ← quiz de demi-journée, QCM final, grille d'évaluation pratique
├── guide-formateur/           ← (édition formateur) déroulé, pièges, réponses aux checkpoints
└── tools/                     ← (édition formateur) extraction des manifestes, édition participant
```

> [!NOTE]
> **Deux éditions** : ce dépôt est l'édition **formateur** (solutions incluses). L'édition **participant**, sans solutions ni guide,
> se génère avec `python3 tools/build_editions.py`.

---

## 🧭 Le fil rouge : TaskFlow

Tout au long de la formation, on fait vivre **la même application** : une liste de tâches.

```mermaid
flowchart LR
    U([👤 Navigateur]) -->|:8080| F[frontend<br/>Nginx]
    F -->|/api/| A[api<br/>Python Flask]
    A -->|tâches| D[(db<br/>PostgreSQL)]
    A -->|compteur de visites| C[(cache<br/>Redis)]
```

| Jour | Ce qu'on fait avec TaskFlow |
|---|---|
| Jour 1 | On construit l'image de l'API, on la versionne, on stocke ses données dans un volume |
| Jour 2 | On lance les 4 services d'un coup avec Docker Compose, on fait une mise à jour v1 → v2 |
| Jour 3 | On déploie TaskFlow sur Kubernetes : Deployments, Services, Ingress, probes, autoscaling, supervision |

L'API affiche toujours **sa version** et **le nom du conteneur qui répond** : c'est ce qui permet de *voir*
le load-balancing, le scaling et les mises à jour progressives.


---

## 💻 Environnement technique

Chaque poste (ou binôme) dispose d'**une VM Ubuntu 22.04 / 24.04 — 4 vCPU, 8 Go de RAM, 40 Go de disque**.

```mermaid
flowchart TB
    subgraph VM["🖥️ VM Ubuntu (4 vCPU / 8 Go)"]
        D[Docker Engine]
        subgraph MK["Cluster Minikube (driver docker, CNI Calico)"]
            CP["minikube<br/>control-plane"]
            W1["minikube-m02<br/>worker"]
            W2["minikube-m03<br/>worker"]
        end
        D --- MK
    end
    K[kubectl] --> CP
```

- **Jour 1 et matin du jour 2** : Docker et Docker Compose directement sur la VM.
- **À partir du LAB-09** : un cluster Minikube de **3 nœuds** (chaque nœud est un conteneur Docker).

### Installation avec Vagrant (recommandé)

Le `Vagrantfile` à la racine du kit crée la VM et l'installe entièrement : Docker, Compose, kubectl, Minikube, Helm,
images des labs, kit copié dans `~/Kub_participant`, le chemin utilisé par les labs. Prérequis sur le poste : **VirtualBox 7** (ou VMware Workstation)
et **Vagrant 2.3+**, 8 Go de RAM libres pour la VM.

```bash
# Se placer dans le dossier décompressé, qui contient le Vagrantfile
cd Kub_participant

# Créer et installer la VM (20 à 30 min la première fois)
vagrant up

# Se connecter à la VM, puis : cd ~/Kub_participant
vagrant ssh
```

| Besoin | Commande |
|---|---|
| Poste limité (cluster d'un seul nœud) | `VM_MEMORY=6144 vagrant up` |
| Tout préparer la veille, cluster compris | `START_CLUSTER=1 vagrant up` |
| Démarrer le cluster sur une VM existante | `vagrant provision --provision-with cluster` |
| Miroir Docker Hub de la salle | `REGISTRY_MIRROR=http://10.0.0.5:5000 vagrant up` |
| Arrêter / supprimer la VM | `vagrant halt` / `vagrant destroy -f` |

Dans les labs, `utilisateur@IP-VM` devient **`vagrant@192.168.56.10`**. Les ports publiés par Docker s'ouvrent
directement depuis le navigateur du poste (`http://192.168.56.10:8080`). Pour un port qui n'écoute que dans la VM
(dashboard du LAB-09, Grafana du LAB-17), on crée un tunnel avec `vagrant ssh -- -L <port>:<adresse>:<port>`,
par exemple `vagrant ssh -- -L 30300:192.168.49.2:30300` pour Grafana (`192.168.49.2` = `minikube ip`).

### Installation manuelle (VM Ubuntu existante)

```bash
# Décompresser le kit dans ~/Kub_participant, le chemin utilisé par les labs
unzip Kub_participant.zip -d ~

# Installer Docker (puis se déconnecter et se reconnecter)
cd ~/Kub_participant/setup
bash 01-install-docker.sh

# Installer kubectl, minikube et helm
bash 02-install-k8s-tools.sh

# Vérifier l'environnement : tout doit être vert
bash check-env.sh

# Démarrer le cluster plus tard, pendant le LAB-09 :
# bash 03-start-cluster.sh
```


---

## ✅ Évaluation

| Quand | Quoi | Fichier |
|---|---|---|
| Fin de chaque demi-journée | Quiz de 8 questions (auto-correction collective) | `evaluations/quiz-*.md` |
| Pendant les labs | Prédictions, lectures de résultats et missions de diagnostic | observation du formateur |
| Fin du jour 3 | Cas pratique intégratif (LAB-19) | `evaluations/grille-evaluation-pratique.md` |
| Fin du jour 3 | QCM final de 25 questions | `evaluations/QCM-final.md` |
# Kub_participant
