install ubuntu server 64 bits
user password ubuntu/ubuntu

arch ARM V8

ssh issue/
remove IP from home/.ssh/know-hosts

https://docs.influxdata.com/influxdb/v2.1/install/?t=Raspberry+Pi

find package name here for ubuntu arm 64:
https://portal.influxdata.com/downloads/

example:
wget -qO- https://repos.influxdata.com/influxdb.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/influxdb.gpg > /dev/null
export DISTRIB_ID=$(lsb_release -si); export DISTRIB_CODENAME=$(lsb_release -sc)
echo "deb [signed-by=/etc/apt/trusted.gpg.d/influxdb.gpg] https://repos.influxdata.com/${DISTRIB_ID,,} ${DISTRIB_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/influxdb.list > /dev/null

sudo apt-get update && sudo apt-get install influxdb2

sudo apt install telegraf





install telegraf
Add the repo Key and the repo url
curl -sL https://repos.influxdata.com/influxdb.key | apt-key add -
DISTRIB_ID=$(lsb_release -c -s)
echo "deb https://repos.influxdata.com/debian ${DISTRIB_ID} stable" | tee /etc/apt/sources.list.d/influxdb.list
Now update the packages and install the “telegraf” package
apt-get update
apt install -y telegraf
apt install influxdb2-cli

create a default config:
influx config create -n default -u http://localhost:8086 -o home -t zRKikrLzy77NCT59ZHVtUxeDVbz5S7BkH6bqWTKBVWss6RtDmt6yFrrmcGLjW1zAX7QveogS2BuG6kdF2TCvUA==  -a


This configures a new profile named default and makes the profile active so your influx CLI commands run against the specified InfluxDB instance.


COonfigure raspi monitoring in influx:
go to settings/templaes paste yaml url out of repo:
https://github.com/influxdata/community-templates/tree/master/raspberry-pi
and run

after install, check in settings/templates -> raspi template and in the 7 resources, click on the telegraf.
run the telegraph with the given url for tepmplate/config

 install mosquito and client
sudo apt-get install mosquitto mosquitto-clients
tests:
mosquitto_pub -h localhost -t sensor/temperature -m 22.5
mosquitto_sub -h localhost -t "sensor/temperature"

change config to accept external connections
sudo nano /etc/mosquitto/mosquitto.conf 

add:
listener 1883
allow_anonymous true

restart service




telegraf config:
https://docs.influxdata.com/telegraf/v1.20/administration/configuration/



/etc/systemd/system/multi-user.target.wants$ cat telegraf.service 

Configuration file locations
Use the --config flag to specify the configuration file location:

Filename and path, for example: --config /etc/default/telegraf
Remote URL endpoint, for example: --config "http://remote-URL-endpoint"
Use the --config-directory flag to include files ending with .conf in the specified directory in the Telegraf configuration.

On most systems, the default locations are /etc/telegraf/telegraf.conf for the main configuration file and /etc/telegraf/telegraf.d for the directory of configuration files.


demarrer telegraf
telegraf --config /home/ubuntu/telegraf.conf

INFLUX_HOST=http://localhost:8086
INFLUX_TOKEN=zRKikrLzy77NCT59ZHVtUxeDVbz5S7BkH6bqWTKBVWss6RtDmt6yFrrmcGLjW1zAX7QveogS2BuG6kdF2TCvUA==
INFLUX_ORG=home