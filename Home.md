## Set Up

docker run -p 389:389 -p 636:636 --name="LDAP" --env LDAP_ORGANISATION="Dark Wolf Solutions" --env LDAP_DOMAIN="monster-slayer.com" --env LDAP_ADMIN_PASSWORD="admin" --detach osixia/openldap:1.3.0

## Check LDAP is set up

docker exec LDAP ldapsearch -x -H ldap://localhost -b dc=monster-slayer,dc=com -D "cn=admin,dc=monster-slayer,dc=com" -w admin

## Log in to container

docker exec -it LDAP bash

## Initial Setup of container

Run 'setupUsers' in the home directory


## Adding user through the command line (must create LDIF first)

ldapadd -f eric.ldif -x -D cn=admin,dc=monster-slayer,dc=com -w admin

## Example LDIF

dn: cn=Eric,dc=monster-slayer,dc=com

cn: Eric

objectclass: organizationalRole

## Installing text editors on container

apt-get update

apt-get install vim

## Helpful Resources

https://www.zytrax.com/books/ldap/
https://www.thegeekstuff.com/2015/02/openldap-add-users-groups/
https://directory.apache.org/apacheds/basic-ug/2.1.1-adding-entries.html
https://likegeeks.com/linux-ldap-server/
https://docs.openshift.com/container-platform/4.1/authentication/identity_providers/configuring-ldap-identity-provider.html
https://www.openldap.org/lists/openldap-software/200511/msg00400.html
https://github.com/osixia/docker-openldap#seed-ldap-database-with-ldif
