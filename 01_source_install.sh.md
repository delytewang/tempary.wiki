#!/bin/bash

# 以Oracle角色登录
su - oracle

# 创建安装包存放目录
mkdir /home/goldengate

# 创建目录
if [ ! -d /home/oracle  ];then
  mkdir /home/oracle
else
  echo dir exist
fi

if [ ! -d /home/oracle/flash_recovery_area  ];then
  mkdir /home/oracle/flash_recovery_area
else
  echo dir exist
fi

if [ ! -d /home/oracle/ogg_data  ];then
  mkdir /home/oracle/ogg_data
else
  echo dir exist
fi

if [ ! -d /home/oracle/product  ];then
  mkdir /home/oracle/product
else
  echo dir exist
fi

if [ ! -d /home/oracle/product/ogg_src  ];then
  mkdir /home/oracle/product/ogg_src
else
  echo dir exist
fi

# 进入安装包存储目录
cd /home/goldengate

yum install wget unzip -y
# 下载安装包
curl -O https://sias-tools.oss-cn-shanghai.aliyuncs.com/123014_fbo_ggs_Linux_x64_shiphome.zip

# 解压
unzip 123014_fbo_ggs_Linux_x64_shiphome.zip

# 进入安装包目录
cd /home/goldengate/fbo_ggs_Linux_x64_shiphome/Disk1

# 修改配置文件
vi ./response/oggcore.rsp

# 修改对应的值
# INSTALL_OPTION=ORA11g
# SOFTWARE_LOCATION=/home/oracle/product/ogg_src
# DATABASE_LOCATION=/opt/oracle/app/product/11.2.0/dbhome_1
# INVENTORY_LOCATION=/opt/oracle/apporaInventory 

# roo用户解决Swap(可能出现)
# dd if=/dev/zero of=/swapfile bs=1024 count=512k
# mkswap /swapfile
# swapon /swapfile
# 然后修改 /etc/fstab，加上：
# /swapfile swap swap defaults 0 0

./runInstaller -silent -responseFile /home/goldengate/fbo_ggs_Linux_x64_shiphome/Disk1/response/oggcore.rsp

# 新增环境变量
cat >> ~/.bash_profile << EOF
export OGG_HOME=/home/oracle/product/ogg_src
export PATH=$OGG_HOME:$PATH
export LD_LIBRARY_PATH=$OGG_HOME:$LD_LIBRARY_PATH
EOF

# 使环境变量生效
source ~/.bash_profile

# 进入sqlplus操作
sqlplus / as sysdba

# 删除表空间(重装需要)
# drop tablespace OGG including contents and datafiles;
# 创建OGG表空间
create tablespace OGG logging datafile '/home/oracle/ogg_data/OGG.DBF' size 20m autoextend on uniform size 2m;

# 创建OGG操作账号
create user ogg identified by pwd default tablespace OGG temporary tablespace TEMP quota unlimited on OGG;

# 给账号授权
grant unlimited tablespace to ogg;
grant connect, resource, dba to ogg;
grant create session, alter session to ogg;
grant alter system to ogg;
grant select any dictionary to ogg;
grant flashback any table to ogg;
grant select any table, insert any table, update any table, delete any table, drop any table to ogg;
grant create table, create sequence to ogg;
grant select on dba_clusters to ogg;
grant select on v_$database to ogg;
grant select on sys.logmnr_buildlog to ogg;
grant select any transaction to ogg;
grant lock any table to ogg;
grant execute on dbms_flashback to ogg;
grant execute on dbms_logmnr_d to ogg;
grant execute on dbms_capture_adm to ogg;
grant execute on dbms_streams to ogg;
grant execute on utl_file to ogg;
/
exec dbms_streams_auth.grant_admin_privilege('ogg');
commit;

# 开启数据库附加日志 本次所用数据库版本为Oracle 11.2.0.1.0就无需设置此参数了
# alter system set enable_goldengate_replication=true scope=both;

# 查看归档模式、附加日志和强制日志是否开启
select log_mode, supplemental_log_data_min, force_logging from v$database;

# 修改模式
# 立即关闭数据库，不允许新的连接和事物启动
shutdown immediate;
startup mount;
alter database archivelog;
alter system set db_recovery_file_dest_size=100G scope=spfile;
alter system set db_recovery_file_dest='/home/oracle/flash_recovery_area' scope=spfile;
show parameter db_recovery
alter database open;
alter database force logging;
alter database add supplemental log data;
alter system switch logfile;
/

# 查看回收站
show parameter recycle

# 关闭回收站
alter system set recyclebin=off scope=spfile; 

# 关闭数据库
shutdown immediate;

# 启动数据库
startup

exit

cd /home/oracle/product/ogg_src

# 登录数据库
sqlplus / as sysdba

@marker_setup
# 输入ogg
@ddl_setup
# 输入ogg
@role_setup
# 输入ogg

grant ggs_ggsuser_role to ogg;

@ddl_enable

exit

./ggsci

# 查看当前进程信息
info mgr

exit