SQL Server Vendors, we're happy to include your Tests in our module 👍 

To join in, create a file in [\checks](https://github.com/potatoqualitee/dbachecks/tree/master/checks) called `YourName.Tests.ps1`. So if your company name is Acme, then name your test file `Acme.Tests.ps1`.

Follow the [dbachecks developer guide](https://github.com/potatoqualitee/dbachecks/wiki/) and add your tests. Here is a sample Vendor check

``` powershell
# ensure you keep this here, it automatically tags your test Group
$filename = $MyInvocation.MyCommand.Name.Replace(".Tests.ps1", "")

# if you have a custom module, ensure the user can load it
try {
	Import-Module AcmeBackups -ErrorAction Stop
}
catch {
	Stop-PSFFunction -Message "AcmeBackups module could not load" -ErrorRecord $psitem
	return
}

# If your test connects to a Windows server, use the internal command Get-ComputerName to get the computer collection
Describe "Acme Services" -Tags AcmeService, $filename {
	(Get-ComputerName).ForEach{
		Context "Testing Acme Backup Service is running on $psitem" {
			(Get-AcmeService -ComputerName $psitem -Type Engine).ForEach{
				It "Acme Service should be running" {
					$psitem.State | Should be "Running"
				}
				It "Acme Service should have a start mode of Automatic" {
					$psitem.StartMode | Should be "Automatic"
				}
			}
		}
	}
}

# If your test connects to a SQL Server, use the internal command Get-SqlInstance to get the computer collection
Describe "Acme Stored Procedures" -Tags AcmeStordProceure, $filename {
	(Get-SqlInstance).ForEach{
		Context "Testing Acme admin stored procedures exist on $psitem" {
			$results = Get-AcmeAdminSp -SqlInstance $psitem -Database dbadb
			It "5 sprocs should be returned" {
				($results).Count | Should be 5
			}
			$result = Get-AcmeAdminSp -SqlInstance $psitem -Database dbadb -Name restores
			It "restore sproc should auto start" {
				$results.AutoStart | Should Be $true
			}
		}
	}
}
```

Once you reimport the module `Import-Module dbachecks -Force`, you should see the checks appear in `Get-DbcCheck`. DbcCheck shows an index of all checks. 

**Before**
![image](https://user-images.githubusercontent.com/8278033/34339918-1cc601be-e97b-11e7-96c0-92c8668da1b9.png)

**After**
![image](https://user-images.githubusercontent.com/8278033/34339953-92100ce4-e97b-11e7-9c3b-2e64cfc27764.png)

### Note

Vendor checks are for vendor-specific checks. If you have a general check that would benefit the community, please add it to the regular test files (`Database.Tests.ps1`, `Agent.Tests.ps1`, etc)

If you have any questions, please ask us in #dbachecks on the [SQL Community Slack](https://dbatools.io/slack).



