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
`TCAM-EGRESS        -     -       ACL_IPV4-PORT  0          0           0        2          2025-07-31T11:47:44.081327-00:00  0          0`
                                 `ACL_IPV4-SVI   0          0           0        -          -                                 0          0`
                                 `ACL_IPV6-PORT  0          0           0        2          2025-07-31T11:48:49.167156-00:00  0          0`
                                 `ACL_IPV6-SVI   0          0           0        -          -                                 0          0`
                                 `ACL_L2-PORT    0          0           0        -          -                                 0          0`
                                 `ACL_L2-SVI     0          0           0        -          -                                 0          0`
`TCAM-INGRESS       -     -       ACL_IPV4-PORT  0          0           0        2          2025-07-31T11:30:44.604039-00:00  0          0`
                                 `ACL_IPV4-SVI   2          1           0        2          2025-07-31T11:54:43.574081-00:00  8189       99`
                                 `ACL_IPV6-PORT  0          0           0        4          2025-07-31T11:33:31.297066-00:00  0          0`
                                 `ACL_IPV6-SVI   0          0           0        -          -                                 0          0`
                                 `ACL_L2-PORT    0          0           0        2          2025-07-31T11:37:02.01756-00:00   0          0`
                                 `ACL_L2-SVI     0          0           0        2          2025-07-31T11:51:51.543182-00:00  0          0`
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
         group_status=  entries_total=4095, entries_free=3931,
                        allocated_entries_total=2047, allocated_entries_free=1883,
                        meters_total=512, meters_free=408, counters_total=4096, counters_free=3991}
GID 0x00000006: gid=0x6, instance=-1 mode=Double, stage=Ingress lookup=Enabled, ActionResId={1},
         Pbmp={0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000f0000f0000f0001f0000f0000f0000f0001f},
         qset={SrcIp , DstIp , OuterVlanId , RangeCheck , L4SrcPort , L4DstPort , IpProtocol , DSCP , Ttl , TcpControl , IpInfo , IcmpTypeCode , Vpn , IpExtensionHdrNum },
         aset={CopyToCpu:size[4] , CopyToCpuCancel:size[4] , Drop:size[4] , DropCancel:size[4] , MirrorIngress:size[16] , L3Switch:size[16] , GpCopyToCpuCancel:size[32] , RedirectEgrNextHop:size[20] , PolicerGroup:size[36] , StatGroup:size[24] , IngressDstTypeSelect:size[8] },
         aset_size= 144
         preselectors={},
         group_priority= 34
         group_hintId= 6
         slice_primary= {slice_number=4, entries_total=2048, entries_free=2046 },
         slice_secondary= {slice_number=5, entries_total=2048, entries_free=2046 },
         group_status=  entries_total=8191, entries_free=8189,
                        allocated_entries_total=2047, allocated_entries_free=2045,
                        meters_total=512, meters_free=408, counters_total=4096, counters_free=4094}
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
                        meters_total=0, meters_free=0, counters_total=81920, counters_free=81920}
BCM.0>
BCM.0>

[2025/07/31 11:54:02.194949]--INFO--[BCM PLUGIN] bcmsdk_fp_counter_stat_id_detach: unit 0 action 9, stat 2, offset 2, entry:174
[2025/07/31 11:54:02.199442]--INFO--[BCM PLUGIN] bcmsdk_fp_counter_stat_id_detach: unit 0 action 9, stat 1, offset 2, entry:173
[2025/07/31 11:54:43.496640]--INFO--[BCM PLUGIN]  flexctr_create_hint(): Added hint for policer pool for  hintId: 6, ctr_obj: 0, type:2, subtype:1
[2025/07/31 11:54:43.496692]--INFO--[BCM PLUGIN]  flexctr_create_hint(): hintId: 6, ctr_obj: 0, type:2, subtype:1
[2025/07/31 11:54:43.496708]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_pre_fp_group_create() : Hint for FP group type 2 , sub type 1  is : 6
[2025/07/31 11:54:43.564379]--INFO--[BCM PLUGIN] bcmsdk_xgs_td4_flexctr_fp_group_action_create: flexctr action created :action_id=0x1000000B local flexctrId=10
[2025/07/31 11:54:43.565080]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : Installing FP entry 175
[2025/07/31 11:54:43.565098]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : Install = 1 , Reinstall = 0
[2025/07/31 11:54:43.565106]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : fp_group_type = 2
[2025/07/31 11:54:43.567850]--INFO--[BCM_FP_STATS]  bcmsdk_xgs_ltsw_acl_insert_fp_entry(): bcm_create_ace_statsid_obj returned with rc:0for acl_id:2, seq_id:65544, tgt_type:3, dir:1, group_id:6, entry_id:175, flexctr_handle: 139881211700464, stats_id:1
 [2025/07/31 11:54:43.567868]--INFO--[BCM PLUGIN] First Logging bcmsdk_xgs_td4_flexctr_fp_entry_attach: unit 0 action 268435467, stat 1, color 0  entry:175
[2025/07/31 11:54:43.568221]--INFO--[BCM_FP_STATS]  bcmsdk_xgs_ltsw_acl_insert_fp_entry(): !reinstall, bcm_field_entry_stat_attach successful for acl_id:2, seq_id:65544, tgt_type:3, dir:1, group_id:6, entry_id:175, flexctr_id : 0, stats_id:1
[2025/07/31 11:54:43.570232]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : FP Entry installed
[2025/07/31 11:54:43.571692]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : Installing FP entry 176
[2025/07/31 11:54:43.571710]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : Install = 1 , Reinstall = 0
[2025/07/31 11:54:43.571715]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : fp_group_type = 2
[2025/07/31 11:54:43.571818]--INFO--[BCM_FP_STATS]  bcmsdk_xgs_ltsw_acl_insert_fp_entry(): bcm_create_ace_statsid_obj returned with rc:0for acl_id:2, seq_id:1, tgt_type:3, dir:1, group_id:6, entry_id:176, flexctr_handle: 139881211700464, stats_id:2
 [2025/07/31 11:54:43.571828]--INFO--[BCM PLUGIN] First Logging bcmsdk_xgs_td4_flexctr_fp_entry_attach: unit 0 action 268435467, stat 2, color 0  entry:176
[2025/07/31 11:54:43.572150]--INFO--[BCM_FP_STATS]  bcmsdk_xgs_ltsw_acl_insert_fp_entry(): !reinstall, bcm_field_entry_stat_attach successful for acl_id:2, seq_id:1, tgt_type:3, dir:1, group_id:6, entry_id:176, flexctr_id : 0, stats_id:2
[2025/07/31 11:54:43.573939]--INFO--[BCM PLUGIN] bcmsdk_xgs_ltsw_install_fp_ent() : FP Entry installed