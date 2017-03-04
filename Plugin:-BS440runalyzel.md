---Work in Progress---
# What is it
BS440runalyzel stores the scale data into a local hosted Runalyze database. Runa;yze is a Running/Fitness data tracker / analyser which receives data from manual enty or fitness trackers like Runtastic, Polar etc. The tool can be used locally where the data is stored in a MySQL database or in the cloud. An API to store data in the cloud is not yet available. Runalyze also tracks body data and BS440runalyze is used to read the scale data and store it into the local Runalyze database.

# Prequisits
This plugin assumes a MySQL database and server running
On a RPi Install MySQLdb and the MySQL server with
`sudo apt-get install mysql-server python-mysqldb`
Runalyze will create a database named "runalyze". The table we are updating here looks like this:
```
CREATE TABLE IF NOT EXISTS `runalyze_user` (
`id` int(10) unsigned NOT NULL,
  `time` int(10) unsigned NOT NULL,
  `weight` decimal(5,2) DEFAULT NULl,
  `pulse_rest` tinyint unsigned DEFAULT NULl,
  `pulse_max` tinyint unsigned DEFAULT NULl,
  `fat` decimal(3,1) DEFAULT NULl,
  `water` decimal(3,1) DEFAULT NULl,
  `muscles` decimal(3,1) DEFAULT NULl,
  `sleep_duration` smallint(3) unsigned DEFAULT NULl,
  `notes` text,
  `accountid` int(10) unsigned NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

# .ini file
Assign the proper ID to each user 

# Output
