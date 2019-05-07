[Varnish](https://varnish-cache.org) is tested [as packaged on Arch Linux](https://www.archlinux.org/packages/extra/x86_64/varnish/).

VCL isn't modified, beyond setting up a `backend`. The service port is set in the Systemd service file, and it is started with `-p default_ttl=0 -p default_grace=0 -p default_keep=3600`.