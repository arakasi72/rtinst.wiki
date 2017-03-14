It has been tested with clean installs of Ubuntu 14, and 16, and Debian 7, and Debian 8

Now works with Ubuntu 16

Services that will be setup are
1. vsftpd - ftp server
2. libtorrent/rtorrent
3. rutorrent
4. Nginx or Apache2 Webserver
5. autodl-irssi

I use nginx with Apache2 as an option. It uses less system resources, and I find it easier to configure. I don't think the difference is huge, given that we will have at most a handful of users, accessing our server, but unless you really want to stick with Apache I would recommend nginx, it is what I am currently using on my live seedbox.

It uses latest versions of all software at time of posting.

As you go through the guide make sure you follow the instructions for your OS.

When you have completed the guide, and everything is working, I suggest a reboot

Tip: in Nano use Ctrl-\ to do a find and replace, and use Ctrl-k to delete a line

I will pretty this up with formatting and colours when I get a chance.

Contents
1. Installation with script
2. Secure access to your server
3. Prepare System
4. Installing FTP - VSFTPD
5. Install rtorrent
6. Install rutorrent
7. Install Webserver - Nginx (include section on https download)
8. Autodl-irssi
9. Start irssi and rtorrent on boot
10. Add new user
Appendix A - Alternative Webserver - Apache2


1. Installation Script (optional)


I have writtena an installation script that automatically runs through sections 2-9. This is not a fork of seed box from scratch, it is a simple script that automates the commands used in this guide. It will install vsftps, rtorrent, rutorrent, autodl-irssi, and nginx, as well as all the configuration, so on completion of the script your seedbox will be ready for use.

This script has been tested on Ubuntu 12, 13, 14, 15, 16 and Debian 7, 8

It takes about 10 minutes to run.

Run the script from root, or if you have a sudo user already set up you can run it from there. If for some reason it is interrupted you can run it again to completion. 

First download the script
`wget --no-check-certificate https://raw.githubusercontent.com/arakasi72/rtinst/master/rtinst.sh`

and then to run it
`bash rtinst.sh`

or if you run it from a non-root sudo user
`sudo bash rtinst.sh`

For more information on this script as well as information on additional utility scripts installed please look at the readme file located on github

rtinst/README.md at master * arakasi72/rtinst * GitHub




For manual installation begin here

2. Secure access to your server


2.1 Log into your server

Log into your server with a terminal client like Putty. Fill in the following details in Putty: 
host name: The IP address or the host name e.g. ksxxxxxx.kimsufi.ovh.com
protocol: SSH (port 22)
username: root
password: use the password your vendor provided


2.2 Create an User account

Root logins are a security risk, so we will want to create an user account rather than login as the root user every time.
In this tutorial, always replace "<username>" with the actual name that you wish to use. 
e.g. if your user name will be "Yogi" then the command would be "useradd -m Yogi", without the quotes. Choose a password, when prompted.

Install sudo
`apt-get -y install sudo`

For all systems
    adduser --gecos "" <username>
    groupadd sshuser
    adduser <username> sudo
    adduser <username> sshuser
Save and exit

2.3 Secure SSH logins

`nano /etc/ssh/sshd_config`

Change the following lines in the sshd_config file. You should choose a high port number in the 20000 - 65535 range. e.g. 21976

    Port 21976
    PermitRootLogin no
    X11Forwarding no
Then add these lines at the end of the sshd_config file, change <user name> to your user name:
    UseDNS no
    AllowGroups sudo sshuser

Save and exit

2.4 Restart the SSH daemon

`service ssh restart`

log in with your new user



3. Prepare System


3.1 Upgrade packages
You should now be logged in with the user you created. Everything you need to do can be done with this user and the sudo command.

For ALL versions
First of all lets make sure all the existing services and programs on our system are up to date.
    sudo apt-get update && sudo apt-get -y upgrade
    sudo apt-get clean && sudo apt-get autoclean

3.2 Install Dependencies
Now we are going to install the packages we are going to need in order to make all our programs work, the following is all 1 line
For all systems except Ubuntu16
`sudo apt-get -y install autoconf build-essential ca-certificates comerr-dev curl cfv dtach htop irssi libcloog-ppl-dev libcppunit-dev libcurl3 libncurses5-dev libterm-readline-gnu-perl libsigc++-2.0-dev libperl-dev libtool libxml2-dev ncurses-base ncurses-term ntp patch pkg-config php5 php5-cli php5-dev php5-fpm php5-curl php5-geoip php5-mcrypt php5-xmlrpc pkg-config python-scgi git screen subversion texinfo unrar-free unzip zlib1g-dev libcurl4-openssl-dev mediainfo`

For Ubuntu16 only
`sudo apt-get -y install autoconf build-essential ca-certificates comerr-dev curl cfv dtach htop irssi libcloog-ppl-dev libcppunit-dev libcurl3 libncurses5-dev libterm-readline-gnu-perl libsigc++-2.0-dev libperl-dev libtool libxml2-dev ncurses-base ncurses-term ntp patch pkg-config php7.0 php7.0-cli php7.0-dev php7.0-fpm php7.0-curl php7.0-mcrypt php7.0-xmlrpc php7.0-json pkg-config python-scgi git screen subversion texinfo unrar-free unzip zlib1g-dev libcurl4-openssl-dev mediainfo`

3.3 Raise file limits
We will raise the file limits, to ensure we do not have issues, when dealing with torrents with lots of small files, like archives.
`sudo sed -i '/# End of file/ i\* hard nofile 32768\n* soft nofile 32768\n' /etc/security/limits.conf`

3.4 Set Server IP variable
We will set a variable for your server ip which we will use when we create certificates, and configure the web server
    SERVERIP=$(ip route get 8.8.8.8 | awk 'NR==1 {print $NF}')
    
Ensure we have the correct IP address
`echo $SERVERIP`

if the IP address is incorrect or you want to use your server domain name enter it manually
`SERVERIP=<Your Server IP or Server Name>`

This variable is tied to the session, so reset it if you start a new session during the course of this guide. This variable is used in sections 4 and 7, (or Appendix A if you choose to use apach2 instead of nginx) of this guide only

4. Installing FTP - VSFTPD


4.1 Install vsftpd

If you wish to chroot users which means restrict them to their home directory, for Ubuntu 12.04, and Debian 7.6 you will need to include a backport feature. This is only required if you wish to use chroot.

For Debian 7 you need to add a backport only if you wish to use chroot
    echo "deb http://ftp.cyconet.org/debian wheezy-updates main non-free contrib" | sudo tee -a /etc/apt/sources.list.d/wheezy-updates.cyconet2.list > /dev/null
    sudo aptitude update
    sudo aptitude -o Aptitude::Cmdline::ignore-trust-violations=true -y install -t wheezy-updates debian-cyconet-archive-keyring vsftpd

For all other systems
`sudo apt-get -y install vsftpd`

4.2 Configure vsftpd

`sudo nano /etc/vsftpd.conf`

Make changes to the following lines. If they are commented out with a #, delete the # to uncomment, or add them if they are not there and then save & exit:
    listen=yes
    listen_ipv6=NO
    anonymous_enable=NO
    local_enable=YES
    write_enable=YES
    local_umask=022

Comment out the line beginning with 'rsa_private_key_file'
`#rsa_private_key_file=/etc/ssl/private/ssl-cert-snakeoil.key`

If you wish to restrict users to their home directory also uncomment/add
    chroot_local_user=YES
    allow_writeable_chroot=YES

To secure using TL/SSL uncomment/add to the end of the file. listen_port=43421 is the port you will use to access, and you will need to specify this in your ftp client. You can change it to something else if you like.

    rsa_cert_file=/etc/ssl/private/vsftpd.pem
    ssl_enable=YES
    allow_anon_ssl=NO
    force_local_data_ssl=YES
    force_local_logins_ssl=YES
    ssl_sslv2=YES
    ssl_sslv3=YES
    ssl_tlsv1=YES
    require_ssl_reuse=NO
    listen_port=43421
    ssl_ciphers=HIGH

Save and exit

4.3 Create the ssl cerificate for vsftpd

For TL/SSL you will need to make a certificate
`sudo openssl req -x509 -nodes -days 3650 -subj /CN=$SERVERIP -newkey rsa:2048 -keyout /etc/ssl/private/vsftpd.pem -out /etc/ssl/private/vsftpd.pem`


4.4 restart vsftpd

`sudo service vsftpd restart`


5 Install rtorrent & libtorrent


5.1 Get rtorrent packages
Enter the following to get the libtorrent and rtorrent packages. Make sure these are the versions that you want, before you begin. These are the latest versions at time of writing.
    cd ~
    mkdir source
    cd source
    svn co https://svn.code.sf.net/p/xmlrpc-c/code/stable xmlrpc
    curl http://rtorrent.net/downloads/libtorrent-0.13.6.tar.gz | tar xz
    curl http://rtorrent.net/downloads/rtorrent-0.9.6.tar.gz | tar xz

5.2 Configure and make xmlrpc
    cd xmlrpc
    ./configure --prefix=/usr --disable-cplusplus
    make
    sudo make install

5.3 Configure and make libtorrent
    cd ../libtorrent-0.13.6
    ./autogen.sh
    ./configure --prefix=/usr
    make -j2
    sudo make install

5.4 Configure and make rtorrent
    cd ../rtorrent-0.9.6
    ./autogen.sh
    ./configure --prefix=/usr --with-xmlrpc-c
    make -j2
    sudo make install
    sudo ldconfig

5.5 Set up directories
    cd ~ && mkdir rtorrent && cd rtorrent
    mkdir .session download watch

5.6 Edit the rtorrent configuration file
`nano ~/.rtorrent.rc`

Paste the following content into the .rtorrent.rc file. This should get you started, it is the .rtorrent.rc I use. The fine tuning of settings that one should use will depend on your set-up, and is not going to be addressed here.

    # This is the rtorrent configuration file installed by rtinst script - https://github.com/arakasi72/rtinst# This file is installed to ~/.rtorrent.rc
    # Enable/modify the options as needed, uncomment the options you wish to enable.
    # This configuration will work well with most systems, but optimal settings are dependant on specific server setup
    
    
    ### Set Directories
    method.insert = cfg.basedir,    private|const|string, (cat,"/home/<user name>/rtorrent/")
    method.insert = cfg.watch,      private|const|string, (cat,(cfg.basedir),"watch/")
    
    
    #method.insert = cfg.logs,       private|const|string, (cat,(cfg.basedir),"log/")
    #method.insert = cfg.logfile,    private|const|string, (cat,(c   fg.logs),"rtorrent-",(system.time),".log")
    
    
    session.path.set = (cat,(cfg.basedir),".session")
    directory.default.set = (cat,(cfg.basedir),"download")
    
    
    schedule = watch_directory,5,5,((load.start,(cat,(cfg.watch),"*.torrent")))
    
    
    ### BitTorrent
    # Global upload and download rate in KiB, `0` for unlimited
    throttle.global_down.max_rate.set = 0
    throttle.global_up.max_rate.set = 0
    
    
    # Maximum number of simultaneous downloads and uploads slots
    throttle.max_downloads.global.set = 150
    throttle.max_uploads.global.set = 150
    
    
    # Maximum and minimum number of peers to connect to per torrent while downloading
    throttle.min_peers.normal.set = 30
    throttle.max_peers.normal.set = 150
    
    
    # Same as above but for seeding completed torrents (seeds per torrent)
    throttle.min_peers.seed.set = -1
    throttle.max_peers.seed.set = -1
    
    
    ### Networking
    network.port_range.set = 51001-51250
    network.port_random.set = yes
    dht.mode.set = disable
    protocol.pex.set = no
    trackers.use_udp.set = yes
    
    
    # network.scgi.open_port = localhost:5000
    network.scgi.open_port = 127.0.0.1:5000
    network.http.ssl_verify_peer.set = 0
    protocol.encryption.set = allow_incoming,enable_retry,prefer_plaintext
    
    
    network.max_open_files.set = 4096
    network.max_open_sockets.set = 1536
    network.http.max_open.set = 48
    network.send_buffer.size.set = 4M
    network.receive_buffer.size.set = 4M
    
    
    ### Memory Settings
    pieces.hash.on_completion.set = no
    pieces.preload.type.set = 1
    pieces.memory.max.set = 3500M
    
    
    ### Logging:
    #   Levels = critical error warn notice info debug
    #   Groups = connection_* dht_* peer_* rpc_* storage_* thread_* tracker_* torrent_*
    #print = (cat,"Logging to ",(cfg.logfile))
    #log.open_file = "log", (cfg.logfile)
    #log.add_output = "info", "log"
    #log.add_output = "tracker_debug", "log"
    
    
    
    
    ### The following line initialises rutorrent plugins without needing to open the web interface
    execute = {sh,-c,/usr/bin/php /var/www/rutorrent/php/initplugins.php <user name> &}
    
    
    #EOF
    

Save and exit

And insert your username into the file
`perl -pi -e "s/<user name>/$LOGNAME/g" ~/.rtorrent.rc`

5.7 Check that rtorrent starts properly

`rtorrent`

After checking, close rtorrent with CTRL-Q
If you get an error, note the error and fix the configuration. 
The most likely causes will be an invalid <username>, invalid path in .rtorrent.rc or a permissions issue

5.8 Start rtorrent with screen

`screen -d -m -S rtorrent rtorrent`

6. Install rutorrent


6.1 Install rutorrent

Create the directory
`sudo mkdir /var/www && cd /var/www`

It is important that you do not change the directory throughout this section (6 Install rutorrent), until instructed to by this guide

    sudo git clone https://github.com/Novik/ruTorrent.git rutorrent
    



6.2 Configure rutorrent configuration files

    sudo mkdir /var/www/rutorrent/conf/users/$LOGNAME
    sudo mkdir /var/www/rutorrent/conf/users/$LOGNAME/plugins
    
    sudo rm rutorrent/conf/config.php
    sudo nano rutorrent/conf/config.php

Replace the contents of config.php with the following:
    <?php
    // configuration parameters
    
    // for snoopy client
    @define('HTTP_USER_AGENT', 'Mozilla/5.0 (Windows; U; Windows NT 5.1; pl; rv:1.9) Gecko/2008052906 Firefox/3.0', true);
    @define('HTTP_TIME_OUT', 30, true); // in seconds
    @define('HTTP_USE_GZIP', true, true);
    $httpIP = null; // IP string. Or null for any.
    
    @define('RPC_TIME_OUT', 5, true); // in seconds
    
    @define('LOG_RPC_CALLS', false, true);
    @define('LOG_RPC_FAULTS', true, true);
    
    // for php
    @define('PHP_USE_GZIP', false, true);
    @define('PHP_GZIP_LEVEL', 2, true);
    
    $do_diagnostic = true;
    $log_file = '/tmp/rutorrent_errors.log'; // path to log file (comment or leave blank to disable logging)
    
    $saveUploadedTorrents = true; // Save uploaded torrents to profile/torrents directory or not
    $overwriteUploadedTorrents = false; // Overwrite existing uploaded torrents in profile/torrents directory or make unique name
    
    // $topDirectory = '/home'; // Upper available directory. Absolute path with trail slash.
    $forbidUserSettings = false;
    
    //$scgi_port = 5000;
    $scgi_host = "127.0.0.1";
    
    // For web->rtorrent link through unix domain socket
    // (scgi_local in rtorrent conf file), change variables
    // above to something like this:
    //
    //$scgi_port = 0;
    //$scgi_host = "unix:///tmp/rtorrent.sock";
    
    //$XMLRPCMountPoint = "/RPC2"; // DO NOT DELETE THIS LINE!!! DO NOT COMMENT THIS LINE!!!
    
    $pathToExternals = array(
    "php" => '/usr/bin/php', // Something like /usr/bin/php. If empty, will be found in PATH.
    "curl" => '/usr/bin/curl', // Something like /usr/bin/curl. If empty, will be found in PATH.
    "gzip" => '/bin/gzip', // Something like /usr/bin/gzip. If empty, will be found in PATH.
    "id" => '/usr/bin/id', // Something like /usr/bin/id. If empty, will be found in PATH.
    "stat" => '/usr/bin/stat', // Something like /usr/bin/stat. If empty, will be found in PATH.
    );
    
    $localhosts = array( // list of local interfaces
    "127.0.0.1",
    "localhost",
    );
    
    $profilePath = '../share'; // Path to user profiles
    $profileMask = 0777; // Mask for files and directory creation in user profiles.
    // Both Webserver and rtorrent users must have read-write access to it.
    // For example, if Webserver and rtorrent users are in the same group then the value may be 0770.
    
    ?>

Save and exit

And now create the user specific config file
`sudo nano /var/www/rutorrent/conf/users/$LOGNAME/config.php`

and replace contents with the following.
    <?php
    
    $topDirectory = '/home/<user name>';
    $scgi_port = 5000;
    $XMLRPCMountPoint = "/RPC2";
    
    ?>
Save and exit.

and replace in your actual username
`sudo perl -pi -e "s/<user name>/$LOGNAME/g" /var/www/rutorrent/conf/users/$LOGNAME/config.php`

6.3 Configure rutorrent plugins

    cd rutorrent
    sudo nano conf/plugins.ini

Replace the contents of plugins.ini with the following:
NOTE: You can go in and edit this if you wish to change the defaults I have set here.
    ;; Plugins' permissions.;; If flag is not found in plugin section, corresponding flag from "default" section is used.
    ;; If flag is not found in "default" section, it is assumed to be "yes".
    ;;
    ;; For setting individual plugin permissions you must write something like that:
    ;;
    ;; [ratio]
    ;; enabled = yes ;; also may be "user-defined", in this case user can control plugin's state from UI
    ;; canChangeToolbar = yes
    ;; canChangeMenu = yes
    ;; canChangeOptions = no
    ;; canChangeTabs = yes
    ;; canChangeColumns = yes
    ;; canChangeStatusBar = yes
    ;; canChangeCategory = yes
    ;; canBeShutdowned = yes
    
    
    [default]
    enabled = user-defined
    canChangeToolbar = yes
    canChangeMenu = yes
    canChangeOptions = yes
    canChangeTabs = yes
    canChangeColumns = yes
    canChangeStatusBar = yes
    canChangeCategory = yes
    canBeShutdowned = yes
    
    
    ;; Default
    
    
    [autodl-irssi]
    enabled = user-defined
    [cookies]
    enabled = user-defined
    [cpuload]
    enabled = user-defined
    [create]
    enabled = user-defined
    [data]
    enabled = user-defined
    [diskspace]
    enabled = user-defined
    [edit]
    enabled = user-defined
    [extratio]
    enabled = user-defined
    [extsearch]
    enabled = user-defined
    [filedrop]
    enabled = user-defined
    [geoip]
    enabled = user-defined
    [lookat]
    enabled = user-defined
    [mediainfo]
    enabled = user-defined
    [ratio]
    enabled = user-defined
    [rss]
    enabled = user-defined
    [rssurlrewrite]
    enabled = user-defined
    [screenshots]
    enabled = no
    [show_peers_like_wtorrent]
    enabled = user-defined
    [throttle]
    enabled = user-defined
    [trafic]
    enabled = user-defined
    [unpack]
    enabled = user-defined
    
    
    ;; Enabled
    [_getdir]
    enabled = yes
    canBeShutdowned =no
    [_noty]
    enabled = yes
    canBeShutdowned =no
    [_task]
    enabled = yes
    canBeShutdowned =no
    [autotools]
    enabled = yes
    [datadir]
    enabled = yes
    [erasedata]
    enabled = yes
    [httprpc]
    enabled = yes
    canBeShutdowned = no
    [seedingtime]
    enabled = yes
    [source]
    enabled = yes
    [theme]
    enabled = yes
    [tracklabels]
    enabled = yes
    
    
    ;; Disabled
    [check_port]
    enabled = no
    [chunks]
    enabled = no
    [feeds]
    enabled = no
    [history]
    enabled = no
    [ipad]
    enabled = no
    [loginmgr]
    enabled = no
    [retrackers]
    enabled = no
    [rpc]
    enabled = no
    [rutracker_check]
    enabled = no
    [scheduler]
    enabled = no
    

Save and exit

6.4 Transfer ownership of rutorrent files to webserver so that they are accessible
    sudo chown -R www-data:www-data /var/www
    sudo chmod -R 755 /var/www/rutorrent


Rutorrent is now installed but you cannot access it until we have set up a web server.


7. Setup nginx Webserver

If you would prefer to use apache2 complete section 10 instead of this section. This author recommends using nginx as it is lighter on resource and easier to configure.

7.1 Install nginx

`sudo apt-get -y install nginx-full apache2-utils`

7.2 Configure your rutorrent login

Choose a user name and password for your rutorrent login.
Enter a password when prompted.
    sudo htpasswd -c /etc/nginx/.htpasswd $LOGNAME
    sudo chown www-data:www-data /etc/nginx/.htpasswd
    sudo chmod 644 /etc/nginx/.htpasswd

7.3 Create ssl certificates

`sudo openssl req -x509 -nodes -days 3650 -subj /CN=$SERVERIP -newkey rsa:2048 -keyout /etc/ssl/ruweb.key -out /etc/ssl/ruweb.crt`

7.4 Configure Nginx

We will set some basic configurations.
`sudo nano /etc/nginx/nginx.conf`

Make sure the following items are set to these values, uncomment or add them if needed
    user www-data www-data;
    pid /var/run/nginx.pid;
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    server_tokens off;
    client_max_body_size 40m;
    access_log off;
    error_log /var/log/nginx/error.log crit;
    

We also need to update the max file size we just set here to 40m in php to the same value.
For Ubuntu16 only
`sudo sed -i "/upload_max_filesize/ c\upload_max_filesize = 40M" /etc/php/7.0/fpm/php.ini`

For all other systems
`sudo sed -i "/upload_max_filesize/ c\upload_max_filesize = 40M" /etc/php5/fpm/php.ini`

and for Ubuntu 14.10 only php access settings (these can be changed on any system, but must be done on 14.10) If changing on Ubuntu16 the file is located at /etc/php/7.0/fpm/pool.d/www.conf
`sudo nano /etc/php5/fpm/pool.d/www.conf`
and make sure the following variables are uncommented and set to:
    listen.owner = www-data
    listen.group = www-data
    listen.mode = 0660
save and exit

7.5 Configure nginx Site File

For Debian 7
`sudo cp /usr/share/nginx/www/* /var/www`

For all other versions
`sudo cp /usr/share/nginx/html/* /var/www`

For all versions
    sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.old
    sudo nano /etc/nginx/sites-available/default

Replace contents of the site file with the following.

    server {        listen 80;
            #server_name <Server IP>;
            root /var/www;
            
            index index.html index.php index.htm;
            
            return 301 https://$host$request_uri;
            
            location / {
                   try_files $uri $uri/ =404;
            }
    
    
            location /rutorrent {
                   auth_basic "Restricted";
                   auth_basic_user_file /etc/nginx/.htpasswd;
                   include /etc/nginx/conf.d/php;
                   include /etc/nginx/conf.d/cache;
            }
    
    
            #include /etc/nginx/sites-available/dload-loc;
    
    
            location ~ /\.ht {
                    deny all;
            }
    }
    
    
    server {
            listen 443 ssl;
    
    
            #server_name <Server IP>;
            root /var/www;
            index index.html index.php index.htm;
    
    
            client_max_body_size 40m;
            
            ssl_certificate /etc/ssl/ruweb.crt;
            ssl_certificate_key /etc/ssl/ruweb.key;
            ssl_session_timeout 5m;
            
            location / {
                   try_files $uri $uri/ =404;
            }
    
    
            location /rutorrent {
                   client_max_body_size 40m;
                   auth_basic "Restricted";
                   auth_basic_user_file /etc/nginx/.htpasswd;
                   include /etc/nginx/conf.d/php;
                   include /etc/nginx/conf.d/cache;
            }
    
    
            #include /etc/nginx/sites-available/dload-loc;
    
    
            location ~ /\.ht {
                    deny all;
            }
    
    
    }
    

save and exit

and to insert our server's ip address
`sudo perl -pi -e "s/<Server IP>/$SERVERIP/g" /etc/nginx/sites-available/default`

Now we will create the files for php and caching, that are 'included' in the rutorrent location in the main site file.

`sudo nano /etc/nginx/conf.d/php`
and replace the contents with the following

NOTE: Ubuntu 16 only find and uncomment the line ‘fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;’ and delete or comment out the line below it ‘fastcgi_pass unix:/var/run/php5-fpm.sock;’
    location ~ \.php$ {
               fastcgi_split_path_info ^(.+\.php)(/.+)$;
    #         fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
               fastcgi_pass unix:/var/run/php5-fpm.sock;
               fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
               fastcgi_index index.php;
               include fastcgi_params;
    }

save and exit

`sudo nano /etc/nginx/conf.d/cache`
and replace the contents with
    location ~* \.(jpg|jpeg|gif|css|png|js|woff|ttf|svg|eot)$ {
            expires 365d;
    }

7.6 Restart nginx

For Ubuntu16 only
`sudo service nginx restart && sudo service php7.0-fpm restart`

For all other systems
`sudo service nginx restart && sudo service php5-fpm restart`
Make sure rtorrent is running and log into RuTorrent by going to http://<Server IP>/rutorrent.

7.6 HTTPS Download

If you wish to access your home directory via the web to download files, follow this section. I recommend using ftp for downloads, but this is an alternative if for what ever reason ftp is a problem for you.

I am using the same password file that we set up for rutorrent.

We need to add the location for users home directory.
`sudo nano /etc/nginx/sites-available/dload-loc`

and replace contents with the following

    location ~ ^/download/(.+?)(/.*)?$ {
        alias /home/$1$2;
        charset UTF-8;
        set $user $1;
        if ($remote_user = '') { break; }
        if ($user != $remote_user) { return 403; }
        auth_basic "Restricted";
        auth_basic_user_file /etc/nginx/.htpasswd;
        index index.html index.htm; autoindex on;
    }
    

save and exit.

To enable download nano into the site file
`sudo nano /etc/nginx/sites-available/default`

and uncomment the line 
`#include /etc/nginx/sites-available/dload-loc;`

and reload nginx
`sudo service nginx reload`

(to disable do the same except comment out the line) 

Set permissions on directories so the web server can access them, the ~ in the command below is the current users home directory, and will also change permissions on all subdirectories.


    find ~ -type d -print0 | xargs -0 chmod 755 
    

You should now be able to access your home directory at https://<Server IP>/download/<user name>


8 Autodl-irssi


Autodl-irssi is a powerful program that can be set up to automatically download torrents that match your description.
It is more powerful than and recommended over RSS for trackers that have an IRC announce channel.

8.1 Install dependencies

(irssi was installed earlier in this tutorial)

Note that this command is one long line, not two separate commands

`sudo apt-get -y install git libarchive-zip-perl libnet-ssleay-perl libhtml-parser-perl libxml-libxml-perl libjson-perl libjson-xs-perl libxml-libxslt-perl libxml-libxml-perl libjson-rpc-perl libarchive-zip-perl`



8.2 Install Autodl-irssi

    mkdir -p ~/.irssi/scripts/autorun
    cd ~/.irssi/scripts
    curl -sL http://git.io/vlcND | grep -Po '(?<="browser_download_url": ")(.*-v[\d.]+.zip)' | xargs wget --quiet -O autodl-irssi.zip
    unzip -o autodl-irssi.zip
    rm autodl-irssi.zip
    cp autodl-irssi.pl autorun/
    mkdir -p ~/.autodl
    touch ~/.autodl/autodl.cfg && touch ~/.autodl/autodl2.cfg

8.3 Install the rutorrent plugin for Autodl-irssi

    cd /var/www/rutorrent/plugins
    sudo git clone https://github.com/autodl-community/autodl-rutorrent.git autodl-irssi
    sudo mkdir /var/www/rutorrent/conf/users/$LOGNAME/plugins/autodl-irssi
    sudo cp autodl-irssi/_conf.php /var/www/rutorrent/conf/users/$LOGNAME/plugins/autodl-irssi/conf.php

8.4 Transfer ownership of Autodl-irssi to the webserver

`sudo chown -R www-data:www-data /var/www`

8.5 Configure Autodl-irssi passwords.

Edit the autodl-irssi conf.php file to add a port and password.


`sudo nano /var/www/rutorrent/conf/users/$LOGNAME/plugins/autodl-irssi/conf.php`

Replace the content of conf.php file with the following
You can change the port number and password to ones of your choice.
    <?php
    
    $autodlPort = 38800;
    $autodlPassword = "fab7Rxtpp";
    
    ?>

Save and exit

Edit the ~/.autodl/autodl2.cfg file
    cd ~/.autodl
    nano autodl2.cfg

Copy the following content into the autodl.cfg file
Note that the GUI port and password must match the ones from the conf.php file
    [options]
    gui-server-port = 38800
    gui-server-password = fab7Rxtpp

Save and exit

8.6 Start IRSSI

If you want to use irssi for other things it is very customisable, but that is a whole separate subject. For now we will just start it
`screen -d -m -S irssi irssi`

If rtorrent is not already running go ahead and start that to.
`screen -d -m -S rtorrent rtorrent`

Now login to your rutorrent web interface and make sure it is working


9 Start irssi and rtorrent on boot

We want to start these services automatically when the system boots.

9.1 Create script file


`sudo nano /usr/local/bin/rtcheck`

and add the following
    #!/bin/bash
    # rTorrent Auto Restart
    PATH=/usr/local/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/bin:/sbin
    FILE="$HOME/rtorrent/.session/rtorrent.lock"
    
    service_running(){
    pgrep -fx -u $LOGNAME $1 > /dev/null
    }
    
    for arg do if ! ( service_running $arg )
      then
        if [[ $arg = "rtorrent" && -a $FILE ]]
          then
            echo "Removing $FILE"
            rm -f $FILE
        fi
        echo "Starting $arg"
        screen -d -m -S $arg $arg
      else
        echo "$arg already running"
    fi
    done

save and exit

Make it executable
`sudo chmod 755 /usr/local/bin/rtcheck`

9.2 Add to crontab


To open crontab type
`crontab -e`

And add the following line at the end of the file
`@reboot sleep 5; /usr/local/bin/rtcheck irssi rtorrent`

Save and exit

Now both services will start on reboot. If they don't then it is probably due to start-up order of services. Change the line to
`@reboot sleep 10; /usr/local/bin/rtcheck irssi rtorrent`
This should fix it, with a 10 second delay before running.


If you just want to start rtorrent, you can remove the irssi argument like in the next example

If you want to regularly check that rtorrent is running and start it if it is not, you could also add the line
    
    */5 * * * * /usr/local/bin/rtcheck rtorrent

This will check every 5 minutes.

10. Add New User

This section will cover adding an additional user, and all the configuration. This does not cover using individual IP's for each user. This is something I can add if their is a demand for it.

To make this easier we will set a variable for the new user name before we begin, which we can then user throughout this process.

`newuser=<new username>`

10.1 Add user

`sudo adduser --gecos "" $newuser`

if you want to grant them ssh access then 
`sudo adduser $newuser sshuser`

10.2 rtorrent

First we will create the rtorrent directories
    sudo mkdir /home/$newuser/rtorrent
    sudo mkdir /home/$newuser/rtorrent/downloads
    sudo mkdir /home/$newuser/rtorrent/.session
    sudo mkdir /home/$newuser/rtorrent/watch

Now we need to set the .rtorrent.rc file. Use the same template as in section 5.6 of this guide. We need to configure unique ports for rtorrent, scgi. In this example we will use port 5001 for scgi and for the rtorrent port range, 51251-51500. You can use other ports just make sure they are unique to this user.

`sudo nano /home/$newuser/.rtorrent.rc`

copy in the text from the template in section 5.6 and then find and change the following to our new ports.
    port_range = 51251-51500
    network.scgi.open_port = 127.0.0.1:5001

save and exit

then replace <user name> in the file with our new user name.
`sudo perl -pi -e "s/<user name>/$newuser/g" /home/$newuser/.rtorrent.rc`

10.3 rutorrent

First we will make the directory
    sudo mkdir /var/www/rutorrent/conf/users/$newuser
    sudo mkdir /var/www/rutorrent/conf/users/$newuser/plugins

and create the user confing file, where we will use the same scgi port as we did in the rtorrent config, and also use a unique RPC mount. In this example RPC3
`sudo nano /var/www/rutorrent/conf/users/$newuser/config.php`

And replace the content with the following, replacing <username> with the actual user's name
    <?php
    
    $topDirectory = '/home/<username>';
    $scgi_port = 5001;
    $XMLRPCMountPoint = "/RPC3";
    
    ?>
    

save and exit

And add our user to the rutorrent password file
`sudo htpasswd /etc/nginx/.htpasswd $newuser`

10.4 autodl-irssi

We will create the directories we need and download the autodl scripts
    sudo mkdir /var/www/rutorrent/conf/users/$newuser/plugins/autodl-irssi
    sudo mkdir -p /home/$newuser/.irssi/scripts/autorun
    cd /home/$newuser/.irssi/scripts
    sudo wget --no-check-certificate -O autodl-irssi.zip http://update.autodl-community.com/autodl-irssi-community.zip
    sudo unzip -o autodl-irssi.zip
    sudo rm autodl-irssi.zip
    sudo cp autodl-irssi.pl autorun/
    sudo mkdir -p /home/$newuser/.autodl
    sudo touch /home/$newuser/.autodl/autodl.cfg
    sudo touch /home/$newuser/.autodl/autodl2.cfg
    


Now we will add the autodl config. We need to set a port and password, which are unique to this user.

`sudo nano /home/$newuser/.autodl/autodl2.cfg`

and replace contents with the following, you can change the values.
    [options]
    gui-server-port = 36755
    gui-server-password = ct7HRww3

Save and exit

now we need to use the same port and password in the rutorrent autodl config
`sudo nano /var/www/rutorrent/conf/users/$newuser/plugins/autodl-irssi/conf.php`

and replace the contents with the following
    <?php
    
    $autodlPort = 36755;
    $autodlPassword = "ct7HRww3";
    
    ?>

10.5 Permissions

Now we need to set ownership and permissions
    sudo chown -R $newuser:$newuser /home/$newuser
    sudo chown -R www-data:www-data /var/www/rutorrent/conf/users/$newuser
    sudo chmod -R 755 /var/www/rutorrent/conf/users/$newuser
    


10.6 Schedule with crontab
And finally add the cron jobs so rtorrent and irssi are started automatically
`sudo crontab -u $newuser -e`

and add the lines
    @reboot sleep 10; /usr/local/bin/rtcheck irssi rtorrent
    */10 * * * * /usr/local/bin/rtcheck irssi rtorrent

Check everything is working and send all the relevant info to the new user.

The remaining sections are optional, an alternative web server

Appendix A - Setup Apache Web Server (alternative to nginx in section 7)

A.1 Install Apache and webserver modules
    sudo apt-get -y install apache2 apache2-utils libapache2-mod-php5
    sudo a2enmod auth_digest
    sudo a2enmod reqtimeout
    sudo a2enmod ssl

A.2 Edit the Apache configuration file
    sudo nano /etc/apache2/apache2.conf
    
Edit the following lines in the apache2.conf file. Add them if they are absent.

    
    ServerSignature Off
    Timeout 30
    ServerTokens Prod
    
A.3 Create SSL Certificates

    sudo openssl req -x509 -nodes -days 3650 -subj /CN=$SERVERIP -newkey rsa:2048 -keyout /etc/ssl/ruweb.key -out /etc/ssl/ruweb.crt
    

A.4 Configure your rutorrent login
Choose a user name and password for your rutorrent login.
<WEBusername> can be the same as your system <username> but it would be more secure to choose a new user name.
Enter a password when prompted.
    sudo htdigest -c /etc/apache2/htpasswd rutorrent <WEBusername>
    

A.5 Configure Apache access
For Debian 7
    sudo cp /etc/apache2/sites-available/default /etc/apache2/sites-available/default.old
    sudo nano /etc/apache2/sites-available/default
    
For all other versions
    sudo cp /var/www/html/index.html /var/www/index.html
    sudo cp /etc/apache2/sites-available/000-default.conf  /etc/apache2/sites-available/000-default.old
    sudo nano /etc/apache2/sites-available/000-default.conf
    

For all systems replace the contents with the following, be sure to replace <Server IP> with your server’s IP
NOTE 1: If you do not wish to redirect to SSL you can remove or comment out the 3rd line ‘Redirect 301 / https://<Server IP>/’
    <VirtualHost *:80>
            ServerAdmin webmaster@localhost
            Redirect 301 / https://<Server IP>/
            DocumentRoot /var/www
            <Directory />
                    Options FollowSymLinks
                    AllowOverride None
            </Directory>
            <Directory /var/www/>
                    Options Indexes FollowSymLinks MultiViews
                    AllowOverride None
                    Order allow,deny
                    allow from all
            </Directory>
    
            ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
            <Directory "/usr/lib/cgi-bin">
                    AllowOverride None
                    Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
                    Order allow,deny
                    Allow from all
            </Directory>
    
            ErrorLog ${APACHE_LOG_DIR}/error.log
    
            # Possible values include: debug, info, notice, warn, error, crit,
            # alert, emerg.
            LogLevel warn
    
            CustomLog ${APACHE_LOG_DIR}/access.log combined
    
    
            <Location /rutorrent>
                    AuthType Digest
                    AuthName "rutorrent"
                    AuthDigestProvider file
                    AuthUserFile /etc/apache2/htpasswd
                    Require valid-user
                    SetEnv R_ENV "/var/www/rutorrent"
                    Options -Indexes
            </Location>
    
    </VirtualHost>
    
    <VirtualHost *:443>
            ServerAdmin webmaster@localhost
             DocumentRoot /var/www
            
            <Directory />
                    Options FollowSymLinks
                    AllowOverride None
            </Directory>
    
            <Directory /var/www/>
                    Options Indexes FollowSymLinks MultiViews
                    AllowOverride None
                    Order allow,deny
                    allow from all
            </Directory>
    
            ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
            <Directory "/usr/lib/cgi-bin">
                    AllowOverride None
                    Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
                    Order allow,deny
                    Allow from all
            </Directory>
    
            ErrorLog ${APACHE_LOG_DIR}/error.log
    
            # Possible values include: debug, info, notice, warn, error, crit,
            # alert, emerg.
            LogLevel warn
    
            CustomLog ${APACHE_LOG_DIR}/ssl_access.log combined
            #   SSL Engine Switch:
            #   Enable/Disable SSL for this virtual host.
            SSLEngine on
            SSLCertificateFile /etc/ssl/ruweb.crt
            SSLCertificateKeyFile /etc/ssl/ruweb.key
    
            <FilesMatch "\.(cgi|shtml|phtml|php)$">
                    SSLOptions +StdEnvVars
            </FilesMatch>
            <Directory /usr/lib/cgi-bin>
                    SSLOptions +StdEnvVars
            </Directory>
    
            BrowserMatch "MSIE [2-6]" \
                    nokeepalive ssl-unclean-shutdown \
                    downgrade-1.0 force-response-1.0
            # MSIE 7 and newer should be able to use keepalive
            BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown
    
            <Location /rutorrent>
                    AuthType Digest
                    AuthName "rutorrent"
                    AuthDigestProvider file
                    AuthUserFile /etc/apache2/htpasswd
                    Require valid-user
                    SetEnv R_ENV "/var/www/rutorrent"
                    Options -Indexes
            </Location>
    
    </VirtualHost>
    

save and exit

To insert our servers ip address
For Debian 7
`sudo perl -pi -e "s/<Server IP>/$SERVERIP/g" /etc/apache2/sites-available/default`

For all other versions
`sudo perl -pi -e "s/<Server IP>/$SERVERIP/g" /etc/apache2/sites-available/000-default.conf`


A.6 Restart Apache

    sudo service apache2 restart
    

Make sure rtorrent is running and log into RuTorrent by going to http://<Server IP>/rutorrent.


A.7 HTTPS Download

If you wish to set up https downloads follow this sub-section
We need to add directory block to our site file. We will add it in the https section only, and we need to add one for each user. We will use the same password file as rutorrent

For Debian 7
`sudo nano /etc/apache2/sites-available/default`

For all other versions
`sudo nano /etc/apache2/sites-available/000-default.conf`

For all systems add the following block below the rutorrent block in the https section of the file, or right at the end of the file just before </VirtualHost> Replace all instances of <user name> with the user name who you want to grant access to their home directory.
    Alias /download/<user name> /home/<user name>
    <Directory /home/<user name>>
                    AuthType Digest
                    AuthName "rutorrent"
                    AuthDigestProvider file
                    AuthUserFile /etc/apache2/htpasswd
                    Require user <user name>
                    Options Indexes FollowSymLinks MultiViews
    </Directory>
    

Save and Exit.

Restart Apache2
`sudo service apache2 restart`

Set permissions on directories so the web server can access them, the ~ in the command below is the current users home directory, and will also change permissions on all subdirectories.


    find ~ -type d -print0 | xargs -0 chmod 755 
     

You should now be able to access the home directory for downloads via https://<Server IP>/download/<user name>