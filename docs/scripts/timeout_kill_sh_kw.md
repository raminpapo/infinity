# Keywords Index: timeout_kill.sh

**Source:** `scripts/timeout_kill.sh`
**Total Keywords:** 73

---


## A

### `All`

```
    if $all_dead; then
        echo "All processes have terminated successfully."
        exit 0
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `all`

```
fi
# kill all infinity process
for pid in "${@:2}"; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `all_dead`

```
    # Check if all processes are still running
    all_dead=true
    for pid in "${@:2}"; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `and`

```

# Wait and check all processes status in a loop
while true; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `are`

```
DURATION=$1
# Check if no PIDs are provided
if [ $# -eq 1 ]; then
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `arguments`

```

# Check arguments
if [ $# -lt 1 ]; then
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `avoid`

```

    # Sleep briefly to avoid a tight loop
    sleep 1
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## B

### `bash`

```
#!/bin/bash

```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `bin`

```
#!/bin/bash

```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `break`

```
            all_dead=false
            break
        fi
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `briefly`

```

    # Sleep briefly to avoid a tight loop
    sleep 1
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## C

### `Check`

```

# Check arguments
if [ $# -lt 1 ]; then
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `check`

```

# Wait and check all processes status in a loop
while true; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `continue`

```
                if [ -z $pid ]; then
                  continue
                fi
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `current_time`

```
    # Check if the duration has elapsed
    current_time=$(date +%s)
    if [ $current_time -ge $end_time ]; then
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## D

### `DURATION`

```

DURATION=$1
# Check if no PIDs are provided
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `date`

```
# Start a timer
start_time=$(date +%s)
end_time=$((start_time + DURATION))
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `dev`

```
        echo "Check pid: $pid status"
        if ps -p $pid > /dev/null; then
            all_dead=false
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `did`

```
    if [ $current_time -ge $end_time ]; then
        echo "Some processes did not terminate in time. Sending SIGKILL."
        for pid in "${@:2}"; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `didn`

```
            if ps -p $pid > /dev/null; then
                echo "Pid: $pid didn't terminate"
                if [ -z $pid ]; then
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `different`

```
        done
        exit 2  # Return a different value
    fi
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `done`

```
    kill -15 $pid
done

```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `duration`

```
if [ $# -lt 1 ]; then
    echo "Usage: $0 <duration_in_seconds> [pids]"
    exit 1
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `duration_in_seconds`

```
if [ $# -lt 1 ]; then
    echo "Usage: $0 <duration_in_seconds> [pids]"
    exit 1
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## E

### `Exiting`

```
if [ $# -eq 1 ]; then
    echo "No PIDs provided. Exiting."
    exit 0
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `echo`

```
if [ $# -lt 1 ]; then
    echo "Usage: $0 <duration_in_seconds> [pids]"
    exit 1
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `elapsed`

```

    # Check if the duration has elapsed
    current_time=$(date +%s)
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `end_time`

```
start_time=$(date +%s)
end_time=$((start_time + DURATION))

```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `exit`

```
    echo "Usage: $0 <duration_in_seconds> [pids]"
    exit 1
fi
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## F

### `false`

```
        if ps -p $pid > /dev/null; then
            all_dead=false
            break
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `for`

```
# kill all infinity process
for pid in "${@:2}"; do
    # Send SIGTERM
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## H

### `has`

```

    # Check if the duration has elapsed
    current_time=$(date +%s)
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `have`

```
    if $all_dead; then
        echo "All processes have terminated successfully."
        exit 0
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## I

### `infinity`

```
fi
# kill all infinity process
for pid in "${@:2}"; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## K

### `kill`

```
fi
# kill all infinity process
for pid in "${@:2}"; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## L

### `loop`

```

# Wait and check all processes status in a loop
while true; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## N

### `not`

```
    if [ $current_time -ge $end_time ]; then
        echo "Some processes did not terminate in time. Sending SIGKILL."
        for pid in "${@:2}"; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `null`

```
        echo "Check pid: $pid status"
        if ps -p $pid > /dev/null; then
            all_dead=false
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## P

### `PIDs`

```
DURATION=$1
# Check if no PIDs are provided
if [ $# -eq 1 ]; then
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `Pid`

```
            if ps -p $pid > /dev/null; then
                echo "Pid: $pid didn't terminate"
                if [ -z $pid ]; then
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `pid`

```
if [ $# -lt 1 ]; then
    echo "Usage: $0 <duration_in_seconds> [pids]"
    exit 1
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `pids`

```
if [ $# -lt 1 ]; then
    echo "Usage: $0 <duration_in_seconds> [pids]"
    exit 1
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `ppid`

```
                fi
                ppid=$(ps -o ppid= -p $pid)
                kill -9 $ppid
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `process`

```
fi
# kill all infinity process
for pid in "${@:2}"; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `processes`

```

# Wait and check all processes status in a loop
while true; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `provided`

```
DURATION=$1
# Check if no PIDs are provided
if [ $# -eq 1 ]; then
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## R

### `Return`

```
        done
        exit 2  # Return a different value
    fi
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `running`

```
while true; do
    # Check if all processes are still running
    all_dead=true
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## S

### `SIGKILL`

```
    if [ $current_time -ge $end_time ]; then
        echo "Some processes did not terminate in time. Sending SIGKILL."
        for pid in "${@:2}"; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `SIGTERM`

```
for pid in "${@:2}"; do
    # Send SIGTERM
    echo "Terminate pid: $pid"
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `Send`

```
for pid in "${@:2}"; do
    # Send SIGTERM
    echo "Terminate pid: $pid"
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `Sending`

```
    if [ $current_time -ge $end_time ]; then
        echo "Some processes did not terminate in time. Sending SIGKILL."
        for pid in "${@:2}"; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `Sleep`

```

    # Sleep briefly to avoid a tight loop
    sleep 1
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `Some`

```
    if [ $current_time -ge $end_time ]; then
        echo "Some processes did not terminate in time. Sending SIGKILL."
        for pid in "${@:2}"; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `Start`

```

# Start a timer
start_time=$(date +%s)
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `sleep`

```
    # Sleep briefly to avoid a tight loop
    sleep 1
done
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `start_time`

```
# Start a timer
start_time=$(date +%s)
end_time=$((start_time + DURATION))
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `status`

```

# Wait and check all processes status in a loop
while true; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `still`

```
while true; do
    # Check if all processes are still running
    all_dead=true
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `successfully`

```
    if $all_dead; then
        echo "All processes have terminated successfully."
        exit 0
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## T

### `Terminate`

```
    # Send SIGTERM
    echo "Terminate pid: $pid"
    kill -15 $pid
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `terminate`

```
    if $all_dead; then
        echo "All processes have terminated successfully."
        exit 0
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `terminated`

```
    if $all_dead; then
        echo "All processes have terminated successfully."
        exit 0
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `the`

```
# Check arguments
if [ $# -lt 1 ]; then
    echo "Usage: $0 <duration_in_seconds> [pids]"
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `then`

```
# Check arguments
if [ $# -lt 1 ]; then
    echo "Usage: $0 <duration_in_seconds> [pids]"
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `tight`

```

    # Sleep briefly to avoid a tight loop
    sleep 1
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `time`

```

# Start a timer
start_time=$(date +%s)
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `timer`

```

# Start a timer
start_time=$(date +%s)
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `true`

```
# Wait and check all processes status in a loop
while true; do
    # Check if all processes are still running
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## U

### `Usage`

```
if [ $# -lt 1 ]; then
    echo "Usage: $0 <duration_in_seconds> [pids]"
    exit 1
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## V

### `value`

```
        done
        exit 2  # Return a different value
    fi
```

[↑ Back to docs](timeout_kill_sh_docs.md)


## W

### `Wait`

```

# Wait and check all processes status in a loop
while true; do
```

[↑ Back to docs](timeout_kill_sh_docs.md)

### `while`

```
# Wait and check all processes status in a loop
while true; do
    # Check if all processes are still running
```

[↑ Back to docs](timeout_kill_sh_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
