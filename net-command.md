        [netnamespace]
        ip netns add test_ns                                #新建一个叫test_ns的netns
        ip link set eth0 netns test_ns                      #把eth0网卡划入到test_ns
        ip netns exec test_ns my_process                    #在test_ns中启动my_process

        [virtual eth]
        ip link add link eth0 name macv1 type macvlan       #创建macvlan
        ip link add veth0 type veth peer name veth1         #创建一对虚拟网卡

        [net bridge]
        brctl addbr br0                                     #创建网桥
        brctl addif br0 eth1                                #将eth1 加入网桥
        ifconfig br0 172.16.58.1 netmask 255.255.255.0 up   #为网桥设置IP

        [interface config]
        ifconfig tap0 0                                     #去掉tap0的IP地址
        ifconfig veth0 hw ether 22:43:43:43:43:43           #设置网卡mac地址 

        [route]
        ip route add 192.168.9.0/24 via 172.16.58.3         #添加一条路由

        iptables -t nat -A POSTROUTING -s 172.16.0.0/16 -d 172.16.58.0/24 -o br0 -j SNAT --to 172.16.58.1 #设置路由转发
