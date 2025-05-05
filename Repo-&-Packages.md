## :bangbang: Do not use this on any other Distro then Debian 13 (Trixie)

#### To enable all GuideOS mechanics the Repositories: Trixie, Universe and Cinnamon-Trixie are needed    
    
### Trixie Repo

```
echo 'deb http://download.opensuse.org/repositories/home:/guideos:/trixie/Debian_Testing/ /' | sudo tee /etc/apt/sources.list.d/home:guideos:trixie.list
curl -fsSL https://download.opensuse.org/repositories/home:guideos:trixie/Debian_Testing/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_guideos_trixie.gpg > /dev/null
```
    
### Universe Repo

```
echo 'deb http://download.opensuse.org/repositories/home:/guideos:/universe/Debian_Testing/ /' | sudo tee /etc/apt/sources.list.d/home:guideos:universe.list
curl -fsSL https://download.opensuse.org/repositories/home:guideos:universe/Debian_Testing/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_guideos_universe.gpg > /dev/null
```
    
### Cinnamon Repo
```
echo 'deb http://download.opensuse.org/repositories/home:/guideos:/cinnamon-trixie/Debian_Testing/ /' | sudo tee /etc/apt/sources.list.d/home:guideos:cinnamon-trixie.list
curl -fsSL https://download.opensuse.org/repositories/home:guideos:cinnamon-trixie/Debian_Testing/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_guideos_cinnamon-trixie.gpg > /dev/null```    
```
#### To install all nassesary packages native to GuideOS

```
sudo apt update && sudo apt upgrade
```

```
sudo apt install guideos-version
```