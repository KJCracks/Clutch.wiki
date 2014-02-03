
***

### Pre-cracking

You can modify Clutch's configuration on the fly.

`cp /etc/clutch.conf /tmp/myscript.conf`

`plutil -key CrackerName -value wow_such_cracker /tmp/myscript.conf`

`export CLUTCH_CONFIG=/tmp/myscript.conf`

### Post-cracking
You can get access to many variables from Clutch, simply run `source /tmp/clutch.source` in your script

The following variables will be imported into the script's environment
* `ApplicationExecutableName="doge"`
* `ApplicationDirectory="/private/var/mobile/Applications/1B59C08A-32BB-4782-A7F8-D79AC1800A5A/doge.app/"`
* `ApplicationBundleID="au.com.pepperlabs.doge"`
* `RealUniqueID="1B59C08A-32BB-4782-A7F8-D79AC1800A5A"`
* `ApplicationBasename="doge.app"`
* `ApplicationContainer="/private/var/mobile/Applications/1B59C08A-32BB-4782-A7F8-D79AC1800A5A/"`
* `ApplicationName="doge"`
* `MinimumOSVersion="7.0"`
* `ApplicationVersion="1.0"`
* `IPAPath="/var/root/Documents/Cracked/Instadoge-v1.0-ttwj-iOS7.0-(Clutch-1.4).ipa"`


### Sample
[RastiClutch](https://gist.github.com/ttwj/8771034) uses these scripting functionalities, do use it as a reference for your future scripts!