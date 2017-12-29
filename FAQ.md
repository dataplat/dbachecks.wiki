# FAQ
Here's a FAQ 

## Module-related questions

Q: I want to unload the `dbatools` module but it's complaining about a `dbachecks` requirement. What do I do?

![image](https://user-images.githubusercontent.com/8278033/34435916-5f33b762-ec91-11e7-81be-3cd30f6bdd5e.png)

A: Just add `Remove-Module dbatools -Force` and it'll unload all related modules in memory.