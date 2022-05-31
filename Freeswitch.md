# Console:

Run colnsole 
```
fs_cli
```

Run debbuging
```
sofia loglevel all 9
sofia global siptrace on
```

Reload configuration file
```
reloadxml
```

List modules
```
show modules
```

Run python script
```
python nlp.start
```

Test is module exists 
```
module_exists mod_python
```

Test is connecto to client:
```
sofia_contact */1000
```


## Ports
```
3478 - STUN Discovery (UDP)
3479 - STUN Discovery (UDP)
5060 - Sofia Internal Profile (TCP & UDP)
5080 - Sofia External Profile (TCP & UDP)
8021 - Event Socket (TCP)
16384-32768 - RTP Ports (UDP)
```


