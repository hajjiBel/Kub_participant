# -*- mode: ruby -*-
# vi: set ft=ruby :
# =============================================================================
#  Vagrantfile — Formation « Kubernetes : orchestrer et déployer des conteneurs »
#  (3 jours, 21 h, LAB-01 à LAB-19)
#
#  Une VM Ubuntu 24.04 par stagiaire, prête pour toute la formation :
#    - Docker Engine et Docker Compose (jour 1 et matin du jour 2)
#    - kubectl, Minikube et Helm (à partir du LAB-09)
#    - images des labs pré-téléchargées
#    - le kit de formation copié dans ~/Kub_participant
#  Le cluster Minikube (3 nœuds, CNI Calico) est démarré pendant le LAB-09,
#  ou à l'avance avec le provisionneur « cluster » (voir plus bas).
#
#  ► Ce fichier se place à la RACINE du kit (à côté de README.md et de setup/) :
#    les provisionneurs réutilisent les scripts du dossier setup/.
#
#  Commandes
#    vagrant up                                    créer et préparer la VM (20 à 30 min)
#    vagrant ssh                                   se connecter
#    vagrant provision --provision-with cluster    démarrer le cluster à l'avance
#    vagrant halt                                  arrêter la VM (le cluster est conservé)
#    vagrant destroy -f                            supprimer la VM
#
#  Réglages facultatifs (variables d'environnement)
#    VM_CPUS=4  VM_MEMORY=8192           ressources de la VM (8 Go recommandés)
#    VM_IP=192.168.56.10                 adresse de la VM, joignable depuis le poste
#    VM_BOX=bento/ubuntu-24.04           box de base (ou une box préparée, voir le guide formateur)
#    VM_TIMEZONE=Africa/Tunis            fuseau horaire
#    START_CLUSTER=1                     démarrer aussi le cluster pendant « vagrant up »
#    SKIP_PREPULL=1                      ne pas pré-télécharger les images
#    REGISTRY_MIRROR=http://10.0.0.5:5000  miroir Docker Hub de la salle (conseillé à 11 postes)
#
#  Exemples
#    VM_MEMORY=6144 vagrant up           poste limité : le cluster aura 1 seul nœud
#    START_CLUSTER=1 vagrant up          tout préparer la veille, en une commande
#
#  Sous Windows (PowerShell) : $env:VM_MEMORY="6144" ; vagrant up
# =============================================================================

Vagrant.require_version ">= 2.3.0"

BOX           = ENV.fetch("VM_BOX", "bento/ubuntu-24.04")
CPUS          = Integer(ENV.fetch("VM_CPUS", "4"))
MEMORY        = Integer(ENV.fetch("VM_MEMORY", "8192"))
VM_IP         = ENV.fetch("VM_IP", "192.168.56.10")
TIMEZONE      = ENV.fetch("VM_TIMEZONE", "Africa/Tunis")
MIRROR        = ENV.fetch("REGISTRY_MIRROR", "").strip.chomp("/")
START_CLUSTER = ENV["START_CLUSTER"] == "1"
PREPULL       = ENV["SKIP_PREPULL"] != "1"

# Minikube : 3 nœuds de 2 Go. En dessous de 8 Go de RAM, un seul nœud
# (tous les labs fonctionnent ; seule la répartition entre nœuds n'est pas visible).
NODES = MEMORY >= 8000 ? 3 : 1

HOME_DIR = "/home/vagrant"
# Même chemin que dans les labs (cp ~/Kub_participant/...)
KIT      = "#{HOME_DIR}/Kub_participant"

# Exécute une commande en tant qu'utilisateur « vagrant » avec un shell de connexion :
# le groupe docker, ajouté par 01-install-docker.sh, est ainsi actif sans se reconnecter.
def as_vagrant(cmd)
  "set -e\nsudo -iu vagrant bash -c '#{cmd}'\n"
end

# Configuration du daemon Docker : rotation des journaux (+ miroir de registre si fourni)
DAEMON_JSON = begin
  cfg = %(  "log-driver": "json-file",\n  "log-opts": { "max-size": "10m", "max-file": "3" })
  unless MIRROR.empty?
    cfg += %(,\n  "registry-mirrors": ["#{MIRROR}"])
    if MIRROR.start_with?("http://")
      cfg += %(,\n  "insecure-registries": ["#{MIRROR.sub(%r{\Ahttp://}, "")}"])
    end
  end
  "{\n#{cfg}\n}\n"
end

Vagrant.configure("2") do |config|
  config.vm.box          = BOX
  config.vm.hostname     = "k8s-formation"
  config.vm.boot_timeout = 600

  # Réseau privé : depuis le navigateur du poste, http://192.168.56.10:<port>
  config.vm.network "private_network", ip: VM_IP

  # Le kit est visible dans /vagrant ; une copie de travail est faite dans ~/Kub_participant
  config.vm.synced_folder ".", "/vagrant"

  config.vm.provider "virtualbox" do |vb|
    vb.name   = "k8s-formation"
    vb.cpus   = CPUS
    vb.memory = MEMORY
    vb.gui    = false
    # résolution DNS par l'hôte : évite les pannes DNS derrière certains réseaux d'entreprise
    vb.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
  end

  # VMware Workstation / Fusion (plugin vagrant-vmware-desktop) : vagrant up --provider vmware_desktop
  config.vm.provider "vmware_desktop" do |vm|
    vm.gui = false
    vm.vmx["displayname"] = "k8s-formation"
    vm.vmx["numvcpus"]    = CPUS.to_s
    vm.vmx["memsize"]     = MEMORY.to_s
  end

  # ---------------------------------------------------------------------------
  # 1. Système : fuseau horaire, disque, limites du noyau, apt sans interruption
  # ---------------------------------------------------------------------------
  config.vm.provision "systeme", type: "shell", inline: <<~SHELL
    set -euo pipefail
    echo "==> Fuseau horaire : #{TIMEZONE}"
    timedatectl set-timezone "#{TIMEZONE}" || true

    echo "==> Disque : utilisation de tout l'espace disponible (LVM)"
    lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv >/dev/null 2>&1 || true
    df -h / | tail -1

    echo "==> Mises à jour automatiques désactivées (bande passante réservée aux labs)"
    systemctl disable --now apt-daily.timer apt-daily-upgrade.timer unattended-upgrades.service 2>/dev/null || true
    if [ -d /etc/needrestart/conf.d ]; then
      echo "\\$nrconf{restart} = 'a';" > /etc/needrestart/conf.d/90-formation.conf
    fi

    echo "==> Limites du noyau pour Minikube multi-nœuds"
    cat > /etc/sysctl.d/99-formation-k8s.conf <<'EOF'
    # Chaque nœud Minikube est un conteneur qui surveille de nombreux fichiers
    fs.inotify.max_user_instances = 1024
    fs.inotify.max_user_watches = 1048576
    EOF
    sysctl --system >/dev/null

    echo "==> Message d'accueil"
    cat > /etc/motd <<'EOF'

      Formation Kubernetes — orchestrer et déployer des conteneurs
      ------------------------------------------------------------
      Supports      : ~/Kub_participant  (README.md, jour-1, jour-2, jour-3)
      Vérification  : bash ~/Kub_participant/setup/check-env.sh
      Cluster       : bash ~/Kub_participant/setup/03-start-cluster.sh   (LAB-09)
      Navigateur    : http://#{VM_IP}:<port> depuis votre poste

    EOF
  SHELL

  # ---------------------------------------------------------------------------
  # 2. Copie du kit dans ~/Kub_participant (une seule fois : le travail des stagiaires
  #    n'est jamais écrasé). Les fins de ligne Windows (CRLF) sont corrigées.
  # ---------------------------------------------------------------------------
  config.vm.provision "kit", type: "shell", inline: <<~SHELL
    set -euo pipefail
    if [ ! -f /vagrant/setup/01-install-docker.sh ]; then
      echo "ERREUR : setup/01-install-docker.sh introuvable dans /vagrant."
      echo "Placez ce Vagrantfile à la racine du kit de formation, puis relancez : vagrant provision"
      exit 1
    fi
    if [ -d "#{KIT}" ]; then
      echo "==> #{KIT} existe déjà : conservé tel quel"
    else
      echo "==> Copie du kit dans #{KIT}"
      mkdir -p "#{KIT}"
      tar --exclude=.vagrant --exclude=Vagrantfile -C /vagrant -cf - . | tar -C "#{KIT}" -xf -
      find "#{KIT}" -type f \\( -name '*.sh' -o -name '*.yaml' -o -name '*.yml' -o -name '*.py' \\
           -o -name '*.md' -o -name '*.conf' -o -name '*.txt' -o -name '*.html' -o -name '*.env' \\
           -o -name '.env*' -o -name 'Dockerfile*' \\) -exec sed -i 's/\\r$//' {} +
      find "#{KIT}" -name '*.sh' -exec chmod +x {} +
      chown -R vagrant:vagrant "#{KIT}"
    fi
  SHELL

  # ---------------------------------------------------------------------------
  # 3. Docker Engine + Docker Compose (script du kit), puis réglages du daemon
  # ---------------------------------------------------------------------------
  config.vm.provision "docker", type: "shell",
    inline: as_vagrant("cd #{KIT}/setup && bash 01-install-docker.sh")

  config.vm.provision "docker-config", type: "shell", inline: <<~SHELL
    set -euo pipefail
    echo "==> Configuration du daemon Docker"
    mkdir -p /etc/docker
    cat > /etc/docker/daemon.json <<'EOF'
    #{DAEMON_JSON.rstrip}
    EOF
    cat /etc/docker/daemon.json
    systemctl restart docker
  SHELL

  # ---------------------------------------------------------------------------
  # 4. kubectl, Minikube, Helm, autocomplétion et alias « k » (script du kit)
  # ---------------------------------------------------------------------------
  config.vm.provision "outils", type: "shell",
    inline: as_vagrant("cd #{KIT}/setup && bash 02-install-k8s-tools.sh")

  # ---------------------------------------------------------------------------
  # 5. Images des labs (≈ 1,5 Go) : évite 11 téléchargements simultanés en séance
  # ---------------------------------------------------------------------------
  config.vm.provision "images", type: "shell", run: (PREPULL ? "once" : "never"),
    inline: as_vagrant("cd #{KIT}/setup && bash 04-prepull-images.sh docker")

  # ---------------------------------------------------------------------------
  # 6. Cluster Minikube (facultatif) : normalement démarré pendant le LAB-09.
  #    Pour le préparer la veille : vagrant provision --provision-with cluster
  #    (puis, si vous le souhaitez : vagrant ssh -c "minikube stop")
  # ---------------------------------------------------------------------------
  config.vm.provision "cluster", type: "shell", run: (START_CLUSTER ? "once" : "never"),
    inline: as_vagrant("cd #{KIT}/setup && NODES=#{NODES} REGISTRY_MIRROR=#{MIRROR} bash 03-start-cluster.sh " \
                       "&& bash 04-prepull-images.sh cluster")

  # ---------------------------------------------------------------------------
  # 7. Vérification du poste (à chaque « vagrant up »)
  # ---------------------------------------------------------------------------
  config.vm.provision "verification", type: "shell", run: "always",
    inline: as_vagrant("bash #{KIT}/setup/check-env.sh")

  config.vm.post_up_message = <<~MSG
    VM de formation Kubernetes prête.
      Connexion   : vagrant ssh            (supports dans ~/Kub_participant)
      Navigateur  : http://#{VM_IP}:<port>
      Cluster     : #{NODES} nœud(s) Minikube, démarré au LAB-09 (bash ~/Kub_participant/setup/03-start-cluster.sh)
  MSG
end
