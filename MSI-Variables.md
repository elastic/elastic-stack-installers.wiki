MSI Public variable can be modified when running `msiexec` from command line as follows:
```cmd
msiexec /i {filename}.msi {VARIABLE}={value}
```

MSI public variables are always in `UPPER CASE`.

- `WIXUI_EXITDIALOGOPTIONALCHECKBOX` = `1/0`
  Sets the value of the checkbox on the final wizard page. Current version uses this checkbox to optionally open data directory in Windows Explorer. **Note:** There is a [known issue #45](https://github.com/elastic/elastic-stack-installers/issues/45) where UI appearance of the checkbox is de-synchronized with in-memory value. It is only a visual glitch.