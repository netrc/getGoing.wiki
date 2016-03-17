Welcome to the getGoing wiki!


----
Architecture Notes

* currently, checking times for all tasks every second. This is a bit of overwork. Alternative is to set exactly the right timers for each task. But then there are race condititions when editing the tasks and deleting timers, etc. Also, unless you'd create 120 timers (one for each second) of the progress bars during a task countdown, you'd still need to check each second to make the progress bars work. (Unless there's a nice way to make the progress bars auto-animate).

