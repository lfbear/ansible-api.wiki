# commad mode

## request uri: /command
## data type: json string
## method: post
## post data struct:
- m: command / script
- a: your shell command / your script path
- t: host you wanna to run at, ex: all / 127.0.0.1 / 192.168.1.1,192.168.1.2
- s: sign string for this request = md5(m+t+key) (key can be defined at sign_key)
- r: exec shell/script as root (optional, default:False)
- c: the number of concurrence  (optional, default value in your ansible conf)

## post data sample:
- shell mode: {"m":"command","a":"df -h","t":"127.0.0.1","s":"1aa8c17520df23f0479423ff830316acf"}
- script mode: {"m":"script","a":"/home/myname/myscript.sh","t":"all","s":"1aa8c17520df23f0479423ff830316acf","r":"True","c":50"}
