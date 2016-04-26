https://github.com/gitlabhq/gitlab-recipes/tree/master/install/centos

```
    rpm --import http://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL
    rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
    yum -y update
    yum -y install vim-enhanced httpd readline readline-devel ncurses-devel gdbm-devel glibc-devel tcl-devel openssl-devel curl-devel expat-devel db4-devel byacc sqlite-devel gcc-c++ libyaml libyaml-devel libffi libffi-devel libxml2 libxml2-devel libxslt libxslt-devel libicu libicu-devel python-devel redis sudo mysql-server wget mysql-devel crontabs logwatch logrotate perl-Time-HiRes libxslt-devel libyaml-devel libxml2-devel gdbm-devel libffi-devel zlib zlib-devel openssl-devel libyaml-devel readline readline-devel curl-devel openssl-devel pcre-devel git memcached-devel valgrind-devel mysql-devel ImageMagick-devel ImageMagick libicu libicu-devel libffi-devel make bzip2 autoconf automake libtool bison iconv-devel redis gcc-c++ patch readline readline-devel zlib zlib-devel libyaml-devel libffi-devel openssl-devel make bzip2 autoconf automake libtool bison

    ## Ruby関連インストール ##
    bash -s stable < <(curl -s https://raw.github.com/wayneeseguin/rvm/master/binscripts/rvm-installer)
    source /etc/profile.d/rvm.sh
    rvm install ruby 1.9.3
    gem install bundler --no-rdoc --no-ri
    gem install charlock_holmes --version '0.6.9' --no-rdoc --no-ri
    gem install sanitize -v '2.0.3'

    ## MySQLインストール
    chkconfig mysqld on
    service mysqld start
    #mysql_secure_installation
    cat << _EOF_ | mysql -u root -p mysql
      CREATE USER gitlab@localhost IDENTIFIED BY 'gitlab';
      CREATE DATABASE gitlab_production;
      GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER ON gitlab_production.* TO gitlab@localhost;
_EOF_

    ## redis起動 ## 
    chkconfig redis on
    service redis start

    ## gitユーザ追加 ##
    adduser --system --shell /bin/bash --comment 'GitLab' --create-home --home-dir /home/git git
    su - git
      mkdir .ssh
      touch .ssh/authorized_keys
      chmod 700 .ssh
      chmod 600 .ssh/authorized_keys
      git config --global user.name  "GitLab"
      git config --global user.email "gitlab@example.com"
    exit

    ## gitlab-shellインストール ##
    su - git
      git clone https://github.com/gitlabhq/gitlab-shell.git
      cd gitlab-shell
      git checkout -b v1.4.0 v1.4.0
      cp config.yml.example config.yml
#      sed -i 's|http://localhost/|http://localhost:9292/|' config.yml
      ./bin/install
    exit

    ## GitLabインストール ##
    su - git
      git clone https://github.com/gitlabhq/gitlabhq.git gitlab
      cd gitlab
      git checkout 5-1-stable
      cp config/gitlab.yml.example config/gitlab.yml
#      vi config/gitlab.yml
      chown -R git log/
      chown -R git tmp/
      chmod -R u+rwX log/
      chmod -R u+rwX tmp/
      cp config/puma.rb.example config/puma.rb
#      vi config/puma.rb
      cp config/database.yml.mysql config/database.yml
      sed -i 's/password: "secure password"/password: mysql/' config/database.yml
      mkdir ~/gitlab-satellites
      bundle install --deployment --without development test postgres
      bundle exec rake gitlab:setup RAILS_ENV=production
    exit

    ## GitLabの起動スクリプト導入＆実行 ##
    curl --output /etc/init.d/gitlab https://raw.github.com/gitlabhq/gitlab-recipes/5-1-stable/init.d/gitlab
    chmod +x /etc/init.d/gitlab
    chkconfig --add gitlab

    ## SSL導入 ##
#	yum -y install mod_ssl
#	cd /etc/pki/tls/certs/
#	sed -i 's/365/3650/g' Makefile
#	make server.crt
#	vi /etc/httpd/conf.d/ssl.conf

```