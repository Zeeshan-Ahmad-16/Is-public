# Is-public
LAB COMMANDS  (NET = network range, IP = target)

== SETUP ==
sudo apt update                                  # setup: update
sudo apt install nmap traceroute whois xsltproc  # setup: install nmap tools
sudo apt install hping3 tcpdump -y               # setup: install packet tools
nmap --version                                   # setup: check version
hping3 --version                                 # setup: check version
tcpdump --version                                # setup: check version
mkdir -p ~/Week10_Nmap && cd ~/Week10_Nmap       # setup: lab folder
ip -4 addr                                       # setup: my IP address
ip -4 route                                      # setup: network range
ip addr show lo                                  # setup: loopback interface

== NMAP: HOST DISCOVERY ==
sudo nmap -sn NET                                # host discovery: live hosts
sudo nmap -sn -PE NET                            # host discovery: ICMP echo
sudo nmap -sn -PS22,80,443 NET                   # host discovery: TCP SYN ping
sudo nmap -sn NET -oN hosts.txt                  # host discovery: save
cat hosts.txt                                    # host discovery: view

== NMAP: PORT SCANNING ==
sudo nmap -sS IP                                 # port scan: TCP SYN
sudo nmap -sS -p- IP                             # port scan: all TCP ports
sudo nmap -sV IP                                 # port scan: service version
sudo nmap -sU --top-ports 20 IP                  # port scan: UDP
sudo nmap -sC IP                                 # port scan: default scripts

== NMAP: OS DETECTION AND FIREWALL ==
sudo nmap -O IP                                  # OS detection
sudo nmap -A IP                                  # aggressive detection
sudo nmap -sA IP                                 # firewall: ACK scan

== NETWORK MAPPING ==
traceroute google.com                            # mapping: route
sudo nmap --traceroute IP                        # mapping: nmap route
whois google.com                                 # mapping: domain info

== REPORTS ==
sudo nmap -sV IP -oN scan_report.txt             # report: text
cat scan_report.txt                              # report: view
sudo nmap -sV IP -oX scan_report.xml             # report: XML
ls /usr/share/nmap/nmap.xsl                      # report: check stylesheet
xsltproc -o scan_report.html /usr/share/nmap/nmap.xsl scan_report.xml   # report: HTML
xdg-open scan_report.html                        # report: open HTML

== ICMP (hping3) ==
sudo hping3 -1 127.0.0.1 -c 5                    # icmp: echo requests
sudo hping3 -1 127.0.0.1 --data 200 -c 5         # icmp: packet size
sudo hping3 -1 127.0.0.1 --ttl 1 -c 5            # icmp: custom TTL
sudo hping3 -1 127.0.0.1 -a 1.2.3.4 -c 3         # icmp: spoof source
ping -c 5 127.0.0.1                              # icmp: normal ping

== TCP FLAGS (hping3) ==
sudo hping3 -S 127.0.0.1 -p 80 -c 3              # tcp: SYN
sudo hping3 -A 127.0.0.1 -p 80 -c 3              # tcp: ACK
sudo hping3 -F 127.0.0.1 -p 80 -c 3              # tcp: FIN
sudo hping3 -S -A -F 127.0.0.1 -p 80 -c 3        # tcp: multiple flags
sudo hping3 -F -P -U 127.0.0.1 -p 80 -c 3        # tcp: xmas

== UDP (hping3) ==
sudo hping3 --udp 127.0.0.1 -p 53 -c 3                 # udp: basic
sudo hping3 --udp 127.0.0.1 -p 53 --data 500 -c 3      # udp: larger data
sudo hping3 --udp 127.0.0.1 -p 53 --rand-source -c 3   # udp: random source

== DOS CONCEPTS (limited count) ==
top                                              # dos: resources (q quits)
sudo hping3 -S 127.0.0.1 -p 80 -c 20             # dos: limited SYN
sudo hping3 -1 127.0.0.1 -c 20                   # dos: limited ICMP

== TCPDUMP (Ctrl+C stops) ==
sudo tcpdump -i lo                                        # capture: loopback
sudo tcpdump -i lo -nn tcp                                # capture: TCP
sudo tcpdump -i lo -nn udp                                # capture: UDP
sudo tcpdump -i lo -nn host 127.0.0.1                     # capture: by host
sudo tcpdump -i lo -nn 'tcp[tcpflags] & tcp-syn != 0'     # capture: SYN filter
sudo tcpdump -vvv -i lo -c 20 -w capture.pcap             # capture: save
ls -l capture.pcap                                        # capture: verify
sudo tcpdump -nn -vvv -r capture.pcap                     # capture: read

== HELP ==
man nmap                                         # help: also man hping3, man tcpdump
nmap -h                                          # help: short nmap list
man -k packet                                    # help: find a tool
