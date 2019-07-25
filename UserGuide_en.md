# Potaufeu user's guide (draft)

## To install and uninstall

See Readme or [[Home]].

## Samples

### file extension

```
$ ls
a.java b.txt c.JPG d.TXT e.jpg
$ potf .txt
b.txt
d.TXT
$ potf .txt,jpg
b.txt
c.JPG
d.TXT
e.jpg
$ potf -F --exts
java
txt
JPG
TXT
jpg
$ potf -F --exts | tr '[:upper:]' '[:lower:]' | sort -u
java
jpg
txt
$
```

### time

mtime(last modified)

```
# last modified on July 2019 ( is same as between 2019-07-01T00:00:00 and 2019-07-31T23:59:59 )
$ potf -t 201907

# between 2019-07-01T00:00:00 and 2019-07-31T23:59:59
$ potf --mtime 20190701-20190731 
```

If you filter by ctime(last change), use `--ctime` option.  
If you filter by atime(last access), use `--atime` option.  
Each argument of these options is same as mtime.

### range pattern of time options

The range pattern of time options(`--mtime`,`--ctime`,`--atime`) is following expression:
```
<timepattern>
<timepattern>-<timepattern>
<timepattern>-
-<timepattern>

timepattern:
  yyyy
  yyyyMM
  yyyyMMdd
  yyyyMMddHH
  yyyyMMddHHmm
  yyyyMMddHHmmss
  0d
  0h
  0m
  0s

examples:
  201907
  20190628-1d
  23h-
  -20190712120000
```

### file size

```
$ potf -s 10M- # larger than or equals 10MB
$ potf --size 3.5KB-6KB # between 3.5KB and 6KB
```
