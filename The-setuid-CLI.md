Many *commands*, e.g., *postgrest-server*, when running in namespaces,
requires run by a given user. But [sudo](http://linux.die.net/man/8/sudo)
and [su](http://man7.org/linux/man-pages/man1/su.1.html) don't work.
Hence, we gave the *setuid* CLI.

To see how to use the *setuid* CLI

    setuid

You will see the something like this

    USAGE: setuid uid|name [cmd]

Let's try it by an interactive shell

    your_login_name=$(id -u -n)
    setuid ${your_login_name}

If you want to run some command, e.g., to start
[postgresql-server](https://www.postgresql.org/)

    sudo setuid postgres pg_ctl -D data_dir
