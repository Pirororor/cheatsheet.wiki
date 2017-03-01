# Message of the day

This is very useful when you want a message when you login to a server. This is helpful to identify which server you have logged in to, and give it a personal touch!

## Setting up

1) Create an ascii message of the day. 

You can come here to generate some ascii art using text: http://patorjk.com/software/taag/

2) Open the file below on your server, and copy and paste the ascii into the file.

```
vi /etc/motd
```

3) Enable Message of the day

```
sed -i 's/PrintMotd no/PrintMotd yes/' /etc/ssh/sshd_config
service sshd restart
```

You can now have a message whenever you log in!

[[images/message-of-the-day.jpg]]