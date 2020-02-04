#### 后端安装
```
mkdir v2raypanel  &&  \
cd v2raypanel && \
curl https://raw.githubusercontent.com/dalaolala/v2ray-sspanel-v3-mod_Uim-plugin/master/install.sh -o install.sh && \
chmod +x install.sh && \
bash install.sh
```

#### 前端安装
```
cd /www/wwwroot/sspanel
yum update -y && yum install git -y
git clone -b master https://github.com/v2rayv3/ss-panel-v3-mod_Uim.git tmp && mv tmp/.git . && rm -rf tmp && git reset --hard
cp config/.config.php.example config/.config.php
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