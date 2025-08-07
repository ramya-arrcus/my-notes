`root@UFI-TH5-OSFP-Spine2#    show hardware unit 0 resource | tab`
`resource`
                                                           `OBJECTS                                                                     ESTIMATED`
                   `RAW   RAW                    OBJECTS    ALLOCATED   OBJECTS  HIGH                                        ESTIMATED  FREE`
`NAME               USED  FREE    NAME           ALLOCATED  PERCENTAGE  FAILED   WATERMARK  HIGH WATERMARK TIME              FREE       PERCENTAGE`
---------------------------------------------------------------------------------------------------------------------------------------------------
`Flex Egress Stat   0     16384`
`Flex Ingress Stat  0     38912`
`L2 Entry           0     32768   L2_ENTRY       0          0           0        -          -                                32768      100`
`L3 ALPM            0     350000  v6route        0          0           0        -          -                                87500      100`
                                 `v4route        0          0           0        -          -                                350000     100`
`L3 ECMP            0     4096    L3 ECMP        0          0           0        -          -                                4096       100`
`L3 Egress          0     32768   L3 Egress      0          0           0        -          -                                32768      100`
`L3 Host            0     16384   v6route        0          0           0        -          -                                8192       100`
                                 `v4route        0          0           0        -          -                                16384      100`
`TCAM-EGRESS        -     -       ACL_IPV4-PORT  0          0           0        -          -                                0          0`
                                 `ACL_IPV4-SVI   0          0           0        -          -                                0          0`
                                 `ACL_IPV6-PORT  0          0           0        -          -                                0          0`
                                 `ACL_IPV6-SVI   0          0           0        -          -                                0          0`
                                 `ACL_L2-PORT    0          0           0        -          -                                0          0`
                                 `ACL_L2-SVI     0          0           0        -          -                                0          0`

`TCAM-INGRESS       -     -       ACL_IPV4-PORT  0          0           0        2          2025-08-03T18:35:47.14952-00:00  0          0`
                                 `ACL_IPV4-SVI   0          0           0        -          -                                0          0`
                                 `ACL_IPV6-PORT  4          1           0        4          2025-08-03T18:37:04.04482-00:00  763        99`
                                 `ACL_IPV6-SVI   0          0           0        -          -                                0          0`
                                 `ACL_L2-PORT    0          0           0        -          -                                0          0`
                                 `ACL_L2-SVI     0          0           0        -          -                                0          0`
                                 `CUSTOM_COPP    0          0           0        141        2025-08-03T18:11:29.37951-00:00  0          0`

`root@UFI-TH5-OSFP-Spine2#`

BCM.0> fp show brief
fp show brief
PIPELINE STAGE INGRESS
FP:	      :tcam_sz=3072(0xc00), tcam_slices=9
PIPELINE STAGE EGRESS
FP:	      :tcam_sz=512(0x200), tcam_slices=4
PIPELINE STAGE LOOKUP
FP:	      :tcam_sz=2048(0x800), tcam_slices=4
PIPELINE STAGE EXACT MATCH
FP:	      :tcam_sz=0(0), tcam_slices=0
PIPELINE STAGE FLOW TRACKER
FP:	      :tcam_sz=0(0), tcam_slices=0
GID 0x00000001: gid=0x1, instance=-1 mode=Triple, stage=Ingress lookup=Enabled, ActionResId={0},
         Pbmp={0x000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000600c0180300600c0180300600c0180300600c0180300600c0180300600c0180300600c0180300600c01807},
         qset={SrcIp6High , SrcMac , DstMac , SrcIp , DstIp , InPort , OuterVlanId , RangeCheck , L4SrcPort , L4DstPort , EtherType , IpProtocol , DSCP , Ttl , DstPort , TcpControl , PacketRes , DstClassL3 , IpType , IpFrag , L2SrcHit , L2StationMove , IcmpTypeCode },
         aset={CosQCpuNew , PrioIntNew , CopyToCpu , CopyToCpuCancel , SwitchToCpuCancel , Drop , DropCancel , MirrorIngress , L3Switch , RpDrop , RpSwitchToCpuCancel , GpCopyToCpu , RedirectEgrNextHop , StatGroup , GpStatGroup , RpStatGroup },
         preselectors={},
         group_priority= 14
         slice_primary= {slice_number=0, entries_total=256, entries_free=115 },
         slice_secondary= {slice_number=1, entries_total=256, entries_free=115 },
         slice_ternary= {slice_number=2, entries_total=256, entries_free=115 },
         group_status=  entries_total=767, entries_free=626,
                        allocated_entries_total=255, allocated_entries_free=114,
                        meters_total=1024, meters_free=920, counters_total=1024, counters_free=971}
GID 0x00000003: gid=0x3, instance=-1 mode=Triple, stage=Ingress lookup=Enabled, ActionResId={1},
         Pbmp={0x000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000600c0180300600c0180300600c0180300600c0180300600c0180300600c0180300600c0180300600c01807},
         qset={SrcIp6 , DstIp6 , InPorts , RangeCheck , L4SrcPort , L4DstPort , IpProtocol , DSCP , Ttl , TcpControl , IpType , IcmpTypeCode , MplsForwardingLabelId },
         aset={CosQCpuNew , PrioIntNew , CopyToCpu , CopyToCpuCancel , SwitchToCpuCancel , Drop , DropCancel , MirrorIngress , L3Switch , RpDrop , RpSwitchToCpuCancel , RedirectEgrNextHop , StatGroup , GpStatGroup , RpStatGroup },
         preselectors={},
         group_priority= 24
         slice_primary= {slice_number=3, entries_total=256, entries_free=252 },
         slice_secondary= {slice_number=4, entries_total=256, entries_free=252 },
         slice_ternary= {slice_number=5, entries_total=256, entries_free=252 },
         group_status=  entries_total=767, entries_free=763,
                        allocated_entries_total=255, allocated_entries_free=251,
                        meters_total=1024, meters_free=920, counters_total=1024, counters_free=1020}
GID 0x02000001: gid=0x1, instance=-1 mode=Double, stage=Lookup lookup=Enabled, ActionResId={3},
         Pbmp={0x000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000600c0180300600c0180300600c0180300600c0180300600c0180300600c0180300600c0180300600c01807},
         qset={InPort , SrcTrunk , VlanFormat },
         aset={VpnSet , SvpNew },
         preselectors={},
         group_priority= 10
         slice_primary= {slice_number=0, entries_total=512, entries_free=511 },
         slice_secondary= {slice_number=1, entries_total=512, entries_free=511 },
         group_status=  entries_total=1023, entries_free=1023,
                        allocated_entries_total=511, allocated_entries_free=511,
                        meters_total=0, meters_free=0, counters_total=14336, counters_free=14336}
BCM.0>
BCM.0>


