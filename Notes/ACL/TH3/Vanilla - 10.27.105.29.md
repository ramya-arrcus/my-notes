root@td4-th3# show hardware unit 0 resource | tab
resource
                                                               OBJECTS                                                                     ESTIMATED
                   RAW   RAW                        OBJECTS    ALLOCATED   OBJECTS  HIGH                                        ESTIMATED  FREE
NAME               USED  FREE    NAME               ALLOCATED  PERCENTAGE  FAILED   WATERMARK  HIGH WATERMARK TIME              FREE       PERCENTAGE
-------------------------------------------------------------------------------------------------------------------------------------------------------
Flex Egress Stat   0     16384   VNI_EGRESS_STAT    0          0           0        -          -                                8192       100
                                 VTEP_EGRESS_STAT   0          0           0        -          -                                8192       100
Flex Ingress Stat  0     38912   VNI_INGRESS_STAT   0          0           0        -          -                                12970      100
                                 VTEP_INGRESS_STAT  0          0           0        -          -                                12970      100
L2 Entry           0     32768   L2_ENTRY           0          0           0        -          -                                32768      100
L3 ALPM            0     350000  v6route            0          0           0        -          -                                87500      100
                                 v4route            0          0           0        -          -                                350000     100
L3 ECMP            0     512     L3 ECMP            0          0           0        -          -                                512        100
L3 Egress          0     32768   L3 Egress          0          0           0        -          -                                32768      100
L3 Host            0     16384   v6route            0          0           0        -          -                                8192       100
                                 v4route            0          0           0        -          -                                16384      100
TCAM-EGRESS        -     -       ACL_IPV4-PORT      0          0           0        -          -                                0          0
                                 ACL_IPV4-SVI       0          0           0        -          -                                0          0
                                 ACL_IPV6-PORT      0          0           0        -          -                                0          0
                                 ACL_IPV6-SVI       0          0           0        -          -                                0          0
                                 ACL_L2-PORT        0          0           0        -          -                                0          0
                                 ACL_L2-SVI         0          0           0        -          -                                0          0
TCAM-INGRESS       -     -       ACL_IPV4-PORT      0          0           0        -          -                                0          0
                                 ACL_IPV4-SVI       0          0           0        -          -                                0          0
                                 ACL_IPV6-PORT      0          0           0        -          -                                0          0
                                 ACL_IPV6-SVI       0          0           0        -          -                                0          0
                                 ACL_L2-PORT        0          0           0        -          -                                0          0
                                 ACL_L2-SVI         0          0           0        -          -                                0          0
                                 CUSTOM_COPP        0          0           0        139        2000-01-01T00:03:29.85384-00:00  0          0

root@td4-th3# 

BCM.0> attach
attach
Attach: Unit 0 (BCM56980_B0): attached (current unit)
BCM.0>
BCM.0> fp show brief
fp show brief
FP:	unit 0:
 tcam_slices=0, tcam_ext_numb=0,
PIPELINE STAGE INGRESS
FP:	      :tcam_sz=3072(0xc00), tcam_slices=9, tcam_ext_numb=0,
PIPELINE STAGE EGRESS
FP:	      :tcam_sz=512(0x200), tcam_slices=4, tcam_ext_numb=0,
PIPELINE STAGE LOOKUP
FP:	      :tcam_sz=512(0x200), tcam_slices=4, tcam_ext_numb=0,
GID          1: gid=0x1, mode=Triple, stage=Ingress lookup=Enabled, ActionResId={-1}, pbmp={0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000ff000ff000ff000ff000ff000ff000ff001ff}
         qset={SrcMac, DstMac, SrcIp, DstIp, InPort, OuterVlanId, RangeCheck, L4SrcPort, L4DstPort, EtherType, IpProtocol, DSCP, Ttl, DstPort, TcpControl, PacketRes, DstClassL3, IpType, Stage, StageIngress, IpFrag, IcmpTypeCode},
         selcodes[0]=
{ {SrcMac->DstIp->RangeCheck->L4SrcPort->IpProtocol->DSCP->DstPort->PacketRes->DstClassL3->IcmpTypeCode},
         selcodes[1]=
{ {SrcMac->DstMac->InPort->OuterVlanId->RangeCheck->L4DstPort->Ttl},
         selcodes[2]=
{ {DstMac->SrcIp->RangeCheck->EtherType->TcpControl->IpType->IpFrag},

         slice_pri= 14    {slice_number=0, Entry count=256(0x100), Entry free=117(0x75)},
         slice_sec = {slice_number=1}
         slice_ter = {slice_number=2}
         group_status={prio_min=2146435073, prio_max=2147483646, entries_total=1024, entries_free=885,
                       counters_total=38912, counters_free=38759, meters_total=512, meters_free=412}
BCM.0>
BCM.0>