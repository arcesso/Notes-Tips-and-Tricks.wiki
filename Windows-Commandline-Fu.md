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



