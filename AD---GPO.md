# Tech Journal – AD Group Policy & Software Deployment

## Creating an OU via PowerShell

To create an Organizational Unit in Active Directory using PowerShell, use the `New-ADOrganizationalUnit` cmdlet:
```powershell
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=domain,DC=local"
```

- `-Name` sets the display name of the OU  
- `-Path` specifies where in the AD hierarchy the OU will be created  
- Run this on **AD01** (via RDP from MGMT01 or a remote PS session)

---

## Deleting an OU via PowerShell (and Issues)

By default, OUs created via the GUI have **accidental deletion protection** enabled. Attempting to delete straight away will throw an error like:
```
Remove-ADOrganizationalUnit : The object "OU=Test OU,DC=domain,DC=local" cannot be deleted
```

**Fix:** First disable the protection, then delete:
```powershell
Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=domain,DC=local" -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=domain,DC=local" -Confirm:$false
```

> 💡 If the OU was created via PowerShell (not the GUI), protection may already be off — but it's good practice to check first.

---

## Moving Items to a New OU (via PowerShell)

Use `Move-ADObject` to move both computers and user accounts:
```powershell
# Move a computer
Move-ADObject -Identity "CN=WKS01,CN=Computers,DC=domain,DC=local" `
              -TargetPath "OU=Software Deploy,DC=domain,DC=local"

# Move a user account
Move-ADObject -Identity "CN=FirstLast,CN=Users,DC=domain,DC=local" `
              -TargetPath "OU=Software Deploy,DC=domain,DC=local"
```

You can verify the move in **AD Users & Computers** or with:
```powershell
Get-ADComputer -Identity "WKS01" | Select DistinguishedName
Get-ADUser -Identity "firstlast" | Select DistinguishedName
```

---

## Searching the Event Log Using PowerShell

To find the specific GPO software install event on **WKS01**, use `Get-WinEvent` with a filter:
```powershell
Get-WinEvent -LogName System | Where-Object {
    $_.ProviderName -eq "Application Management Group Policy" -and
    $_.LevelDisplayName -eq "Information"
} | Select-Object TimeCreated, Message | Format-List
```

Or use a more targeted filter hash for better performance:
```powershell
Get-WinEvent -FilterHashtable @{
    LogName      = 'System'
    ProviderName = 'Application Management Group Policy'
    Level        = 4   # Information
} | Select-Object TimeCreated, Message | Format-List
```

This surfaces the event confirming:  
> *"The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded."*