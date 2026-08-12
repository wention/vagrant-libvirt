# Cloud-Init Support for vagrant-libvirt

## Changes Made

### 1. action.rb Modifications

- Added integration of Vagrant core's `CloudInitSetup` action
- Added integration of Vagrant core's `CloudInitWait` action
- These actions are now included in the `action_start` workflow
- Cloud-init is executed after the VM is running and the communicator is available
- Cloud-init completion is waited for before proceeding with other operations

### 2. How It Works

The cloud-init workflow is now integrated as follows:

```
1. VM Creation/Start
2. Wait for Communicator
3. CloudInitSetup (generates ISO with cloud-init configuration)
4. CloudInitWait (waits for cloud-init to complete)
5. Forward Ports & Continue
```

### 3. Configuration Usage

Users can now use cloud-init in their Vagrantfile:

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm"
  
  # Configure cloud-init
  config.vm.cloud_init do |init|
    init.content_type = "text/cloud-config"
    init.inline = <<-CLOUD_INIT
      #cloud-config
      packages:
        - htop
        - vim
      runcmd:
        - apt-get update
    CLOUD_INIT
  end
  
  config.vm.provider :libvirt do |libvirt|
    libvirt.memory = 2048
    libvirt.cpus = 2
  end
end
```

Alternatively, using a file path:

```ruby
config.vm.cloud_init do |init|
  init.content_type = "text/cloud-config"
  init.path = "cloud-config.yml"
end
```

### 4. Key Features

- **First-boot optimization**: Cloud-init ISO is only generated on the first boot by default
- **Sentinel file tracking**: Uses `.vagrant/machines/<name>/libvirt/action_cloud_init` to track completion
- **Configurable behavior**: Set `config.vm.cloud_init_first_boot_only = false` to run on every boot
- **Multiple MIME types supported**: text/cloud-config, text/x-shellscript, text/jinja2, and more
- **ISO caching**: Generated ISO is cached to avoid regeneration on subsequent boots

### 5. Compatibility

- Works with Vagrant 2.4.6 and later (which includes cloud-init support)
- Compatible with all cloud-init supported guest types (Ubuntu, Debian, CentOS, etc.)
- Requires ISO generation capability on the host (mkisofs/xorriso on Linux, hdiutil on macOS, oscdimg on Windows)

### 6. Testing

To test cloud-init support:

```bash
# Basic test with cloud-config
VAGRANT_DEFAULT_PROVIDER=libvirt vagrant up

# Check cloud-init logs in the VM
vagrant ssh
sudo cloud-init status
sudo tail -f /var/log/cloud-init-output.log
```

### 7. Limitations

- DVD/CDROM disk attachment is handled through libvirt's standard disk configuration
- Some guest systems may require additional packages for cloud-init (e.g., `cloud-init` package must be installed in the box)
- Network interface configuration via cloud-init may require additional setup depending on the guest OS

## Integration with Vagrant Core

This implementation leverages the cloud-init support already present in Vagrant core:
- `Vagrant::Action::Builtin::CloudInitSetup` - Prepares and attaches cloud-init ISO
- `Vagrant::Action::Builtin::CloudInitWait` - Waits for cloud-init to complete

These classes handle all the complexity of generating MIME multipart messages, creating ISO files, and managing the lifecycle of cloud-init data.
