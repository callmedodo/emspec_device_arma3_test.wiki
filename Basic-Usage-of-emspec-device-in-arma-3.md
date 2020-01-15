How to use?:

currently you have to set some variables in the players init:

`missionNamespace setVariable ["#EM_FMin", 140];//min Freq`

`missionNamespace setVariable ["#EM_FMax", 143];//max Freq`

`missionNamespace setVariable ["#EM_SMin", -110];//min stärke` 

`missionNamespace setVariable ["#EM_SMax", 10];//max stärke`

`missionNamespace setVariable ["#EM_SelMin", 141.6];//selection beginn`

`missionNamespace setVariable ["#EM_SelMax", 141.9];//selection end`

`missionNamespace setVariable ["#EM_Progress", 0];//not begun hacking`

when these is done you can either make the following call from the player's init or for example from a trigger

`[caller,antenna,ring,detecDegree,freq] execVM "customAntenna.sqf";`

* caller -> how can hack
* antenna -> source of signal example: uav1
* ring -> furthest possible detection radius, on 25% of this distance you can hack
* detecDegree -> how precise has the player to point the device on the source, currently this number is used on 200% of its input value
* freq -> on which frequency will the antenna "send", this should be between Fmin and Fmax, in future this should allow multiple antennas in the future 