

```
doas mkdir /usr/include/sys
doas touch /usr/include/sys/random.h

C_INCLUDE_PATH=/usr/local/include doas gem install --install-dir /var/www/bundler/ruby/3.3 rugged -- --with-opt-include=/usr/local/include
```