ref.: https://wiki.cdot.senecacollege.ca/wiki/Dhrystone_howto

ref.: https://github.com/Keith-S-Thompson/dhrystone

### 1. Obtain code
```
~$ git clone  https://github.com/iamljs/Dhrystone_BBB.git
...
```

### 2. Build
```
~$ cd Dhrystone_BBB/
~/Dhrystone_BBB$ make
...
```

### 3. Run

- Enter 100000000 to ask for number of runs.

```
~/Dhrystone_BBB$ gcc_dry2
...
Please give the number of runs through the benchmark: 100000000
...
Microseconds for one run through Dhrystone:    0.3 
Dhrystones per Second:                      3448275.8 
```
