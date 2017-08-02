-- VNC Server<br>
docker run -d --restart=always --name vnc3 -p 6901:6901 -p 5901:5901 -e 'VNC_PW=MYPASS' -v /srv/docker/share:/file 
consol/ubuntu-xfce-vnc<br>
