I recently (10/1/2019) installed eol_website on a GNU/Linux laptop (distro = PureOS which is similar to Ubuntu).  Here is a cleaned up version of what I did. I may have made mistakes in the cleanup process, but maybe this information will be useful.

### Install appropriate version of ruby, and initialize the web app
```
  <install rbenv, e.g. with sudo apt-get install rbenv>
rbenv init
  <add to .bashrc the following: eval "$(rbenv init -)">
  <restart shell (or whatever) to activate this>
mkdir -p "$(rbenv root)"/plugins
git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build
rbenv install 2.4.4
gem install bundler -v 1.17.3 -n ~/.rbenv/versions/2.4.4/bin -w
  <NOTE: since I did this the web app has been updated to use bundler 2.0.2>
rbenv rehash
  <cd to your clone of the eol_website repo>
bundle
```
### Install and set up mariadb (mysql)
```
sudo apt-get install libmariadb-dev
sudo apt-get install mariadb-server
cp -p config/secrets.sample.yml config/secrets.tml
  <add json_web_token_secret: ... to the secrets file>
  <start mariadb = mysql>
sudo mysql_secure_installation
  <set the root password>
sudo mysql -u root -p
create user 'eol'@'localhost' identified by 'eol';
  <change 'root' to 'eol' in secrets.yml, change passwords to agree with 'eol' user>
create database eol_development;
grant all privileges on eol_development.* to 'eol'@'localhost';
flush privileges;
```
### Install and start neo4j, which requires Java
```
sudo apt-get install openjdk-8-jdk
  <download Neo4j Community Edition 3.5.11 from neo4j.com>
tar xzf ~/Downloads/neo4j-community-3.5.11-unix.tar.gz 
cd /usr/local/src; tar xzf ~/Downloads/neo4j-community-3.5.11-unix.tar.gz
/usr/local/src/neo4j-community-3.5.11/bin/neo4j start
  <set neo4j password in secrets.yml correctly>
```
### Install elasticsearch
```
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.2.1-amd64.deb
sudo dpkg -i elasticsearch-7.2.1-amd64.deb
sudo systemctl start elasticsearch
```
### Get the web app started
```
bin/rake db:migrate RAILS_ENV=development 
bin/rails r 'user = User.create!({email: "qwy104@mumble.net", username: "eol4", password: "not-in-wiki", role: :power_user}); user.activate'
mysql -ueol -peol eol_development
bin/rails s
  <get api token>
```
Maybe in future for benefit of neo4j: increase OS limit on number of open files