# Background
## splice problem
splice() may return -ERESTARTSYS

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

