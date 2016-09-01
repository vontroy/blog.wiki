#### Command Description
1. Open the file using command `crontab -e`
2. Add an item formated as `* * * * * command script_file`
```
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  * user-name  command to be executed
```
**↑ Cited From:** [Related Datas At StackOverflow](http://stackoverflow.com/questions/5398014/using-crontab-to-execute-script-every-minute-and-another-every-24-hours/5398044#5398044)

#### Examples:
* Execute every 3 minutes  
`*/3 * * * * /bin/sh /vontroy/shells/test.sh >> /data1/shells/out.log`

* Execute every 10 seconds
```
* * * * * /bin/bash /vontroy/dev/scribe-master/examples/log_time.sh
* * * * * sleep 10; /bin/bash /vontroy/dev/scribe-master/examples/log_time.sh
* * * * * sleep 20; /bin/bash /vontroy/dev/scribe-master/examples/log_time.sh
* * * * * sleep 30; /bin/bash /vontroy/dev/scribe-master/examples/log_time.sh
* * * * * sleep 40; /bin/bash /vontroy/dev/scribe-master/examples/log_time.sh
* * * * * sleep 50; /bin/bash /vontroy/dev/scribe-master/examples/log_time.sh
```

* Execute at 3:30 every day  
`30 3 * * * /bin/bash /vontroy/dev/scribe-master/examples/send_log.sh`