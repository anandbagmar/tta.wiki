1. Install ruby 1.9.3 and Rails 3.2.9.
2. Install MySQL 5.5.28 and start the server.
3. Get the TTA code from Github by executing the following command from the folder of your choice.
'git clone https://github.com/anandbagmar/tta.git'
4. Install Bundler and Run the bundle of commands in the same folder using command 'bundle install'
5. Specify destination path for storing logs in server.
6. To see the available commands use: 'rake -T'
7. To setup the database,for test environment use: 'RAILS_ENV=test rake db:create db:setup db:migrate'
8. To start TTA in test mode use: 'RAILS_ENV=test rails s'
9. To run the specs use: 'rake spec'
10. Write rake task to upload logs and hit the server with the given static IP.