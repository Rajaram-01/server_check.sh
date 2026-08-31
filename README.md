#!/bin/bash

echo "===== SERVER HEALTH CHECK ====="
//command

echo " "
echo "1. current location:"
//pwd

echo " "
echo "2. ip address:"
//ip addr

echo " "
echo "3. ram usage:"
//free -h

echo " "
echo "4. disk usage:"
//df -h

echo " "
echo "5. folder size:"
//du -sh /var/log

echo  "  "
echo "6. running processes:"
//ps aux |head

echo " "
echo "7. cpu monitoring:"
//top -b -n |head -10

echo " "
echo "8. network connectivity:"
//ping -c 4 8.8.8.8

echo " "
echo "9. opne ports:"
//ss -tuln

echo " "
echo "10. ssh srvice:"
//systemct1 status ssh --no-pager

echo " "
echo "===== check complete ====="
