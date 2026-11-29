# linux_configs
List of my linux configs

## Using stow
use
```bash
stow -t ~/ dotfiles
```

## Recreate the setup with Ansible

On an Ubuntu/Debian-based target with Ansible installed, add the Flatpak
collection and run the playbook as the target user:

```bash
ansible-galaxy collection install community.general
ansible-playbook -i 'target-host,' ansible/setup.yml --ask-become-pass
```

The playbook installs the listed distro packages and Flatpak app, clones this
repository into `~/linux_configs`, then uses GNU Stow to link `dotfiles/` into
the user's home directory. Existing conflicting config files are not replaced;
move or back them up before running if needed.

To install only Atuin for the SSH user on a target with `curl` and Bash:

```bash
ansible-playbook -i 'target-host,' ansible/setup.yml --tags atuin
```

This uses Atuin's official binary installer without editing shell startup
files. The repo's `.zshrc` already initializes Atuin. Reruns keep the installed
version, history, and sync settings.

## Useful tips
`fzf kill -9 **<TAB>` to kill a process using fzf
