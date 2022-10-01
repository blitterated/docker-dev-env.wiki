### First read this description of s6's init sequence and code

[s6-overlay / doc / init.txt](https://github.com/just-containers/s6-overlay/blob/master/doc/init.txt)

### s6 initialization sequence

* `docker run`
  * [`/init`](https://github.com/just-containers/s6-overlay/blob/master/layout/rootfs-overlay/init)
    * [`s6-overlay-suexec`](https://github.com/just-containers/s6-overlay-helpers/blob/main/src/s6-overlay-suexec/s6-overlay-suexec.c)
      * [`preinit`](https://github.com/just-containers/s6-overlay/blob/master/layout/rootfs-overlay/package/admin/s6-overlay-%40VERSION%40/libexec/preinit)
      * [`stage0`](https://github.com/just-containers/s6-overlay/blob/master/layout/rootfs-overlay/package/admin/s6-overlay-%40VERSION%40/libexec/stage0)
        * [`s6-linux-init-maker`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init-maker.c) - configures `/run/s6/basedir/bin/init` below with [s6-overlay environment variable customizations](https://github.com/just-containers/s6-overlay#customizing-s6-behaviour).
          * [`make_env()`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init-maker.c#L464) - needs more research. where is `autofile()`?
          * [`make_image()`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init-maker.c#L558) - auto_*() ???
          * [`make_scripts()`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init-maker.c#L620) - auto_script() ???
          * [`make_bins()`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init-maker.c#L629)
        * [`exec /run/s6/basedir/bin/init`](#s6-linux-init-maker-generated-init-script) - only exists in container. Created by [`s6-linux-init-maker`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init-maker.c#L632).
          * [`s6-linux-init`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c) - LOTS of tty stuff in here!
            * [`s6-linux-init-telinit`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init-telinit.c) - will execute this instead [if `s6-linux-init`'s PID is not 1](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L163-L167).

### `stage0` call to `s6-linux-init-maker`

Here's the call to `s6-linux-init-maker`, which can be found in `stage0` [here](https://github.com/just-containers/s6-overlay/blob/master/layout/rootfs-overlay/package/admin/s6-overlay-%40VERSION%40/libexec/stage0#L67).

```sh
s6-linux-init-maker -NC -D top -c "$basedir" -p "$PATH" -f /package/admin/s6-overlay-@VERSION@/etc/s6-linux-init/skel $stampopt $dumpopt $logopt $loguseropt $graceopt $syncopt -- "$basedir"
```

Impact on `s6-linux-init-maker` variable values:

| switch | variable | value | comments |
| ----- | ----- | ----- |
| `-N`  | `mounttype` | `0` | passed in as `-NC` |
| `-C`  | `inns` | `1` | passed in as `-NC` |
| `-D`  | `initdefault` | `top` |   |
| `-c`  | `robase` | `/run/s6/basedir` | passed as `-c "$basedir"`. `basedir` set [here](https://github.com/just-containers/s6-overlay/blob/master/layout/rootfs-overlay/package/admin/s6-overlay-%40VERSION%40/libexec/stage0#L27) |
| `-f`  | `skeldir` | `/package/admin/s6-overlay-@VERSION@/etc/s6-linux-init/skel` | Directory contents can be seen [here](https://github.com/just-containers/s6-overlay/tree/master/layout/rootfs-overlay/package/admin/s6-overlay-%40VERSION%40/etc/s6-linux-init/skel) |
| `-p`  | `initial_path` | `/command:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin` | passed as `-p "$PATH"`. This picks up on what was set in [`/init`](https://github.com/just-containers/s6-overlay/blob/master/layout/rootfs-overlay/init). See [here](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init-maker.c#L264-L269) for how it's added. See [here](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init-maker.c#L45), [here](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init-maker.c#L26), and [here](https://github.com/skarnet/s6-linux-init/blob/master/src/include-local/defaults.h#L7) for defaults. |
| `-s`  | `env_store` | `/run/s6/container_environment` | set due to `S6_KEEP_ENV` |
| `-B`  | `nologger` | `1` | set due to lack of `S6_LOGGING` |

### `s6-linux-init-maker` generated init script

Dumped in container with:

```sh
cat /run/s6/basedir/bin/init
```

Contents:

```text
#!/package/admin/execline/command/execlineb -S0

/package/admin/s6-linux-init/command/s6-linux-init -c "/run/s6/basedir" -m 0022 -p "/command:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin" -s "/run/s6/container_environment" -D "top" -N -C -B -- "$@"
```

Impact on `s6-linux-init` variable values:

| switch | variable | value |
| ----- | ----- | ----- |
| `-c`  | `basedir` | `/run/s6/basedir` |
| `-m`  | `if (!uint0_oscan(l.arg, &mask)) dieusage()` | [Default for `mask`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L151) is `0022`, `root`'s `umask`. I think this is checking that `umask` matches either `root` or another explicitly specified user's `umask` |
| `-p`  | `path` | `/command:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin` |
| `-s`  | `envdumpdir` | `/run/s6/container_environment` |
| `-D`  | `initdefault` | `top` |
| `-N`  | `mounttype` | `0` |
| `-C`  | `inns` | `1` |
| `-B`  | `nologger` | `1` |

### Other observations

| switch | var name | info | links |
| ----- | ----- | ----- | ----- |
| `-d` | `slashdev` | specify a devtmpfs directory overriding `udev` and `/dev` tmpfs | [using devtmpfs for /dev](https://unix.stackexchange.com/a/77936) |
| `-C` | `inns` | is this used to specify an init runlevel? | [tldp: Run Levels](https://tldp.org/LDP/sag/html/run-levels-intro.html), [s6-linux-init code that looks like run levels](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L46) |

### Filling in some blanks regarding terminals and ttys

* s6-overlay does not set the TERM variable: it purposefully does not inherit any variables from the host. If you see it set to `dumb`, it's probably bash seeing it unset and setting it to `dumb` by default. If you want a different TERM variable, you can set it in your Dockerfile.
* s6-overlay isn't designed to handle interactive sessions. It tries to accommodate interactive containers as best as it can, but there will inevitably be things that don't work perfectly. The reason for this is that the terminal needs to be closed and reopened during the container boot, because s6-overlay's init process does not want to use it as a control terminal - only the CMD may run with a control terminal.
  * [Controlling Terminal of a Process](https://www.gnu.org/software/libc/manual/html_node/Controlling-Terminal.html)
  * s6 init code that closes and reopens the terminal
    * [`reset_stdin()`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L102-L106)
      * [`call site #1`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L239)
      * [`call site #2`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L309)
    * [`kbspecials`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L71-L88)
      * [`call site #1`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L316)
      * [`call site #2`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L324)
* This also interacts poorly with the ad-hoc terminal transmission performed by the `docker` command. Behind the scenes, `docker run -it` does very ugly things to pretend that the container is running directly in your terminal - while it absolutely isn't. This makes it very difficult to support interactive sessions that work in all possible cases; s6-overlay is already jumping through several hoops in order for `^C` to work properly in most cases.
* tmux is a third layer of terminal transmission, inside the container. At this point, it would be a miracle if terminals worked perfectly through the whole chain.
