- install zsh
    
    ```Bash
    \#install git if not yet
    sudo apt install wget curl get -y
    \#install zsh 
    sudo apt-get install zsh -y
    \#make zsh default shell
    sudo chsh -s /usr/bin/zsh $USER
    \#install oh-my-zsh
    wget https://github.com/robbyrussell/oh-my-zsh/raw/master/tools/install.sh -O - | zsh
    \#setup env
    cp ~/.oh-my-zsh/templates/zshrc.zsh-template ~/.zshrc
    source ~/.zshrc
    ```
    
- using “ctrl-tab” switch wndow
    
    install dconf-editor
    
    ![[Screenshot_from_2023-05-27_08-15-36.png]]
    
- Amggpu install
    
    GPU gui
    
    ```Flow
    2975  radeon-profile
     2976  sudo add-apt-repository ppa:radeon-profile/stable\n
     2978  sudo apt install -y radeon-profile
     2979  radeon-profile
     3017  radeon-profile
    ```
    
- logs
    
    intellij -> /home/scao/.cache/JetBrains/
    
      
    
      
    
- find where java installed / and symbol link actually point to
    
    readlink -f $(which java)
    

## Trouble shoot

### dnf install failing “yum"

- make sure it’s OK to overwrite file
- go to /var/cache/dnf find the location of downloaded rpm file
- using **sudo rpm -i —force <filename>** to force install.