# Obscreen templates for Unraid

Unraid Community Applications (CA) templates for [Obscreen](https://obscreen.com), the self-hosted digital signage Studio.

| Template | Image |
| --- | --- |
| [templates/obscreen.xml](templates/obscreen.xml) | [obscreen/obscreen](https://hub.docker.com/r/obscreen/obscreen) |

## License note

Obscreen itself is a commercial product. It needs a license file (`obscreen.lic`): a free Solo license (1 screen, commercial use allowed) is available at [obscreen.com](https://obscreen.com), and paid plans are available. Upload it in the web setup screen at first start, or put it in `/mnt/user/appdata/obscreen/license`.

The files in this repository (templates, metadata, docs) are released under the MIT license. That license covers the contents of this repository only: the Obscreen software and the `obscreen/obscreen` Docker image are distributed under their own commercial license (see [obscreen.com](https://obscreen.com)).

## Quick setup

1. Install Obscreen from the Apps tab.
2. Set `SECRET_KEY` to a long random string (`openssl rand -hex 32`).
3. Optional: set `External URL` to the address your players use, for example `http://192.168.1.10:5000`.
4. Open the WebUI and add your license.
5. Enable authentication in Settings > General > Security (default credentials are then admin / admin, change them).

## Notes

- The template runs in bridge mode with `NO_ZEROCONF=true`. Automatic discovery of ObscreenOS devices needs host networking: switch Network Type to Host if you need it.
- Set `BEHIND_REVERSE_PROXY=true` only when Obscreen is served through a reverse proxy.
- Other supported variables (`SETTING_TIMEZONE`, `FALLBACK_LANG`, `LOG_LEVEL`, `BIND`) can be added with "Add another Path, Port, Variable".

## Install the template by hand (before CA listing)

From the Unraid terminal:

```sh
wget -O /boot/config/plugins/dockerMan/templates-user/my-Obscreen.xml \
  https://raw.githubusercontent.com/obscreen/unraid-templates/main/templates/obscreen.xml
```

Then Docker > Add Container > Template: Obscreen.

## Support

- Unraid forum support thread: TODO (link added after the thread is created)
- Issues: https://github.com/obscreen/obscreen/issues
- Documentation: https://docs.obscreen.com

The icon is the Obscreen logo, padded to a square.
