## Usage

To start up the app, run this command:
```shell
cd ~/epdtext
python3 app.py
```

or if you installed the `systemd` unit file:

```shell
sudo systemctl start epdtext
```

## CLI client

To use the CLI interface, first make sure the app is running. Then, run this command:

```shell
cd ~/epdtext
./cli.py reload
```

This will reload the current page. Other commands include `previous`, `next`, `button1`, `button2`, etc.