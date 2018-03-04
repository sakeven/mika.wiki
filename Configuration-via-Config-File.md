# Configuration via Config File

```json
{
    "server": [
        {
            "address": "45.32.12.173",
            "port": 1080,
            "password": "password",
            "method": "aes-256-cfb",
            "protocol": "obfs-http",
            "obfs-http-uri": "www.baidu.com/abc"
        }
    ],
    "local": [
        {
            "address": "127.0.0.1",
            "port": 1060,
            "protocol": "socks5"
        }
    ],
    "timeout": 300
}
```

For server side, `local` field is not required and useless.

# Start server or client
```bash
$ ./server -c server.json
$. ./client -c client.json
```