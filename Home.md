# ssh

## Password-less connections
https://help.dreamhost.com/hc/en-us/articles/216499537-How-to-configure-passwordless-login-in-Mac-OS-X-and-Linux
1. Generate public and private keys if needed

2. From local maching copy public key to remote server
```
ssh-copy-id -i path/to/public/key user@ip_address -p port -i path/to/private/key
```

3. Enter password for key to be copied

4. Try to connect from local
```
ssh user@ip_address -p port -i path/to/private/key
```

ssh-copy-id -i -> identity file to copy
ssh -p -> port
ssh -i -> identity file

## Checking for ssh connections
This works on the local and remote machines.
```
lsof -i -n -P | grep -E '^ssh'
```

grep -E -> --extended-regexp
lsof -i -> selects  the listing of files any of whose Internet address matches the address specified in
  i.  If no address is specified, this option selects the listing of  all  Internet  and  x.25
  (HP-UX) network files.
lsof -n -> inhibits the conversion of network numbers to host names for network files.  Inhibiting con-
  version may make lsof run faster.  It is also useful when host name lookup  is  not  working
  properly.
lsof -P ->  inhibits  the  conversion  of  port numbers to port names for network files.  Inhibiting the
  conversion may make lsof run a little faster.  It is also useful when port  name  lookup  is
  not working properly.

## Checking OS version on Linux
https://www.cyberciti.biz/faq/how-to-check-os-version-in-linux-command-line/

Run any of the following:
```
cat /etc/os-release
lsb_release -a
hstnamectl
```

Kernal version
```
uname -r
```
