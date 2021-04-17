**DONE**
```
lon1-fw# show failover 
Failover On 
Failover unit Primary
Failover LAN Interface: folink GigabitEthernet0/1 (up)
Reconnect timeout 0:00:00
Unit Poll frequency 1 seconds, holdtime 15 seconds
Interface Poll frequency 5 seconds, holdtime 25 seconds
Interface Policy 1
Monitored Interfaces 1 of 311 maximum
MAC Address Move Notification Interval not set
Version: Ours 9.14(1), Mate 9.14(1)
Serial Number: Ours 9AW2PSRETDT, Mate 9ASGGBEE416
Last Failover at: 20:37:30 UTC Apr 11 2021
        This host: Primary - Active 
                Active time: 1106 (sec)
                slot 0: ASAv hw/sw rev (/9.14(1)) status (Up Sys)
                  Interface management (192.168.253.14): Normal (Waiting)
                  Interface outside (0.0.0.0/fe80::ecd:e9ff:fe5c:5301): Normal (Not-Monitored)
                  Interface inside (0.0.0.0/fe80::ecd:e9ff:fe5c:5301): Normal (Not-Monitored)
        Other host: Secondary - Standby Ready 
                Active time: 0 (sec)
                  Interface management (0.0.0.0): Normal (Waiting)
                  Interface outside (0.0.0.0/fe80::ecd:e9ff:fe27:a401): Normal (Not-Monitored)
                  Interface inside (0.0.0.0/fe80::ecd:e9ff:fe27:a401): Normal (Not-Monitored)

Stateful Failover Logical Update Statistics
        Link : Unconfigured.
```