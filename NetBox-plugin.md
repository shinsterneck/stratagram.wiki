The NetBox plugin (NetBox 4.5 to 4.7) puts the Stratagram editor on every site's **Diagram** tab.

- The site is drawn from its devices, cables, circuits and patch panels, with a sheet for each
  location, also shown on the location's own Diagram tab.
- The diagram is saved in NetBox and refreshed from it later without moving what you arranged.
- The data comes from NetBox's own models, filtered by each user's object permissions, with no API
  tokens. Viewing, adding and changing site diagrams are NetBox permissions of their own.
- The editor follows NetBox's light/dark switch until you pick a [[theme|Themes]].

## Install

```sh
sudo /opt/netbox/venv/bin/pip install netbox-stratagram
```

With [netbox-docker](https://github.com/netbox-community/netbox-docker), add `netbox-stratagram` to
`plugin_requirements.txt` instead. Then enable it in `configuration.py`:

```python
PLUGINS = ["netbox_stratagram"]
```

and run NetBox's migrations and `collectstatic`.

The settings (`PLUGINS_CONFIG`: device types by role, which devices are drawn, layers by type, line
routing, which devices show their front ports) are described in the
[plugin's README](https://github.com/shinsterneck/stratagram/blob/main/netbox-plugin/README.md),
which is also its page on [PyPI](https://pypi.org/project/netbox-stratagram/).

How NetBox's patch panels, front and rear ports and interfaces are drawn is described in
[[Device types and front panels]].
