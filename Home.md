Welcome to the zephyr-AICSemi wiki!

# Manjaro
## 网络
* 若出现  SSL certificate problem: certificate is not yet valid
    1. 同步时钟 `sudo ntpdate cn.pool.ntp.org && sudo hwclock --systohc`
    2. 关闭IPv6 `sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1 && sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1`
## 安装
1. `sudo pacman -S git yay cmake ninja make gcc dtc openocd`
2. `yay -S zephyr-sdk`
3. `west init -m https://github.com/talpachen/zephyr-AICSemi.git --mr dev-aic8800 ./zephyrproject`
4. `cd zephyrproject`
5. `west update`
## 构建
1. `cd ~/zephyrproject/zephyr`
2. `west zephyr-export`
3. `west build -p auto -b aic8800m_basic samples/basic/blinky`
## 清理
1. `cd ~/zephyrproject/zephyr`
2. `rm -rf ./build`
## 自动清理
1. `west config build.pristine auto`


