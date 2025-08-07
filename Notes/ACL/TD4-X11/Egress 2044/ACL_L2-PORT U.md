[2025/07/31 11:49:51.466084]--INFO--[BCM PLUGIN] bcmsdk_fp_counter_stat_id_detach: unit 0 action 8, stat 1, offset 2, entry:16777219
[2025/07/31 11:49:51.469276]--INFO--[BCM PLUGIN] bcmsdk_fp_counter_stat_id_detach: unit 0 action 8, stat 2, offset 2, entry:16777222
[2025/07/31 11:49:51.791623]**ERR**[BCM PLUGIN] app : FP group creation failed
, sdk : **Feature unavailable**
[2025/07/31 11:49:51.791686]**ERR**[BCM PLUGIN] app : FP group create failure, sdk : (null), acl_id 1, tgt_id 1002
[2025/07/31 11:49:51.791720]**ERR**[BCM PLUGIN] bcm_find_update_filter_grp()  failed to create group 0 for direction 2, target_type 1, acl_type 5, group type:6 fp_group_subtype:0
[2025/07/31 11:49:51.791817]**ERR**[BCM PLUGIN] app : Error to create field entry id
, sdk : Entry not found
[2025/07/31 11:49:51.791852]**ERR**[BCM PLUGIN] app : failed to create eth fp entry
, sdk : (null)
[2025/07/31 11:49:51.791922]**ERR**[BCM PLUGIN] app : Error to create field entry id
, sdk : Entry not found
[2025/07/31 11:49:51.791954]**ERR**[BCM PLUGIN] app : failed to create eth fp entry
, sdk : (null)
[2025/07/31 11:49:51.792059]**ERR**[BCM_ACE]  bcm_xgs_ace_hw_main_cb():DPAL_OBJ_UPDATE  fp entry not set for acl id:1, seq id: 1, target: ctxt:5, id:1002, type:1, direction:2
[2025/07/31 11:49:51.792160]**ERR**[BCM_ACE]  bcm_xgs_ace_hw_main_cb():DPAL_OBJ_UPDATE  fp entry not set for acl id:1, seq id: 65544, target: ctxt:5, id:1002, type:1, direction:2


root@td4-4# show hardware unit 0 resource | tab
resource
                                                           OBJECTS                                                                      ESTIMATED
                   RAW   RAW                    OBJECTS    ALLOCATED   OBJECTS  HIGH                                         ESTIMATED  FREE
NAME               USED  FREE    NAME           ALLOCATED  PERCENTAGE  FAILED   WATERMARK  HIGH WATERMARK TIME               FREE       PERCENTAGE
----------------------------------------------------------------------------------------------------------------------------------------------------
Flex Egress Stat   0     8192
Flex Ingress Stat  0     14336
L2 Entry           0     163840  L2_ENTRY       0          0           0        -          -                                 163840     100
L3 ALPM            1     122879  v6route        0          0           0        -          -                                 30719      100
                                 v4route        1          1           0        1          2025-07-31T11:46:54.155176-00:00  122879     99
L3 ECMP            0     4096    L3 ECMP        0          0           0        -          -                                 4096       100
L3 Egress          0     24576   L3 Egress      0          0           0        1          2025-07-29T07:26:34.693663-00:00  24576      100
L3 Host            1     163839  v6route        0          0           0        -          -                                 81919      100
                                 v4route        1          1           0        2          2025-07-29T07:26:34.694173-00:00  163839     99
TCAM-EGRESS        -     -       ACL_IPV4-PORT  0          0           0        2          2025-07-31T11:47:44.081327-00:00  0          0
                                 ACL_IPV4-SVI   0          0           0        -          -                                 0          0
                                 ACL_IPV6-PORT  0          0           0        2          2025-07-31T11:48:49.167156-00:00  0          0
                                 ACL_IPV6-SVI   0          0           0        -          -                                 0          0
                                 ACL_L2-PORT    0          0           0        -          -                                 0          0
                                 ACL_L2-SVI     0          0           0        -          -                                 0          0
TCAM-INGRESS       -     -       ACL_IPV4-PORT  0          0           0        2          2025-07-31T11:30:44.604039-00:00  0          0
                                 ACL_IPV4-SVI   0          0           0        -          -                                 0          0
                                 ACL_IPV6-PORT  0          0           0        4          2025-07-31T11:33:31.297066-00:00  0          0
                                 ACL_IPV6-SVI   0          0           0        -          -                                 0          0
                                 ACL_L2-PORT    0          0           0        2          2025-07-31T11:37:02.01756-00:00   0          0
                                 ACL_L2-SVI     0          0           0        -          -                                 0          0
                                 CUSTOM_COPP    0          0           0        164        2025-07-29T06:49:12.298669-00:00  0          0

root@td4-4#
