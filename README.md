# ansible-apps_traefik

[![Galaxy Role](https://img.shields.io/badge/galaxy-apps_traefik-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/apps_traefik)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-apps_traefik.svg)](https://github.com/lotusnoir/ansible-apps_traefik/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-apps_traefik?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/apps_traefik)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/apps_traefik)](https://galaxy.ansible.com/lotusnoir/apps_traefik)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Description](#description)
- [Requirements](#requirements)
- [Role variables](#role-variables)
- [Examples](#examples)
- [License](#license)
- [Author Information](#author-information)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Deploy [traefik](https://doc.traefik.io/traefik/) without docker, manage community and enterprise versions.

## Requirements

none

## Role variables

See [variables](/defaults/main.yml) for more details.

## Examples

        ---
        - hosts: apps_traefik
          become: true
          become_method: sudo
          gather_facts: true
          roles:
            - role: ansible-apps_traefik

## Grafana Dashboard

You can find a grafana dashboard [here](https://grafana.com/grafana/dashboards/)

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
