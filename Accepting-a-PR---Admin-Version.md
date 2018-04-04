# Accepting a PR

The build process for dbachecks is pretty much automated now.

The overall process is that a merge into the Development branch sets of a build in VSTS.
The build 

installs the PowerShell modules and versions in the RequiredModules property using

````
# Get the Module versions

$Modules = Get-ManifestValue -Path .\dbachecks.psd1 -PropertyName RequiredModules

$PesterVersion = $Modules.Where{$_.Get_Item('ModuleName') -eq 'Pester'}[0].Get_Item('ModuleVersion')
$PSFrameworkVersion = $Modules.Where{$_.Get_Item('ModuleName') -eq 'PSFramework'}[0].Get_Item('ModuleVersion')
$dbatoolsVersion = $Modules.Where{$_.Get_Item('ModuleName') -eq 'dbatools'}[0].Get_Item('ModuleVersion')

...............

  Install-Module PSFramework  -RequiredVersion $PsFrameworkVersion  -Scope CurrentUser -Force 

````
and then runs the Integration tests with 

````
Invoke-Pester .\tests -ExcludeTag Integration,IntegrationTests
````

and publishes the results at

https://sqlcollaborative.visualstudio.com/dbachecks/ 

![image](https://user-images.githubusercontent.com/6729780/38161009-26fb6b4e-34bf-11e8-81f2-34b8d7c44af3.png)

If the build passes, either merge another PR running the build again or merge Development into master

The merge into Master runs an automated build in VSTS

this build

* Updates the Module Version and commits the change
* Uses the certificate to sign the code
* Publishes the artifacts

![image](https://user-images.githubusercontent.com/6729780/38161028-645ebefa-34bf-11e8-996c-12cad26db98f.png)

it will then automatically kick of a release which will publish the module to the gallery

![image](https://user-images.githubusercontent.com/6729780/38161039-99e62662-34bf-11e8-82e7-c353986c2ab5.png)

If the build fails

![image](https://user-images.githubusercontent.com/6729780/38161044-bd08c9a6-34bf-11e8-82d1-a2b5dddd6062.png)

have a look at the history, if it has failed at the Pester you can click on the tests and see where it failed

![image](https://user-images.githubusercontent.com/6729780/38161050-e6f26efc-34bf-11e8-9312-e6a8fece9aa8.png)

You can also checkout the development branch locally and run

````
Invoke-Pester .\tests -ExcludeTag Integration,IntegrationTests -Show Fails
````

To see where the Pester Failed

![image](https://user-images.githubusercontent.com/6729780/38161085-24784170-34c0-11e8-9bcc-c455a6e69057.png)

Resolve the issues and commit changes or revert the PR in GitHub 