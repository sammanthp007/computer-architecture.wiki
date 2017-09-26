Welcome to the computer-architecture wiki!

The first option in `simple.py`. The help shows:
```
$ build/X86/gem5.opt configs/tutorial/simple.py --help
gem5 Simulator System.  http://gem5.org
gem5 is copyrighted software; use the --copyright option for details.

gem5 compiled Sep 20 2017 01:35:53
gem5 started Sep 26 2017 16:54:48
gem5 executing on gwachey-gem5-vm, pid 3114
command line: build/X86/gem5.opt configs/tutorial/simple.py --help

Usage: simple.py [options]

Options:
  -h, --help            show this help message and exit
  --cpu_model=CPU_MODEL
                        CPU Model. 1 - TimingSimpleCPU or 2 - MinorCPU
```

The first option is:
```
$ build/X86/gem5.opt configs/tutorial/simple.py --cpu_model=2
```
