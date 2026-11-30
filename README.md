# linux_configs
List of my linux configs

## Using stow
use
```bash
stow -t ~/ dotfiles
```

Zsh puts `~/.local/bin` on `PATH` before loading plugins and keeps each
directory only once when you reload `.zshrc`.

## Recreate the setup with Ansible

From a machine with Ansible installed, run the playbook against the
Ubuntu/Debian-based target:

```bash
ansible-playbook -i 'target-host,' ansible/setup.yml --ask-become-pass
```

The playbook installs the listed distro packages and Atuin, clones this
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

## Inventory examples

[`ansible/examples/inventory.yaml`](ansible/examples/inventory.yaml) starts
with a plain hostname, then shows inventory tags, SSH options, and groups.
Preview the examples without connecting to any hosts:

```bash
ansible-inventory -i ansible/examples/inventory.yaml --graph
```

Adapt the entries you need in your local `ansible/inventory.yaml`.

## Strata maintenance

```bash
ansible-playbook -i ansible/inventory.yaml ansible/strata-maintenance.yaml
```

Only hosts with `strata` in their inventory `tags` list receive maintenance.
On those hosts the playbook stops Strata, updates it, and launches the
Swift-Large preset as a transient systemd service. Check its output with
`journalctl -u strata-launch.service` on the host.

## Useful tips
`fzf kill -9 **<TAB>` to kill a process using fzf

## Vim
- Markdown files are set to the `markdown` filetype for syntax highlighting.
