root@localhost# show hardware unit 0 resource | tab
resource
                                                               OBJECTS                                                                      ESTIMATED
                   RAW   RAW                        OBJECTS    ALLOCATED   OBJECTS  HIGH                                         ESTIMATED  FREE
NAME               USED  FREE    NAME               ALLOCATED  PERCENTAGE  FAILED   WATERMARK  HIGH WATERMARK TIME               FREE       PERCENTAGE
--------------------------------------------------------------------------------------------------------------------------------------------------------
Flex Egress Stat   0     16384   VNI_EGRESS_STAT    0          0           0        -          -                                 8192       100
                                 VTEP_EGRESS_STAT   0          0           0        -          -                                 8192       100
Flex Ingress Stat  0     32768   VNI_INGRESS_STAT   0          0           0        -          -                                 10922      100
                                 VTEP_INGRESS_STAT  0          0           0        -          -                                 10922      100
L2 Entry           0     32768   L2_ENTRY           0          0           0        -          -                                 32768      100
L3 ALPM            0     131072  v6route            0          0           0        -          -                                 32768      100
                                 v4route            0          0           0        -          -                                 131072     100
L3 ECMP            0     768     L3 ECMP            0          0           0        -          -                                 768        100
L3 Egress          0     49152   L3 Egress          0          0           0        -          -                                 49152      100
L3 Host            0     16384   v6route            0          0           0        -          -                                 8192       100
                                 v4route            0          0           0        -          -                                 16384      100
TCAM-EGRESS        -     -       ACL_IPV4-PORT      0          0           0        -          -                                 0          0
                                 ACL_IPV4-SVI       0          0           0        -          -                                 0          0
                                 ACL_IPV6-PORT      0          0           0        -          -                                 0          0
                                 ACL_IPV6-SVI       0          0           0        -          -                                 0          0
                                 ACL_L2-PORT        0          0           0        -          -                                 0          0
                                 ACL_L2-SVI         0          0           0        -          -                                 0          0
TCAM-INGRESS       -     -       ACL_IPV4-PORT      0          0           0        2          2025-08-06T17:20:08.803926-00:00  0          0
                                 ACL_IPV4-SVI       0          0           0        2          2025-08-06T17:23:34.721391-00:00  0          0
                                 ACL_IPV6-PORT      0          0           0        4          2025-08-06T17:21:46.65131-00:00   0          0
                                 ACL_IPV6-SVI       0          0           0        4          2025-08-06T17:24:24.576991-00:00  0          0
                                 ACL_L2-PORT        0          0           0        -          -                                 0          0
                                 ACL_L2-SVI         2          1           0        2          2025-08-06T17:25:14.16013-00:00   3582       99
                                 CUSTOM_COPP        0          0           0        -          -                                 0          0

root@localhost#