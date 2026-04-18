# nixos
## basic commands
### loading nix file from local path instead of default
```
sudo nixos-rebuild switch -I nixos-config=./myine.nix
```
# mac

## install order
 **_NOTE:_**   do not using nix-build , go flake path .

1. install nix. in company owned machine, check troubleshoot for ssl error
2. install and config flake
```
mkdir -p ~/.config/nix
cd ~/.config/nix
nix flake init -t nix-darwin --extra-experimental-features "nix-command flakes"
```
3. a file flake.nix should be created. edit it. then run
```
cd ~/.config/nix
nix run nix-darwin --extra-experimental-features "nix-command flakes" -- switch --flake 
```
4. run "which darwin-rebuild" check if install success, maybe need restart terminal

## troubleshoot

#### SSL peer certificate or SSH remote key was not OK (60)
- generate a.pem file
- sudo cp a.pem /etc/nix/
- edit /etc/nix/nix.conf
	- add "ssl-cert-file  = /etc/nix/a.pem"
- **relaunch the daemon**
```
sudo launchctl unload /Library/LaunchDaemons/org.nixos.nix-daemon.plist
sudo launchctl load /Library/LaunchDaemons/org.nixos.nix-daemon.plist
```
- update packages
```
sudo -i nix-channel --update nixpkgs
```

#### more rude approach if none of above works
got to /etc/ssl/certs
attach content of company pem file to end of ca-certification.crt file