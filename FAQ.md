# FAQ

### Installation

Q. [How Do I install dbachecks?](#q-how-do-i-install-dbachecks)  
Q. [I cannot access the PowerShell Gallery. How can I install dbachecks?](#q-i-cannot-access-the-powershell-gallery-how-can-i-install-dbachecks)  

### Module-related questions

Q: [I want to unload the `dbatools` module but it's complaining about a `dbachecks` requirement. What do I do?](#q-i-want-to-unload-the-dbatools-module-but-its-complaining-about-a-dbachecks-requirement-what-do-i-do)  
Q. [When I try to import or update the module I get an error about The required module 'Pester' with version '4.1.1' is not loaded](#q-when-i-try-to-import-or-update-the-module-i-get-an-error-about-the-required-module-pester-with-version-411-is-not-loaded)  
Q. [When I try to import the module I get an error saying "The required module 'Pester' is not loaded. Load the module or remove the module"](#q-when-i-try-to-import-the-module-i-get-an-error-saying-the-required-module-pester-is-not-loaded-load-the-module-or-remove-the-module)  

## Installation

#### Q. How Do I install dbachecks?

A. dbachecks is installed from the PowerShell Gallery from a machine with PowerShell version 4 or above in an **elevated prompt** using

````Install-Module dbachecks````

This will install it for all users of the machine. If you are unabel to run as Administrator or only want to install the module for the current user use

````Install-Module dbachecks -Scope CurrentUser````

[Back To Top](#faq)

***

#### Q. I cannot access the PowerShell Gallery. How can I install dbachecks?

A. You will need to use a machine that can access the internet and the PowerShell Gallery and

````Save-Module -Name dbachecks, dbatools, PSFramework, Pester -Path C:\temp````

Then move them to somewhere in your $env:PSModulePath, perhaps Documents\WindowsPowerShell\Modules or C:\Program Files\WindowsPowerShell\Modules and Import the module.

You can also save the files in a folder and import them using

````Import-Module PATHTOFOLDER\dbachecks.psd1 # -Scope CurrentUser # if not admin````

but this will not make the module available to you all of the time and you will have to import it every time you wish to use it

[Back To Top](#faq)

***

## Module-related questions

#### Q: I want to unload the `dbatools` module but it's complaining about a `dbachecks` requirement. What do I do?

![image](https://user-images.githubusercontent.com/8278033/34435916-5f33b762-ec91-11e7-81be-3cd30f6bdd5e.png)

A: Just add `Remove-Module dbatools -Force` and it'll unload all related modules in memory.

[Back To Top](#faq)


***


#### Q. When I try to import or update the module I get an error about The required module 'Pester' with version '4.2.0' is not loaded

![error](https://user-images.githubusercontent.com/6729780/35032185-dfe988a2-fb5d-11e7-83e3-6a41a9c89b81.png)

A: If you have already installed the module and you update it, you may be required to update the Pester or the PSFramework modules before it will import. To resolve this

````
Update-Module Pester -SkipPublisherCheck
Import-Module Pester -Force
````

You may need to do the same thing for the PSFramework or dbatools modules also

[Back To Top](#faq)

***

#### Q. When I try to import the module I get an error saying "The required module 'Pester' is not loaded. Load the module or remove the module"

![image](https://user-images.githubusercontent.com/6729780/35032574-3497c89a-fb5f-11e7-8e8c-a32c47fdd7d6.png)

A. Import the module Pester using

````Import-Module Pester ````

[Back To Top](#faq)
