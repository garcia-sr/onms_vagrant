# -*- mode: ruby -*-
# vi: set ft=ruby :

opennms_cfg = {
  :vboxname => "onms",
  :hostname => "onms.local",
  :ip       => "192.168.205.100",
  :mem      => "4096",
  :cpu      => "2",
  :timezone => "America/New_York",
  :repo     => "stable",
  :version  => "-latest-", # Use '-latest-' or an archived version like '36.0.6' (normally the same on both VMs)
  :rocky    => "9", # Use 9 or 10
  :java     => "21", # Use 17 or 21 (must be 21 for Horizon 36)
  :postgres => "16" # Use "16" or higher because that is what ONMS requires
}

minion_cfg = {
  :vboxname => "onms-minion",
  :hostname => "minion.local",
  :ip       => "192.168.205.101",
  :mem      => "2048",
  :cpu      => "1",
  :timezone => "America/New_York",
  :repo     => "stable",
  :version  => "-latest-", # Use '-latest-' or an archived version like '36.0.6' (normally the same on both VMs)
  :rocky   => "9", # Use 9 or 10
  :java     => "21", # Use 17 or 21
  :location => "wherever", #Enter whatever location you would like
  :onms_url => "http://#{opennms_cfg[:ip]}:8980/opennms",
  :amq_url  => "failover:tcp://#{opennms_cfg[:ip]}:61616"
}

# Workaround for macOS + VirtualBox 7+: Vagrant (2.4.9 at least) creates host-only
# networks with lower-ip == upper-ip == the subnet address (e.g. 192.168.205.0),
# which macOS's vmnet rejects at boot with "vmnet_start_interface returned 1001
# (VERR_INVALID_PARAMETER)". Vagrant reuses any existing host-only network on the
# same subnet, so make sure one with a valid range exists (or repair a broken one).
def ensure_hostonly_networks(ips, ui, netmask = "255.255.255.0")
  return unless Vagrant::Util::Platform.darwin?
  return if `VBoxManage --version 2>/dev/null`.to_i < 7

  # Parse `VBoxManage list hostonlynets` into one hash per network
  networks = []
  `VBoxManage list hostonlynets`.each_line do |line|
    key, value = line.strip.split(/:\s+/, 2)
    next if value.nil?
    networks << {} if key == "Name"
    networks.last[key] = value if networks.last
  end

  ips.map { |ip| IPAddr.new(ip).mask(netmask) }.uniq.each do |subnet|
    lower = IPAddr.new(subnet.to_i + 1, Socket::AF_INET).to_s           # e.g. .1
    upper = IPAddr.new(subnet.to_range.last.to_i - 1, Socket::AF_INET).to_s # e.g. .254
    net = networks.find { |n| IPAddr.new(n["LowerIP"]).mask(n["NetworkMask"]) == subnet }

    if net.nil?
      index = networks.map { |n| n["Name"][/\Avagrantnet-vbox(\d+)\z/, 1].to_i }.max.to_i + 1
      name = "vagrantnet-vbox#{index}"
      ui.info("Creating host-only network #{name} for #{subnet}/#{netmask} (#{lower}-#{upper})")
      system("VBoxManage", "hostonlynet", "add", "--name", name, "--netmask", netmask,
             "--lower-ip", lower, "--upper-ip", upper, "--enable") or
        raise "Failed to create host-only network #{name}"
      networks << { "Name" => name, "LowerIP" => lower, "NetworkMask" => netmask }
    elsif IPAddr.new(net["LowerIP"]) == subnet
      ui.info("Repairing host-only network #{net["Name"]} range to #{lower}-#{upper}")
      system("VBoxManage", "hostonlynet", "modify", "--name", net["Name"],
             "--lower-ip", lower, "--upper-ip", upper) or
        raise "Failed to repair host-only network #{net["Name"]}"
    end
  end
end

Vagrant.configure("2") do |config|
  config.vm.box_check_update = false
  config.vm.synced_folder ".", "/vagrant", disabled: true

  config.trigger.before [:up, :reload] do |t|
    t.name = "Ensure valid VirtualBox host-only networks"
    t.ruby do |env, machine|
      if machine.provider_name == :virtualbox
        ensure_hostonly_networks([opennms_cfg[:ip], minion_cfg[:ip]], machine.ui)
      end
    end
  end

  if Vagrant.has_plugin?("vagrant-vbguest")
    config.vbguest.auto_update = false
  end

  config.vm.define "opennms" do |o|
    o.vm.box = "bento/rockylinux-#{opennms_cfg[:rocky]}"
    o.vm.hostname = opennms_cfg[:hostname]
    o.vm.provider "virtualbox" do |v|
      v.name = opennms_cfg[:vboxname]
      v.customize [ "modifyvm", :id, "--cpus", opennms_cfg[:cpu] ]
      v.customize [ "modifyvm", :id, "--memory", opennms_cfg[:mem] ]
#      v.default_nic_type = "virtio"
    end
    o.vm.network "private_network", ip: opennms_cfg[:ip]
    o.vm.provision "shell" do |s|
      s.path = "bootstrap-common.sh"
      s.args = [ opennms_cfg[:java], opennms_cfg[:timezone] ]
    end
    o.vm.provision "shell" do |s|
      s.path = "bootstrap-opennms.sh"
      s.args = [ opennms_cfg[:rocky], opennms_cfg[:repo], opennms_cfg[:version], opennms_cfg[:postgres] ]
    end
  end

  config.vm.define "minion" do |m|
    m.vm.box = "bento/rockylinux-#{minion_cfg[:rocky]}"
    m.vm.hostname = minion_cfg[:hostname]
    m.vm.provider "virtualbox" do |v|
      v.name = minion_cfg[:vboxname]
      v.customize [ "modifyvm", :id, "--cpus", minion_cfg[:cpu] ]
      v.customize [ "modifyvm", :id, "--memory", minion_cfg[:mem] ]
#      v.default_nic_type = "virtio"
    end
    m.vm.network "private_network", ip: minion_cfg[:ip]
    m.vm.provision "shell" do |s|
      s.path = "bootstrap-common.sh"
      s.args = [ minion_cfg[:java], minion_cfg[:timezone] ]
    end
    m.vm.provision "shell" do |s|
      s.path = "bootstrap-minion.sh"
      s.args = [ minion_cfg[:rocky], minion_cfg[:repo], minion_cfg[:version], minion_cfg[:location], minion_cfg[:onms_url], minion_cfg[:amq_url] ]
    end
  end

end
