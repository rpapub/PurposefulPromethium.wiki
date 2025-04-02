
## 📬 IMAP Connection Timeout in UiPath

**Problem**  
UiPath Studio throws a timeout error when connecting to an IMAP mailbox.

**Observed Symptoms**
- IMAP activity fails with timeout
- PowerShell `Test-NetConnection` also times out
- Thunderbird or other clients work fine

---

**Cause**  
The server hostname configured in UiPath (e.g., `wildduck.email`) may be incorrect or incomplete. Many providers require using a subdomain like `mail.` or `imap.` (e.g., `mail.wildduck.email`). Thunderbird works because it auto-discovers the correct hostname.

---

**Solution**  
1. Update your IMAP server in UiPath to the full hostname:
   ```
   mail.wildduck.email
   ```
2. Set:
   - Port: `993`
   - Security: `SSL`
   - Auth: Username + password

3. Test connectivity using PowerShell:
   ```powershell
   Test-NetConnection mail.wildduck.email -Port 993
   ```

---

**Notes**  
You can also test SSL handshake manually:
```powershell
$client = New-Object System.Net.Sockets.TcpClient
$client.Connect("mail.wildduck.email", 993)
$ssl = New-Object System.Net.Security.SslStream($client.GetStream(), $false, ({ $true }))
$ssl.AuthenticateAsClient("mail.wildduck.email")
"SSL handshake successful"
```
