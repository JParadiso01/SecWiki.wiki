# Welcome to the SecWiki!

This is a repository for holding my knowledge of penetration testing and other resources to use and look back to.

### Nmap

Nmap is used to scan a host or network for open ports. You can see what version a service is running on and other information.

The nmap command I use is ``` nmap -sC -sV -vv -oN {OUTPUT_FILE_NAME} {IP_ADDRESS} ```

If you are not getting any ports open on a host, you can also add the ```-Pn``` flag.

### De4js 

De4js is a tool that can deobfuscate minified JS code.

### SQL Injection

SQL Injection is a way to inject your own SQL commands into a database. Try it in only forms, or anywhere you can provide input. 
You write the code you want to inject first, end the quote, and then comment the rest of the information out. 

An example is ``` admin'# ```.

You can also look up different SQL injection commands for the specific scenario you need. 

### gobuster

gobuster is a tool used for enumerating URL paths. Good for reconnaissance.

``` gobuster dir -w {WORDLIST} -u "URL" ```

### wfuzz

Wfuzz is a web fuzzer for URLs. It is useful in domain enumeration and bruteforce attacks. The words will populate "FUZZ" in the URL

``` wfuzz -c -w {WORDLIST} --hc {RESPONSE CODE TO IGNORE} {URL} ```


### Su

Su is a command used to change the privileges of a user to a different one. This command requires the password of the user you are changing to, not the user you are currently on.

### Terminal

These are the commands used to upgrade reverse shells

``` python3 -c 'import pty;pty.spawn("/bin/bash")' ```

``` ctrl-Z ```

``` stty raw -echo;fg ```

``` export TERM=xterm ```
