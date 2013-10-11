- Install git on windows 

- git clone URL https://github.com/anandbagmar/tta.git 

- Install mysql from msi file

- Install ruby 1.9.3 p448 using ruby installer and then open cmd using ruby ( Location for ruby is "C:\Ruby193" )

- Update gem version using "gem update --system"

- Install rails using "gem install rails -v 3.2.14"

- Install dev kit for respective ruby version and set the location of devkit as "C:\DevKit"

- Follow the instruction on "https://github.com/oneclick/rubyinstaller/wiki/Development-Kit" for devkit

- Remove unwanted gem ( jasmine-headless-webkit , libv8 , rubyracer , cukeforker , cukeforker-webdriver ) from Gemfile and GemFile.lock . Also modify rake file to remove parallel_run_task and delete the    

  require statement which uses cukeforker 

- Install MySql using the following

     * Download respective connecter from http://dev.mysql.com/downloads/connector/c/#downloads

     * Then extract the connecter to "C:\mysql-connector"

     * To install mysql2 gem use the following - 

       gem install mysql2 --platform=ruby -- '--with-mysql-lib="C:\mysql-connector\lib" --with-mysql-include="C:\mysql-connector\include" --with-mysql-dir="C:\mysql-connector"'

     * Then copy the libmysql.dll from mysql-connector to Ruby-Folder\bin i.e. ( C:\Ruby193\bin )  [ This is done to avoid installation of active record mysql adapter ]

- Then create and migrate db using "rake db:create db:migrate"

- Then start the rails server using "rails s"