All you need to do is change something in the [config file](https://github.com/j3ssie/c2s/blob/master/template-config.conf) and rename it to config.conf or just run

```
./c2s.py -c whatever-name-your-config-file.conf
```

## Details some part config file.

### configs
```
[configs]
sender_token = xoxb-xxx
user_token = xoxp-xxx
....
```
Contain some token that you gonna use to send and search message in your workspace.

### bots

```
[bots]
name = jbot
collector = @UUUUUUUU
control = @UUUUUUUU
```
Special name of the bot to send noti or used to detect some syntax.

### channels

```
[channels]
corp = CFFFFFFFF
corp_name = corp

;place for bot posting status
status = CFFFFFFFF
status_name = status
...
```

Special channel to push and get noti, output and command syntax.