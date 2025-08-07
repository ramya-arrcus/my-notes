[2025/08/03 16:20:20.390097]--INFO--[BCM PLUGIN] bcmsdk_fp_counter_stat_id_detach: unit 0 action 5, stat 2, offset 2, entry:16777222
[2025/08/03 16:20:20.393227]--INFO--[BCM PLUGIN] bcmsdk_fp_counter_stat_id_detach: unit 0 action 5, stat 1, offset 2, entry:16777219
[2025/08/03 16:20:20.648170]**ERR**[BCM PLUGIN] app : FP group creation failed
, sdk : Feature unavailable
[2025/08/03 16:20:20.648218]**ERR**[BCM PLUGIN] app : FP group create failure, sdk : (null), acl_id 1, tgt_id 20005
[2025/08/03 16:20:20.648236]**ERR**[BCM PLUGIN] bcm_find_update_filter_grp()  failed to create group 0 for direction 2, target_type 3, acl_type 5, group type:5 fp_group_subtype:0
[2025/08/03 16:20:20.648277]**ERR**[BCM PLUGIN] app : Error to create field entry id
, sdk : Entry not found
[2025/08/03 16:20:20.648292]**ERR**[BCM PLUGIN] app : failed to create eth fp entry
, sdk : (null)
[2025/08/03 16:20:20.648321]**ERR**[BCM PLUGIN] app : Error to create field entry id
, sdk : Entry not found
[2025/08/03 16:20:20.648336]**ERR**[BCM PLUGIN] app : failed to create eth fp entry
, sdk : (null)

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
                        meters_total=512, meters_free=410, counters_total=4096, counters_free=3991}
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

root@td4-4#    show hardware unit 0 resource | tab
resource
                                                           OBJECTS                                                                      ESTIMATED
                   RAW   RAW                    OBJECTS    ALLOCATED   OBJECTS  HIGH                                         ESTIMATED  FREE
NAME               USED  FREE    NAME           ALLOCATED  PERCENTAGE  FAILED   WATERMARK  HIGH WATERMARK TIME               FREE       PERCENTAGE
----------------------------------------------------------------------------------------------------------------------------------------------------
Flex Egress Stat   0     8192
Flex Ingress Stat  0     14336
L2 Entry           0     163840  L2_ENTRY       0          0           0        -          -                                 163840     100
L3 ALPM            0     122880  v6route        0          0           0        -          -                                 30720      100
                                 v4route        0          0           0        -          -                                 122880     100
L3 ECMP            0     4096    L3 ECMP        0          0           0        -          -                                 4096       100
L3 Egress          0     24576   L3 Egress      0          0           0        -          -                                 24576      100
L3 Host            0     163840  v6route        0          0           0        -          -                                 81920      100
                                 v4route        0          0           0        -          -                                 163840     100
TCAM-EGRESS        -     -       ACL_IPV4-PORT  0          0           0        -          -                                 0          0
                                 ACL_IPV4-SVI   0          0           0        2          2025-08-03T16:13:26.309874-00:00  0          0
                                 ACL_IPV6-PORT  0          0           0        -          -                                 0          0
                                 ACL_IPV6-SVI   0          0           0        2          2025-08-03T16:18:25.613365-00:00  0          0
                                 ACL_L2-PORT    0          0           0        -          -                                 0          0
                                 ACL_L2-SVI     0          0           0        -          -                                 0          0
TCAM-INGRESS       -     -       ACL_IPV4-PORT  0          0           0        -          -                                 0          0
                                 ACL_IPV4-SVI   0          0           0        -          -                                 0          0
                                 ACL_IPV6-PORT  0          0           0        -          -                                 0          0
                                 ACL_IPV6-SVI   0          0           0        -          -                                 0          0
                                 ACL_L2-PORT    0          0           0        -          -                                 0          0
                                 ACL_L2-SVI     0          0           0        -          -                                 0          0
                                 CUSTOM_COPP    0          0           0        164        2025-08-03T02:17:05.958398-00:00  0          0

root@td4-4#
root@td4-4#
