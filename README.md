# tailscale-on-UniFiOS
Guide to install tailscale on a UniFi Console

Step 1:

SSH into the UniFi Console

Step 2: 
```
echo 'deb [trusted=yes] https://archive.debian.org/debian bullseye-backports main' > /etc/apt/sources.list.d/backports.list
```
Step 3: 
```
sed -i '/bullseye-backports/d' /etc/apt/sources.list
```
Step 4: 
```
apt-get update
```
Step 5: 
```
curl -sSLq https://raw.githubusercontent.com/SierraSoftworks/tailscale-udm/main/install.sh | sh
```
Step 6:

To run without exit node or subnet router, use:
```
Tailscale up
```
To run with exit node, use: 
```
tailscale up 
  --advertise-exit-node \
```
  To run as subnet router use
```
  	tailscale up \
	  --advertise-routes=10.0.0.0/24 \
```
Make sure to change the IP range to match that of your network (Home networks are usually 192.168.0.0\24 or 192.168.1.0\24)
   
   To run as subnet router and exit node, use:
```
   	5. tailscale up \
	  --advertise-routes=10.0.0.0/24 \
  --advertise-exit-node \
```
Make sure to change the IP range to match that of your network (Home networks are usually 192.168.0.0\24 or 192.168.1.0\24)
