# Installation guides

```bash
git clone https://github.com/Szerwigi1410/brokefetch
cd brokefetch
chmod +x brokefetch.sh
./brokefetch.sh
```
### using install.sh
```bash
git clone https://github.com/Szerwigi1410/brokefetch
cd brokefetch
chmod +x install.sh
./install.sh
```
### or use the installer "OS-wide"(experemental)

```bash
curl -sSL https://raw.githubusercontent.com/Szerwigi1410/brokefetch/refs/heads/main/install.sh > install.sh ; chmod +x install.sh ; bash -c "./install.sh" ; rm -f install.sh
```

### AUR (yes it's back)
```bash
yay -S brokefetch-git
```

### ~AUR mod~ (guess who deleted it from AUR)
```bash
yay -S brokefetch-mod
```

### Homebrew
```bash
brew tap T1mohtml/brokefetch
brew install brokefetch
```

### pacman

install aserdev's repo

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/aserdevyt/aserdev-repo/refs/heads/main/install.sh)
```

### Nix Flake
```flake.nix```
```
{
  ...
  inputs = {
    # rest of the inputs

    brokefetch.url = "github:Szerwigi1410/brokefetch";    
  };

  outputs =
    {
      # other outputs
      ...
    }@inputs:
    {
      # implement modules here
    }
}
```

```configuration.nix```
```
{
  # rest of inputs (eg: pkgs, config, lib)
  inputs,
  ...
}

{
  # your configuration

  environment.systemPackages = with pkgs; [
    # rest of the packages
    inputs.brokefetch.packages.x86_64-linux.brokefetch # or replace brokefetch package with brokefetch-beta
  ];

  # rest of configuration
}
```
---