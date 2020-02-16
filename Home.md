#### install Server about v2ray
```
mkdir v2raypanel  &&  \
cd v2raypanel && \
curl https://raw.githubusercontent.com/dalaolala/v2ray-sspanel-v3-mod_Uim-plugin/master/install.sh -o install.sh && \
chmod +x install.sh && \
bash install.sh

systemctl status firewalld.service
systemctl stop firewalld.service	
systemctl disable firewalld.service		
```
注意：此脚本在有ipv6情况下会不好用
需要在面板处的ip地址改为ipv6地址

#### install panel
```
cd /www/wwwroot/sspanel
yum update -y && yum install git -y
git clone -b dev https://github.com/v2rayv3/ss-panel-v3-mod_Uim.git tmp && mv tmp/.git . && rm -rf tmp && git reset --hard
cp config/.config.example.php config/.config.php
chown -R root:root *
chmod -R 755 *
chown -R www:www storage
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
composer install
```

#### Example Nginx Configuration
```
location / {
    try_files $uri /index.php$is_args$args;
}
```

#### Config Database Download sql file(glzjin_all.sql) from /www/wwwroot/sspanel/sql/ then import to mysql database

#### Final things
```
php xcat createAdmin
php xcat syncusers
php xcat initQQWry
php xcat resetTraffic
php xcat initdownload
```

#### remove some disable fuction in php about bt-panel
for example: 
```
system proc_open proc_get_status  putenv()
```
remove it!

#### add crontab 
```
30 22 * * * php /wwwroot/xcat sendDiaryMail
0 0 * * * php -n /wwwroot/xcat dailyjob
*/1 * * * * php /wwwroot/xcat checkjob
*/1 * * * * php /wwwroot/xcat syncnode
```


via:
1、https://github.com/NS-Sp4ce/V2Ray-With-SSpanel <br>
2、https://moesakura.world/archives/sspanel-v2ray-docker <br>
3、https://github.com/v2rayv3/pay-v2ray-sspanel-v3-mod_Uim-plugin/wiki