# Background
## splice problem
1.6.18 - linux can interrupt splice operations by returning -ERESTARTSYS
* `splice operations were used by the OpenAFS client for StoreData RPCs to avoid an extra memory copy of every page that is written to the fileserver.`
 * The 1.6.18 release removed it.
* `symptoms of the splice change on OpenAFS clients was operations failing in such a fashion that the OpenAFS client marked the fileserver state as "down"`
 * "Connection timed out"

duct tape fix: do not use splice() https://gerrit.openafs.org/#/c/12217/

## what is ERESTARTSYS
**-ERESTARTSYS** is used by kernel to re-run a command with the same args (by default, or modified by altering the contents of the restart block)

### sigaction - examine and change a signal action
> we can avoid altering the signal handler even momentarily, by using the feature of sigaction that lets us examine the current action without specifying a new one. [GNU](https://www.gnu.org/software/libc/manual/html_node/Sigaction-Function-Example.html)

### historical context for the Linux ERESTARTSYS
[PATCH] Make {posix,flock}_lock_file interface simpler https://lkml.org/lkml/2002/11/20/205 :
> I choosed **ERESTARTSYS** just arbitrary: it was not used by
> currentl locking code, it must not be returned to userspace,
> and it already exists.

# Approach
The goal is to re-enable splice() for Linux OpenAFS clients.
* Revert gerrit 12217
* Repeat the failure case
* Instrument the _afs_linux_splice_actor()_ and _afs_linux_storeproc()_ to observe the failures
* Explore the problem space, modify OpenAFS signal handling
 1. Handle ERESTARTSYS
 1. Create a duplicate version of splice() which does not use ERESTARTSYS
* Test, test, test... test harness

## initial afs setup
Platform: a 4.7.0 vagrant box called 'debian-dev' from: https://github.com/openafs-contrib/afs-vagrant
Repo: https://github.com/jhgorse/openafs
Branch: tree/feature/-12217_Splice https://github.com/jhgorse/openafs/tree/feature/-12217_Splice

```
cd /vagrant
git clone https://gerrit.openafs.org/openafs && cd openafs
## revert gerrit 12217, ae5f411c3b374367ab8ae69488f78f8e0484ce48 on master
git revert ae5f411c3b374367ab8ae69488f78f8e0484ce48
./configure --enable-debug --enable-debug-kernel --disable-optimize --disable-optimize-kernel --without-dot --enable-checking --enable-transarc-paths
make -j`nproc` all
# update kernel module for systemtap
sudo cp /vagrant/openafs/src/libafs/MODLOAD-`uname -r`-MP/libafs.ko /lib/modules/`uname -r`/kernel/fs/openafs/libafs.ko
sudo depmod -a
```

## test setup
### terminal 2 - log viewer
```
tail -f /usr/afs/logs/FileLog
```
### terminal 1 - copy interrupt
```
# initial setup
cd /vagrant
mkdir splice_testing && cd splice_testing
dd if=/dev/urandom of=bigfile.bin bs=1M count=128

# test
cd /vagrant/splice_testing
afs-robotest teardown
afs-robotest setup
afs-robotest login
/usr/afs/bin/fs sq /afs/.robotest/test/ 0
# make it fail by interrupting with ctrl+c during the copy operation
cp bigfile.bin /afs/.robotest/test/
ctrl+c
cp bigfile.bin /afs/.robotest/test/
> cp: cannot stat ‘/afs/.robotest/test/bigfile.bin’: Connection timed out
```

## instrument _afs_linux_splice_actor()_ and _afs_linux_storeproc()_
afs/LINUX/osi_fetchstore.c: afs_linux_splice_actor()
afs/LINUX/osi_fetchstore.c: afs_linux_storeproc()

### systemtap-fu
```
cd /vagrant/splice_testing
# stap -v -l 'module("libafs").function("*")' | head
stap -v -l 'module("libafs").function("afs_linux_storeproc")'
> module("libafs").function("afs_linux_storeproc@/vagrant/openafs/src/libafs/MODLOAD-4.7.0-MP/osi_fetchstore.c:86")
```
what are we looking for? signals, backtraces (u & k)
trace on signal ERESTARTSYS and -ERESTARTSYS

call ordering:
* 2 afs_CacheStoreVCache             -> -1
* 3 afs_StoreAllSegments             -> -1
* 5 afs_linux_flush                  -> -110

* 01 afs_linux_storeproc             -> -512
* 02 afs_linux_storeproc    bytesXferred M(0xffff880216207a30) = 0
* 1 afs_CacheStoreDCaches            -> -512
* 2 afs_CacheStoreVCache             -> -1
* 3 afs_StoreAllSegments             -> -1
* 5 afs_linux_flush                  -> -110

involved in the error handling:
* afs_linux_storeproc   -> -512 ERESTARTSYS
* afs_CacheStoreDCaches -> -512
* afs_linux_flush       -> -110 ETIMEDOUT
* afs_StoreAllSegments  -> -1

### repeat the error path
Override the return values upstream of those above during a file transfer instead of ctrl-c interrupting the transfer.

splice_direct_to_actor() is upstream/called by afs_linux_storeproc() 