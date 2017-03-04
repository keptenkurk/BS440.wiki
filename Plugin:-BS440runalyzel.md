---Work in Progress---
# What is it
BS440runalyzel stores the scale data into a local hosted Runalyze database. Runa;yze is a Running/Fitness data tracker / analyser which receives data from manual enty or fitness trackers like Runtastic, Polar etc. The tool can be used locally where the data is stored in a MySQL database or in the cloud. An API to store data in the cloud is not yet available. Runalyze also tracks body data and BS440runalyze is used to read the scale data and store it into the local Runalyze database.

# Prequisits
This plugin assumes a MySQL database and server running
On a RPi Install MySQLdb and the MySQL server with
`sudo apt-get install mysql-server python-mysqldb`

# .ini file
Assign the proper ID to each user 

# Output
