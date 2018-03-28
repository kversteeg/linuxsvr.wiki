1. Install ddclient
<code>sudo apt-get install ddclient</code>

2. Locate and update ddclient.conf
Config stored @: /etc/ddclient.conf

Example config for Google Domains:
<code>
protocol=dyndns2 
use=web 
server=domains.google.com 
ssl=yes 
login=[login]
password=[password]
sub.example.com
</code>

3. Run ddclient to update DDNS record
<code>ddclient</code>
