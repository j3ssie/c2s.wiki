## Channels part
```
;list all register bot ;; currently just information
corp = CFFFFFFFF
corp_name = corp

;place for bot posting status
status = CFFFFFFFF
status_name = status

;place for passing command
irc = CFFFFFFFF
irc_name = irc

;put the output here
report = CFFFFFFFF
report_name = report
```

_**status**_ and _**status_name**_ is code name and friendly name(used for query message purpose) of the channel that used to contain notification message.

_**irc**_ and _**irc_name**_ is code name and friendly name(used for query message purpose) of the channel that used to contain command message and the bot gonna grab it to execute if no one executed that [details](https://github.com/j3ssie/c2s/wiki/Syntaxes).

_**report**_ and _**report_name**_ is code name and friendly name(used for query message purpose) of the channel that used to contain output message that have been done.

