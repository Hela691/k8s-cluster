Vagrant.configure("2") do |config|
  # Box Ubuntu 20.04 LTS
  config.vm.box = "ubuntu/focal64"
  config.vm.boot_timeout = 800

  # Dossier synchronisé Windows ↔ VM
  config.vm.synced_folder "./", "/vagrant"

  # Définition des nœuds
  nodes = [
    { hostname: "k8s-master", ip: "192.168.56.10", cpus: 2, memory: 4096 },
    { hostname: "k8s-worker1", ip: "192.168.56.11", cpus: 2, memory: 2048 },
    { hostname: "k8s-worker2", ip: "192.168.56.12", cpus: 2, memory: 2048 }
  ]

  nodes.each do |node|
    config.vm.define node[:hostname] do |node_config|
      node_config.vm.hostname = node[:hostname]
      node_config.vm.network :private_network, ip: node[:ip]

      # Configuration VirtualBox
      node_config.vm.provider "virtualbox" do |vb|
        vb.cpus = node[:cpus]
        vb.memory = node[:memory]
      end

      # Provisionnement Ansible directement dans la VM
      node_config.vm.provision "ansible_local" do |ansible|
        ansible.playbook = "/vagrant/setup_k8s.yml"
        ansible.extra_vars = {
          node_role: node[:hostname].include?("master") ? "master" : "worker" ,
          master_ip: node[:ip]  
        }
        # Installer Ansible si nécessaire
        ansible.install = true
      end
    end
  end
end
