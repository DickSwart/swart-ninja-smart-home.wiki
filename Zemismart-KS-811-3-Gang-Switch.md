**URL** : https://blakadder.github.io/templates/zemismart_KS-811_3gang.html

**Tasmota Template** : ```{"NAME":"KS-811 Triple","GPIO":[255,255,52,255,19,18,255,255,22,21,23,255,17],"FLAG":0,"BASE":18}```

Easy to flash tasmota, no soldering, ground IO0 pad for boot mode

Once Tasmota is loaded configure the following from console (Change the topic - XXXXXXX)
```
ButtonTopic 0
SetOption1 1
SetOption11 1
SetOption32 20
Rule on button1#state=3 do Publish cmnd/XXXXXXX/SPECIAL1 HOLD endon on button1#state=2 do Publish cmnd/XXXXXXX/SPECIAL1 DOUBLE_PRESS endon on button2#state=3 do Publish cmnd/XXXXXXX/SPECIAL2 HOLD endon on button2#state=2 do Publish cmnd/XXXXXXX/SPECIAL2 DOUBLE_PRESS endon on button3#state=3 do Publish cmnd/XXXXXXX/SPECIAL3 HOLD endon on button3#state=2 do Publish cmnd/XXXXXXX/SPECIAL3 DOUBLE_PRESS endon
Rule 1
```