<pre>
-- VNC Server<br>
docker run -d --restart=always --name vnc3 -p 6901:6901 -p 5901:5901 -e 'VNC_PW=MYPASS' -v /srv/docker/share:/file 
consol/ubuntu-xfce-vnc<br>

docker run -d --restart=always --name vnc2 -p 80:80 -p 5900:5900 -e VNC_PASSWORD=MYPASS -v /srv/dockerdata/share:/file dorowu/ubuntu-desktop-lxde-vnc<br>

-- shadowsocks-privoxy
docker run -d --name=ssc1 --restart=always -e SERVER_ADDR=<SERVER_ADDR> -p2080:7070 -p 8118:8118 -e SERVER_PORT=5348 -e 'PASSWORD=PASSWORD' bluebu/shadowsocks-privoxy


-- openvpn docekr Quick Start
https://github.com/kylemanna/docker-openvpn

OVPN_DATA="ovpn-data-rasa"
docker volume create --name $OVPN_DATA
-- docker volume remove $OVPN_DATA

-- 1194
docker run -v $OVPN_DATA:/etc/openvpn --rm kylemanna/openvpn ovpn_genconfig -u udp://95.211.78.229:9141
docker run -v $OVPN_DATA:/etc/openvpn --rm -it kylemanna/openvpn ovpn_initpki

docker run -v $OVPN_DATA:/etc/openvpn -d -p 9141:1194/udp --cap-add=NET_ADMIN kylemanna/openvpn

docker run --name=openvpn --restart=always -v $OVPN_DATA:/etc/openvpn -d -p 9141:1194/udp --cap-add=NET_ADMIN kylemanna/openvpn
docker run -v $OVPN_DATA:/etc/openvpn --rm -it kylemanna/openvpn easyrsa build-client-full 4rasa nopass
docker run -v $OVPN_DATA:/etc/openvpn --rm kylemanna/openvpn ovpn_getclient 4rasa > 4rasa.ovpn

https://github.com/vimagick/dockerfiles/tree/master/youtube/youtube-worker

PREVENTING MULTIPLE INSTANCES OF A SCRIPT FROM RUNNING USING FLOCK
* * * * * flock -n /var/run/getcdrs_lock /file/cdr/getcdrs.sh

SELECT DISTINCT process.name, listening.port, process.pid, listening.address FROM processes AS process JOIN listening_ports AS listening ON process.pid = listening.pid WHERE 1;


</pre>