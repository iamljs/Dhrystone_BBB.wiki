ref.: https://wiki.cdot.senecacollege.ca/wiki/Dhrystone_howto

ref.: https://github.com/Keith-S-Thompson/dhrystone

ref.: http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dai0273a/index.html

ref.: http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dai0273a/ar01s05.html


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
- DMIPS = Dhrystones per second / 1757 = 3448275.8 / 1757 = 1962.592942515652