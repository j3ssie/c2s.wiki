# Syntaxes


## Command syntax
Command syntax start with [@control](https://github.com/j3ssie/c2s/wiki/Bots-part) then add #cmd and the command, if you want output is a file just specific #out and path of the output file 

### Simple command 

```
@control #cmd ls -lah /
```

### Command with output
```
@control #cmd echo 'foo' > /tmp/c2s/bar; sleep 1 #out /tmp/c2s/bar
```

