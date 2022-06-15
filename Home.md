![screenshot](https://raw.githubusercontent.com/bitbeans/SimpleDnsCrypt/master/img/simplednscrypt_256.png)

## [Download SimpleDnsCrypt Here](https://github.com/bitbeans/SimpleDnsCrypt/releases)

------------------------------------------------------

## Common Issue

If there is a issue with the `DNSCrypt Service` starting, please try starting `WindowsPower Shell` as `administrator` and try the following commands: 

```
cd "C:\Program Files\bitbeans\Simple DNSCrypt x64\dnscrypt-proxy"
.\dnscrypt-proxy -service install
.\dnscrypt-proxy -service start
```
If you are having problems with Windows showing your network as offline while using dnscrypt-proxy, it may be due to a failing Windows Network Connectivity Status Indicator (NCSI) check. This can manifest as a yellow task bar icon or a tooltip indicating no or limited network connectivity.

On Windows 10 build 1709 or later, you can configure the check to do its DNS lookup on the interface where dns-proxy is running by enabling the **Specify Global DNS** policy inside Local Group Policy (Run `gpedit.msc`). The setting can be found under _Computer Configuration > Administrative Templates > Network > Network Connectivity Status Indicator_. If you do not have the group policy editor available on your Windows version, you can also enable the policy in the registry by running the following command as administrator.

```
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\POLICIES\MICROSOFT\Windows\NetworkConnectivityStatusIndicator" /v UseGlobalDNS /t REG_DWORD /d 1 /f
```

A reboot will be required for the setting to take effect.