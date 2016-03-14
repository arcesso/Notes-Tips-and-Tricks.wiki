### Resolve external IP in CLI
For native windows:

    nslookup myip.opendns.com resolver1.opendns.com

For powershell:

    $wc = new-object System.Net.WebClient
    $wc.DownloadString("http://myexternalip.com/raw")
