
acl acl-set l2 ACL_L2
 acl-entry 1
  actions forwarding-action ACCEPT
 !
!
acl acl-set v4 ACL_IPV4
 acl-entry 1
  actions forwarding-action ACCEPT
 !
!
acl acl-set v6 ACL_IPV6
 acl-entry 1
  actions forwarding-action ACCEPT
commit
end

show hardware unit 0 resource | tab


**INGRESS**

conf
interface swp1
 type    ethernetCsmacd
 enabled true
 acl-service-policies ingress-acl-sets ACL_INTF
  acl-set ACL_IPV4
   set-name v4
   commit
   end
show hardware unit 0 resource | tab

conf
int swp1
no acl-service-policies
commit


interface swp1
 type    ethernetCsmacd
 enabled true
 acl-service-policies ingress-acl-sets ACL_INTF
  acl-set ACL_IPV6
   set-name v6
   commit
   end
   show hardware unit 0 resource | tab
   

conf
int swp1
no acl-service-policies
commit



interface swp1
 type    ethernetCsmacd
 enabled true
acl-service-policies ingress-acl-sets ACL_INTF 
acl-set ACL_L2 
set-name l2
commit
   end
show hardware unit 0 resource | tab


conf
int swp1
no acl-service-policies
commit
end

show hardware unit 0 resource | tab


**SVI**

conf

vlan 1
commit

conf
interface vlan1
 type    l3ipvlan
 enabled true
 acl-service-policies ingress-acl-sets ACL_INTF
  acl-set ACL_IPV4
   set-name v4
   commit
   end
show hardware unit 0 resource | tab

conf
int vlan1
no acl-service-policies
commit


interface vlan1
  type    l3ipvlan
 enabled true
 acl-service-policies ingress-acl-sets ACL_INTF
  acl-set ACL_IPV6
   set-name v6
   commit
   end
   show hardware unit 0 resource | tab
   
conf
int vlan1
no acl-service-policies
commit


interface vlan1
 type    l3ipvlan
 enabled true
 acl-service-policies ingress-acl-sets ACL_INTF
  acl-set ACL_L2
   set-name l2
commit
   end
show hardware unit 0 resource | tab

conf
int vlan1
no acl-service-policies
commit
end


**EGRESS**

conf
interface swp1
 type    ethernetCsmacd
 enabled true
 acl-service-policies egress-acl-sets ACL_INTF
  acl-set ACL_IPV4
   set-name v4
   commit
   end
show hardware unit 0 resource | tab

conf
int swp1
no acl-service-policies
commit


interface swp1
 type    ethernetCsmacd
 enabled true
 acl-service-policies egress-acl-sets ACL_INTF
  acl-set ACL_IPV6
   set-name v6
   commit
   end
   show hardware unit 0 resource | tab
   
conf
int swp1
no acl-service-policies
commit


interface swp1
 type    ethernetCsmacd
 enabled true
acl-service-policies egress-acl-sets ACL_INTF 
acl-set ACL_L2 
set-name l2
commit
   end
show hardware unit 0 resource | tab

conf
int swp1
no acl-service-policies
commit

**SVI**

conf
interface vlan1
 type    l3ipvlan
 enabled true
 acl-service-policies egress-acl-sets ACL_INTF
  acl-set ACL_IPV4
   set-name v4
   commit
   end
show hardware unit 0 resource | tab

conf
int vlan1
no acl-service-policies
commit

interface vlan1
  type    l3ipvlan
 enabled true
 acl-service-policies egress-acl-sets ACL_INTF
  acl-set ACL_IPV6
   set-name v6
   commit
   end
   show hardware unit 0 resource | tab
   
conf
int vlan1
no acl-service-policies
commit


interface vlan1
 type    l3ipvlan
 enabled true
 acl-service-policies egress-acl-sets ACL_INTF
  acl-set ACL_L2
   set-name l2
commit
   end
   show hardware unit 0 resource | tab

conf
int vlan1
no acl-service-policies
commit