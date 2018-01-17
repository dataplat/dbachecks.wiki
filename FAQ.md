# FAQ
Here's a FAQ 

## Module-related questions

Q: I want to unload the `dbatools` module but it's complaining about a `dbachecks` requirement. What do I do?

![image](https://user-images.githubusercontent.com/8278033/34435916-5f33b762-ec91-11e7-81be-3cd30f6bdd5e.png)

A: Just add `Remove-Module dbatools -Force` and it'll unload all related modules in memory.


***


Q. When I try to import or update the module I get an error about The required module 'Pester' with version '4.1.1' is not loaded

![error](https://user-images.githubusercontent.com/6729780/35032185-dfe988a2-fb5d-11e7-83e3-6a41a9c89b81.png)

A: If you have already installed the module and you update it, you may be required to update the Pester or the PSFramework modules before it will import. To resolve this

````
Update-Module Pester -SkipPublisherCheck
Import-Module Pester -Force
````

You may need to do the same thing for the PSFramework or dbatools modules also

***

Q. When I try to import the module I get an error saying "The required module 'Pester' is not loaded. Load the module or remove the module"

![image](https://user-images.githubusercontent.com/6729780/35032574-3497c89a-fb5f-11e7-8e8c-a32c47fdd7d6.png)

A. Import the module Pester using

````Import-Module Pester ````


