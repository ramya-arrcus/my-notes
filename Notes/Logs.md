
root@localhost:~#
root@localhost:~# onlpd -S
Port  Type            Media   Status  Len    Vendor            Model             S/N
----  --------------  ------  ------  -----  ----------------  ----------------  ----------------
   0  100GBASE-CR4    Copper          1m     FS                Q-4S28PC01        G2420028653
   1  100GBASE-SR4    Fiber                  FS                QSFP28-SR4-100G   S2202328114
07-25 11:20:49.459252 [sff] sff_eeprom_validate() failed: invalid base QSFP checksum (0xf5 should be 0xb6)
            2  UNK
07-25 11:20:49.516136 [sff] sff_eeprom_validate() failed: invalid base QSFP checksum (0x4d should be 0x5)
            3  UNK
   4  100GBASE-CR4    Copper          1m     FS                Q28-PC01          F1940193227-1
   5  100GBASE-CR4    Copper          1m     FS                Q28-PC01          F2011475364-2
   6  NONE
   7  100GBASE-CR4    Copper          1m     FS                Q28-PC01          F1940193230-2
   8  NONE
   9  100GBASE-CR4    Copper          1m     FS                Q28-PC01          F2011475339-2
  10  NONE
  11  NONE
  12  NONE
  13  NONE
  14  NONE
  15  NONE
  16  NONE
07-25 11:20:49.804347 [x86_64_ufispace_s9610_46dx] Port[17] Type: 2 is Unknown.

07-25 11:20:49.861224 [x86_64_ufispace_s9610_46dx] Port[17] Type: 2 is Unknown.

  17  40GBASE-CR4     Copper          1m     FS                Q-4SPC01          C1811049706
  18  NONE
  19  NONE
  20  100GBASE-SR4    Fiber                  FS                QSFP28-SR4-100G   G1912178493
  21  NONE
  22  100GBASE-LR     Fiber                  FS                QSFP28-LR-100G    C2301231786
  23  100GBASE-LR     Fiber                  FS                QSFP28-LR-100G    C2301231785
  24  100GBASE-FR     Fiber                  Intel Corp        SPTSLP3SLCDE      PJF122050778P
  25  100GBASE-FR     Fiber                  INNOLIGHT         TR-ZC13T-N00      INMAGB030139
  26  100GBASE-LR     Fiber                  Intel Corp        SPTSLP4SLCDE      PJF122230112P
  27  100GBASE-LR     Fiber                  INNOLIGHT         TR-ZC13L-N00      INNBEA970348
  28  100GBASE-LR     Fiber                  Intel Corp        SPTSLP4SLCDE      PJF122230188P
  29  100GBASE-LR     Fiber                  INNOLIGHT         TR-ZC13L-N00      INNBEA970249
  30  40GBASE-CR4     Copper  X       1m     FS                QSFP-PC01         G1906277166-2
  31  NONE
  32  40GBASE-CR4     Copper          1m     FS                QSFP-PC01         G1906277166-1
  33  100GBASE-LR     Fiber                  INNOLIGHT         TR-ZC13L-N00      INNAAA990104
  34  100GBASE-LR     Fiber                  INNOLIGHT         TR-ZC13L-N00      INNAAA990102
  35  100GBASE-LR     Fiber                  INNOLIGHT         TR-ZC13L-N00      INNAAA990027
  36  100GBASE-LR     Fiber                  INNOLIGHT         TR-ZC13L-N00      INNAAA990018
  37  NONE
  38  NONE
  39  NONE
  40  4x100G-LR       Fiber                  INNOLIGHT         T-DP4CNL-NEQ      INNBEI140016
  41  NONE
  42  4x100G-LR       Fiber                  JABIL             QD4CLRLCCCR4PAM   RMDR242901E8S
  43  NONE
  44  400GBASE-DR4    Fiber                  FS                QDD-PLR4-400G     C2412418001
  45  NONE
  46  NONE
  47  NONE
  48  NONE
  49  NONE
  50  NONE
  51  NONE
  52  NONE
  53  NONE
root@localhost:~# cli
Welcome to the ArcOS CLI
User root last logged in 2025-07-25T11:12:02.912278+00:00, to localhost, from 127.0.0.1 using cli-console
root connected from 10.11.1.30 using ssh on localhost
root@localhost#
root@localhost# conf
Entering configuration mode terminal
root@localhost(config)# no int swp42
root@localhost(config)# break-out slot 0
root@localhost(config-slot-0)# ports 42 mode 100gx4
root@localhost(config-ports-42)# commit
Commit complete.
root@localhost(config-ports-42)# exit
root@localhost(config-slot-0)# exit
root@localhost(config)# int swp42s*
root@localhost(config-interface-swp42s*)# enabled true
root@localhost(config-interface-swp42s*)# ethernet port-speed SPEED_100GB
root@localhost(config-interface-swp42s*)# commit
Commit complete.
root@localhost(config-interface-swp42s*)#
root@localhost(config-interface-swp42s*)# end
root@localhost#
root@localhost# conf
Entering configuration mode terminal
root@localhost(config)# int swp33-36
root@localhost(config-interface-swp33-36)# enabled true
root@localhost(config-interface-swp33-36)# fec fec-none
root@localhost(config-interface-swp33-36)# ethernet port-speed SPEED_100GB
root@localhost(config-interface-swp33-36)# commit
Commit complete.
root@localhost(config-interface-swp33-36)#
root@localhost(config-interface-swp33-36)# end
root@localhost# show interface swp* oper-status
interface
         OPER
NAME     STATUS
-----------------
swp0     DOWN
swp1     DOWN
swp2     DOWN
swp3     DOWN
swp4     DOWN
swp5     DOWN
swp6     DOWN
swp7     DOWN
swp8     DOWN
swp9     DOWN
swp10    DOWN
swp11    DOWN
swp12    DOWN
swp13    DOWN
swp14    DOWN
swp15    DOWN
swp16    DOWN
swp17    DOWN
swp18    DOWN
swp19    DOWN
swp20    DOWN
swp21    DOWN
swp22    UP
swp23    UP
swp24    UP
swp25    UP
swp26    DOWN
swp27    DOWN
swp28    DOWN
swp29    DOWN
swp30    DOWN
swp31    DOWN
swp32    DOWN
swp33    UP
swp34    UP
swp35    UP
swp36    UP
swp37    DOWN
swp38    DOWN
swp39    DOWN
swp40    DOWN
swp41    DOWN
swp43    DOWN
swp45    DOWN
swp42s1  UP
swp42s2  UP
swp42s3  UP
swp42s4  UP
swp44s1  UP
swp44s2  UP
swp44s3  UP
swp44s4  UP

root@localhost# bash onlpd -S
Port  Type            Media   Status  Len    Vendor            Model             S/N
----  --------------  ------  ------  -----  ----------------  ----------------  ----------------
   0  100GBASE-CR4    Copper          1m     FS                Q-4S28PC01        G2420028653
   1  100GBASE-SR4    Fiber                  FS                QSFP28-SR4-100G   S2202328114
07-25 11:23:10.380664 [sff] sff_eeprom_validate() failed: invalid base QSFP checksum (0xf5 should be 0xb6)
            2  UNK
07-25 11:23:10.437320 [sff] sff_eeprom_validate() failed: invalid base QSFP checksum (0x4d should be 0x5)
            3  UNK
   4  100GBASE-CR4    Copper          1m     FS                Q28-PC01          F1940193227-1
   5  100GBASE-CR4    Copper          1m     FS                Q28-PC01          F2011475364-2
   6  NONE
   7  100GBASE-CR4    Copper          1m     FS                Q28-PC01          F1940193230-2
   8  NONE
   9  100GBASE-CR4    Copper          1m     FS                Q28-PC01          F2011475339-2
  10  NONE
  11  NONE
  12  NONE
  13  NONE
  14  NONE
  15  NONE
  16  NONE
07-25 11:23:10.725574 [x86_64_ufispace_s9610_46dx] Port[17] Type: 2 is Unknown.

07-25 11:23:10.782659 [x86_64_ufispace_s9610_46dx] Port[17] Type: 2 is Unknown.

  17  40GBASE-CR4     Copper          1m     FS                Q-4SPC01          C1811049706
  18  NONE
  19  NONE
  20  100GBASE-SR4    Fiber                  FS                QSFP28-SR4-100G   G1912178493
  21  NONE
  22  100GBASE-LR     Fiber                  FS                QSFP28-LR-100G    C2301231786
  23  100GBASE-LR     Fiber                  FS                QSFP28-LR-100G    C2301231785
  24  100GBASE-FR     Fiber                  Intel Corp        SPTSLP3SLCDE      PJF122050778P
  25  100GBASE-FR     Fiber                  INNOLIGHT         TR-ZC13T-N00      INMAGB030139
  26  100GBASE-LR     Fiber                  Intel Corp        SPTSLP4SLCDE      PJF122230112P
  27  100GBASE-LR     Fiber                  INNOLIGHT         TR-ZC13L-N00      INNBEA970348
  28  100GBASE-LR     Fiber                  Intel Corp        SPTSLP4SLCDE      PJF122230188P
  29  100GBASE-LR     Fiber                  INNOLIGHT         TR-ZC13L-N00      INNBEA970249
  30  40GBASE-CR4     Copper  X       1m     FS                QSFP-PC01         G1906277166-2
  31  NONE
  32  40GBASE-CR4     Copper          1m     FS                QSFP-PC01         G1906277166-1
  33  100GBASE-LR     Fiber                  INNOLIGHT         TR-ZC13L-N00      INNAAA990104
  34  100GBASE-LR     Fiber                  INNOLIGHT         TR-ZC13L-N00      INNAAA990102
  35  100GBASE-LR     Fiber                  INNOLIGHT         TR-ZC13L-N00      INNAAA990027
  36  100GBASE-LR     Fiber                  INNOLIGHT         TR-ZC13L-N00      INNAAA990018
  37  NONE
  38  NONE
  39  NONE
  40  4x100G-LR       Fiber                  INNOLIGHT         T-DP4CNL-NEQ      INNBEI140016
  41  NONE
  42  4x100G-LR       Fiber                  JABIL             QD4CLRLCCCR4PAM   RMDR242901E8S
  43  NONE
  44  400GBASE-DR4    Fiber                  FS                QDD-PLR4-400G     C2412418001
  45  NONE
  46  NONE
  47  NONE
  48  NONE
  49  NONE
  50  NONE
  51  NONE
  52  NONE
  53  NONE
root@localhost# conf
Entering configuration mode terminal
root@localhost(config)# no int swp40
root@localhost(config)# break-out slot 0
root@localhost(config-slot-0)# ports 40 mode 100gx4
root@localhost(config-ports-40)# commit
Commit complete.
root@localhost(config-ports-40)# top
root@localhost(config)# int swp40s*
root@localhost(config-interface-swp40s*)# enabled true
root@localhost(config-interface-swp40s*)# ethernet port-speed SPEED_100GB
root@localhost(config-interface-swp40s*)# commit
Commit complete.
root@localhost(config-interface-swp40s*)#
root@localhost(config-interface-swp40s*)# top
root@localhost(config)# int swp26-29
root@localhost(config-interface-swp26-29)# enabled true
root@localhost(config-interface-swp26-29)# ethernet port-speed SPEED_100GB
root@localhost(config-interface-swp26-29)# fec fec-none
root@localhost(config-interface-swp26-29)# commit
Commit complete.
root@localhost(config-interface-swp26-29)# end
root@localhost#
root@localhost# show interface swp* oper-status
interface
         OPER
NAME     STATUS
-----------------
swp0     DOWN
swp1     DOWN
swp2     DOWN
swp3     DOWN
swp4     DOWN
swp5     DOWN
swp6     DOWN
swp7     DOWN
swp8     DOWN
swp9     DOWN
swp10    DOWN
swp11    DOWN
swp12    DOWN
swp13    DOWN
swp14    DOWN
swp15    DOWN
swp16    DOWN
swp17    DOWN
swp18    DOWN
swp19    DOWN
swp20    DOWN
swp21    DOWN
swp22    UP
swp23    UP
swp24    UP
swp25    UP
swp26    UP
swp27    UP
swp28    UP
swp29    UP
swp30    DOWN
swp31    DOWN
swp32    DOWN
swp33    UP
swp34    UP
swp35    UP
swp36    UP
swp37    DOWN
swp38    DOWN
swp39    DOWN
swp41    DOWN
swp43    DOWN
swp45    DOWN
swp40s1  UP
swp40s2  UP
swp40s3  UP
swp40s4  UP
swp42s1  UP
swp42s2  UP
swp42s3  UP
swp42s4  UP
swp44s1  UP
swp44s2  UP
swp44s3  UP
swp44s4  UP
