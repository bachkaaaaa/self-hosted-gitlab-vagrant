
Vagrant.configure("2") do |config|
  # Specify the base box
  config.vm.box = "ubuntu/focal64"

  # Configure the VM
  config.vm.define "gitlab" do |gitlab|
    # Set hostname
    gitlab.vm.hostname = "gitlab.local"

    # Configure network with private IP and port forwarding
    gitlab.vm.network "private_network", ip: "192.168.56.10"
    gitlab.vm.network "forwarded_port", guest: 80, host: 8080   # GitLab web interface
    gitlab.vm.network "forwarded_port", guest: 22, host: 8022   # SSH access

    # VirtualBox provider settings
    gitlab.vm.provider "virtualbox" do |vb|
      vb.memory = 4096  # GitLab requires at least 4GB RAM
      vb.cpus = 2       # 2 CPUs for better performance
      vb.name = "gitlab-vm"
    end

    # Provisioning script to install GitLab CE
   # gitlab.vm.provision "shell", inline: <<-SHELL
   #   # Update package lists
   #   sudo apt-get update
#
   #   # Install required dependencies
   #   sudo apt-get install -y curl openssh-server ca-certificates tzdata perl
#
   #   # Install Postfix for email notifications (non-interactive)
   #   sudo DEBIAN_FRONTEND=noninteractive apt-get install -y postfix
#
   #   # Add GitLab package repository
   #   curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash
#
   #   # Install GitLab CE
   #   sudo EXTERNAL_URL="http://gitlab.local" apt-get install -y gitlab-ce
#
   #   # Reconfigure GitLab to apply settings
   #   sudo gitlab-ctl reconfigure
#
   #   # Output initial root password
   #   echo "GitLab installed! Access it at http://localhost:8080"
   #   echo "Initial root password:"
   #   sudo cat /etc/gitlab/initial_root_password
   # SHELL
  end
end