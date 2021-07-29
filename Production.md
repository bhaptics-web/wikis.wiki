## 

1. buring image
   - use etcher
2. enable ssh / enable use otg mode(g_ether)
   - make ssh, edit /boot/config.txt, edit /boot/cmdline.txt
3. disable onboard ble(as we use ble dongle)
   - dtoverlay=disable-bt at /boot/config.txt
4. update raspi-config
   - if required add wifi or share host com's internet
5. update system
   - sudo apt-get update 
   - sudo apt-get upgrade -y
6. docker / docker-compose(option)
   - install
     - curl -sSL https://get.docker.com | sh
   - add non root user to docker group
     - sudo usermod -aG docker ${USER}
   - reboot
   - docker-compose
     - sudo apt-get install libffi-dev libssl-dev
     - sudo apt install python3-dev
     - sudo apt-get install -y python3 python3-pip
     - sudo pip3 install docker-compose
   - enable docker on boot
     - sudo systemctl enable docker