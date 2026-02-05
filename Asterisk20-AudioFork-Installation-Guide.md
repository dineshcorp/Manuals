# Asterisk 20 AudioFork Installation Guide

> Example Asterisk source path: `/usr/src/asterisk-20.8.1/`

## 1) Install Asterisk headers

```bash
cd /usr/src/asterisk-20.8.1/
make install-headers
ldconfig
```

## 2) Download Asterisk AudioFork

```bash
wget https://github.com/nadirhamid/asterisk-audiofork/archive/refs/heads/master.zip
```

## 3) Unzip the downloaded file

```bash
unzip master.zip
```

## 4) Navigate to the extracted directory

```bash
cd asterisk-audiofork-master
```

## 5) Compile and install

```bash
make
make install
```

## 6) Load the module in Asterisk (CLI one-liners)

```bash
asterisk -rx "module load app_audiofork.so"
```

## 7) Verify the module

```bash
asterisk -rx "module show like app_audiofork.so"
```

## 8) (Optional) Auto-load the module at startup

Edit the modules config:

```bash
vim /etc/asterisk/modules.conf
```

Add (or ensure) this line exists:

```ini
load = app_audiofork.so
```
