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

Each row is one app or a `*` group of related apps. Enable a row by setting the flag named after its method: `apt_*`, `snap_*`, `flatpak_*`, `dpkg_*`, `distribution_key_*` or `app_image_*`; per-user features use `gnome_*`, `vs_code_ext`, `firefox_setup` and `inst_fonts`. The complete flag list with defaults is in the YAML block above.

`x` = supported method, `TODO` = planned, `*` = grouped flag.

> some of below service installations includes more packages which combined by topic

| App                    | snap | flathub | apt | pip | go  | source/conf | Enable flag                               | topic       |
| :--------------------- | :--: | :-----: | :-: | :-: | :-: | :---------: | :---------------------------------------- | :---------- |
| curl                   |      |         |  x  |     |     |             | apt_base                                  | base\*      |
| rsync                  |      |         |  x  |     |     |             | apt_base                                  | base\*      |
| git                    |      |         |  x  |     |     |             | apt_base, inst_git_conf                   | base\*      |
| vim                    |      |         |  x  |     |     |             | apt_base                                  | base\*      |
| nano                   |      |         |  x  |     |     |             | apt_base                                  | base\*      |
| duf                    |      |         |  x  |     |     |             | apt_duf                                   | tool\*      |
| eza                    |      |         |  x  |     |     |             | apt_eza                                   | tool\*      |
| bat                    |      |         |  x  |     |     |             | apt_bat                                   | tool\*      |
| ncdu                   |      |         |  x  |     |     |             | apt_ncdu                                  | tool\*      |
| dirmngr                |      |         |  x  |     |     |             | apt_auth_priv                             | auth_priv\* |
| gnupg                  |      |         |  x  |     |     |             | apt_auth_priv                             | auth_priv\* |
| libpam-u2f             |      |         |  x  |     |     |             | apt_auth_priv                             | auth_priv\* |
| libfido2-dev           |      |         |  x  |     |     |             | apt_auth_priv                             | auth_priv\* |
| openssl                |      |         |  x  |     |     |             | apt_cert                                  | cert\*      |
| ca-certificates        |      |         |  x  |     |     |             | apt_cert                                  | cert\*      |
| apt-transport-https    |      |         |  x  |     |     |             | apt_cert                                  | cert\*      |
| rar                    |      |         |  x  |     |     |             | apt_archive                               | archive\*   |
| unrar                  |      |         |  x  |     |     |             | apt_archive                               | archive\*   |
| zip                    |      |         |  x  |     |     |             | apt_archive                               | archive\*   |
| p7zip-full             |      |         |  x  |     |     |             | apt_archive                               | archive\*   |
| xz-utils               |      |         |  x  |     |     |             | apt_archive                               | archive\*   |
| pigz                   |      |         |  x  |     |     |             | apt_archive                               | archive\*   |
| jq                     |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| iftop                  |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| htop                   |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| iotop                  |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| nvtop                  |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| powertop               |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| sysstat                |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| sysbench               |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| smem                   |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| iozone3                |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| haveged                |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| ethtool                |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| net-tools              |      |         |  x  |     |     |             | apt_base                                  | dev\*       |
| iperf3                 |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| stress                 |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| stress-ng              |      |         |  x  |     |     |             | apt_dev                                   | dev\*       |
| freeglut3-dev          |      |         |  x  |     |     |             | apt_build                                 | build\*     |
| cmake                  |      |         |  x  |     |     |             | apt_build                                 | build\*     |
| g++                    |      |         |  x  |     |     |             | apt_build                                 | build\*     |
| build-essential        |      |         |  x  |     |     |             | apt_build                                 | build\*     |
| autoconf               |      |         |  x  |     |     |             | apt_build                                 | build\*     |
| pkg-config             |      |         |  x  |     |     |             | apt_build                                 | build\*     |
| mesa-utils             |      |         |  x  |     |     |             | apt_build                                 | build\*     |
| libgl1-mesa-dev        |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| libegl1-mesa-dev       |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| libgles2-mesa          |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| libgles2-mesa-dev      |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| libnet1-dev            |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| libnet1                |      |         |  x  |     |     |             | apt_build                                 | libs\*      |
| libpcap0.8-dev         |      |         |  x  |     |     |             | apt_build                                 | libs\*      |
| libpcap0.8             |      |         |  x  |     |     |             | apt_build                                 | libs\*      |
| libpcap-dev            |      |         |  x  |     |     |             | apt_build                                 | libs\*      |
| libssl-dev             |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| zlib1g-dev             |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| libxml2-dev            |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| libxslt1-dev           |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| libffi-dev             |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| libpq-dev              |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| libgirepository1.0-dev |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| libgpgme-dev           |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| libboost-dev           |      |         |  x  |     |     |             | apt_libs                                  | libs\*      |
| php                    |      |         |  x  |     |     |             | apt_php                                   | php\*       |
| php-gmp                |      |         |  x  |     |     |             | apt_php                                   | php\*       |
| php-curl               |      |         |  x  |     |     |             | apt_php                                   | php\*       |
| php-intl               |      |         |  x  |     |     |             | apt_php                                   | php\*       |
| php-mbstring           |      |         |  x  |     |     |             | apt_php                                   | php\*       |
| php-xmlrpc             |      |         |  x  |     |     |             | apt_php                                   | php\*       |
| php-mysql              |      |         |  x  |     |     |             | apt_php                                   | php\*       |
| php-gd                 |      |         |  x  |     |     |             | apt_php                                   | php\*       |
| php-xml                |      |         |  x  |     |     |             | apt_php                                   | php\*       |
| php-zip                |      |         |  x  |     |     |             | apt_php                                   | php\*       |
| lua                    |      |         |  x  |     |     |             | apt_lua                                   | dev         |
| jre_headless           |      |         |  x  |     |     |      x      | apt_java_jre_headless                     | dev         |
| jdk                    |      |         |  x  |     |     |      x      | apt_java_jdk, snap_openjdk                | dev         |
| ant                    |      |         |  x  |     |     |             | apt_java_ant                              | dev         |
| maven                  |      |         |  x  |     |     |             | apt_java_maven                            | dev         |
| gradle                 |      |         |  x  |     |     |             | apt_java_gradle                           | dev         |
| snap                   |      |         |  x  |     |     |             | apt_snap                                  | system      |
| qemu_guest_agent       |      |         |  x  |     |     |             | apt_qemu_guest_agent                      | system      |
| rasp_pi_pkg            |      |         |  x  |     |     |             | apt_rasp_pi_pkg                           | system      |
| wireguard              |      |         |  x  |     |     |             | apt_vpn_wireguard                         | vpn         |
| openvpn\*              |      |         |  x  |     |     |             | apt_vpn_openvpn                           | vpn         |
| openconnect            |      |         |  x  |     |     |             | apt_vpn_openconnect                       | vpn         |
| latex\*                |      |         |  x  |     |     |             | apt_latex                                 | office      |
| pandoc\*               |      |         |  x  |     |     |             | apt_pandoc                                | office      |
| john_the_ripper        |  x   |  TODO   |  x  |     |     |             | apt_john_the_ripper, snap_john_the_ripper | pen         |
| nmap                   |  x   |  TODO   |  x  |     |     |             | apt_nmap, snap_nmap                       | pen         |
| juju                   |  x   |         |     |     |     |             | snap_juju                                 | sys         |
| maas                   |  x   |         |     |     |     |             | snap_maas                                 | sys         |
| microk8s               |  x   |         |     |     |     |             | snap_microk8s                             | sys         |
| kubectl                |  x   |         |     |     |     |             | snap_kubectl                              | sys         |
| helm                   |  x   |         |     |     |     |             | snap_helm                                 | sys         |
| multipass              |  x   |         |     |     |     |             | snap_multipass                            | sys         |
| btop                   |  x   |         |     |     |     |             | snap_btop                                 | sys         |
| glow                   |  x   |         |     |     |     |             | snap_glow                                 | sys         |
| go                     |  x   |         |     |     |     |             | snap_go                                   | dev         |
| httpie                 |  x   |         |     |     |     |             | snap_httpie                               | dev         |
| node                   |  x   |         |     |     |     |             | snap_node                                 | dev         |
| openjdk                |  x   |         |     |     |     |             | snap_openjdk                              | dev         |
| openjfx                |  x   |         |     |     |     |             | snap_openjfx                              | dev         |
| ruby                   |  x   |         |     |     |     |             | snap_ruby                                 | dev         |
| rust                   |  x   |         |     |     |     |             | snap_rust                                 | dev         |
| shellcheck             |  x   |         |     |     |     |             | snap_shellcheck                           | dev         |
| git                    |      |         |  x  |     |     |      x      | apt_base, inst_git_conf                   | sys         |
| zsh                    |      |         |  x  |     |     |      x      | inst_zsh_conf                             | sys         |
| tmux                   |      |         |     |     |     |      x      | inst_tmux_conf                            | sys         |
| nvim                   |      |         |     |     |     |      x      | inst_nvim_conf                            | sys         |
| python\*               |      |         |  x  |     |     |             | apt_python                                | dev         |
| python pip\*           |      |         |  x  |     |     |             | apt_python_pip                            | dev         |
| python venv\*          |      |         |  x  |     |     |             | apt_python_venv                           | dev         |
| python dev\*           |      |         |  x  |     |     |             | apt_python_dev                            | dev         |
| s_tui                  |      |         |     |  x  |     |             | pip_s_tui                                 | sys         |
| virtualenv             |      |         |     |  x  |     |             | pip_virtualenv                            | dev         |
| ruff                   |      |         |     |  x  |     |             | pip_ruff                                  | dev         |
| autopep8               |      |         |     |  x  |     |             | pip_autopep8                              | dev         |
| black                  |      |         |     |  x  |     |             | pip_black                                 | dev         |
| mypy                   |      |         |     |  x  |     |             | pip_mypy                                  | dev         |
| pre_commit             |      |         |     |  x  |     |             | pip_pre_commit                            | dev         |
| uv                     |      |         |     |  x  |     |             | pip_uv                                    | dev         |
| openconnect_sso        |      |         |     |  x  |     |             | pip_openconnect_sso                       | sys         |
| ansible\*              |      |         |     |  x  |     |             | pip_ansible                               | sys         |
| kompose                |      |         |     |     |  x  |             | go_kompose                                | dev         |
| act                    |      |         |     |     |  x  |             | go_act                                    | dev         |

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
