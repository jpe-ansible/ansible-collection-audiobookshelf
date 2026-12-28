# audiobookshelf

Installs Audiobookshelf from its official apt repository as a native service on Debian (amd64). Configuration and
metadata stay on the local filesystem; audiobooks and podcasts live in a media folder that a group shares.

## Usage

```yaml
- name: Configure Audiobookshelf
  hosts: audiobookshelf
  become: true
  roles:
    - role: jacobpevans.audiobookshelf.audiobookshelf
      vars:
        audiobookshelf_media_dir: /srv/media
        audiobookshelf_required_mount: /srv
        audiobookshelf_root_password: "{{ vault_audiobookshelf_root_password }}"
```

`meta/argument_specs.yml` describes every variable.

- **Mount check:** the role stops before the install when `audiobookshelf_required_mount` (default `/data`) is not a
  mount point. Set it to an empty string on a host without a separate media filesystem.
- **First user and libraries:** with `audiobookshelf_root_password` the role creates the root user on a new server and
  adds missing libraries. It never changes the password of an existing user. Without it, do both in the web interface.
- **Podcasts:** automatic downloads are off until you switch them on for each podcast in the web interface.
- **Check mode:** on a host without the apt repository, check mode ends before the package install.
