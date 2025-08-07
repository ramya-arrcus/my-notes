`root@localhost#    show hardware unit 0 resource | tab`
`resource`
                                                               `OBJECTS                                                                      ESTIMATED`
                   `RAW   RAW                        OBJECTS    ALLOCATED   OBJECTS  HIGH                                         ESTIMATED  FREE`
`NAME               USED  FREE    NAME               ALLOCATED  PERCENTAGE  FAILED   WATERMARK  HIGH WATERMARK TIME               FREE       PERCENTAGE`
--------------------------------------------------------------------------------------------------------------------------------------------------------
`Flex Egress Stat   0     32768   VNI_EGRESS_STAT    0          0           0        -          -                                 16384      100`
                                 `VTEP_EGRESS_STAT   0          0           0        -          -                                 16384      100`
`Flex Ingress Stat  0     83968   VNI_INGRESS_STAT   0          0           0        -          -                                 27989      100`
                                 `VTEP_INGRESS_STAT  0          0           0        -          -                                 27989      100`
`L2 Entry           0     32768   L2_ENTRY           0          0           0        -          -                                 32768      100`
`L3 ALPM            0     393216  v6route            0          0           0        -          -                                 98304      100`
                                 `v4route            0          0           0        -          -                                 393216     100`
`L3 ECMP            0     256     L3 ECMP            0          0           0        -          -                                 256        100`
`L3 Egress          0     65536   L3 Egress          0          0           0        -          -                                 65536      100`
`L3 Host            0     16384   v6route            0          0           0        -          -                                 8192       100`
                                 `v4route            0          0           0        -          -                                 16384      100`
`TCAM-EGRESS        -     -       ACL_IPV4-PORT      0          0           0        -          -                                 0          0`
                                 `ACL_IPV4-SVI       0          0           0        -          -                                 0          0`
                                 `ACL_IPV6-PORT      0          0           0        -          -                                 0          0`
                                 `ACL_IPV6-SVI       0          0           0        -          -                                 0          0`
                                 `ACL_L2-PORT        1          1           0        -          -                                 2047       99`
                                 `ACL_L2-SVI         0          0           0        -          -                                 0          0`
`TCAM-INGRESS       -     -       ACL_IPV4-PORT      0          0           0        2          2025-08-03T17:28:02.849041-00:00  0          0`
                                 `ACL_IPV4-SVI       0          0           0        -          -                                 0          0`
                                 `ACL_IPV6-PORT      4          1           0        4          2025-08-03T17:57:46.770183-00:00  2300       99`
                                 `ACL_IPV6-SVI       0          0           0        -          -                                 0          0`
                                 `ACL_L2-PORT        0          0           0        -          -                                 0          0`
                                 `ACL_L2-SVI         0          0           0        -          -                                 0          0`
                                 `CUSTOM_COPP        0          0           0        140        2025-08-03T17:21:04.716583-00:00  0          0`

`root@localhost#`


Last login: Sun Aug  3 23:24:51 on ttys008
ramyabhat@Ramyas-MacBook-Pro ~ % ssh root@10.27.202.29
ArcOS (c) Arrcus, Inc.
root@10.27.202.29's password:
root@localhost:~# telnet localhost 8888
Trying ::1...
Connection failed: Connection refused
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.


BCM.0>
BCM.0> fp show brief
fp show brief
FP:	unit 0:
 tcam_slices=0, tcam_ext_numb=0,
PIPELINE STAGE INGRESS
FP:	      :tcam_sz=18432(0x4800), tcam_slices=12, tcam_ext_numb=0,
FP: Range ID=1, flag=0x2, min=3784, max=3785, hw_index=0(0), style=BCM56504
FP: Range ID=2, flag=0x1, min=319, max=320, hw_index=1(0x1), style=BCM56504
FP: Range ID=3, flag=0x2, min=319, max=320, hw_index=2(0x2), style=BCM56504
FP: Range ID=4, flag=0x1, min=49152, max=65535, hw_index=3(0x3), style=BCM56504
FP: Range ID=5, flag=0x2, min=33434, max=33534, hw_index=4(0x4), style=BCM56504
FP: Range ID=6, flag=0x1, min=67, max=68, hw_index=5(0x5), style=BCM56504
FP: Range ID=7, flag=0x2, min=67, max=68, hw_index=6(0x6), style=BCM56504
FP: Range ID=8, flag=0x1, min=546, max=547, hw_index=7(0x7), style=BCM56504
FP: Range ID=9, flag=0x2, min=546, max=547, hw_index=8(0x8), style=BCM56504
PIPELINE STAGE EGRESS
FP:	      :tcam_sz=2048(0x800), tcam_slices=4, tcam_ext_numb=0,
PIPELINE STAGE LOOKUP
FP:	      :tcam_sz=1024(0x400), tcam_slices=4, tcam_ext_numb=0,
GID          2: gid=0x2, mode=Double, stage=Lookup lookup=Enabled, ActionResId={-1}, pbmp={0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000088888888888888882222222222222223}
         qset={InPort, SrcTrunk, StageLookup, VlanFormat},
         selcodes[0]=
{
         FPF1=0
         SrcEntitySelect=9
         Intraslice=Primary slice.
 {InPort->StageLookup->VlanFormat},
         selcodes[1]=
{
         FPF1=0
         SrcEntitySelect=5
         Intraslice=Primary slice.
 {SrcTrunk},

         slice_pri= 15    {slice_number=0, Entry count=256(0x100), Entry free=256(0x100)},
         slice_sec = {slice_number=1}
         group_status={prio_min=-2147483647, prio_max=2147483647, entries_total=512, entries_free=512,
                       counters_total=71680, counters_free=68608, meters_total=0, meters_free=0}
GID          1: gid=0x1, mode=Single, stage=Egress lookup=Enabled, ActionResId={-1}, pbmp={0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000088888888888888882222222222222223}
         qset={SrcMac, DstMac, OuterVlanId, InnerVlanId, EtherType, StageEgress, OutPort, EgressClass, DstVxlanGport},
         selcodes[0]=
{
         FPF3=KEY4
         Intraslice=Primary slice.
 {SrcMac->DstMac->StageEgress->EtherType->OuterVlanId->InnerVlanId->DstVxlanGport->OutPort->EgressClass},

         slice_pri= 15    {slice_number=0, Entry count=512(0x200), Entry free=511(0x1ff)},
         group_status={prio_min=0, prio_max=0, entries_total=2048, entries_free=2047,
                       counters_total=2048, counters_free=2048, meters_total=2048, meters_free=2048}
GID          3: gid=0x3, mode=Triple, stage=Ingress lookup=Enabled, ActionResId={-1}, pbmp={0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000088888888888888882222222222222223}
         qset={SrcIp6High, DstIp6High, SrcMac, DstMac, SrcIp, DstIp, InPort, OuterVlanId, RangeCheck, L4SrcPort, L4DstPort, EtherType, IpProtocol, DSCP, Ttl, DstPort, TcpControl, PacketRes, DstClassL3, IpType, Stage, StageIngress, IpFrag, L2SrcHit, L2SrcStatic, L2StationMove, IcmpTypeCode},
         selcodes[0]=
{ {SrcIp6High->DstIp6High->SrcMac->SrcIp->OuterVlanId->L4SrcPort->DstPort->L2SrcHit->L2SrcStatic->IcmpTypeCode},
         selcodes[1]=
{ {SrcIp6High->SrcMac->DstIp->InPort->RangeCheck->L4DstPort->IpProtocol->DSCP->IpType},
         selcodes[2]=
{ {DstIp6High->DstMac->RangeCheck->EtherType->Ttl->TcpControl->PacketRes->DstClassL3->IpFrag->L2StationMove},

         slice_pri= 19    {slice_number=0, Entry count=768(0x300), Entry free=628(0x274)},
         slice_sec = {slice_number=1}
         slice_ter = {slice_number=2}
         group_status={prio_min=2146435073, prio_max=2147483645, entries_total=2304, entries_free=2164,
                       counters_total=83968, counters_free=82326, meters_total=6144, meters_free=6040}
GID          4: gid=0x4, mode=Triple, stage=Ingress lookup=Enabled, ActionResId={-1}, pbmp={0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000088888888888888882222222222222223}
         qset={SrcIp6, DstIp6, InPorts, RangeCheck, L4SrcPort, L4DstPort, IpProtocol, DSCP, Ttl, TcpControl, IpType, Stage, StageIngress, IcmpTypeCode, MplsForwardingLabelId, SrcVxlanGport, _InPorts_1, _InPorts_2},
         selcodes[0]=
{ {SrcIp6->DstIp6->InPorts->RangeCheck->DSCP->IpType->MplsForwardingLabelId->SrcVxlanGport},
         selcodes[1]=
{ {SrcIp6->DstIp6->RangeCheck->L4SrcPort->TcpControl->IcmpTypeCode->_InPorts_2},
         selcodes[2]=
{ {SrcIp6->DstIp6->L4DstPort->IpProtocol->Ttl->IpType->_InPorts_1},

         slice_pri= 29    {slice_number=3, Entry count=768(0x300), Entry free=764(0x2fc)},
         slice_sec = {slice_number=4}
         slice_ter = {slice_number=5}
         group_status={prio_min=2146369427, prio_max=2146434970, entries_total=2304, entries_free=2300,
                       counters_total=83968, counters_free=82428, meters_total=6144, meters_free=5376}
BCM.0>
BCM.0>