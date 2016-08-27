Many *commands*, e.g., *postgrest-server*, when running in namespaces,
requires run by a given user. But [sudo](http://linux.die.net/man/8/sudo)
and [su](http://man7.org/linux/man-pages/man1/su.1.html) don't work.
Hence, we gave the *mamaji* command.

To see how to use the *mamaji* command

    mamaji

You will see its usage and supported options. And let's try it by an interactive shell

    your_login_name=$(id -u -n)
    sudo mamaji --user ${your_login_name} id

If you want to run some command, e.g., to start
[postgresql-server](https://www.postgresql.org/)

    sudo mamaji --effective-user postgres --effective-group postgres pg_ctl -D data_dir
