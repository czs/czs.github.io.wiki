### Add below file to path: /etc/init.d

### File content:
>
Note: -u lhjz need to change to the real user.

```
#! /bin/sh
#chkconfig: - 85 15
#description: Default Jsp Web Site

START=/usr/tomcat/bin/startup.sh
SHUTDOWN=/usr/tomcat/bin/shutdown.sh

do_start() {
sudo -H -u lhjz bash -c $START
}

do_stop() {
sudo -H -u lhjz bash -c $SHUTDOWN
}

do_reload() {
$SHUTDOWN
sleep 2
$START
}

case "$1" in
start)
do_start
;;
stop)
do_stop
;;
reload|graceful|restart)
do_reload
;;
*)
echo "Usage: $SCRIPTNAME {start|stop|reload|restart}" >&2
exit 3
;;
esac

exit 0
```