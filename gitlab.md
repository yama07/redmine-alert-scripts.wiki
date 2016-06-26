https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/install/installation.md
https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/install/relative_url.md


yum groupinstall "Development Tools"

yum install kernel-devel kernel-headers

yum install zlib-devel openssl-devel gdbm-devel readline-devel ncurses-devel ibcurl-devel pkgconfig

sudo yum install epel-release
sudo yum install nodejs npm



yum install curl-devel expat-devel gettext-devel   openssl-devel zlib-devel perl-ExtUtils-MakeMaker
cd /usr/local/src
curl -O --progress https://www.kernel.org/pub/software/scm/git/git-2.7.4.tar.gz
tar xvfz git-2.7.4.tar.gz
cd ./git-2.7.4
./configure
make prefix=/opt/git-2.7.4 all
make prefix=/opt/git-2.7.4 install
ln -s /opt/git-2.7.4/bin/git* /usr/local/bin/


yum install openssl-devel readline-devel zlib-devel curl-devel

git clone https://github.com/sstephenson/rbenv.git /opt/rbenv
git clone https://github.com/sstephenson/ruby-build.git /opt/rbenv/plugins/ruby-build

cat << '_EOF_' > /etc/profile.d/rbenv.sh
export RBENV_ROOT=/opt/rbenv
export PATH=${RBENV_ROOT}/bin:$PATH
eval "$(rbenv init -)"
_EOF_

rbenv install 2.1.8
rbenv rehash 
rbenv global 2.1.8
gem install bundler



cd /usr/local/src
curl -O --progress https://storage.googleapis.com/golang/go1.5.3.linux-amd64.tar.gz
tar -C /usr/local -xzf go1.5.3.linux-amd64.tar.gz
ln -s /usr/local/go/bin/* /usr/local/bin/


useradd git



yum install mariadb mariadb-server mariadb-devel
systemctl enable mariadb
systemctl start mariadb

mysql_secure_installation

mysql -u root -p
CREATE USER 'git'@'localhost' IDENTIFIED BY 'gitgit';
SET storage_engine=INNODB;
CREATE DATABASE IF NOT EXISTS `gitlabhq_production` DEFAULT CHARACTER SET `utf8` COLLATE `utf8_unicode_ci`;
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, CREATE TEMPORARY TABLES, DROP, INDEX, ALTER, LOCK TABLES ON `gitlabhq_production`.* TO 'git'@'localhost';





yum install redis
cp /etc/redis.conf /etc/redis.conf.orig
sed 's/^port .*/port 0/' /etc/redis.conf.orig > /etc/redis.conf
echo 'unixsocket /var/run/redis/redis.sock' >> /etc/redis.conf
echo 'unixsocketperm 770' >> /etc/redis.conf

echo 'd  /var/run/redis  0755  redis  redis  10d  -' > /etc/tmpfiles.d/redis.conf

systemctl enable redis
systemctl start redis

usermod -aG redis git





sudo yum install icu libicu-devel cmake

chmod 777 /home/git
cd /home/git

sudo -u git -H git clone https://gitlab.com/gitlab-org/gitlab-ce.git -b 8-9-stable gitlab

cd /home/git/gitlab

sudo -u git -H cp config/gitlab.yml.example config/gitlab.yml
sudo -u git -H vi config/gitlab.yml
diff config/gitlab.yml config/gitlab.yml.example 

sudo -u git -H cp config/secrets.yml.example config/secrets.yml
sudo -u git -H chmod 0600 config/secrets.yml


chown -R git log/
chown -R git tmp/
chmod -R u+rwX,go-w log/
chmod -R u+rwX tmp/

sudo chmod -R u+rwX tmp/pids/
sudo chmod -R u+rwX tmp/sockets/

sudo -u git -H mkdir public/uploads/
chmod 0700 public/uploads

chmod -R u+rwX builds/

chmod -R u+rwX shared/artifacts/

sudo -u git -H cp config/unicorn.rb.example config/unicorn.rb

vi config/unicorn.rb

sudo -u git -H cp config/initializers/rack_attack.rb.example config/initializers/rack_attack.rb

sudo -u git -H git config --global core.autocrlf input
sudo -u git -H git config --global gc.auto 0

sudo -u git -H cp config/resque.yml.example config/resque.yml



sudo -u git cp config/database.yml.mysql config/database.yml
vi config/database.yml
sudo -u git -H chmod o-rwx config/database.yml


sudo -u git sh -c ". /etc/profile; bundle install --deployment --without development test postgres aws kerberos"


sudo -u git sh -c ". /etc/profile; bundle exec rake gitlab:shell:install REDIS_URL=unix:/var/run/redis/redis.sock RAILS_ENV=production"


cd /home/git
sudo -u git -H git clone https://gitlab.com/gitlab-org/gitlab-workhorse.git
cd gitlab-workhorse
sudo -u git -H git checkout v0.7.5
sudo -u git sh -c "export PATH=$PATH; make"


cd /home/git/gitlab

sudo -u git sh -c ". /etc/profile; bundle exec rake gitlab:setup RAILS_ENV=production"

sudo -u git sh -c ". /etc/profile; bundle exec rake add_limits_mysql RAILS_ENV=production"

cp lib/support/init.d/gitlab /etc/init.d/gitlab
vi /etc/init.d/gitlab


sudo -u git sh -c ". /etc/profile; bundle exec rake gitlab:env:info RAILS_ENV=production"

sudo -u git sh -c ". /etc/profile; bundle exec rake assets:precompile RAILS_ENV=production"



sudo -u git sh -c ". /etc/profile; bundle exec rake assets:clean assets:precompile RAILS_ENV=production"



yum install http://nginx.org/packages/centos/7/noarch/RPMS/nginx-release-centos-7-0.el7.ngx.noarch.rpm
yum install --enablerepo=nginx nginx

