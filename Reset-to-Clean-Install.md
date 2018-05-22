If you've experimented with dbachecks, you might have a need to reset back to a clean slate. To do that, run:

```powershell
Unregister-PSFConfig -Module dbachecks
```

`Unregister-PSFConfig` is a command from [PSFramework](https://github.com/PowershellFrameworkCollective/psframework), which is one of the modules that dbachecks relies on internally.

This will completely remove the registry entries created by the configuration system. At this point, you'll need to reload the module to re-initialize the default values of the config entries:

```powershell
Remove-Module dbachecks
Import-Module dbachecks
```

And that's it.