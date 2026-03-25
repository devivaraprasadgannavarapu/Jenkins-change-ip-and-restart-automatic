# Jenkins-change-ip-and-restart-automatic



1. Script (same script)

Create:

sudo nano /usr/local/bin/update_jenkins_ip.sh

Script:

#!/bin/bash

FILE="/var/lib/jenkins/jenkins.model.JenkinsLocationConfiguration.xml"

# get current public ip
CURRENT_IP=$(curl -s https://checkip.amazonaws.com)

# get old ip from config
OLD_IP=$(grep -oP '(?<=http://)[^:]*' $FILE)

# update if ip changed
if [ "$CURRENT_IP" != "$OLD_IP" ]; then
    sed -i "s|http://$OLD_IP:8080/|http://$CURRENT_IP:8080/|g" $FILE
    systemctl restart jenkins
fi

Make it executable:

sudo chmod +x /usr/local/bin/update_jenkins_ip.sh
2. Add Cron Job at Startup

Open root cron:

sudo crontab -e

Add this line:

@reboot /usr/local/bin/update_jenkins_ip.sh
3. What Happens Now

When the server restarts:

system boot
   ↓
cron daemon starts
   ↓
@reboot job runs
   ↓
script fetches public IP
   ↓
updates Jenkins URL
   ↓
restarts Jenkins
4. Better Version (important)

Sometimes at boot network is not ready yet, so add a small delay:

#!/bin/bash

sleep 30

FILE="/var/lib/jenkins/jenkins.model.JenkinsLocationConfiguration.xml"

CURRENT_IP=$(curl -s https://checkip.amazonaws.com)
OLD_IP=$(grep -oP '(?<=http://)[^:]*' $FILE)

if [ "$CURRENT_IP" != "$OLD_IP" ]; then
    sed -i "s|http://$OLD_IP:8080/|http://$CURRENT_IP:8080/|g" $FILE
    systemctl restart jenkins
fi
5. Interview-level explanation

If asked:

How to run a script automatically after server reboot?

Possible answers:

cron @reboot

systemd service

/etc/rc.local

But modern Linux prefers systemd.

✅ Simple solution: cron @reboot
✅ Production solution: systemd service
