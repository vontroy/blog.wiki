#### The Load Sequence of System environment variable in Mac OS X：  
`/etc/profile` --> `/etc/paths` --> `~/.bash_profile` --> `~/.bash_login` --> `~/.profile` --> `/.bashrc`

* `/etc/profile` and `/etc/paths` are **system level** configuration files whick will be loaded by the start of the system, while the others are **user level** ones and they will be read one by one as the sequence above. It should be noted that if the file `~/.bash_profile` exists, the following files `~/.bash_login` and `~/.profile` will be ignored.

* For the file `/.bashrc`, there is no such rules above, it will be loaded only when `bash shell` is opened.

#### To add new items to the PATH permanently in Mac OS X, we can just update the file `/etc/paths` and insert new items at the end of the file