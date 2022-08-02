Welcome to the utools wiki!

```py
def get_lock(process_name):
    """
    [pid](https://pypi.org/project/pid/), F34 ok
    [pidfile](https://pypi.org/project/python-pidfile/)
    Not required. Systemd did it
    https://stackoverflow.com/a/7758075/13294736
    """
    get_lock._lock_socket = socket.socket(socket.AF_UNIX, socket.SOCK_DGRAM)

    try:
        get_lock._lock_socket.bind('\0' + process_name)
    except socket.error:
        sys.exit()
```

```py
def log_open():
    """Open logger
    :todo: handle loglevel
    """
    logging.basicConfig(
        level=logging.DEBUG,
        format="%(levelname)s(SMS): %(msg)s",
        handlers=(
            logging.StreamHandler(),
            logging.handlers.SysLogHandler(
                address='/var/run/syslog' if sys.platform == 'darwin' else '/dev/log'
            )
        )
    )
```