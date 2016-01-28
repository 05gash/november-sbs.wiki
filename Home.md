Welcome to the november-sbs wiki!


When running anything which outputs in real time to candump2analyzer (possible others as well), you need to disable UNIX pipe buffering, otherwise the output will be massively delayed (4KB buffer is the default).

python candump.py | stdbuf -oL ./candump2analyzer | ./analyzer -json