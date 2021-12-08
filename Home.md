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


