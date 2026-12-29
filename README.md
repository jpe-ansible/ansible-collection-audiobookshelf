# Audiobookshelf

Ansible collection that installs and configures the Audiobookshelf audiobook and podcast server as a native service.

## Supported systems

| Role | Purpose | Systems |
| --- | --- | --- |
| [audiobookshelf](roles/audiobookshelf/README.md) | Installs and configures Audiobookshelf as a native service. | Debian 12, Debian 13 |

Systems are those that the role metadata declares or a Molecule scenario runs.

The audiobookshelf role uses amd64 packages.

## Install

Add this collection to `requirements.yml`:

```yaml
collections:
  - name: https://github.com/jpe-ansible/ansible-collection-audiobookshelf.git
    type: git
    version: v0
```

Or build and install from source:

```sh
ansible-galaxy collection build
ansible-galaxy collection install ./jacobpevans-audiobookshelf-*.tar.gz
```

## Tested with

- ansible-core 2.21 and 2.22

## Usage

```yaml
- name: Configure Audiobookshelf
  hosts: all
  become: true
  roles:
    - jacobpevans.audiobookshelf.audiobookshelf
```

## Test

```sh
molecule test -s audiobookshelf
```

## Support and contributing

- Report bugs and request features in [GitHub issues](https://github.com/jpe-ansible/ansible-collection-audiobookshelf/issues).
- This collection follows the [Ansible Code of Conduct](https://docs.ansible.com/ansible/latest/community/code_of_conduct.html).
- Releases follow semantic versioning; see [CHANGELOG.md](CHANGELOG.md) for release history.
- See the [Ansible collection contributor guide](https://docs.ansible.com/projects/ansible/latest/community/collection_contributors/index.html).

## License

Apache-2.0
