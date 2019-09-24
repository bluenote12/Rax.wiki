#!/bin/sh
#============================================================================
# File:         chkinst.sh
# Type:         Korn-shell script
# Date:         May-29-2015
# Author:       Rakesh Shukla
#
# Description:
# Sending email and SMS regarding the status of the database when instance is
# down.
#
# Modifications:
# Who           What                                            When
#
#============================================================================

#----------------------------------------------------------------------------
# Set important shell variable values...
#----------------------------------------------------------------------------
export emailList="olufolajimi.okunlola@agcocorp.com,Daniel.Maar@agcocorp.com,Khurshid.Pervez@agcocorp.com"
cnt=`ps -ef | grep pmon |grep -v grep | grep $1 | wc -l`
if [ $cnt -eq 0 ]; then
   echo "The instance $1 is not running!!. Connect to OEM link http://stoaoccav01p.eame.agcocorp.com:7788/em to resolve the issue on $1 instance." | mailx -s "Emergency!!! On Server `hostname -a`, Database Instance $1 Status - DOWN!!!!" "${emailList}"
   echo "On server `hostname -a`, database instance $1 status is DOWN!!!" | mailx -s "!Emergency!" 0014042424354@sms.agcocorp.com
   echo "On server `hostname -a`, database instance $1 status is DOWN!!!" | mailx -s "!Emergency!" 0036709303930@sms.agcocorp.com
   echo "On server `hostname -a`, database instance $1 status is DOWN!!!" | mailx -s "!Emergency!" 00447880052081@sms.agcocorp.com
fi

