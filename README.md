# Install Server

[![Quality checks](https://github.com/MVladislav/ansible-install-server/actions/workflows/quality.yml/badge.svg)](https://github.com/MVladislav/ansible-install-server/actions/workflows/quality.yml)
[![Ansible Molecule Test](https://github.com/MVladislav/ansible-install-server/actions/workflows/ci.yml/badge.svg)](https://github.com/MVladislav/ansible-install-server/actions/workflows/ci.yml)

- [Install Server](#install-server)
  - [Role Variables](#role-variables)
  - [App list for possible install](#app-list-for-possible-install)
  - [Dependencies](#dependencies)
  - [Example Playbook](#example-playbook)
  - [License](#license)

---

See the [ansible-env-setup playbooks](https://github.com/MVladislav/ansible-env-setup/tree/main/playbooks) for examples of using this role.

Molecule CI scenarios:

- Ubuntu 22.04
- Ubuntu 24.04
- Ubuntu 26.04

CI runs each listed scenario. Run these scenarios locally before applying role changes to real hosts.

## Role Variables

```yml
clients:
  - name: "{{ ansible_user }}"
    dev: true # will used for install additional services per user as (git|zsh|tmux|nvim|python|go|npm)
    updateOrCreate: false # if the user should be updated with below values
    # shell: /bin/bash # optional, else will auto selected depends on installed shells
    # group: 'adm, cdrom, sudo' # optional
    # createhome: true # optional
    # password: # optional
install_server_service_name: "{{ service_name }}"
install_server_git_user: "{{ ansible_user }}"
install_server_git_email: "{{ ansible_user }}"

# some version manually needs to checked and updated
install_server_links_to_check_update:
  # https://snapcraft.io/node
  snap_node_version: 22
  java_version: 21

install_server_config:
  # APT (1) -------------------------------
  apt_base: false
  apt_duf: false
  apt_exa: false
  apt_eza: false
  apt_bat: false
  apt_ncdu: false
  apt_auth_priv: false
  apt_cert: false
  apt_archive: false
  apt_dev: false
  apt_build: false
  apt_libs: false
  # APT (2) -------------------------------
  apt_php: false
  apt_lua: false
  apt_java_jre_headless: false
  apt_java_jdk: false
  apt_java_ant: false
  apt_java_maven: false
  apt_java_gradle: false
  # APT (3) -------------------------------
  apt_snap: false
  apt_qemu_guest_agent: false
  apt_rasp_pi_pkg: false
  apt_vpn_resolvconf: false
  apt_vpn_wireguard: false
  apt_vpn_openvpn: false
  apt_vpn_openconnect: false
  apt_latex: false
  apt_pandoc: false
  apt_john_the_ripper: false
  apt_nmap: false
  # DPKG ----------------------------------
  # dpkg_...: false
  # SNAP ----------------------------------
  snap_juju: false
  snap_maas: false
  snap_microk8s: false
  snap_kubectl: false
  snap_helm: false
  snap_multipass: false
  snap_btop: false
  snap_glow: false
  snap_go: false # NOTE: pks installs depends on clients[...].dev
  snap_httpie: false
  snap_node: false # NOTE: pks installs depends on clients[...].dev
  snap_openjdk: false
  snap_openjfx: false
  snap_ruby: false
  # need to run "rustup default stable"
  snap_rust: false
  snap_shellcheck: false
  snap_john_the_ripper: false
  snap_nmap: false
  # # FLATHUB ----------------------------------
  # flatpak_john_the_ripper: false
  # flatpak_nmap: false
  # OTHER --------------------------------
  inst_git_conf: false # NOTE: depends on clients[...].dev
  inst_fonts: false
  inst_zsh_conf: false # NOTE: depends on clients[...].dev
  inst_tmux_conf: false # NOTE: depends on clients[...].dev
  inst_nvim_conf: false # NOTE: depends on clients[...].dev
  # PYTHON --------------------------------
  apt_python: false # NOTE: pks installs depends on clients[...].dev
  apt_python_pip: false
  apt_python_venv: false
  apt_python_dev: false
  pip_s_tui: false
  pip_virtualenv: false
  pip_ruff: false
  pip_autopep8: false
  pip_black: false
  pip_mypy: false
  pip_pre_commit: false
  pip_uv: false
  pip_openconnect_sso: false
  pip_ansible: false
  # NPM --------------------------------
  npm_typescript: false
  # GO --------------------------------
  go_kompose: false
  go_act: false
```

## App list for possible install

> some of below service installations includes more packages which combined by topic

| App                    | snap | flathub | apt | pip | go  | source/conf | topic       |
| :--------------------- | :--: | :-----: | :-: | :-: | :-: | :---------: | :---------- |
| curl                   |      |         |  x  |     |     |             | base\*      |
| rsync                  |      |         |  x  |     |     |             | base\*      |
| git                    |      |         |  x  |     |     |             | base\*      |
| vim                    |      |         |  x  |     |     |             | base\*      |
| nano                   |      |         |  x  |     |     |             | base\*      |
| duf                    |      |         |  x  |     |     |             | tool\*      |
| exa                    |      |         |  x  |     |     |             | tool\*      |
| eza                    |      |         |  x  |     |     |             | tool\*      |
| bat                    |      |         |  x  |     |     |             | tool\*      |
| ncdu                   |      |         |  x  |     |     |             | tool\*      |
| dirmngr                |      |         |  x  |     |     |             | auth_priv\* |
| gnupg                  |      |         |  x  |     |     |             | auth_priv\* |
| libpam-u2f             |      |         |  x  |     |     |             | auth_priv\* |
| libfido2-dev           |      |         |  x  |     |     |             | auth_priv\* |
| openssl                |      |         |  x  |     |     |             | cert\*      |
| ca-certificates        |      |         |  x  |     |     |             | cert\*      |
| apt-transport-https    |      |         |  x  |     |     |             | cert\*      |
| rar                    |      |         |  x  |     |     |             | archive\*   |
| unrar                  |      |         |  x  |     |     |             | archive\*   |
| zip                    |      |         |  x  |     |     |             | archive\*   |
| p7zip-full             |      |         |  x  |     |     |             | archive\*   |
| xz-utils               |      |         |  x  |     |     |             | archive\*   |
| pigz                   |      |         |  x  |     |     |             | archive\*   |
| jq                     |      |         |  x  |     |     |             | dev\*       |
| iftop                  |      |         |  x  |     |     |             | dev\*       |
| htop                   |      |         |  x  |     |     |             | dev\*       |
| iotop                  |      |         |  x  |     |     |             | dev\*       |
| nvtop                  |      |         |  x  |     |     |             | dev\*       |
| powertop               |      |         |  x  |     |     |             | dev\*       |
| sysstat                |      |         |  x  |     |     |             | dev\*       |
| sysbench               |      |         |  x  |     |     |             | dev\*       |
| smem                   |      |         |  x  |     |     |             | dev\*       |
| iozone3                |      |         |  x  |     |     |             | dev\*       |
| haveged                |      |         |  x  |     |     |             | dev\*       |
| ethtool                |      |         |  x  |     |     |             | dev\*       |
| net-tools              |      |         |  x  |     |     |             | dev\*       |
| iperf3                 |      |         |  x  |     |     |             | dev\*       |
| stress                 |      |         |  x  |     |     |             | dev\*       |
| stress-ng              |      |         |  x  |     |     |             | dev\*       |
| freeglut3-dev          |      |         |  x  |     |     |             | build\*     |
| cmake                  |      |         |  x  |     |     |             | build\*     |
| g++                    |      |         |  x  |     |     |             | build\*     |
| build-essential        |      |         |  x  |     |     |             | build\*     |
| autoconf               |      |         |  x  |     |     |             | build\*     |
| pkg-config             |      |         |  x  |     |     |             | build\*     |
| mesa-utils             |      |         |  x  |     |     |             | build\*     |
| libgl1-mesa-dev        |      |         |  x  |     |     |             | libs\*      |
| libegl1-mesa-dev       |      |         |  x  |     |     |             | libs\*      |
| libgles2-mesa          |      |         |  x  |     |     |             | libs\*      |
| libgles2-mesa-dev      |      |         |  x  |     |     |             | libs\*      |
| libnet1-dev            |      |         |  x  |     |     |             | libs\*      |
| libnet1                |      |         |  x  |     |     |             | libs\*      |
| libpcap0.8-dev         |      |         |  x  |     |     |             | libs\*      |
| libpcap0.8             |      |         |  x  |     |     |             | libs\*      |
| libpcap-dev            |      |         |  x  |     |     |             | libs\*      |
| libssl-dev             |      |         |  x  |     |     |             | libs\*      |
| zlib1g-dev             |      |         |  x  |     |     |             | libs\*      |
| libxml2-dev            |      |         |  x  |     |     |             | libs\*      |
| libxslt1-dev           |      |         |  x  |     |     |             | libs\*      |
| libffi-dev             |      |         |  x  |     |     |             | libs\*      |
| libpq-dev              |      |         |  x  |     |     |             | libs\*      |
| libgirepository1.0-dev |      |         |  x  |     |     |             | libs\*      |
| libgpgme-dev           |      |         |  x  |     |     |             | libs\*      |
| libboost-dev           |      |         |  x  |     |     |             | libs\*      |
| php                    |      |         |  x  |     |     |             | php\*       |
| php-gmp                |      |         |  x  |     |     |             | php\*       |
| php-curl               |      |         |  x  |     |     |             | php\*       |
| php-intl               |      |         |  x  |     |     |             | php\*       |
| php-mbstring           |      |         |  x  |     |     |             | php\*       |
| php-xmlrpc             |      |         |  x  |     |     |             | php\*       |
| php-mysql              |      |         |  x  |     |     |             | php\*       |
| php-gd                 |      |         |  x  |     |     |             | php\*       |
| php-xml                |      |         |  x  |     |     |             | php\*       |
| php-zip                |      |         |  x  |     |     |             | php\*       |
| lua                    |      |         |  x  |     |     |             | dev         |
| jre_headless           |      |         |  x  |     |     |      x      | dev         |
| jdk                    |      |         |  x  |     |     |      x      | dev         |
| ant                    |      |         |  x  |     |     |             | dev         |
| maven                  |      |         |  x  |     |     |             | dev         |
| gradle                 |      |         |  x  |     |     |             | dev         |
| snap                   |      |         |  x  |     |     |             | system      |
| qemu_guest_agent       |      |         |  x  |     |     |             | system      |
| rasp_pi_pkg            |      |         |  x  |     |     |             | system      |
| resolvconf             |      |         |  x  |     |     |             | vpn         |
| wireguard              |      |         |  x  |     |     |             | vpn         |
| openvpn\*              |      |         |  x  |     |     |             | vpn         |
| openconnect            |      |         |  x  |     |     |             | vpn         |
| latex\*                |      |         |  x  |     |     |             | office      |
| pandoc\*               |      |         |  x  |     |     |             | office      |
| john_the_ripper        |  x   |  TODO   |  x  |     |     |             | pen         |
| nmap                   |  x   |  TODO   |  x  |     |     |             | pen         |
| juju                   |  x   |         |     |     |     |             | sys         |
| maas                   |  x   |         |     |     |     |             | sys         |
| microk8s               |  x   |         |     |     |     |             | sys         |
| kubectl                |  x   |         |     |     |     |             | sys         |
| helm                   |  x   |         |     |     |     |             | sys         |
| multipass              |  x   |         |     |     |     |             | sys         |
| btop                   |  x   |         |     |     |     |             | sys         |
| glow                   |  x   |         |     |     |     |             | sys         |
| go                     |  x   |         |     |     |     |             | dev         |
| httpie                 |  x   |         |     |     |     |             | dev         |
| node                   |  x   |         |     |     |     |             | dev         |
| openjdk                |  x   |         |     |     |     |             | dev         |
| openjfx                |  x   |         |     |     |     |             | dev         |
| ruby                   |  x   |         |     |     |     |             | dev         |
| rust                   |  x   |         |     |     |     |             | dev         |
| shellcheck             |  x   |         |     |     |     |             | dev         |
| git                    |      |         |  x  |     |     |      x      | sys         |
| zsh                    |      |         |  x  |     |     |      x      | sys         |
| tmux                   |      |         |     |     |     |      x      | sys         |
| nvim                   |      |         |     |     |     |      x      | sys         |
| python\*               |      |         |  x  |     |     |             | dev         |
| python pip\*           |      |         |  x  |     |     |             | dev         |
| python venv\*          |      |         |  x  |     |     |             | dev         |
| python dev\*           |      |         |  x  |     |     |             | dev         |
| s_tui                  |      |         |     |  x  |     |             | sys         |
| virtualenv             |      |         |     |  x  |     |             | dev         |
| ruff                   |      |         |     |  x  |     |             | dev         |
| autopep8               |      |         |     |  x  |     |             | dev         |
| black                  |      |         |     |  x  |     |             | dev         |
| mypy                   |      |         |     |  x  |     |             | dev         |
| pre_commit             |      |         |     |  x  |     |             | dev         |
| uv                     |      |         |     |  x  |     |             | dev         |
| openconnect_sso        |      |         |     |  x  |     |             | sys         |
| ansible\*              |      |         |     |  x  |     |             | sys         |
| kompose                |      |         |     |     |  x  |             | dev         |
| act                    |      |         |     |     |  x  |             | dev         |

## Dependencies

Requires Ansible Core 2.14 or newer. Development dependencies are pinned in `requirements.txt`.

## Example Playbook

```yml
- hosts: servers
  roles:
    - role: install_server
      clients:
        - name: "{{ ansible_user }}"
          dev: true # will used for install additional services per user as (git|zsh|tmux|nvim|python|go|npm)
          updateOrCreate: false
      install_server_service_name: "{{ service_name }}"
      install_server_git_user: "{{ ansible_user }}"
      install_server_git_email: "{{ ansible_user }}"
      install_server_config: [] # see example list above
```

## License

MIT. See [LICENCE](LICENCE).
