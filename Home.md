
### If you want to support the Chinese environment, you must install some support, I deployed it on the ubuntu-12.04-server,Download simsun.ttc

```ruby
aptitude install libreoffice 

apt-get install libreoffice-l10n-zh-cn 

sudo cp simsun.ttc /usr/share/fonts 

cd /usr/share/fonts 

sudo chmod 644 simsun.ttc 

sudo fc-cache -fv
```