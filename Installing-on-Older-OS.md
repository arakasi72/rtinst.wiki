There are older OS distributions, which are no longer supported, but have been previously. Snapshot releases of rtinst have been made so people can continue to install rtinst on these older releases.

Please note that for these releases there will be no further development, and no support will be provided.

To install on Debian 7, Raspbian 7, Ubuntu 12 and Ubuntu 13, use the "rtinst for Debian 7 and Ubuntu 12" release tagged deb7ubu12:

    wget --no-check-certificate https://raw.githubusercontent.com/arakasi72/rtinst/master/rtsetup
    sudo bash rtsetup deb7ubu12

To install on Debian 8, Raspbian 8, Ubuntu 14 and Ubuntu 15, use the "rtinst for Debian 8 and Ubuntu 14" release tagged deb8ubu14:

    wget --no-check-certificate https://raw.githubusercontent.com/arakasi72/rtinst/master/rtsetup
    sudo bash rtsetup deb8ubu14

Follow the [main guide](https://github.com/arakasi72/rtinst/wiki/Guide) for instructions on running the scripts, the options available running rtinst are:

    -d --dload
    -l --log
    -t --ssh-default
    -r --rutorrent-stable
    -y --force-yes
    -u --user
    -p --password
    -w --webpass

