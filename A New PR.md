# A New PR

THANK YOU - We love to get PR's and really appreciate your time and help to improve this module

## Accepting a PR

Before we accept the PR - please confirm that you have run the tests locally to avoid our automated build and release process failing.

### How to run the tests

At the root of your forked repo with the branch with your changes checked out. Run the following code to import the required modules and the required versions into your session

````
# Get the Module versions

$Modules = Get-ManifestValue -Path .\dbachecks.psd1 -PropertyName RequiredModules

$PesterVersion = $Modules.Where{$_.Get_Item('ModuleName') -eq 'Pester'}[0].Get_Item('ModuleVersion')
$PSFrameworkVersion = $Modules.Where{$_.Get_Item('ModuleName') -eq 'PSFramework'}[0].Get_Item('ModuleVersion')
$dbatoolsVersion = $Modules.Where{$_.Get_Item('ModuleName') -eq 'dbatools'}[0].Get_Item('ModuleVersion')

Import-Module Pester  -RequiredVersion $PesterVersion  
Import-Module dbatools  -RequiredVersion $dbatoolsVersion  
Import-Module PSFramework  -RequiredVersion $PsFrameworkVersion  
Import-Module .\dbachecks.psd1
````

Then run the Pester Integration tests

````
Invoke-Pester .\tests -ExcludeTag Integration -Show Fails
````
Please confirm that you have 0 failed tests 

![image](https://user-images.githubusercontent.com/6729780/38161590-b72795f8-34c9-11e8-8ff3-dc50fb3d91f0.png)