# About

![](assets/sample.gif)

Paperboy is a simple CLI application which sends a GTK notification when an email is received, allowing the user to just click on the callback button to open the webmail associated to the account.

In order to do what's been described:

- it registers a `GApplication` through which to make GTK notifications flow
- for each account defined, it connects to the corresponding IMAP server, querying for `UNSEEN` emails
- if any, it fires a notification mapping a callback button to the opening of the webmail URL corresponding to the account

## How to use

Usage is very straightforward, as all the options are passed via a configuration file:

```bash
paperboy -c ~/.config/paperboy
```

The configuration is YAML-formatted and should respect the following sample structure:

```yaml
accounts:
  - alias: "Name"
    address: "email@addre.ss"
    password: "pa$word"
    hostname: "imap.host.name"
    proto: "imaps"
    port: "993"
    url: "https://url.to/webmail"
```

The application runs checks at a certain interval, configurable in seconds, using a dedicated flag:

```bash
paperboy -c ~/.config/paperboy -i 60
```

### Configuring a service unit

- Service unit at `~/.config/systemd/user/paperboy.service`

```
[Unit]
Description=PaperBoy service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=paperboy -c  %h/.config/paperboy
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

- Enablement:

```bash
systemctl --user daemon-reload
systemctl --user enable paperboy.service
systemctl --user start paperboy.service
```
