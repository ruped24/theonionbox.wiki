## Welcome to the theonionbox Docker Installation

1. Install _tor_ and start the tor service.
1. Configure the Password [Authentication](https://github.com/ruped24/theonionbox#password-authentication) 
and [ControlPort](https://github.com/ruped24/theonionbox#controlport). 
1. Linux users, use the automated [tips_setup.py](https://github.com/ruped24/tor_ip_switcher#setup-controlport) tool to configure step 2.

**Dependencies:**
- [Dockerfile](https://github.com/ruped24/theonionbox/blob/master/Dockerfile)
- [theonionbox.cfg](https://github.com/ruped24/theonionbox/blob/master/theonionbox.cfg)
- pip
***

**Build image:**
 
`sudo docker build -t theonionbox . `

**Running the app:**

`sudo docker run --network host -p 8080:8080 theonionbox`
***
**Tested / Passed on:**

Linux raspberrypi3 4.9.35-v7+ #1014 SMP Fri Jun 30 14:47:43 BST 2017 armv7l GNU/Linux

Linux centos7 3.10.0-514.26.2.el7.x86_64 #1 SMP Tue Jul 4 15:04:05 UTC 2017 x86_64 GNU/Linux

