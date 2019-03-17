Welcome to the centos6.5_Oracle_XE_DB_instalation wiki!

1 instalace centos  uprava SWAP FILE min 3G ( zaskrtnout pri instalaci ) 
2 vytvoreni slozky /ORACLEXE  mkdir /ORACLEXE
3 winscp zkopirovani databaze instalace do slozky /home/user/XE/ pod uzivatelem root
4 unzip -q oracle-xe-11.2.0-1.0.x86_64.rpm.zip   - rozbali  instalaci 


=======prerequisities========

yum install glibc make binutils bc flex gcc libaio -y



=======Instalace RPM baliku ========
rpm -ivh oracle-xe-11.2.0-1.0.x86_64.rpm


/etc/init.d/oracle-xe configure    spisti ORACLE  config kde vse ponecham default krome SYSTEM hesla 






=========Zapnuti Interface onboot=========

zmena permanetnio zapnu ti interface

/etc/sysconfig/network-scripts/ifcfg-eth0 

pres VI parametr ONBOOT=yes 



=====LOCATE========================
yum install mlocate
updatedb





======IPTABLES======= 



iptables -I INPUT -i eth0 -p tcp --dport 1521 -j ACCEPT      OK!!!
iptables -L -nv

test pres telnet x.x.x.x PORT       ## overeni zda port 1521 je otevreny z CMD 


/etc/init.d/iptables restart     ## pokud se nedari rebootuji IPtables FW




====================pripraveni symbolic linku ===============

ln -s /u01/app/oracle/product/11.2.0/xe/config/scripts/sqlplus.sh /sqlplus1.sh



=====navazani spojeni pres SQL PLUS ======     



./sqlplus1.sh


SQL>
connect SYSTEM/B8.volence@XE



====================================================================

overeni spojeni napr datum 

select sysdate from dual;


===========================

vytvoreni usera 

create user petr identified by heslo_moje;

grant CREATE SESSION, ALTER SESSION, CREATE DATABASE LINK, -
  CREATE MATERIALIZED VIEW, CREATE PROCEDURE, CREATE PUBLIC SYNONYM, -
  CREATE ROLE, CREATE SEQUENCE, CREATE SYNONYM, CREATE TABLE, - 
  CREATE TRIGGER, CREATE TYPE, CREATE VIEW, UNLIMITED TABLESPACE -
  to petr;

Overeni uzivatele

select * from dba_users where USERNAME = 'PETR'

select * from dba_users


connect petr/heslo_moje@XE






