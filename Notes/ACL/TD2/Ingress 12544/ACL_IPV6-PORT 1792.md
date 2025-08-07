`root@localhost#    show hardware unit 0 resource | tab`
`resource`
                                                               `OBJECTS                                                                      ESTIMATED`
                   `RAW   RAW                        OBJECTS    ALLOCATED   OBJECTS  HIGH                                         ESTIMATED  FREE`
`NAME               USED  FREE    NAME               ALLOCATED  PERCENTAGE  FAILED   WATERMARK  HIGH WATERMARK TIME               FREE       PERCENTAGE`
--------------------------------------------------------------------------------------------------------------------------------------------------------
`Flex Egress Stat   0     16384   VNI_EGRESS_STAT    0          0           0        -          -                                 8192       100`
                                 `VTEP_EGRESS_STAT   0          0           0        -          -                                 8192       100`
`Flex Ingress Stat  0     32768   VNI_INGRESS_STAT   0          0           0        -          -                                 10922      100`
                                 `VTEP_INGRESS_STAT  0          0           0        -          -                                 10922      100`
`L2 Entry           0     32768   L2_ENTRY           0          0           0        -          -                                 32768      100`
`L3 ALPM            0     131072  v6route            0          0           0        -          -                                 32768      100`
                                 `v4route            0          0           0        -          -                                 131072     100`
`L3 ECMP            0     768     L3 ECMP            0          0           0        -          -                                 768        100`
`L3 Egress          0     49152   L3 Egress          0          0           0        -          -                                 49152      100`
`L3 Host            0     16384   v6route            0          0           0        -          -                                 8192       100`
                                 `v4route            0          0           0        -          -                                 16384      100`
`TCAM-EGRESS        -     -       ACL_IPV4-PORT      0          0           0        -          -                                 0          0`
                                 `ACL_IPV4-SVI       0          0           0        -          -                                 0          0`
                                 `ACL_IPV6-PORT      0          0           0        -          -                                 0          0`
                                 `ACL_IPV6-SVI       0          0           0        -          -                                 0          0`
                                 `ACL_L2-PORT        0          0           0        -          -                                 0          0`
                                 `ACL_L2-SVI         0          0           0        -          -                                 0          0`
`TCAM-INGRESS       -     -       ACL_IPV4-PORT      0          0           0        2          2025-08-06T17:20:08.803926-00:00  0          0`
                                 `ACL_IPV4-SVI       0          0           0`
    `-          -                                 0          0`
                                 `ACL_IPV6-PORT      4          1           0        4          2025-08-06T17:21:46.65131-00:00   1788       99`
                                 `ACL_IPV6-SVI       0          0           0        -          -                                 0          0`
                                 `ACL_L2-PORT        0          0           0        -          -                                 0          0`
                                 `ACL_L2-SVI         0          0           0        -          -                                 0          0`
                                 `CUSTOM_COPP        0          0           0        -          -                                 0          0`

`root@localhost#`

BCM.0> fp show brief
fp show brief
FP:	unit 0:
PIPELINE STAGE INGRESS
FP:	      :tcam_sz=4096(0x1000), tcam_slices=12, tcam_ext_numb=0,
PIPELINE STAGE EGRESS
FP:	      :tcam_sz=1024(0x400), tcam_slices=4, tcam_ext_numb=0,
PIPELINE STAGE LOOKUP
FP:	      :tcam_sz=1024(0x400), tcam_slices=4, tcam_ext_numb=0,
GID          1: gid=0x1, mode=Double, stage=Ingress lookup=Enabled, ActionResId={-1}, pbmp={0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001ffffffffffffffffff}
         qset={SrcMac, DstMac, SrcIp, DstIp, InPort, OuterVlanId, RangeCheck, L4SrcPort, L4DstPort, EtherType, IpProtocol, DSCP, Ttl, DstPort, TcpControl, PacketRes, DstClassL3, IpType, Stage, StageIngress, IpFrag, IcmpTypeCode, _RangeCheckBits24_31},
         selcodes[0]=
{
         FPF1=14
         FPF2=0
         FPF3=7
         InterfaceClassSelect=3
         TtlClassSelect=0
         TosClassSelect=0
         Intraslice=Primary slice.
 {InPort->Stage->RangeCheck->StageIngress->_RangeCheckBits24_31->IpType->SrcIp->DstIp->SrcMac->L4DstPort->L4SrcPort->IcmpTypeCode->Ttl->DSCP->IpProtocol},
         selcodes[1]=
{
         FPF1=2
         FPF2=5
         FPF3=3
         DestinationClassSelect=1
         DestinationEntitySelect=5
         TcpClassSelect=0
         Intraslice=Primary slice.
 {DstMac->PacketRes->TcpControl->DstClassL3->IpFrag->EtherType->DstPort->OuterVlanId},

         slice_pri= 4    {slice_number=4, Entry count=256(0x100), Entry free=256(0x100)},
         slice_sec = {slice_number=5}
         group_status={prio_min=-2147483647, prio_max=2147483647, entries_total=1536, entries_free=1536,
                       counters_total=1792, counters_free=1792, meters_total=4096, meters_free=4096}
GID          2: gid=0x2, mode=Double, stage=Ingress lookup=Enabled, ActionResId={-1}, pbmp={0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001ffffffffffffffffff}
         qset={SrcIp6, DstIp6, InPorts, RangeCheck, L4SrcPort, L4DstPort, IpProtocol, DSCP, Ttl, TcpControl, IpType, Stage, StageIngress, IcmpTypeCode, MplsForwardingLabelId, SrcVxlanGport, _SvpValid, _RangeCheckBits24_31},
         selcodes[0]=
{
         FPF1=13
         FPF2=2
         FPF3=7
         InterfaceClassSelect=3
         AuxTag1Select=4
         Intraslice=Primary slice.
 {SrcIp6->InPorts->RangeCheck->_RangeCheckBits24_31->IpType->Stage->StageIngress->_SvpValid->MplsForwardingLabelId},
         selcodes[1]=
{
         FPF1=8
         FPF2=3
         FPF3=0
         IngressEntitySelect=11
         TtlClassSelect=0
         TosClassSelect=0
         TcpClassSelect=0
         Intraslice=Primary slice.
 {DstIp6->L4DstPort->IcmpTypeCode->L4SrcPort->DSCP->Ttl->TcpControl->IpProtocol->SrcVxlanGport},

         slice_pri= 14    {slice_number=0, Entry count=512(0x200), Entry free=508(0x1fc)},
         slice_sec = {slice_number=1}
         group_status={prio_min=2146369427, prio_max=2146434970, entries_total=1792, entries_free=1788,
                       counters_total=2304, counters_free=2300, meters_total=4096, meters_free=4096}
BCM.0>
BCM.0>

