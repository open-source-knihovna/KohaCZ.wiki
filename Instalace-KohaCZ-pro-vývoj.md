Návod je napsán pro systém Debian jessie
----------------------------------------
`wget -q -O- http://debian.koha-community.org/koha/gpg.asc | sudo apt-key add -`

`echo "deb http://debian.koha-community.org/koha stable main" | sudo tee /etc/apt/sources.list.d/koha.list`

`sudo apt-get update && sudo apt-get install -y mysql-server koha-common koha-deps koha-perldeps git vim apache2 sudo sed curl`

`cd /tmp && git clone https://github.com/open-source-knihovna/KohaCZ.git`

`sudo mv /tmp/KohaCZ /etc/koha/`

`sudo a2dismod mpm_event mpm_worker && sudo a2enmod rewrite mpm_prefork mpm_itk cgi && sudo service apache2 start`

`sudo koha-create --create-db test`

`cd /etc/koha/KohaCZ/installer/data/mysql && cat kohastructure.sql sysprefs.sql  | sudo mysql --defaults-extra-file=/etc/mysql/koha-common.cnf koha_test`

`sudo sed -ie '5931,5947d' /usr/share/koha/intranet/cgi-bin/installer/data/mysql/updatedatabase.pl`

`sudo dpkg-reconfigure koha-common`

`sudo cp /etc/koha/KohaCZ/installer/data/apache-dev.conf /etc/apache2/sites-available/test.conf`

`sudo sed -i 's_/usr/share/koha/lib_/etc/koha/KohaCZ:/opt/Komodo-PerlRemoteDebugging-4.4.1-20896-linux-x86_g' /etc/koha/apache-shared.conf`

`sudo sed -i 's_/usr/share/koha/intranet/htdocs_/etc/koha/KohaCZ/koha-tmpl_g' /etc/koha/apache-shared-intranet.conf`

`sudo sed -i 's_/usr/share/koha/intranet/cgi-bin/search.pl_/etc/koha/KohaCZ/catalogue/search.pl_g' /etc/koha/apache-shared-intranet.conf`

`sudo sed -i 's_/usr/share/koha/intranet/cgi-bin/_/etc/koha/KohaCZ/_g' /etc/koha/apache-shared-intranet.conf`

`sudo sed -i 's_/usr/share/koha/opac/htdocs_/etc/koha/KohaCZ/koha-tmpl_g' /etc/koha/apache-shared-opac.conf`

`sudo sed -i 's_/usr/share/koha/opac/cgi-bin/opac/_/etc/koha/KohaCZ/opac/_g' /etc/koha/apache-shared-opac.conf`

`sudo sed -i 's_/usr/share/koha/intranet/cgi-bin_/etc/koha/KohaCZ/_g' /etc/koha/sites/test/koha-conf.xml`

`sudo sed -i 's_/usr/share/koha/opac/cgi-bin/opac_/etc/koha/KohaCZ/opac/_g' /etc/koha/sites/test/koha-conf.xml`

`sudo sed -i 's_/usr/share/koha/opac/htdocs/opac-tmpl_/etc/koha/KohaCZ/koha-tmpl/opac-tmpl/_g' /etc/koha/sites/test/koha-conf.xml`

`sudo sed -i 's_/usr/share/koha/intranet/htdocs/intranet-tmpl_/etc/koha/KohaCZ/koha-tmpl/intranet-tmpl/_g' /etc/koha/sites/test/koha-conf.xml`

`sudo sed -i 's_/usr/share/koha/intranet/htdocs/intranet-tmpl/prog/en/includes/_/etc/koha/KohaCZ/koha-tmpl/_g' /etc/koha/sites/test/koha-conf.xml`

`echo "Listen 8080" | sudo tee -a /etc/apache2/ports.conf`

`echo "127.0.1.1 koha.local" | sudo tee -a /etc/hosts`

    sudo tee /usr/local/bin/tailkoha-intra <<EOF
    #!/bin/sh
    tailf -n 30 /var/log/koha/test/intranet-error.log
    EOF

`sudo chmod +x /usr/local/bin/tailkoha-intra`

    sudo tee /usr/local/bin/tailkoha-opac <<EOF
    #!/bin/sh
    tailf -n 30 /var/log/koha/test/opac-error.log
    EOF

`sudo chmod +x /usr/local/bin/tailkoha-opac`

`sudo chmod g+r /var/log/koha -R && sudo chgrp test-koha /var/log/koha -R && sudo usermod -a -G test-koha "$USER"`

`cd /tmp && wget http://downloads.activestate.com/Komodo/releases/archive/4.x/4.4.1/remotedebugging/Komodo-PerlRemoteDebugging-4.4.1-20896-linux-x86.tar.gz && tar xzf Komodo-PerlRemoteDebugging-4.4.1-20896-linux-x86.tar.gz`

`sudo mv Komodo-PerlRemoteDebugging-4.4.1-20896-linux-x86* /opt/`

`sudo apt-get install vim-python-jedi`

`mkdir -p ~/.vim/autoload ~/.vim/bundle && curl -LSso ~/.vim/autoload/pathogen.vim https://tpo.pe/pathogen.vim`

`cd ~/.vim/bundle && git clone https://github.com/joonty/vdebug.git`

    tee -a ~/.vimrc <<EOF
    execute pathogen#infect()
    syntax on
    colorscheme industry
    filetype plugin indent on

    call pathogen#helptags()
    EOF

`sudo mkdir -p /root/.vim/autoload /root/.vim/bundle`

`sudo ln -s /home/$USER/.vim/autoload/pathogen.vim /root/.vim/autoload/`

`sudo ln -s /home/$USER/.vim/bundle/vdebug /root/.vim/bundle/`

    sudo tee -a /root/.vimrc <<EOF
    execute pathogen#infect()
    syntax on
    colorscheme industry
    filetype plugin indent on

    call pathogen#helptags()
    EOF

`sudo service apache2 restart`

    echo "Installation is complete ! :)" && \
    echo "Now go to http://koha.local:8080 & enter these credentials:" && \
    echo "Username: $(sudo xmlstarlet sel -t -v 'yazgfs/config/user' /etc/koha/sites/test/koha-conf.xml)" && \
    echo "Password: $(sudo xmlstarlet sel -t -v 'yazgfs/config/pass' /etc/koha/sites/test/koha-conf.xml)"
