# How to check running process and threads (Linux)
`ps -e -T | grep <process_id or filename>`

* `-e` shows all processes
* `-T` lists all threads
* `|` pipes the output to the next command
* `grep` this filters the contents
