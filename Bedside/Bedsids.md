# Bedside HTB-Understanding the attack chain 

## 1-Reconnaisance: 
we started with an IP address and a hostname bedside.htb
### port enumeration 
we used nmap to do the scanning 
``` 
 nmap -sV -sC
```
we found this :
```
 PORT     STATE      SERVICE
 22/tcp   open       ssh
 80/tcp   open       http
 3000/tcp filtered   ppp
```
## what does this tell us ?
### Port 22 -SSH 
 that target runs OpenSSH 10.0p2 on Debian 13
### 
