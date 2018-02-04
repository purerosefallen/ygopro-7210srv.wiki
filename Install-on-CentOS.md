yum update -y
sudo yum install epel-release yum-utils -y
yum-config-manager --add-repo http://download.mono-project.com/repo/centos7/
curl --silent --location https://rpm.nodesource.com/setup_4.x | sudo bash -
rpm --import "http://keyserver.ubuntu.com/pks/lookup?op=get&search=0x3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF"
sudo yum install nodejs git gcc gcc-c++ sqlite-devel readline-devel openssl-devel wget unzip mono-complete -y
sudo npm install pm2 -g
systemctl stop firewalld

mkdir lib
cd lib

wget 'http://www.lua.org/ftp/lua-5.3.4.tar.gz'
tar zxf lua-5.3.4.tar.gz
cd lua-5.3.4
make linux test
sudo make install
cd ..

wget 'http://downloads.sourceforge.net/project/premake/Premake/4.4/premake-4.4-beta5-src.zip?r=&ts=1457170593&use_mirror=nchc' -O premake-4.4-beta5-src.zip
unzip premake-4.4-beta5-src.zip
cd premake-4.4-beta5/build/gmake.unix/
make
cd ../../bin/release/
sudo cp premake4 /usr/bin/
cd ../../../

wget 'https://github.com/libevent/libevent/releases/download/release-2.0.22-stable/libevent-2.0.22-stable.tar.gz' -O libevent-2.0.22-stable.tar.gz
tar xf libevent-2.0.22-stable.tar.gz
cd libevent-2.0.22-stable/
./configure
make
sudo make install
sudo ln -s /usr/local/lib/libevent-2.0.so.5 /usr/lib64/libevent-2.0.so.5
sudo ln -s /usr/local/lib/libevent_pthreads-2.0.so.5 /usr/lib64/libevent_pthreads-2.0.so.5
cd ..

wget http://download.redis.io/releases/redis-4.0.7.tar.gz 
tar xzfv redis-4.0.7.tar.gz
cd redis-4.0.7
make
sudo make install
cd src
pm2 start redis-server
cd ../../..

git clone --depth=1 https://github.com/purerosefallen/ygopro-server ygopro-server
cd ygopro-server
npm install
cp -rf build.config.json config.user.json
mkdir decks
mkdir decks_save
mkdir replays

git clone --depth=1 https://github.com/purerosefallen/ygopro-7210srv ygopro
cd ygopro
premake4 gmake
cd build
make config=release
cd ..
ln -s bin/release/ygopro .
strip ygopro
mkdir replay
git clone --depth=1 https://github.com/Fluorohydride/ygopro-scripts script
cd script
echo :q | git pull https://github.com/Smile-DK/ygopro-scripts master
cd ../..

git clone --depth=1 https://github.com/purerosefallen/windbot
cd windbot
xbuild /property:Configuration=Release
ln -s bin/Release/WindBot.exe .
ln -s ../ygopro/cards.cdb .
pm2 start pm2.json
cd ..

pm2 start ygopro-server.js