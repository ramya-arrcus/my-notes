root@localhost#    show hardware unit 0 resource | tab
resource
                                                               OBJECTS                                                                      ESTIMATED
                   RAW   RAW                        OBJECTS    ALLOCATED   OBJECTS  HIGH                                         ESTIMATED  FREE
NAME               USED  FREE    NAME               ALLOCATED  PERCENTAGE  FAILED   WATERMARK  HIGH WATERMARK TIME               FREE       PERCENTAGE
--------------------------------------------------------------------------------------------------------------------------------------------------------
Flex Egress Stat   0     16384   VNI_EGRESS_STAT    0          0           0        -          -                                 8192       100
                                 VTEP_EGRESS_STAT   0          0           0        -          -                                 8192       100
Flex Ingress Stat  0     38912   VNI_INGRESS_STAT   0          0           0        -          -                                 12970      100
                                 VTEP_INGRESS_STAT  0          0           0        -          -                                 12970      100
L2 Entry           0     32768   L2_ENTRY           0          0           0        -          -                                 32768      100
L3 ALPM            0     350000  v6route            0          0           0        -          -                                 87500      100
                                 v4route            0          0           0        -          -                                 350000     100
L3 ECMP            0     512     L3 ECMP            0          0           0        -          -                                 512        100
L3 Egress          0     32768   L3 Egress          0          0           0        -          -                                 32768      100
L3 Host            0     16384   v6route            0          0           0        -          -                                 8192       100
                                 v4route            0          0           0        -          -                                 16384      100
TCAM-EGRESS        -     -       ACL_IPV4-PORT      0          0           0        -          -                                 0          0
                                 ACL_IPV4-SVI       0          0           0        -          -                                 0          0
                                 ACL_IPV6-PORT      0          0           0        -          -                                 0          0
                                 ACL_IPV6-SVI       0          0           0        -          -                                 0          0
                                 ACL_L2-PORT        0          0           0        -          -                                 0          0
                                 ACL_L2-SVI         0          0           0        -          -                                 0          0
TCAM-INGRESS       -     -       ACL_IPV4-PORT      0          0           0        2          2025-08-03T18:27:05.647015-00:00  0          0
                                 ACL_IPV4-SVI       0          0           0        2          2025-08-03T17:23:12.024428-00:00  0          0
                                 ACL_IPV6-PORT      0          0           0        -          -                                 0          0
                                 ACL_IPV6-SVI       0          0           0        -          -                                 0          0
                                 ACL_L2-PORT        0          0           0        -          -                                 0          0
                                 ACL_L2-SVI         0          0           0        -          -                                 0          0
                                 CUSTOM_COPP        0          0           0        -          -                                 0          0

root@localhost#


[2025/08/03 18:28:11.769862]**ERR**[BCM PLUGIN] app : FP group creation failed
, sdk : No resources for operation
[2025/08/03 18:28:11.769958]**ERR**[BCM PLUGIN] app : FP group create failure, sdk : (null), acl_id 6, tgt_id 1001
[2025/08/03 18:28:11.769998]**ERR**[BCM PLUGIN] bcm_find_update_filter_grp()  failed to create group 0 for direction 1, target_type 1, acl_type 2, group type:1 fp_group_subtype:2
[2025/08/03 18:28:11.770105]**ERR**[BCM PLUGIN] app : Error field entry create
, sdk : Entry not found
[2025/08/03 18:28:11.770143]**ERR**[BCM PLUGIN] app : failed to create ipv6 fp entry
, sdk : (null)
[2025/08/03 18:28:11.770204]**ERR**[BCM PLUGIN] app : Error field entry create
, sdk : Entry not found
[2025/08/03 18:28:11.770237]**ERR**[BCM PLUGIN] app : failed to create ipv6 fp entry
, sdk : (null)
[2025/08/03 18:28:11.770290]**ERR**[BCM PLUGIN] app : Error field entry create
, sdk : Entry not found
[2025/08/03 18:28:11.770321]**ERR**[BCM PLUGIN] app : failed to create ipv6 fp entry
, sdk : (null)
[2025/08/03 18:28:11.770373]**ERR**[BCM PLUGIN] app : Error field entry create
, sdk : Entry not found
[2025/08/03 18:28:11.770405]**ERR**[BCM PLUGIN] app : failed to create ipv6 fp entry

BCM Logs

BCM.0> 0:_field_th_group_add_slice_align: Slice align failed for group:4
0:_field_th_group_add_slice_align: Slice align failed for group:4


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
GID          1: gid=0x1, mode=Triple, stage=Ingress lookup=Enabled, ActionResId={-1}, pbmp={0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000f0000f0000f0000f0000f0000f0000f0001f}
         qset={SrcMac, DstMac, SrcIp, DstIp, InPort, OuterVlanId, RangeCheck, L4SrcPort, L4DstPort, EtherType, IpProtocol, DSCP, Ttl, DstPort, TcpControl, PacketRes, DstClassL3, IpType, Stage, StageIngress, IpFrag, IcmpTypeCode},
         selcodes[0]=
{ {SrcMac->DstIp->RangeCheck->L4SrcPort->IpProtocol->DSCP->DstPort->PacketRes->DstClassL3->IcmpTypeCode},
         selcodes[1]=
{ {SrcMac->DstMac->InPort->OuterVlanId->RangeCheck->L4DstPort->Ttl},
         selcodes[2]=
{ {DstMac->SrcIp->RangeCheck->EtherType->TcpControl->IpType->IpFrag},

         slice_pri= 14    {slice_number=0, Entry count=256(0x100), Entry free=255(0xff)},
         slice_sec = {slice_number=1}
         slice_ter = {slice_number=2}
         group_status={prio_min=2147483646, prio_max=2147483646, entries_total=256, entries_free=255,
                       counters_total=38912, counters_free=38912, meters_total=512, meters_free=512}
GID          3: gid=0x3, mode=Double, stage=Ingress lookup=Enabled, ActionResId={-1}, pbmp={0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000f0000f0000f0000f0000f0000f0000f0001f}
         qset={SrcIp, DstIp, InPorts, RangeCheck, L4SrcPort, L4DstPort, IpProtocol, DSCP, Ttl, TcpControl, IpType, Stage, StageIngress, IcmpTypeCode, MplsForwardingLabelId},
         selcodes[0]=
{ {SrcIp->InPorts->RangeCheck->L4DstPort->DSCP->TcpControl->IpType->MplsForwardingLabelId},
         selcodes[1]=
{ {DstIp->RangeCheck->L4SrcPort->IpProtocol->Ttl->IcmpTypeCode},

         slice_pri= 23    {slice_number=6, Entry count=512(0x200), Entry free=512(0x200)},
         slice_sec = {slice_number=7}
         group_status={prio_min=-2147483647, prio_max=2147483647, entries_total=512, entries_free=512,
                       counters_total=38912, counters_free=38912, meters_total=512, meters_free=512}
GID          2: gid=0x2, mode=Double, stage=Ingress lookup=Enabled, ActionResId={-1}, pbmp={0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000f0000f0000f0000f0000f0000f0000f0001f}
         qset={SrcIp, DstIp, OuterVlanId, RangeCheck, L4SrcPort, L4DstPort, IpProtocol, DSCP, Ttl, TcpControl, IpType, Stage, StageIngress, IcmpTypeCode},
         selcodes[0]=
{ {SrcIp->OuterVlanId->RangeCheck->L4DstPort->TcpControl->IpType},
         selcodes[1]=
{ {DstIp->RangeCheck->L4SrcPort->IpProtocol->DSCP->Ttl->IcmpTypeCode},

         slice_pri= 29    {slice_number=3, Entry count=256(0x100), Entry free=256(0x100)},
         slice_sec = {slice_number=4}
         group_status={prio_min=-2147483647, prio_max=2147483647, entries_total=256, entries_free=256,
                       counters_total=38912, counters_free=38912, meters_total=512, meters_free=512}
BCM.0>
BCM.0>










