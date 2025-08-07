
`root@td4-4# show hardware unit 0 resource | tab`
`resource`
                                                           `OBJECTS                                                                      ESTIMATED`
                   `RAW   RAW                    OBJECTS    ALLOCATED   OBJECTS  HIGH                                         ESTIMATED  FREE`
`NAME               USED  FREE    NAME           ALLOCATED  PERCENTAGE  FAILED   WATERMARK  HIGH WATERMARK TIME               FREE       PERCENTAGE`
----------------------------------------------------------------------------------------------------------------------------------------------------
`Flex Egress Stat   0     8192`
`Flex Ingress Stat  0     14336`
`L2 Entry           0     163840  L2_ENTRY       0          0           0        -          -                                 163840     100`
`L3 ALPM            1     122879  v6route        0          0           0        -          -                                 30719      100`
                                 `v4route        1          1           0        1          2025-07-31T11:46:54.155176-00:00  122879     99`
`L3 ECMP            0     4096    L3 ECMP        0          0           0        -          -                                 4096       100`
`L3 Egress          0     24576   L3 Egress      0          0           0        1          2025-07-29T07:26:34.693663-00:00  24576      100`
`L3 Host            1     163839  v6route        0          0           0        -          -                                 81919      100`
                                 `v4route        1          1           0        2          2025-07-29T07:26:34.694173-00:00  163839     99`
`TCAM-EGRESS        -     -       ACL_IPV4-PORT  2          1           0        2          2025-07-31T11:47:44.081327-00:00  2045       99`
                                 `ACL_IPV4-SVI   0          0           0        -          -                                 0          0`
                                 `ACL_IPV6-PORT  0          0           0        -          -                                 0          0`
                                 `ACL_IPV6-SVI   0          0           0        -          -                                 0          0`
                                 `ACL_L2-PORT    0          0           0        -          -                                 0          0`
                                 `ACL_L2-SVI     0          0           0        -          -                                 0          0`
`TCAM-INGRESS       -     -       ACL_IPV4-PORT  0          0           0        2          2025-07-31T11:30:44.604039-00:00  0          0`
                                 `ACL_IPV4-SVI   0          0           0        -          -                                 0          0`
                                 `ACL_IPV6-PORT  0          0           0        4          2025-07-31T11:33:31.297066-00:00  0          0`
                                 `ACL_IPV6-SVI   0          0           0        -          -                                 0          0`
                                 `ACL_L2-PORT    0          0           0        2          2025-07-31T11:37:02.01756-00:00   0          0`
                                 `ACL_L2-SVI     0          0           0        -          -                                 0          0`
                                 `CUSTOM_COPP    0          0           0        164        2025-07-29T06:49:12.298669-00:00  0          0`

`root@td4-4#`

BCM.0> fp show brief
fp show brief
PIPELINE STAGE INGRESS
FP:	      :tcam_sz=24576(0x6000), tcam_slices=12
PIPELINE STAGE EGRESS
FP:	      :tcam_sz=2048(0x800), tcam_slices=4
PIPELINE STAGE LOOKUP
FP:	      :tcam_sz=1024(0x400), tcam_slices=4
PIPELINE STAGE EXACT MATCH
FP:	      :tcam_sz=0(0), tcam_slices=0
PIPELINE STAGE FLOW TRACKER
FP:	      :tcam_sz=0(0), tcam_slices=0
GID 0x00000001: gid=0x1, instance=-1 mode=Triple, stage=Ingress lookup=Enabled, ActionResId={0},
         Pbmp={0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000f0000f0000f0001f0000f0000f0000f0001f},
         qset={SrcIp6 , DstMac , SrcIp , InPorts , OuterVlanId , RangeCheck , L4SrcPort , L4DstPort , EtherType , IpProtocol , DSCP , Ttl , TcpControl , DstClassL3 , IpInfo , L2SrcHit , IcmpTypeCode , IpExtensionHdrNum , VpnOpaqueCtrlId , PacketStatus , ForwardingStatus , L2InterfaceMatch , CopyToCpuReasonLow , L3DstMiscClassId },
         aset={CopyToCpu:size[4] , CopyToCpuCancel:size[4] , Drop:size[4] , DropCancel:size[4] , MirrorIngress:size[16] , L3Switch:size[16] , RpDrop:size[32] , GpCopyToCpu:size[32] , GpCopyToCpuCancel:size[32] , RedirectEgrNextHop:size[20] , PolicerGroup:size[36] , StatGroup:size[24] , CosMapNew:size[8] , GpStatGroup:size[32] , RpStatGroup:size[32] },
         aset_size= 144
         preselectors={},
         group_priority= 19
         group_hintId= 1
         slice_primary= {slice_number=0, entries_total=2048, entries_free=1884 },
         slice_secondary= {slice_number=1, entries_total=2048, entries_free=1884 },
         slice_ternary= {slice_number=2, entries_total=2048, entries_free=1884 },
         group_status=  entries_total=6143, entries_free=5979,
                        allocated_entries_total=2047, allocated_entries_free=1883,
                        meters_total=512, meters_free=408, counters_total=4096, counters_free=3991}
GID 0x01000002: gid=0x2, instance=-1 mode=Single, stage=Egress lookup=Enabled, ActionResId={0},
         Pbmp={0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000f0000f0000f0001f0000f0000f0000f0001f},
         qset={SrcIp , DstIp , L4SrcPort , L4DstPort , IpProtocol , DSCP , TcpControl , OutPort },
         aset={Drop:size[4] , DropCancel:size[4] , RpDrop:size[32] , PolicerGroup:size[16] , StatGroup:size[40] },
         aset_size= 92
         preselectors={},
         group_priority= 16
         slice_primary= {slice_number=0, entries_total=512, entries_free=510 },
         group_status=  entries_total=2047, entries_free=2045,
                        allocated_entries_total=511, allocated_entries_free=509,
                        meters_total=128, meters_free=128, counters_total=1024, counters_free=1022}
GID 0x02000001: gid=0x1, instance=-1 mode=Single, stage=Lookup lookup=Enabled, ActionResId={0},
         Pbmp={0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000f0000f0000f0001f0000f0000f0000f0001f},
         qset={OuterVlan , InnerVlan , InnerTpid , OuterTpid , IngressInterfaceClass },
         aset={Drop:size[4] , StatGroup:size[24] , IngressGportSet:size[20] , VpnSet:size[20] },
         aset_size= 68
         preselectors={},
         group_priority= 15
         slice_primary=
         group_status=  entries_total=1023, entries_free=1023,
                        allocated_entries_total=255, allocated_entries_free=255,
                        meters_total=0, meters_free=0, counters_total=90112, counters_free=90112}
BCM.0>
BCM.0>


[2025/07/31 11:43:36.693726]--INFO--[CONFDPROXY] TEST:: Time Taken to Process spoint=119 Time=0.012530
[2025/07/31 11:43:36.722765]**ERR**[BCM PLUGIN] bcmsdk_port_notify_ap_egress_sflow: fp port not set 20005 - 1073741823
[2025/07/31 11:46:17.828517]**ERR**[BCM PLUGIN] Unit: 0 app : Unrecognized linkstatus value linkscan cb-4, sdk : (null), type - 1, id - 1033
[2025/07/31 11:47:44.074546]--INFO--[BCM PLUGIN] bcmsdk_xgs_td4_flexctr_fp_group_action_create: flexctr action created :action_id=0x10002005 local flexctrId=7
[2025/07/31 11:47:44.075083]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : Installing FP entry 16777217
[2025/07/31 11:47:44.075103]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : Install = 1 , Reinstall = 0
[2025/07/31 11:47:44.075112]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : fp_group_type = 6
[2025/07/31 11:47:44.075284]--INFO--[BCM_FP_STATS]  bcmsdk_xgs_ltsw_acl_insert_fp_entry(): bcm_create_ace_statsid_obj returned with rc:0for acl_id:2, seq_id:65544, tgt_type:1, dir:2, group_id:16777218, entry_id:16777217, flexctr_handle: 139881211698224, stats_id:1
 [2025/07/31 11:47:44.075298]--INFO--[BCM PLUGIN] First Logging bcmsdk_xgs_td4_flexctr_fp_entry_attach: unit 0 action 268443653, stat 1, color 0  entry:16777217
[2025/07/31 11:47:44.075730]--INFO--[BCM_FP_STATS]  bcmsdk_xgs_ltsw_acl_insert_fp_entry(): !reinstall, bcm_field_entry_stat_attach successful for acl_id:2, seq_id:65544, tgt_type:1, dir:2, group_id:16777218, entry_id:16777217, flexctr_id : 0, stats_id:1
[2025/07/31 11:47:44.077290]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : FP Entry installed
[2025/07/31 11:47:44.079184]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : Installing FP entry 16777218
[2025/07/31 11:47:44.079210]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : Install = 1 , Reinstall = 0
[2025/07/31 11:47:44.079219]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : fp_group_type = 6
[2025/07/31 11:47:44.079363]--INFO--[BCM_FP_STATS]  bcmsdk_xgs_ltsw_acl_insert_fp_entry(): bcm_create_ace_statsid_obj returned with rc:0for acl_id:2, seq_id:1, tgt_type:1, dir:2, group_id:16777218, entry_id:16777218, flexctr_handle: 139881211698224, stats_id:2
 [2025/07/31 11:47:44.079378]--INFO--[BCM PLUGIN] First Logging bcmsdk_xgs_td4_flexctr_fp_entry_attach: unit 0 action 268443653, stat 2, color 0  entry:16777218
[2025/07/31 11:47:44.079793]--INFO--[BCM_FP_STATS]  bcmsdk_xgs_ltsw_acl_insert_fp_entry(): !reinstall, bcm_field_entry_stat_attach successful for acl_id:2, seq_id:1, tgt_type:1, dir:2, group_id:16777218, entry_id:16777218, flexctr_id : 0, stats_id:2
[2025/07/31 11:47:44.081222]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : FP Entry installed
[2025/07/31 11:47:44.083819]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : Installing FP entry 16777218
[2025/07/31 11:47:44.083836]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : Install = 1 , Reinstall = 1
[2025/07/31 11:47:44.083842]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : fp_group_type = 6
[2025/07/31 11:47:44.084524]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : FP Entry installed
[2025/07/31 11:47:44.086569]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : Installing FP entry 16777217
[2025/07/31 11:47:44.086600]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : Install = 1 , Reinstall = 1
[2025/07/31 11:47:44.086606]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : fp_group_type = 6
[2025/07/31 11:47:44.087281]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : FP Entry installed
