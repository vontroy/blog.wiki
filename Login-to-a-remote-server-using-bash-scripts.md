#### Example Code：
```bash
#!/usr/bin/expect -f
set user username
set host ipaddress
set password pwd
set timeout -1
 
spawn ssh $user@$host
expect "*assword:*"
send "$password\r"
interact
```

1. Use the command `chmod +x shell_name` to convert the source file to an executable file.
2. Run the file to login.