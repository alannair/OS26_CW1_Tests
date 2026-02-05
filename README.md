# Operating Systems Coursework 1 Tests

## Setup

The testing infrastructure uses Ftrace, or the Linux Function Tracer.
Enable the following config options in your .config when you build your Linux-6.12.67 source ode.

```
		CONFIG_DEBUG_FS
		CONFIG_FTRACE
    CONFIG_FUNCTION_TRACER
    CONFIG_FUNCTION_GRAPH_TRACER
    CONFIG_STACK_TRACER
    CONFIG_DYNAMIC_FTRACE
```

Once you have booted into the VM, make 5 test users named `testuser1`, `testuser2`,..., `testuser5`.

First become root (if not already by default)
```bash
sudo su
```

Now create users
```bash
adduser testuser1 # provide a password
```

## Task 1 Tests

The folder `Task1_Tests` contains `test.*.sh` files which may be run as root.
Example:

```bash
cd Task1_Tests
./test.001.sh
```

The output is a file called `trace.txt` that is copied into the folder.
It contains all occurrences of the `sched_switch` event that monitoring scheduling decisions.
Check `kernel/sched/core.c` to find the place where `trace_sched_switch` is invoked inside the `__schedule` function.

The testing scripts configure *tracefs* to trace this event on the entangled CPUs.
Its contents look like this:

```
# tracer: nop
#
# entries-in-buffer/entries-written: 42382/140602   #P:8
#
#                                _-----=> irqs-off/BH-disabled
#                               / _----=> need-resched
#                              | / _---=> hardirq/softirq
#                              || / _--=> preempt-depth
#                              ||| / _-=> migrate-disable
#                              |||| /     delay
#           TASK-PID     CPU#  |||||  TIMESTAMP  FUNCTION
#              | |         |   |||||     |         |
            code-260411  [001] d..2. 119563.404226: sched_switch: prev_comm=code prev_pid=260411 prev_prio=120 prev_state=S ==> next_comm=swapper/1 next_pid=0 next_prio=120
          <idle>-0       [001] d..2. 119563.405777: sched_switch: prev_comm=swapper/1 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=Timer next_pid=3395 next_prio=120
           Timer-3395    [001] d..2. 119563.405796: sched_switch: prev_comm=Timer prev_pid=3395 prev_prio=120 prev_state=S ==> next_comm=swapper/1 next_pid=0 next_prio=120
          <idle>-0       [001] d..2. 119563.405897: sched_switch: prev_comm=swapper/1 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=Timer next_pid=3395 next_prio=120
           Timer-3395    [001] d..2. 119563.405899: sched_switch: prev_comm=Timer prev_pid=3395 prev_prio=120 prev_state=S ==> next_comm=swapper/1 next_pid=0 next_prio=120
          <idle>-0       [001] d..2. 119563.407997: sched_switch: prev_comm=swapper/1 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=Isolated Web Co next_pid=208324 next
```

We will parse this `trace.txt` file to find instances of potential entanglement.