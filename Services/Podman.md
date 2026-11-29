# Podman

<https://podman.io/>

## Install Podman on Arch

```bash
sudo pacman -S podman
loginctl enable-linger $USER
```

## Install Podman on Alpine

```bash
sudo apk add podman
```

## Install Podman on Debian

```bash
sudo apt install podman
loginctl enable-linger $USER
```

## Setup rootless / unprivileged mode on Alpine

The prerequisites to use rootless podman with an unprivileged user should already be done by default on Arch Linux and Debian.  
To be able to use rootless podman with your current unprivileged user in Alpine, do the following:

```bash
sudo rc-update add cgroups
sudo rc-service cgroups start
sudo modprobe tun
echo "tun" | sudo tee -a /etc/modules
echo "$(whoami):100000:65536" | sudo tee -a /etc/subuid
echo "$(whoami):100000:65536" | sudo tee -a /etc/subgid
```

Note that containers started in rootless mode are only accessible / manageable by the user that created them.

## Usage

Generally speaking, just replace `docker` by `podman` in commands with your current user (no need for `sudo` or root privileges).

`podman` also have some extra capabilities / features, such as specific labels, `auto-update`, systemd units supports for containers (see [the related chapter](#containers-running-as-systemd-services-and-podman-auto-update)), etc...  
`podman` can also expose an API via a socket (like `Docker`) if needed (not enabled by default).

**Important notes:**

- Contrary to Docker, Podman does not automatically open ports exposed to containers on the firewall. You need to open exposed ports yourself.
- Contrary to Docker, Podman (rootless) doesn't expose the host's DNS configuration to containers but instead applies internal and / or default resolvers (see `podman exec -it <container_name> cat /etc/resolv.conf`). You can apply your own DNS if needed via the `--dns` parameter in `podman run` (e.g. `podman run -d --dns 192.168.1.1 [...]`).

Refer to the documentation.

## Tips and tricks

### Change (rootless) podman datadir

Defaults in `~/.local/share/containers/storage`.

```bash
mkdir -p ~/.config/containers
vim ~/.config/containers/storage.conf
```

```text
[storage]
driver="overlay" # Adapt if needed
graphroot="/path/to/datadir" # Should be writeable by the user
```

Alternatively, set `rootless_storage_path` in `/etc/containers/storage.conf` to set the path for all rootless users.

### Start the podman-restart service to honor restart policies

For restart policies to be honored, the `podman-restart` service should be enabled.  
Note that this is not needed with Qualdet (see next section).

```bash
systemctl --user enable --now podman-restart.service
```

### Quadlet (containers running as systemd services) and podman auto-update

Thanks to the built-in Quadlet integration, one can run podman containers as systemd services.  
This has multiple advantages, such as standardizing the way to run services through containers, monitoring them as standard systemd services, journalisation of container logs in `journalctl`, etc... It also enables the usage of the podman `auto-update` feature (more on this later in this chapter).

To run a containers via quadlet, one can define their containers parameters in quadlet service files, as documented [here](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html).  
Although, a convenient tool called [podlet](https://github.com/containers/podlet) allows to automatically generate quadlet files for running containers, so you can run your container "normally" with `podman run` and then:

```bash
mkdir -p ~/.config/containers/systemd # Ensure the required directory exists
podlet generate container <container_name> > ~/.config/containers/systemd/<container_name>.container
systemctl --user daemon-reload
```

Then you can manage your container as a systemd service (in the user scope), for instance:

```bash
systemctl --user start <container_name>.service
systemctl --user status <container_name>.service
journalctl --user -ru <container_name>.service
```

To automatically restart the container after a crash, you can add the `Restart=always` parameter to a `[Service]` section (this is automatically done by `podlet` if the container was started with a defined restart policy):

```bash
echo -e "\n[Service]\nRestart=always" >> ~/.config/containers/systemd/<container_name>.container
systemctl --user daemon-reload
systemctl --user restart <container_name>.service
```

To automatically start the container at boot of the host machine, add the `WantedBy=default.target` parameter to a `[Install]` section:

```bash
echo -e "\n[Install]\nWantedBy=default.target" >> ~/.config/containers/systemd/<container_name>.container
systemctl --user daemon-reload
systemctl --user restart <container_name>.service
```

To enable the podman `auto-update` support for a container, add the `AutoUpdate=registry` parameter to the `[Container`] section (this is automatically done by `podlet` if the container was started with `--label io.containers.autoupdate=registry` in its `podman run` command):

```bash
sed -i '/^\[Container\]$/a AutoUpdate=registry' ~/.config/containers/systemd/<container_name>.container
systemctl --user daemon-reload
systemctl --user restart <container_name>.service
```

You can now verify if a new image is available for every containers that have this parameter set (and that are started via quadlet / systemd):

```bash
podman auto-update --dry-run
```

You can also format the output to only show specific columns (useful for scripting):

```bash
podman auto-update --dry-run --format "{{.Image}} {{.Updated}}"
```

You can apply update via:

```bash
podman auto-update
```
