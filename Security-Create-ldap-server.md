

Download ldap package:

```
9.37.204.11:/root/raghav/IBMPrivateCloud/icp-openldap-devel/icp-openldap-devel-0.1.6.tgz
root/c1oud1234
```

Install with `helm install`

```
helm install icp-openldap-devel-0.1.6.tgz --namespace kube-system --name ldap --tls
```

After installed, you can see ldap pod

```
[root@gzf42ocp-inf cluster]# kubectl get pods|grep ldap
ldap-admin-7d8b755cc4-bbxnv                               1/1     Running       0          18h
ldap-d6956b9b8-zbj67                                      1/1     Running       0          18h
```

Access ldap pod `ldap-d6956b9b8-zbj67 ` and run the below command and input ldap info with end of `ctrl+c`
```
root@ldap-d6956b9b8-zbj67:/# ldapdelete -x -H ldap://10.254.1.55:389  -D cn=admin,dc=ibm,dc=com -w Passw0rd
cn=icpusers,ou=Groups,dc=ibm,dc=com
uid=viewer1,ou=People,dc=ibm,dc=com
uid=operator1,ou=People,dc=ibm,dc=com
uid=editor1,ou=People,dc=ibm,dc=com
uid=admin10,ou=People,dc=ibm,dc=com
uid=admin1,ou=People,dc=ibm,dc=com
uid=user4,ou=People,dc=ibm,dc=com
uid=user3,ou=People,dc=ibm,dc=com
uid=user2,ou=People,dc=ibm,dc=com
uid=user1,ou=People,dc=ibm,dc=com
ou=People,dc=ibm,dc=com
ou=Groups,dc=ibm,dc=com
^C
```
and then input the below content

```
root@ldap-d6956b9b8-zbj67:/# ldapadd -x -H ldap://10.254.1.55:389  -D cn=admin,dc=ibm,dc=com -w Passw0rd
dn: ou=people,dc=ibm,dc=com
objectClass: organizationalUnit
description: All people in organization
ou: people

dn: ou=groups,dc=ibm,dc=com
objectClass: organizationalUnit
objectClass: top
ou: groups

dn: uid=testuser,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: TestUser
givenName: TestUser
sn: SN
uid: testuser
userPassword: testuser
mail: testuser@ibm.com

dn: cn=testgroup,ou=groups,dc=ibm,dc=com
objectClass: groupOfUniqueNames
objectClass: top
cn: testgroup
uniquemember: uid=testuser,ou=people,dc=ibm,dc=com

dn: uid=pavan,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Pavan Nagaraja
givenName: Pavan
sn: Nagaraja
uid: pavan
userPassword: pavan
mail: pavan@ibm.com
departmentNumber: default

dn: uid=priya,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizatiadding new entry "ou=people,dc=ibm,dc=com"
onalPerson
objectClass: person
objectClass: top
cn: Priya Kannan
givenName: Priya
sn: Kannan
uid: priya
userPassword: priya
mail: priya@ibm.com
departmentNumber: default

dn: uid=rashmi,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Rashmi Khanna
givenName: Rashmi
sn: Khanna
uid: rashmi
userPassword: rashmi
mail: rashmi@ibm.com
departmentNumber: default

dn: uid=ravi,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Ravi Ranjan
givenName: Ravi
sn: Ranjan
uid: ravi
userPassword: ravi
mail: ravi@ibm.com
departmentNumber: default

dn: uid=raghav,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Raghavendra Thummala
givenName: Raghavendra
sn: Thummala
uid: raghav
userPassword: raghav
mail: raghav@ibm.com
departmentNumber: default

dn: uid=tanuja,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass:
adding new entry "ou=groups,dc=ibm,dc=com"

adding new entry "uid=testuser,ou=people,dc=ibm,dc=com"
 top
cn: Tanuja Nemivant
givenName: Tanuja
sn: Nemivant
uid: tanuja
userPassword: tanuja
mail: tanuja@ibm.com
departmentNumber: default

dn: uid=magesh,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Magesh Kumar
givenName: Magesh
sn: Kumar
uid: magesh
userPassword: magesh
mail: magesh@ibm.com
departmentNumber: default

dn: uid=anmol,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Anmol Agarwal
givenName: Anmol
sn: Agarwal
uid: anmol
userPassword: anmol
mail: anmol@ibm.com
departmentNumber: default

dn: uid=srinivas,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Srinivas Pothuraju
givenName: Srinivas
sn: Pothuraju
uid: srinivas
userPassword: srinivas
mail: srinivas@ibm.com
departmentNumber: default

dn: uid=gowtham,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Gowtham Narasimhaiah
givenName: Gowtham
sn: Narasimhaiah
uid: gowtham
userPassword: gowtham
mail: gowtham@ibm.com
departmentNumber: default

dn: uid=shajeer,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Shajeer Mohammed
givenName: Shajeer
sn: Mohammed
uid: shajeer
userPassword: shajeer
mail: shajeer@ibm.com
departmentNumber: default

dn: uid=sreekanth,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Sreekanth Iyer
givenName: Sreekanth
sn: Iyer
uid: sreekanth
userPassword: sreekanth
mail: sreekanth@ibm.com
departmentNumber: default

dn: ou=isl,ou=groups,dc=ibm,dc=com
objectClass: organizationalUnit
objectClass: top
description: ibm software labs
ou: isl

dn: ou=cloud,ou=isl,ou=groups,dc=ibm,dc=com
objectClass: organizationalUnit
objectClass: top
description: cloud computing
ou: cloud

dn: cn=pla
adding new entry "cn=testgroup,ou=groups,dc=ibm,dc=com"

adding new entry "uid=pavan,ou=people,dc=ibm,dc=com"

adding new entry "uid=priya,ou=people,dc=ibm,dc=com"
tform,ou=cloud,ou=isl,ou=groups,dc=ibm,dc=com
objectClass: groupOfUniqueNames
objectClass: top
description: IBM Cloud private
cn: platform
uniquemember: uid=gowtham,ou=people,dc=ibm,dc=com
uniquemember: uid=shajeer,ou=people,dc=ibm,dc=com

dn: cn=security,cn=platform,ou=cloud,ou=isl,ou=groups,dc=ibm,dc=com
objectClass: groupOfUniqueNames
objectClass: top
cn: security
uniquemember: uid=priya,ou=people,dc=ibm,dc=com
uniquemember: uid=pavan,ou=people,dc=ibm,dc=com
uniquemember: uid=rashmi,ou=people,dc=ibm,dc=com
uniquemember: uid=ravi,ou=people,dc=ibm,dc=com
uniquemember: uid=raghav,ou=people,dc=ibm,dc=com
uniquemember: uid=tanuja,ou=people,dc=ibm,dc=com
uniquemember: uid=gowtham,ou=people,dc=ibm,dc=com
uniquemember: uid=shajeer,ou=people,dc=ibm,dc=com

dn: cn=installer,cn=platform,ou=cloud,ou=isl,ou=groups,dc=ibm,dc=com
objectClass: groupOfUniqueNames
objectClass: top
cn: installer
uniquemember: uid=magesh,ou=people,dc=ibm,dc=com
uniquemember: uid=anmol,ou=people,dc=ibm,dc=com
uniquemember: uid=srinivas,ou=peop
adding new entry "uid=rashmi,ou=people,dc=ibm,dc=com"
le,dc=ibm,dc=com

dn: cn=cloudSecurity,ou=cloud,ou=isl,ou=groups,dc=ibm,dc=com
objectClass: groupOfUniqueNames
objectClass: top
cn: cloudSecurity
uniquemember: uid=sreekanth,ou=people,dc=ibm,dc=com

dn: cn=emptygroup,ou=cloud,ou=isl,ou=groups,dc=ibm,dc=com
objectClass: groupOfUniqueNames
objectClass: top
cn: emptygroup
uniquemember:

dn: cn=testGroup2,ou=gr
adding new entry "uid=ravi,ou=people,dc=ibm,dc=com"
oups,dc=ibm,dc=com
cn: testGroup2
gidnumber: 500
objectclass: posixGroup
objectclass: top

dn: uid=nogroupuser,ou=people,dc=ibm,dc=com
objectClass: inetOrgPerson
objectClass: organizationalPerson
objectClass: person
objectClass: top
cn: Nogroupuser
give
adding new entry "uid=raghav,ou=people,dc=ibm,dc=com"
nName: Nogroupuser
sn: SN
uid: nogroupuser
userPassword: nogroupuser
mail: nogroupuser@ibm.com


adding new entry "uid=tanuja,ou=people,dc=ibm,dc=com"

adding new entry "uid=magesh,ou=people,dc=ibm,dc=com"

adding new entry "uid=anmol,ou=people,dc=ibm,dc=com"

adding new entry "uid=srinivas,ou=people,dc=ibm,dc=com"

adding new entry "uid=gowtham,ou=people,dc=ibm,dc=com"

adding new entry "uid=shajeer,ou=people,dc=ibm,dc=com"

adding new entry "uid=sreekanth,ou=people,dc=ibm,dc=com"

adding new entry "ou=isl,ou=groups,dc=ibm,dc=com"

adding new entry "ou=cloud,ou=isl,ou=groups,dc=ibm,dc=com"

adding new entry "cn=platform,ou=cloud,ou=isl,ou=groups,dc=ibm,dc=com"

adding new entry "cn=security,cn=platform,ou=cloud,ou=isl,ou=groups,dc=ibm,dc=com"

adding new entry "cn=installer,cn=platform,ou=cloud,ou=isl,ou=groups,dc=ibm,dc=com"

adding new entry "cn=cloudSecurity,ou=cloud,ou=isl,ou=groups,dc=ibm,dc=com"

adding new entry "cn=emptygroup,ou=cloud,ou=isl,ou=groups,dc=ibm,dc=com"

adding new entry "cn=testGroup2,ou=groups,dc=ibm,dc=com"

adding new entry "uid=nogroupuser,ou=people,dc=ibm,dc=com"


^C
```
About the `ldapadd` content , you can find this link `https://raw.github.ibm.com/IBMPrivateCloud/security-test-automation/master/docs/openldap/isl_users.ldif?token=AADyK5JjmZYfKdQg_DhBPtC76GAor8zeks5d5lRnwA%3D%3D`

After finish all above, exit from pod and add ldap with the below ldap info:

```
"LDAP_ID": "openLDAP",
"LDAP_REALM": "openLDAPRealm",
"LDAP_HOST": "10.131.0.12",
"LDAP_PORT": "389",
"URL: ldap://10.131.0.12:389
"LDAP_PROTOCOL":"ldap",
"LDAP_IGNORECASE": "false",
"LDAP_BASEDN": "dc=ibm,dc=com",
"LDAP_BINDDN": "cn=admin,dc=ibm,dc=com",
"LDAP_BINDPASSWORD": "Passw0rd",
"LDAP_TYPE": "Custom",
"LDAP_USERFILTER": "objectclass=person",
"LDAP_GROUPFILTER": "objectclass=groupOfUniqueNames",
"LDAP_USERIDMAP": "*:uid",
"LDAP_GROUPIDMAP": "*:cn",
"LDAP_GROUPMEMBERIDMAP": "groupOfUniqueNames:uniquemember"
}
```
