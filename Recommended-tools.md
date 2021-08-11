### 1. onhmyzsh
- nvm  
   ```
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
   ```
- git  
   ```
   sudo apt install git
   ```
- zsh  
   ```
   sudo apt install zsh
   ```
- ohmyzsh  
   ```
   sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
   ```
- power10k  
   ```
   git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k
   echo 'source ~/powerlevel10k/powerlevel10k.zsh-theme' >>~/.zshrc
   ``` 
- auto-suggestion  
   ```
   git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my- zsh/custom}/plugins/zsh-autosuggestions
   ```
  add below in ~/.zshrc
   ```
   plugins=( 
    # other plugins...
    zsh-autosuggestions
   )
   ```
### 2 docker / docker-compose
- docker
  - install  
    ```curl -sSL https://get.docker.com | sh```
  - add non root user to docker group  
    ```sudo usermod -aG docker ${USER}```
  - reboot
  - docker-compose
    ```
    sudo apt-get install libffi-dev libssl-dev
    sudo apt install python3-dev
    sudo apt-get install -y python3 python3-pip
    sudo pip3 install docker-compose
    ```
  - enable docker on boot  
    ```sudo systemctl enable docker```