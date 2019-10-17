```bash
[root@172-18-128-25 yzadmin]$ cat  /etc/ansible/auto_disk22.sh 
#!/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

partition='/data'  # 定义最终挂载的名称
vgname='vgdata'    # 定义逻辑卷组的名称
lvname='lvdata'    # 定义逻辑卷的名称
code='sda'   # 根据块设备名称的实际情况修改
ftype='xfs' # 分区类型

function CreateLVM(){
        if [ ! -e /dev/${vgname}/${lvname} ];then
                pvcreate /dev/${code}
                pvs
                vgcreate -s 32M ${vgname} /dev/${code}
                vgs
                lvcreate -l 100%VG -n ${lvname} ${vgname}
                lvs
                mkfs.${ftype} /dev/${vgname}/${lvname}
        else
                echo "Error! /dev/${vgname}/${lvname} exists!"
                exit 2
        fi


        lsblk

        if [ ! -e ${partition} ];then
                mkdir ${partition}
        fi

        sed -c -i "/\/dev\/${vgname}\/${lvname}/d" /etc/fstab

        echo "/dev/${vgname}/${lvname}     ${partition}        ${ftype}     defaults 0 0"  >>  /etc/fstab

        mount -a

        df -h
}

echo -e "device:\t\t/dev/${code}\nfile type:\t${ftype}\npartition:\t${partition}\n"

if read -t 60 -p "Are you sure (Yes|No)?:" choice
then
    case ${choice} in
                Y|y|YES|yes)
                CreateLVM
                ;;
                *)
                echo "Exiting ..."
                exit 1
                ;;
        esac
else
    echo "Error, timeout!"
        exit 3
fi
```
