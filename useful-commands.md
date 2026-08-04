List largest items in current folder
~~~bash
du -hsx * | sort -rh | head -10
~~~


Find Specific route or file 
~~~bash
find / -name <file-or-folder> 2>/dev/null
~~~

Find a log by date with grep:
~~~bash
grep "YYYY-MM-DD" filename.log
~~~
Find a log by date with sed:
~~~bash
sed -n '/START_DATE/,/END_DATE/p' filename.log
~~~
Find a log by date with journalctl:
~~~bash
journalctl --since="YYYY-MM-DD 00:00:00" --until="YYYY-MM-DD 23:59:59"
~~~
Find a log by date with find (exact date):
~~~bash
find / -type f -newermt "2025-05-03" ! -newermt "2025-05-03" 
~~~
Find a log by date with find (range date):
~~~bash
find / -type f -newermt "2026-05-01" ! -newermt "2026-08-03"
~~~



~~~bash

~~~
~~~bash

~~~
~~~bash

~~~

