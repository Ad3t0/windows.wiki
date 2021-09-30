#### Convert Windows Server 2019 Evaluation to Standard
```
DISM /online /Set-Edition:ServerStandard /ProductKey:N69G4-B89J2-4G8F4-WWYCC-J464C /AcceptEula
```
#### Convert Windows Server 2019 Evaluation to Datacenter
```
DISM /online /Set-Edition:ServerDatacenter /ProductKey:WMDGN-G9PQG-XVVXX-R3X43-63DFG /AcceptEula
```
#### Filter Windows Logins
```
<QueryList>
  <Query Id="0" Path="Security">
    <Select Path="Security">
      *[
        EventData[Data[@Name='LogonType']='2']
        and
        System[(EventID='4624')]
      ]
    </Select>
  </Query>
</QueryList>
```
#### Transfer all FSMO Roles
```
Move-ADDirectoryServerOperationMasterRole "DC1" –OperationMasterRole 0,1,2,3,4
```
#### Seize all FSMO Roles
```
Move-ADDirectoryServerOperationMasterRole "DC1" –OperationMasterRole 0,1,2,3,4 -Force
```
#### Reset Domain Admin Password Error 4000, 4007
```
netdom resetpwd /server:PDC.domain.com /userd:Domain\domain_admin /passwordd:*
```
#### Restore Deleted AD Object
```
Get-ADObject -Filter {displayName -eq 'Full Name'} -IncludeDeletedObjects | Restore-ADObject
```
#### Set time server to domain hierarchy
```
w32tm /query /source
w32tm /config /syncfromflags:DOMHIER /update
w32tm /resync
```
#### Set time server
```
net stop w32time
w32tm /config /syncfromflags:manual /manualpeerlist:time.cloudflare.com
w32tm /config /reliable:yes
net start w32time
w32tm /query /configuration | Select-String NtpServer:
```
#### Check Uptime
```
wmic path Win32_OperatingSystem get LastBootUpTime
```