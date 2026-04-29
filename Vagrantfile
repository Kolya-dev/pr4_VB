Vagrant.configure("2") do |config|
  
  config.vm.box = "my-debian11"
  
  # Общая папка для VirtualBox (работает "из коробки")
  config.vm.synced_folder ".", "/vagrant"
  
  # File provisioner: копирует файл с рабочего стола в гостевую ОС
  config.vm.provision "file", 
    source: "~/Desktop/hello.txt", 
    destination: "/home/vagrant/hello.txt"
  
  # Shell provisioner: создаёт файл с результатами
  config.vm.provision "shell", inline: <<-SHELL
    echo "Провизия выполнена в $(date)" > /home/vagrant/provision_result.txt
    echo "Содержимое общей папки /vagrant:" >> /home/vagrant/provision_result.txt
    ls -la /vagrant/ >> /home/vagrant/provision_result.txt
    echo "" >> /home/vagrant/provision_result.txt
    echo "Файл hello.txt скопирован?" >> /home/vagrant/provision_result.txt
    ls -la /home/vagrant/hello.txt >> /home/vagrant/provision_result.txt
    chown vagrant:vagrant /home/vagrant/provision_result.txt /home/vagrant/hello.txt
  SHELL
  
  # ПЕРВАЯ ВИРТУАЛЬНАЯ МАШИНА
  config.vm.define "debian1" do |node1|
    node1.vm.hostname = "debian1"
    node1.vm.network "private_network", type: "dhcp"
    
    node1.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 1
    end
  end
  
  # ВТОРАЯ ВИРТУАЛЬНАЯ МАШИНА
  config.vm.define "debian2" do |node2|
    node2.vm.hostname = "debian2"
    node2.vm.network "private_network", type: "dhcp"
    
    node2.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 1
    end
  end
end
