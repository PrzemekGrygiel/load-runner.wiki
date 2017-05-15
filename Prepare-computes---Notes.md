yum install screen git gcc gcc-c++ python-devel python-setuptools libxml2-devel libxslt-devel

curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"

python get-pip.py

pip install netaddr python-keystoneclient python-neutronclient python-novaclient pyzmq PyYAML pbr six prettytable argparse oslo.config

echo "screen -d -S cmd_agent -m /usr/bin/python2.7 /opt/cmd_agent/command_agent.py" >> /etc/rc.local 

git clone https://github.com/PrzemekGrygiel/load-runner.git
mkdir /opt/cmd_agent/

cp load-runner/cpu-monit.sh /root/

screen -d -S cmd_agent -m /usr/bin/python2.7 /opt/cmd_agent/command_agent.py




echo "200 mgmt" >>/etc/iproute2/rt_tables 

ip rule add to 10.87.29.144/28 lookup mgmt 

ip route add default via 10.87.29.177 table mgmt 


 iptables -I INPUT -p tcp -m multiport --dports 5500,5501  -j ACCEPT