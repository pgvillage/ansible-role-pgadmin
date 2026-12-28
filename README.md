pgAdmin
=======

[pgAdmin](https://www.pgadmin.org) is a graphical interface to manage PostgreSQL databases.
This role installs pgAdmin in server mode behind Apache, for example on the management VM.
This role is part of PgVillage, which is an opinionated PostgreSQL deployment for Virtual Machines.

Requirements
------------

- RHEL 9 or 10 (or a rebuild such as Rocky Linux), Ubuntu 24.04 or 26.04, or openSUSE Leap 16.
- The collections in [requirements.yml](requirements.yml).
- RHEL and Ubuntu: the upstream pgAdmin package repository, already configured on the host.
- openSUSE: Python 3.10 or newer with `venv`, and access to a Python package index.
- A server certificate and private key on the host, unless TLS is disabled.

See [Prerequisites](docs/api.md#prerequisites) for the details.

Role Variables
--------------

Please see the [API docs](docs/api.md) for a description of the variables.
All defaults can be found in [defaults/main.yml](defaults/main.yml).

Dependencies
------------

No dependencies on other roles.

Example Playbook
----------------

    - hosts: pgadmin
      become: true
      roles:
        - role: pgvillage.pgadmin
          vars:
            pgadmin_server_name: pgadmin.example.org
            pgadmin_admin_email: database-admin@example.org
            pgadmin_admin_password: "{{ vault_pgadmin_admin_password }}"
            pgadmin_tls_certificate_file: /etc/ssl/certs/pgadmin-fullchain.pem
            pgadmin_tls_key_file: /etc/ssl/private/pgadmin.key

Then browse to `https://pgadmin.example.org/pgadmin4`.

License
-------

[PostgreSQL](LICENSE)
