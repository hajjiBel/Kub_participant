
# -*- mode: ruby -*-
# vi: set ft=ruby :
# =============================================================================
# Vagrantfile — Formation Kubernetes : orchestrer et déployer des conteneurs
# (3 jours, 21 h, LAB-01 à LAB-19)
#
# Une VM Ubuntu 24.04 par stagiaire, prête pour toute la formation :
#   - Docker Engine et Docker Compose
#   - kubectl, Minikube et Helm
#   - Images des labs pré-téléchargées
#   - Kit de formation dans ~/Kub_participant
#
# Commandes :
#   vagrant up
#   vagrant ssh
#   vagrant provision --provision-with cluster
#   vagrant halt
#   vagrant destroy -f
#
# Variables facultatives :
#   VM_CPUS=4
#   VM_MEMORY=8192
#   VM_IP=192.168.56.10
#   VM_BOX=bento/ubuntu-24.04
#   VM_TIMEZONE=Europe/Paris
#   START_CLUSTER=1
#   SKIP_PREPULL=1
#   REGISTRY_MIRROR=http://10.0.0.5:5000
# =============================================================================

Vagrant.require_version ">= 2.3.0"

BOX           = ENV.fetch("VM_BOX", "bento/ubuntu-24.04")
CPUS          = Integer(ENV.fetch("VM_CPUS", "4"))
MEMORY        = Integer(ENV.fetch("VM_MEMORY", "8192"))
VM_IP         = ENV.fetch("VM_IP", "192.168.56.10")
TIMEZONE      = ENV.fetch("VM_TIMEZONE", "Europe/Paris")
MIRROR        = ENV.fetch("REGISTRY_MIRROR", "").strip.chomp("/")
START_CLUSTER = ENV["START_CLUSTER"] == "1"
PREPULL       = ENV["SKIP_PREPULL"] != "1"

# Minikube : 3 nœuds de 2 Go.
NODES = MEMORY >= 8000 ? 3 : 1

HOME_DIR = "/home/vagrant"
KIT      = "#{HOME_DIR}/Kub_participant"

def as_vagrant(cmd)
  "set -e\nsudo -iu vagrant bash -c '#{cmd}'\n"
end

# Configuration Docker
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

  # ---------------------------------------------------------------------------
  # 1. Box Ubuntu 24.04
  # ---------------------------------------------------------------------------

  config.vm.box = BOX
  config.vm.box_architecture = "amd64"
  config.vm.box_version = "202510.26.0"

  config.vm.hostname = "k8s-formation"
  config.vm.boot_timeout = 600

  # Réseau privé
  config.vm.network "private_network", ip: VM_IP

  # Dossier partagé
  config.vm.synced_folder ".", "/vagrant"

  # ---------------------------------------------------------------------------
  # 2. Configuration VirtualBox
  # ---------------------------------------------------------------------------

  config.vm.provider "virtualbox" do |vb|
    vb.name   = "k8s-formation"
    vb.cpus   = CPUS
    vb.memory = MEMORY
    vb.gui    = false

    vb.customize [
      "modifyvm", :id,
      "--natdnshostresolver1", "on"
    ]
  end

  # Support VMware si nécessaire
  config.vm.provider "vmware_desktop" do |vm|
    vm.gui = false
    vm.vmx["displayname"] = "k8s-formation"
    vm.vmx["numvcpus"] = CPUS.to_s
    vm.vmx["memsize"] = MEMORY.to_s
  end

  # ---------------------------------------------------------------------------
  # 3. Système : fuseau horaire, disque et noyau
  # ---------------------------------------------------------------------------

  config.vm.provision "systeme", type: "shell", inline: <<~SHELL
    set -euo pipefail

    echo "==> Fuseau horaire : #{TIMEZONE}"
    timedatectl set-timezone "#{TIMEZONE}"

    echo "==> Extension du disque LVM"
    lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv >/dev/null 2>&1 || true
    df -h / | tail -1

    echo "==> Désactivation des mises à jour automatiques"
    systemctl disable --now apt-daily.timer apt-daily-upgrade.timer unattended-upgrades.service 2>/dev/null || true

    if [ -d /etc/needrestart/conf.d ]; then
      echo "\\$nrconf{restart} = 'a';" > /etc/needrestart/conf.d/90-formation.conf
    fi

    echo "==> Configuration des limites du noyau"
    cat > /etc/sysctl.d/99-formation-k8s.conf <<'EOF'
    fs.inotify.max_user_instances = 1024
    fs.inotify.max_user_watches = 1048576
    EOF

    sysctl --system >/dev/null

    echo "==> Message d'accueil"
    cat > /etc/motd <<'EOF'

    Formation Kubernetes — orchestrer et déployer des conteneurs
    ------------------------------------------------------------
    Supports      : ~/Kub_participant
    Vérification  : bash ~/Kub_participant/setup/check-env.sh
    Cluster       : bash ~/Kub_participant/setup/03-start-cluster.sh
    Navigateur    : http://#{VM_IP}:<port>

    EOF
  SHELL

  # ---------------------------------------------------------------------------
  # 4. Copie du kit dans ~/Kub_participant
  # ---------------------------------------------------------------------------

  config.vm.provision "kit", type: "shell", inline: <<~SHELL
    set -euo pipefail

    if [ ! -f /vagrant/setup/01-install-docker.sh ]; then
      echo "ERREUR : setup/01-install-docker.sh introuvable."
      exit 1
    fi

    if [ -d "#{KIT}" ]; then
      echo "==> #{KIT} existe déjà : conservé tel quel"
    else
      echo "==> Copie du kit dans #{KIT}"

      mkdir -p "#{KIT}"
      tar --exclude=.vagrant --exclude=Vagrantfile -C /vagrant -cf - . | tar -C "#{KIT}" -xf -

      find "#{KIT}" -type f \\( \
        -name '*.sh' -o -name '*.yaml' -o -name '*.yml' \
        -o -name '*.py' -o -name '*.md' -o -name '*.conf' \
        -o -name '*.txt' -o -name '*.html' -o -name '*.env' \
        -o -name '.env*' -o -name 'Dockerfile*' \
      \\) -exec sed -i 's/\\r$//' {} +

      find "#{KIT}" -name '*.sh' -exec chmod +x {} +
      chown -R vagrant:vagrant "#{KIT}"
    fi
  SHELL

  # ---------------------------------------------------------------------------
  # 5. Installation Docker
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
  # 6. Installation kubectl, Minikube et Helm
  # ---------------------------------------------------------------------------

  config.vm.provision "outils", type: "shell",
    inline: as_vagrant("cd #{KIT}/setup && bash 02-install-k8s-tools.sh")

  # ---------------------------------------------------------------------------
  # 7. Pré-téléchargement des images Docker
  # ---------------------------------------------------------------------------

  config.vm.provision "images", type: "shell",
    run: (PREPULL ? "once" : "never"),
    inline: as_vagrant("cd #{KIT}/setup && bash 04-prepull-images.sh docker")

  # ---------------------------------------------------------------------------
  # 8. Cluster Minikube facultatif
  # ---------------------------------------------------------------------------

  config.vm.provision "cluster", type: "shell",
    run: (START_CLUSTER ? "once" : "never"),
    inline: as_vagrant(
      "cd #{KIT}/setup && NODES=#{NODES} REGISTRY_MIRROR=#{MIRROR} bash 03-start-cluster.sh " \
      "&& bash 04-prepull-images.sh cluster"
    )

  # ---------------------------------------------------------------------------
  # 9. Vérification de l'environnement
  # ---------------------------------------------------------------------------

  config.vm.provision "verification", type: "shell",
    run: "always",
    inline: as_vagrant("bash #{KIT}/setup/check-env.sh")

  # ---------------------------------------------------------------------------
  # 10. Message final
  # ---------------------------------------------------------------------------

  config.vm.post_up_message = <<~MSG
    VM de formation Kubernetes prête.

      Connexion   : vagrant ssh
      Supports    : ~/Kub_participant
      Navigateur  : http://#{VM_IP}:<port>
      Fuseau      : #{TIMEZONE}
      Cluster     : #{NODES} nœud(s) Minikube

    Pour démarrer le cluster :
      bash ~/Kub_participant/setup/03-start-cluster.sh
  MSG

end
