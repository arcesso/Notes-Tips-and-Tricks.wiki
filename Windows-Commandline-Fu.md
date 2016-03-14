### Great resources for continued reading

<http://ccm.net/faq/403-command-prompts-for-windows> <br> 
<https://www.gfi.com/blog/57-tips-admin/>

### Resolve external IP in CLI
For native windows:

    nslookup myip.opendns.com resolver1.opendns.com

For powershell:

    $wc = new-object System.Net.WebClient
    $wc.DownloadString("http://myexternalip.com/raw")

### Reset trust between client and DC
   
    Reset-ComputerMachinePassword -Server <Name of any domain controller> -Credential <domain admin account>

### Copy to clipboard from cli

    Echo stuff | clip

### HTTP via cli
Groks http

    http://curl.haxx.se/

Powershell:

    $wc = new-object System.Net.WebClient
    $wc.DownloadString("http://myexternalip.com/raw")

### Stuck GPO
Remove:
    
	HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Group Policy

Run:

    gpupdate /force