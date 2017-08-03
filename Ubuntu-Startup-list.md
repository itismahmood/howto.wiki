apt-get update <br />
apt-get install docker.io mc vim.tiny net-tools <br />
apt-get install python2.7 python-setuptools <br />

usefull list: <br />
privoxy, shadowsocks-libev <br />

docker run --name=shadowsocksserver -d --restart=always\
  --publish=PORT:1443 \
  --env='SS_SERVER_PORT=1443' \
  --env='SS_PASSWORD=MYPASSWORD' \
  dockerzone/shadowsocks-server:latest <br />

ss-local -c /etc/shadowsocks-libev/config.json <br />
vim.tiny /etc/privoxy/config<br />
forward-socks5 / 127.0.0.1:2080 . <br />

dpkg -i google-chrome-stable_current_amd64.deb <br />

easy_install predictionio <br />
curl https://raw.githubusercontent.com/apache/spark/master/data/mllib/sample_movielens_data.txt --create-dirs -o data/sample_movielens_data.txt <br />
