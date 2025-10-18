<!--
SPDX-FileCopyrightText: 2020 - 2024 MDAD project contributors
SPDX-FileCopyrightText: 2020 - 2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Julian-Samuel Gebühr
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024 Thomas Miceli
SPDX-FileCopyrightText: 2024 - 2025 Suguru Hirahara

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Karakeep

This is an [Ansible](https://www.ansible.com/) role which installs [Karakeep](https://karakeep.app/) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Karakeep is a self-hosted, open-source bookmark manager to collect, organize and archive webpages, enabling LLM providers to add tags to them automatically.

See the project's [documentation](https://docs.karakeep.app) to learn what Karakeep does and why it might be useful to you.

## Adjusting the playbook configuration

To enable Karakeep with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# karakeep                                                             #
#                                                                      #
########################################################################

karakeep_enabled: true

########################################################################
#                                                                      #
# /karakeep                                                            #
#                                                                      #
########################################################################
```

### Set the hostname

To enable Karakeep you need to set the hostname as well. To do so, add the following configuration to your `vars.yml` file. Make sure to replace `example.com` with your own value.

```yaml
karakeep_hostname: "example.com"
```

After adjusting the hostname, make sure to adjust your DNS records to point the domain to your server.

**Note**: hosting Karakeep under a subpath (by configuring the `karakeep_path_prefix` variable) does not seem to be possible due to Karakeep's technical limitations.

### Set a random string

You also need to set a random string used for session management. To do so, add the following configuration to your `vars.yml` file. The value can be generated with `pwgen -s 64 1` or in another way.

```yaml
karakeep_environment_variables_nextauth_secret: YOUR_SECRET_KEY_HERE
```

### Enabling signing up

By default this role is configured to disable signing up for an account on the service. To enable it, add the following configuration to your `vars.yml` file:

```yaml
karakeep_environment_variables_disable_signups: false
```

### Connecting to a Meilisearch instance (optional)

To enable the search function, you can optionally have the Karakeep instance connect to a Meilisearch instance by adding the following configuration to your `vars.yml` file:

```yaml
karakeep_environment_variables_meili_addr: YOUR_MEILISEARCH_HOSTNAME_HERE
karakeep_environment_variables_meili_key: YOUR_MEILISEARCH_KEY_HERE
```

>[!NOTE]
>
> - The default Admin API Key is sufficient for using Meilisearch on a Karakeep instance. It is [not recommended](https://www.meilisearch.com/docs/learn/security/basic_security) to use the master key for operations anything but managing other API keys.
> - Without a Meilisearch instance, the search function is completely disabled.

If you are looking for an Ansible role for Meilisearch, you can check out [ansible-role-meilisearch](https://github.com/mother-of-all-self-hosting/ansible-role-meilisearch) maintained by the [Mother-of-All-Self-Hosting (MASH)](https://github.com/mother-of-all-self-hosting) team.

### Setting the crawler's HTTP / WebSocket address (optional)

To have Karakeep take bookmarks' screenshots allowing JavaScript execution, it is necessary for the service to connect to an external browser's debugging console. You can enable it by adding the following configuration to your `vars.yml` file:

```yaml
# Specify the websocket address of browser's debugging console
karakeep_environment_variables_browser_websocket_url: WEBSOCKET_ADDRESS_HERE
```

If you wish to use a [Browserless](https://docs.browserless.io/) headless browser, set its WebSocket address here. Alternatively, you can set a HTTP address to `karakeep_environment_variables_browser_websocket_url` if WebSocket is not available.

If you are looking for an Ansible role for Browserless, you can check out [ansible-role-browserless](https://github.com/mother-of-all-self-hosting/ansible-role-browserless) maintained by the [Mother-of-All-Self-Hosting (MASH)](https://github.com/mother-of-all-self-hosting) team.

### Configuring a SMTP mailer (optional)

You can configure a SMTP mailer to enable email functions such as email address verification.

>[!NOTE]
> Enforcing email address verification requires `karakeep_environment_variables_email_verification_required` to be set to `true`. See [this section](https://docs.karakeep.app/configuration/#authentication--signup) on the documentation about authentication for details about it and other related settings.

To configure the mailer, add the following configuration to your `vars.yml` file as below (adapt to your needs):

```yaml
karakeep_mailer_enabled: true

# Specify SMTP server hostname
karakeep_environment_variables_smtp_host: ""

# Specify SMTP server port
karakeep_environment_variables_smtp_port: 587

# Control if SSL/TLS encryption is enabled
# Set to `true` for port 465, `false` for port 587 with STARTTLS
karakeep_environment_variables_smtp_secure: false

# Specify SMTP server username
karakeep_environment_variables_smtp_user: ""

# Specify SMTP server password
karakeep_environment_variables_smtp_password: ""

# Specify the email address that emails will be sent from
karakeep_environment_variables_smtp_from: ""
```

See [this section](https://docs.karakeep.app/configuration/#smtp-configuration) on the official documentation for details.

⚠️ **Note**: without setting an authentication method such as DKIM, SPF, and DMARC for your hostname, emails are most likely to be quarantined as spam at recipient's mail servers. If you have set up a mail server with the [MASH project's exim-relay Ansible role](https://github.com/mother-of-all-self-hosting/ansible-role-exim-relay), you can enable DKIM signing with it. Refer [its documentation](https://github.com/mother-of-all-self-hosting/ansible-role-exim-relay/blob/main/docs/configuring-exim-relay.md#enable-dkim-support-optional) for details.

### Extending the configuration

There are some additional things you may wish to configure about the component.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file. You can override settings (even those that don't have dedicated playbook variables) using the `karakeep_environment_variables_additional_variables` variable

See [this page](https://docs.karakeep.app/configuration/) for a complete list of Karakeep's config options that you could put in `karakeep_environment_variables_additional_variables`.

>[!NOTE]
> Enabling automatic tagging with LLM providers requires environment variables to be specified manually. See [this section](https://docs.karakeep.app/configuration/#inference-configs-for-automatic-tagging) on the documentation for details.

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, Karakeep becomes available at the specified hostname like `https://example.com`.

To get started, open the URL with a web browser, and register the account. **Note that the first registered user becomes an administrator automatically.**

Since account registration is disabled by default, you need to enable it first by setting `karakeep_environment_variables_disable_signups` to `false` temporarily in order to create your own account.

## Troubleshooting

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu karakeep` (or how you/your playbook named the service, e.g. `mash-karakeep`).
