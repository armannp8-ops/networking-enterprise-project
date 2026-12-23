#DAY 1
-*today I checked pipx version*\
-`pipx --version`\
-*then I downloaded both gns server and gns gui*\
-`pipx install gns3-server==2.2.63`\
-`pipx install gns3-gui==2.2.63`\
-*then I hit the command to run gns and decided to run the software on my local computer as I didnt need a VM as its resource intesnive that way*\
-`gns3`\
-*I created a new project*\
-*I tried to ping on my server with a curl command*\
-`curl -i --max-time 5 http://localhost:30**/v2/version`\
-*but I got unautharized error 401, which means daemon was listening, server was responding but Im not authorized yet, I didnt know why initially, so I went to settings>server and I checked an option that said "enable console connection to the server" but even then its still unauthorized ☠️ "wtf" was my initial reaction but then I realized that its because by default password is turned on and thats actually a good thing, phew, wasted 30 minutes there btw*\
-*next step was to check if ubridge was installed, as it is required for interconnections of all sorts*\
-`which ubridge`\
-*wow it returned nothing, lets check pacman if that package is available*\
```bash
  ❯ pacman -Ss ubridge
  ~
  ❯
  ```
-*I knew it, pacman had nothing, time to do it manual using git clone and make*
-*I installed it and did few version checks, thats it for today*
