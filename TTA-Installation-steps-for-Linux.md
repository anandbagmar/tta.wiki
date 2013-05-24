* Tried on Ubuntu 13.04(VM)

1. Install ruby 1.9.3:
 * [Ruby 1.9.3](http://pkgs.org/ubuntu-13.04/ubuntu-universe-i386/ruby1.9.3_1.9.3.194-8.1ubuntu1_all.deb.html)
2. Install mysql 5.5.28 start the server
 * [Mysql](https://help.ubuntu.com/13.04/serverguide/mysql.html)
3. Resolve dependancies:
 * mysql dependancies:
   * _gem install mysql2_
   * _sudo apt-get install libmysqlclient-dev_
 * Nokogiri requirements:
   * _sudo apt-get install libxslt-dev libxml2-dev_
   * _sudo gem install nokogiri_
 *  Install QT SDK :
   * [QT-SDK](http://www.wikihow.com/Install-Qt-SDK-on-Ubuntu-Linux)
 * Install git client:
   * _sudo apt-get install git-core_ [Details](http://docs.oseems.com/general/operatingsystem/ubuntu/install-git-client)
4. Get the TTA code from github by following below process:
  * [Generate SSH Keys](https://help.github.com/articles/generating-ssh-keys)
  * _git clone git@github:anandbagmar/tta.git_
  * _cd tta_
  * _sudo apt-get install bundler_
  * _bundle install_
5. Start rails server:
  * _rails s_
6. Test setup:
  * Open a new browser and visit _localhost:3000_


