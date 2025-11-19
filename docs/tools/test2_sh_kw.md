# Keywords Index: test2.sh

**Source:** `tools/test2.sh`
**Total Keywords:** 31

---


## B

### `bash`

```
#!/bin/bash

```

[↑ Back to docs](test2_sh_docs.md)

### `bin`

```
#!/bin/bash

```

[↑ Back to docs](test2_sh_docs.md)

### `build`

```
echo "#    - name: install pysdk"
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
if [ $? -ne 0 ] ; then
```

[↑ Back to docs](test2_sh_docs.md)


## C

### `cmake`

```
echo "#    - name: start infinity debug version"
sudo docker exec infinity_build bash -c "cd /infinity/ && rm -fr /var/infinity && cmake-build-debug/s...
```

[↑ Back to docs](test2_sh_docs.md)


## D

### `debug`

```

echo "#    - name: start infinity debug version"
sudo docker exec infinity_build bash -c "cd /infinity/ && rm -fr /var/infinity && cmake-build-debug/...
```

[↑ Back to docs](test2_sh_docs.md)

### `docker`

```
echo "#    - name: install pysdk"
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
if [ $? -ne 0 ] ; then
```

[↑ Back to docs](test2_sh_docs.md)


## E

### `echo`

```

echo "#    - name: install pysdk"
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
```

[↑ Back to docs](test2_sh_docs.md)

### `exec`

```
echo "#    - name: install pysdk"
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
if [ $? -ne 0 ] ; then
```

[↑ Back to docs](test2_sh_docs.md)

### `exit`

```
    echo "### failure! $? ###"
    exit 1
fi
```

[↑ Back to docs](test2_sh_docs.md)


## F

### `failure`

```
if [ $? -ne 0 ] ; then
    echo "### failure! $? ###"
    exit 1
```

[↑ Back to docs](test2_sh_docs.md)


## I

### `infinity`

```
echo "#    - name: install pysdk"
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
if [ $? -ne 0 ] ; then
```

[↑ Back to docs](test2_sh_docs.md)

### `infinity_build`

```
echo "#    - name: install pysdk"
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
if [ $? -ne 0 ] ; then
```

[↑ Back to docs](test2_sh_docs.md)

### `install`

```

echo "#    - name: install pysdk"
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
```

[↑ Back to docs](test2_sh_docs.md)


## K

### `kill`

```
echo "#    - name: stop infinity debug version"
sudo kill `pidof infinity`
if [ $? -ne 0 ] ; then
```

[↑ Back to docs](test2_sh_docs.md)


## L

### `log`

```
echo "#    - name: start infinity debug version"
sudo docker exec infinity_build bash -c "cd /infinity/ && rm -fr /var/infinity && cmake-build-debug/s...
```

[↑ Back to docs](test2_sh_docs.md)


## N

### `name`

```

echo "#    - name: install pysdk"
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
```

[↑ Back to docs](test2_sh_docs.md)


## P

### `pidof`

```
echo "#    - name: stop infinity debug version"
sudo kill `pidof infinity`
if [ $? -ne 0 ] ; then
```

[↑ Back to docs](test2_sh_docs.md)

### `pysdk`

```

echo "#    - name: install pysdk"
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
```

[↑ Back to docs](test2_sh_docs.md)

### `python`

```
echo "#    - name: install pysdk"
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
if [ $? -ne 0 ] ; then
```

[↑ Back to docs](test2_sh_docs.md)

### `python3`

```
echo "#    - name: install pysdk"
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
if [ $? -ne 0 ] ; then
```

[↑ Back to docs](test2_sh_docs.md)


## R

### `release`

```

echo "#    - name: start infinity release version"
sudo docker exec infinity_build bash -c "cd /infinity/ && rm -fr /var/infinity && cmake-build-rele...
```

[↑ Back to docs](test2_sh_docs.md)


## S

### `setup`

```
echo "#    - name: install pysdk"
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
if [ $? -ne 0 ] ; then
```

[↑ Back to docs](test2_sh_docs.md)

### `sqllogictest`

```

echo "#    - name: pysdk & sqllogictest debug version"
sudo docker exec infinity_build bash -c "cd /infinity/ && python3 tools/sqllogictest.py"
```

[↑ Back to docs](test2_sh_docs.md)

### `src`

```
echo "#    - name: start infinity debug version"
sudo docker exec infinity_build bash -c "cd /infinity/ && rm -fr /var/infinity && cmake-build-debug/s...
```

[↑ Back to docs](test2_sh_docs.md)

### `start`

```

echo "#    - name: start infinity debug version"
sudo docker exec infinity_build bash -c "cd /infinity/ && rm -fr /var/infinity && cmake-build-debug/...
```

[↑ Back to docs](test2_sh_docs.md)

### `stop`

```

echo "#    - name: stop infinity debug version"
sudo kill `pidof infinity`
```

[↑ Back to docs](test2_sh_docs.md)

### `sudo`

```
echo "#    - name: install pysdk"
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
if [ $? -ne 0 ] ; then
```

[↑ Back to docs](test2_sh_docs.md)


## T

### `then`

```
sudo docker exec infinity_build bash -c "cd /infinity/python && python3 setup.py install"
if [ $? -ne 0 ] ; then
    echo "### failure! $? ###"
```

[↑ Back to docs](test2_sh_docs.md)

### `tools`

```
echo "#    - name: pysdk & sqllogictest debug version"
sudo docker exec infinity_build bash -c "cd /infinity/ && python3 tools/sqllogictest.py"
if [ $...
```

[↑ Back to docs](test2_sh_docs.md)


## V

### `var`

```
echo "#    - name: start infinity debug version"
sudo docker exec infinity_build bash -c "cd /infinity/ && rm -fr /var/infinity && cmake-build-debug/s...
```

[↑ Back to docs](test2_sh_docs.md)

### `version`

```

echo "#    - name: start infinity debug version"
sudo docker exec infinity_build bash -c "cd /infinity/ && rm -fr /var/infinity && cmake-build-debug/...
```

[↑ Back to docs](test2_sh_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
