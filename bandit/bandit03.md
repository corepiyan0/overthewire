# username
bandit3
# password
7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
# Level Goal
The password for the next level is stored in a hidden file in the inhere directory.
# method of solve
```
ls
cd inhere
ls -la
cat ...Hiding-From-You
```
# output
```
bandit3@bandit:~$ ls
inhere
bandit3@bandit:~$ cd inhere
bandit3@bandit:~/inhere$ ls
bandit3@bandit:~/inhere$ ls -la
total 12
drwxr-xr-x 2 root    root    4096 Oct 25 13:37 .
drwxr-xr-x 3 root    root    4096 Oct 25 13:37 ..
-rw-r----- 1 bandit4 bandit3   33 Oct 25 13:37 ...Hiding-From-You
bandit3@bandit:~/inhere$ cat ...Hiding-From-You
xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq

```
