# Installation / Setup

Install a JRE or JDK 8 and above, either OpenJDK or Oracle would do.

## Debian/Ubuntu

```
sudo apt install openjdk-8-jre
```

## Fedora/CentOS

```
sudo dnf install java-1.8.0-openjdk.x86_64
```
## All Platforms

Choose between a `.zip` or `.tar.gz` format package.

Option 1: Download and extract the latest WOLS .zip package to `/opt`.

```
wget https://github.com/gyk4j/wols/releases/download/vx.x.x/wols-x.x.x-SNAPSHOT.zip
sudo unzip wols-x.x.x-SNAPSHOT.zip -d /opt/wols-x.x.x
```

Option 2: Download and extract the latest WOLS .tar.gz package to `/opt`.

```
wget https://github.com/gyk4j/wols/releases/download/vx.x.x/wols-x.x.x-SNAPSHOT.tar.gz
sudo tar -xzvf wols-x.x.x-SNAPSHOT.tar.gz -C /opt/wols-x.x.x
```

# Uninstallation / Removal

* Remove WOLS directory

* Uninstall JRE/JDK

## Debian/Ubuntu

```
sudo apt remove openjdk-8-jre
```

## Fedora/CentOS

```
sudo dnf remove java-1.8.0-openjdk.x86_64
```

## All Platforms

Remove wols directory

```
sudo rm -R /opt/wols-x.x.x
```

Remove any Desktop launcher if created. *(Optional)*
