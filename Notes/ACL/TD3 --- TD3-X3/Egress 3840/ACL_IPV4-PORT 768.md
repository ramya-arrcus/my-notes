`root@Edgecore-4630-54PE-6# show hardware unit 0 resource | tab`
`resource`
                                                              `OBJECTS                                                                      ESTIMATED`
                   `RAW   RAW                       OBJECTS    ALLOCATED   OBJECTS  HIGH                                         ESTIMATED  FREE`
`NAME               USED  FREE   NAME               ALLOCATED  PERCENTAGE  FAILED   WATERMARK  HIGH WATERMARK TIME               FREE       PERCENTAGE`
-------------------------------------------------------------------------------------------------------------------------------------------------------
`Flex Egress Stat   0     8192   VNI_EGRESS_STAT    0          0           0        -          -                                 4096       100`
                                `VTEP_EGRESS_STAT   0          0           0        -          -                                 4096       100`
`Flex Ingress Stat  0     14336  VNI_INGRESS_STAT   0          0           0        -          -                                 4778       100`
                                `VTEP_INGRESS_STAT  0          0           0        -          -                                 4778       100`
`L2 Entry           0     16384  L2_ENTRY           0          0           0        -          -                                 16384      100`
`L3 ALPM            0     98306  v6route            0          0           0        -          -                                 24576      100`
                                `v4route            0          0           0        -          -                                 98306      100`
`L3 ECMP            0     4096   L3 ECMP            0          0           0        -          -                                 4096       100`
`L3 Egress          0     24576  L3 Egress          0          0           0        -          -                                 24576      100`
`L3 Host            0     16384  v6route            0          0           0        -          -                                 8192       100`
                                `v4route            0          0           0        -          -                                 16384      100`
`TCAM-EGRESS        -     -      ACL_IPV4-PORT      2          1           0        2          2025-08-06T16:57:23.032439-00:00  766        99`
                                `ACL_IPV4-SVI       0          0           0        -          -                                 0          0`
                                `ACL_IPV6-PORT      0          0           0        -          -                                 0          0`

                                `ACL_IPV6-SVI       0          0           0        -          -                                 0          0`
                                `ACL_L2-PORT        1          1           0        -          -                                 767        99`
                                `ACL_L2-SVI         0          0           0        -          -                                 0          0`
`TCAM-INGRESS       -     -      ACL_IPV4-PORT      0          0           0        2          2025-08-06T16:47:40.979707-00:00  0          0`
                                `ACL_IPV4-SVI       0          0           0        2          2025-08-06T16:52:36.164521-00:00  0          0`
                                `ACL_IPV6-PORT      0          0           0        4          2025-08-06T16:50:55.721058-00:00  0          0`
                                `ACL_IPV6-SVI       0          0           0        4          2025-08-06T16:53:22.04927-00:00   0          0`
                                `ACL_L2-PORT        0          0           0        -          -                                 0          0`
                                `ACL_L2-SVI         0          0           0        2          2025-08-06T16:54:05.606223-00:00  0          0`
                                `CUSTOM_COPP        0          0           0        138        2025-06-06T20:12:41.953015-00:00  0          0`

BCM.0> fp show brief
fp show brief
FP:	unit 0:
 tcam_slices=1, tcam_ext_numb=0,
 tcam_slices=0, tcam_ext_numb=0,
PIPELINE STAGE INGRESS
FP:	      :tcam_sz=9216(0x2400), tcam_slices=18, tcam_ext_numb=0,
PIPELINE STAGE EGRESS
FP:	      :tcam_sz=1024(0x400), tcam_slices=4, tcam_ext_numb=0,
PIPELINE STAGE LOOKUP
FP:	      :tcam_sz=2048(0x800), tcam_slices=4, tcam_ext_numb=0,
GID          1: gid=0x1, mode=Single, stage=Egress lookup=Enabled, ActionResId={-1}, pbmp={0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000023fffffffffffff}
         qset={SrcMac, DstMac, OuterVlanId, InnerVlanId, EtherType, StageEgress, OutPort, EgressClass, DstVxlanGport},
         selcodes[0]=
{
         FPF3=KEY4
         Intraslice=Primary slice.
 {SrcMac->DstMac->StageEgress->EtherType->OuterVlanId->InnerVlanId->DstVxlanGport->OutPort->EgressClass},

         slice_pri= 15    {slice_number=0, Entry count=256(0x100), Entry free=255(0xff)},
         group_status={prio_min=0, prio_max=0, entries_total=768, entries_free=767,
                       counters_total=1024, counters_free=1024, meters_total=768, meters_free=768}
GID          3: gid=0x3, mode=Single, stage=Egress lookup=Enabled, ActionResId={-1}, pbmp={0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000023fffffffffffff}
         qset={SrcIp, DstIp, L4SrcPort, L4DstPort, IpProtocol, DSCP, Ttl, TcpControl, IpType, StageEgress, OutPort, IcmpTypeCode},
         selcodes[0]=
{
         FPF3=KEY1
         EgrDstPortF1Select=0
         Intraslice=Primary slice.
 {SrcIp->DstIp->StageEgress->L4SrcPort->L4DstPort->IpProtocol->Ttl->TcpControl->DSCP->IcmpTypeCode->IpType->OutPort},

         slice_pri= 16    {slice_number=1, Entry count=256(0x100), Entry free=254(0xfe)},
         group_status={prio_min=2146369427, prio_max=2146434970, entries_total=768, entries_free=766,
                       counters_total=1024, counters_free=1024, meters_total=768, meters_free=768}
GID          2: gid=0x2, mode=Triple, stage=Ingress lookup=Enabled, ActionResId={-1}, pbmp={0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000023fffffffffffff}
         qset={SrcIp6High, DstIp6High, SrcMac, DstMac, SrcIp, DstIp, InPort, OuterVlanId, RangeCheck, L4SrcPort, L4DstPort, EtherType, IpProtocol, DSCP, Ttl, DstPort, TcpControl, PacketRes, DstClassL3, IpType, Stage, StageIngress, IpFrag, L2SrcHit, L2SrcStatic, L2StationMove, IcmpTypeCode},
         selcodes[0]=
{ {SrcIp6High->DstIp6High->SrcMac->SrcIp->OuterVlanId->L4SrcPort->DstPort->L2SrcHit->L2SrcStatic->IcmpTypeCode},
         selcodes[1]=
{ {SrcIp6High->SrcMac->DstIp->InPort->RangeCheck->L4DstPort->IpProtocol->DSCP->IpType},
         selcodes[2]=
{ {DstIp6High->DstMac->RangeCheck->EtherType->Ttl->TcpControl->PacketRes->DstClassL3->IpFrag->L2StationMove},

         slice_pri= 19    {slice_number=0, Entry count=512(0x200), Entry free=374(0x176)},
         slice_sec = {slice_number=1}
         slice_ter = {slice_number=2}
         group_status={prio_min=2146435073, prio_max=2147483645, entries_total=3072, entries_free=2934,
                       counters_total=14336, counters_free=13159, meters_total=6144, meters_free=6044}
BCM.0>
BCM.0>


[2025/08/06 16:57:23.031747]--INFO--[BCM PLUGIN] bcm_acl_insert_fp_entry: handle 140337228350128 type 6, sub 1
 [2025/08/06 16:57:23.031825]**ERR**[BCM PLUGIN] Error creating stat object: rv: No resources for operation
[2025/08/06 16:57:23.031861]**ERR**[BCM PLUGIN] bcm_acl_insert_fp_entry(): Failed to allocate stat ID for fp entry ID : 155
[2025/08/06 16:57:23.031887]**ERR**[BCM PLUGIN] Error attaching stat object: fp_entry_id:155 stat_id 81 rv: Entry not found
[2025/08/06 16:57:23.031910]**ERR**[BCM PLUGIN] Failed to create stats field entry 155 statid_1 81,stat_id_2: 81 flexctr id 0
[2025/08/06 16:57:23.031945]**ERR**[BCM PLUGIN] app : ACL ace create, Failed to create stat, sdk : (null), acl_id 2, ace_id 65544stage, egress
[2025/08/06 16:57:23.032263]--INFO--[BCM PLUGIN] bcm_acl_insert_fp_entry: handle 140337228350128 type 6, sub 1
 [2025/08/06 16:57:23.032286]**ERR**[BCM PLUGIN] Error creating stat object: rv: No resources for operation
[2025/08/06 16:57:23.032306]**ERR**[BCM PLUGIN] bcm_acl_insert_fp_entry(): Failed to allocate stat ID for fp entry ID : 156
[2025/08/06 16:57:23.032329]**ERR**[BCM PLUGIN] Error attaching stat object: fp_entry_id:156 stat_id 82 rv: Entry not found
[2025/08/06 16:57:23.032349]**ERR**[BCM PLUGIN] Failed to create stats field entry 156 statid_1 82,stat_id_2: 82 flexctr id 0
[2025/08/06 16:57:23.032367]**ERR**[BCM PLUGIN] app : ACL ace create, Failed to create stat, sdk : (null), acl_id 2, ace_id 1stage, egress
[2025/08/06 16:57:28.931343]**ERR**[BCM_FP_STATS]  bcm_acl_get_stats(): unable to get stat from hw - err:Entry not found, acl_id:2, seq_id:1, dir:2, stats_id:82



























