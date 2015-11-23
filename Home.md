Welcome to the poorMansFIM wiki!

Following, is an explanation of the How and WhereBy of using these fixlets/reports. This was originally created
as a customer-project, and is generalized, here.

# Simple-FIM Proof of Concept Testing Plan
FIRM

Dec/Jan 2013-2014 v.6
## Table of Contents
1. 1.	INTRODUCTION	3
1. 2.	TO DO	3
1. 3.	APPENDIX A: FIM REPORTS- EXPLANATION AND EXAMPLES:	4
1. 4.	APPENDIX B: LIST OF MONITORED FILES/(REGISTRY KEYS FOR WINDOWS):	7
1. 5.	APPENDIX C: FIM FIXLETS/ANALYSES:	15

 
### 1.	Introduction

The scope of this project will be to implement the FIM solution in a laboratory environment, using the BF  Evaluation Software and execute the activities as defined below.  

This will be done on Red Hat, Solaris, AIX, and Windows

The scope of this POC will include demonstrating the successful 

∑	File Integrity Monitoring proof-of-concept

...<Customer Specific Detail Goes Here>...
 
### 3.	Appendix A: FIM Reports- Explanation and examples:

So, the intent of this File Integrity Monitoring implementation is to monitor specific files and/or directories for changes, and to notify the administrator when this happens.  

Initially, a fixlet is run on a scheduled basis, which creates a timestamped list of specific monitored files/directories, and which saves the checksum of this list. If one of the monitored files changes, the original list is saved with a .bak extension, and an updated list is generated
In the FIM2 client folder.

When the system ‘notices’ a change in ‘checksum’, a  report is triggered, and is sent to the administrator who must investigate and resolve the condition. 

Note that additional directories could be added, by modifying the ‘create’ and ‘reset’ fixlets for each of the tested platforms.  For each added directory, a line of the form must be added, substituting the directory’s full pathname where in the place of of the red /sbin, below

**{(if (exists it) then (pathname of it & " folder: " & modification time of it as string) else (it as string & "folder: <N/E>")) of folder   "/sbin"  |  "/sbin folder: <N/E>"}**

For each separate file, one would add a line (substituting the desired filename for the red
/etc/passwd, below

**{(if (exists it) then (pathname of it & ": " & modification time of it as string) else (it as string & ": <N/E>")) of file   "/etc/passwd"  |  "/etc/passwd: <N/E>"}**

The report contains the names of each file and it’s timestamp (see the two screenshots, below, which show the ‘report-triggering’ section of the WebReports interface:
 
Then, after appropriate investigation of the file-change, the administrator executes a ‘reset’ fixlet, which  returns the system to it’s monitoring state. See Appendix C, below, for an example report, received when one of the targeted files was modified:


### 4.	Appendix B: List of monitored Files/(Registry Keys for Windows):

Red Hat:
* _/etc/security/user_
* _/etc/security/login.cfg_
* _/etc/inetd.conf_
* _/etc/rc.tcpip_
* _/etc/inittab_
* _/etc/inetd.conf_
* _/etc/ftpusers_
* _/etc/mail/sendmail.cf_
* _/etc/security_
* _/etc/passwd_
* _/etc/group_
* _/etc/motd_
* _/etc/ntp.conf_
* _/etc/hosts.equiv_
* _/etc/tunables/nextboot_
* _/etc/security/limits_
* _/etc/security/audit/config_
* _/etc/usr/lib/security/mkuser.default auditclasses_
* _/etc/syslog.conf_
* _/etc/ssh/sshd_config_
* _/etc/shosts.equiv_
* _/etc/snmp.conf_
* _/etc/ntp.conf_
* _/sbin_
* _/bin_
* _/lib_
* _/mnt_
* _/mnt/floppy_
* _/root_
* _/boot_
* _/etc_
* _/etc/mtab_
* _/etc/shadow_
* _/etc/rc.d_
* _/etc/pam.d      _
* _/etc/hosts_
* _/etc/hosts.allow_
* _/etc/hosts/deny_
* _/var/spool_
* _/var/spool/cron_
* _/var/spool/mqueue_
* _/var/spool/mail_

 
Solaris:
* _/etc/hosts.deny_
* _/etc/hosts.allow_
* _/etc/init.d_
* _/etc/default/login_
* _/etc/syslog.conf_
* _/etc/default/init_
* _/etc/hosts.equiv_
* _/etc/ssh/sshd_config_
* _/etc/pam.conf_
* _/etc/ftpd/ftpusers_
* _/etc/default/passwd_
* _/etc/passwd_
* _/etc/profile_
* _/etc/.login_
* _/etc/ftpd/ftpaccess_
* _/etc/motd_
* _/etc/issue_
* _/etc/ntp.conf_
* _/etc/default/telnetd_
* _/etc/group_
* _/etc/ldap.conf_
* _/var/ldap/ldap_client_file_
* _/etc/snmp.conf_
* _/sbin_
* _/bin_
* _/lib_
* _/mnt_
* _/mnt/floppy_
* _/root_
* _/boot_
* _/etc_
* _/etc/mtab_
* _/etc/shadow_
* _/etc/rc.d_
* _/etc/pam.d      _
* _/etc/hosts_
* _/etc/hosts.allow_
* _/etc/hosts/deny_
* _/var/spool_
* _/var/spool/cron_
* _/var/spool/mqueue_
* _/var/spool/mail_


 
AIX:
* _/etc/security/user_
* _/etc/security/login.cfg_
* _/etc/inetd.conf_
* _/etc/rc.tcpip_
* _/etc/inittab_
* _/etc/inetd.conf_
* _/etc/ftpusers_
* _/etc/mail/sendmail.cf_
* _/etc/security_
* _/etc/passwd_
* _/etc/group_
* _/etc/motd_
* _/etc/ntp.conf_
* _/etc/hosts.equiv_
* _/etc/tunables/nextboot_
* _/etc/security/limits_
* _/etc/security/audit/config_
* _/etc/usr/lib/security/mkuser.default auditclasses_
* _/etc/syslog.conf_
* _/etc/ssh/sshd_config_
* _/etc/shosts.equiv_
* _/etc/snmp.conf_
* _/etc/ntp.conf_
* _/sbin_
* _/bin_
* _/lib_
* _/mnt_
* _/mnt/floppy_
* _/root_
* _/boot_
* _/etc_
* _/etc/mtab_
* _/etc/shadow_
* _/etc/rc.d_
* _/etc/pam.d      _
* _/etc/hosts_
* _/etc/hosts.allow_
* _/etc/hosts/deny_
* _/var/spool_
* _/var/spool/cron_
* _/var/spool/mqueue_
* _/var/spool/mail_

 
Windows:
* _$(HKLM_WNTCV)\Winlogon|ScreenSaverGracePeriod_
* _$(HKLM_WNTCV)\Winlogon|cachedlogonscount_
* _$(HKLM_WNTCV)\Winlogon|defaultpassword value_
* _$(HKLM_WCV)\policies\system|legalnoticecaption_
* _$(HKLM_WCV)\policies\system|legalnoticetext_
* _$(HKLM_WCV)\Policies\system|DisableBkGndGroupPolicy_
* _$(HKLM_CCS)\Control\Lsa|FIPSAlgorithmPolicy_
* _$(HKLM_CCS)\Control\Lsa|RestrictAnonymous_
* _$(HKLM_CCS)\Control\Lsa|RestrictAnonymousSAM_
* _$(HKLM_CCS)\Control\Lsa|auditbaseobjects_
* _$(HKLM_CCS)\Control\Lsa|everyoneincludesanonymous_
* _$(HKLM_CCS)\Control\Lsa|nolmhash_
* _$(HKCU)\Control Panel\Desktop|ScreenSaveTimeOut_
* _$(HKLM_Services)\NetLogon\parameters|requirestrongkey_
* _$(HKLM_Services)\Netlogon\Parameters|DisablePasswordChange_
* _$(HKLM_Services)\Netlogon\Parameters|maximumpasswordage_
* _$(HKLM_Services)\Netlogon\Parameters|maxpasswordage_
* _$(HKLM_Services)\Netlogon\Parameters|refusepasswordchange_
* _$(HKLM_Services)\Netlogon\Parameters|requiresignorseal_
* _$(HKLM_Services)\Netlogon\Parameters|sealsecurechannel_
* _$(HKLM_Services)\Netlogon\Parameters|signsecurechannel_
* _$(HKLM_Services)\SNMP\Parameters\PermittedManagers_
* _$(HKLM_Services)\SNMP\Parameters\ValidCommunities_
* _$(HKLM_Services)\lanmanserver\parameters|enablesecuritysignature_
* _$(HKLM_Services)\lanmanworkstation\parameters|enableplaintextpassword_
* _$(HKLM_Services)\lanmanworkstation\parameters|requiresecuritysignature_
* _$(HKLM_Services)\lanmanserver\parameters|restrictnullsessaccess_
* _$(HKLM_Services)\lanmanworkstation\Parameters|enablesecuritysignature_
* _$(HKLM_Services)\LanmanWorkstation\Parameters|EnablePlainTestPassword_
* _$(HKLM)\Software\Policies\Microsoft\W32time\Parameters|NTPServer_
* _$(HKLM_CCS)\Control\Lsa|limitblankpassworduse_
* _$(HKLM_Services)\Eventlog\Security|WarningLevel_
* _$(HKLM)\SYSTEM\ControlSet001\Control\Terminal Server\WinStations\RDP-Tcp|MinEncryptionLevel_
* _$(HKLM)\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp|MinEncryptionLevel_
* _$(HKLM)\SECURITY\Policy\Secrets\SAC_
* _$(HKLM)\SECURITY\Policy\Secrets\SAI_
* _$(HKLM)\SECURITY\SAM\Domains\Account_
* _$(HKLM)\SECURITY\SAM\Domains\Account\Users_
* _$(HKLM_CCS)\Control\LSA_
* _$(HKLM_CCS)\Control\LSA|LsaPid_
* _HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Lsa|restrictanonymoussam_

 
### 5.	Appendix C: FIM Fixlets/Analyses:

1.	Properties corresponding to each operating system were created (like FIM-WINcksumNotMatch), the relevance for which was:

**line 1 of file "FIMwindows_dataChecksum.txt" of parent folder of regapp "BESClient.exe" != sha1 of file "FIMwindows_data.txt" of parent folder of regapp "BESClient.exe"**

The equivalent relevance for each system was used in triggering the reports (see step 2, below)

2.	We created web reports of each of the analyses, above,  and saved them as ‘public’, then ‘triggering’ them to be emailed, based on the following relevance (replace the names of the different operating systems where you see Win, below). For example, the ‘saved Windows analysis’ report was triggered by the following relevance:

**disjunction of ((((value of it = "True") of results   from (bes properties whose (name of it contains "FIM-WINcksumNotMatch")) whose(not error flag of it)  of it )) of bes computers whose (operating system of it contains "Win")) ** 

[the ‘translation’ of the above relevance is: ‘evaluate as true if any of the machines with the Windows operating system show the FIM-WINcksumNotMatch flag as ‘true’ (and do not indicate any errors)]


(See github repository <*.bes> for fixlets).
 




