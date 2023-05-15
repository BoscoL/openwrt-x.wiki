# OpenWrt编译指南



## 编译环境

**编译系统**

Ubuntu 22.04 LTS

**环境变量**

```
export FORCE_UNSAFE_CONFIGURE=1
```

**编译运行依赖包**

```shell
sudo apt install build-essential clang flex g++ gawk gcc-multilib gettext git libncurses5-dev libelf-dev libssl-dev zlib1g-dev python3-distutils rsync unzip file wget pkg-config
```



## 编译前准备



### 源码准备

这里的源码存放路径为： `/usr/local/src/openwrt` 

- [OpenWrt](https://github.com/openwrt/openwrt)：官方源码，建议拉取发行版。

 **第三方插件【按需集成】：**

- 【Y】[luci-theme-argon](https://github.com/jerrykuku/luci-theme-argon)：主题插件。
- 【?】[PassWall](https://github.com/xiaorouji/openwrt-passwall)：科学上网插件。
- 【?】[OpenClash](https://github.com/vernesong/OpenClash)：科学上网插件【尚未稳定，不推荐】。

$\textcolor{red}{注意：将要集成的插件源码放在/openwrt/package中，一般插件的编译文档都会有相应的说明。}$



### 更新OpenWrt内置软件包

```
# 授权
sudo chmod -R 777 /usr/local/src/openwrt

cd /usr/local/src/openwrt

# 更新源码，建议挂梯子
./scripts/feeds update -a
./scripts/feeds install -a
```



### 定制OpenWrt配置

```
make menuconfig
```

注意：这一步可能会产生报错，如果报错，请查阅**#问题集#**

#### 配置项

| 项目                              | 描述                                                         |
| --------------------------------- | ------------------------------------------------------------ |
| Target System                     | 目标设备芯片类型                                             |
| Subtarget                         | 目标子类型，一般是具体板子类型                               |
| Target Profile                    | 针对不同路由器的版本再作一个明确选项参数。一般默认即可       |
| Target Images                     | 生成的固件文件采用何种分区格式                               |
| Global build settings             | 编译时的一些全局参数，这些参数与Linux内核或GCC编译器相关     |
| Advanced configuration options    | 高级选项参数，通常提供给OpenWrt开发人员使用                  |
| Build the OpenWrt Image Builder   | 除了编译固件，再编译一个固件编译环境 ，可以分发给第三方使用。 |
| Build the OpenWrt SDK             | 构建OpenWrt SDK，用于开发环境                                |
| Build the OpenWrt based Toolchain | 单独编译生成OpenWrt的交叉编译工具链                          |
| Image configuration               | 编译好的固件所附带的参数信息                                 |
| Package features                  | 一些软件包特性                                               |
| Base system                       | 系统基础命令软件包                                           |
| Administration                    | 高级管理命令软件包，用于调整OpenWrt运维管理配置              |
| Boot Loaders                      | 引导程序，默认即可                                           |
| Development                       | 开发环境使用的工具包                                         |
| Firmware                          | 固件中是否带某些其他外围芯片的固件                           |
| Kernel modules                    | 内核编译参数，这里的参数都来自芯片厂对内核的预设配置         |
| Languages                         | 编程语言软件包                                               |
| Libraries                         | 库软件包                                                     |
| LuCI                              | 用于设置LuCI界面应用                                         |
| Mail                              | 电子邮件相关的软件包                                         |
| Multimedia                        | 多媒体软件包                                                 |
| Network                           | 网络相关的软件包                                             |
| Sound                             | 声音相关的软件包                                             |
| Utilities                         | 工具软件包                                                   |



#### 一份虚拟机镜像的配置表

- **Target System**：x86

- **Subtarget**：x86_64

- **Target Profile**：generic_x86_64

- **Target Images**

  按照官方编译的镜像配置选择，这里调大了内核分区 和 根分区空间。

  $\textcolor{red}{注意：编译的镜像可以直接放磁盘里运行，无需安装。}$

  <img src="https://image.hinas.space:1444/images/202305f45bdb83f7c11bd1.png" alt="image-20230514200755436" style="zoom:67%;" />

  

  - 【关于ext4与squashfs两种固件镜像文件格式的区别】
    - squashfs：支持在面板内恢复初始状态；ext4 不支持。
    - ext4：可以灵活调整分区大小；squashfs不支持。

  

- **Base System**

  - 【N】dnsmasq：用于DNS和DHCP，这里改用全功能版：`dnsmasq-full`。

  - 【Y】dnsmasq-full ：包含了 dnsmasq ，dnsmasq-dhcpv6 ，IPSet 等功能。

  - 【Y】nft-qos：流控插件，适用于 firewall4。

- **Administration**

  - 【?】[rsyslog](https://openwrt.org/packages/pkgdata/rsyslog)：日志管理。
  - 【?】[sudo](https://openwrt.org/packages/pkgdata/sudo)：操作提权。

- **Kernel modules**

  建议最后选择，因为有其他软件会依赖内核模块，会自动选上。

  - 【?】Netfilter Extensions：网络过滤扩展包，看需求选择，可能第三方插件会依赖。
  - Other modules：
    - 【Y】kmod-button-hotplug：热拔插相关（默认选中）
    - 【Y】kmod-gpio-button-hotplug：热拔插相关（建议选上，否则，可能会报错）

- **LUCI**

  - Collections：

    - 【Y】luci：开启LUCI-WebUI管理功能。

  - Modules：

    - 【N】Minify CSS source：是否压缩CSS。主题Argon需要禁用该选项，否则，无法使用内置字体。

    - 【Y】luci-compat：Luci兼容组件，大多数软件包都会依赖。
    - Translations  >>  【Y】Chinese Simplified (zh_Hans) 

  - Applications：

    - 【Y】[luci-app-commands](https://openwrt.org/packages/pkgdata/luci-app-commands)：可视化定义脚本。

    - 【Y】[luci-app-ddns](https://openwrt.org/packages/pkgdata/luci-app-ddns)：动态域名解析。 

    - 【Y】[luci-app-nft-qos](https://openwrt.org/packages/pkgdata/luci-app-nft-qos)：流量控制，仅适用于 nftables 防火墙，即 OpenWrt 22.03 以上版本。

    - 【Y】[luci-app-nlbwmon](https://openwrt.org/packages/pkgdata/luci-app-nlbwmon)：带宽监控。

    - 【Y】[luci-app-upnp](https://openwrt.org/packages/pkgdata/luci-app-upnp)：可视化UPNP配置。

    - 【?】[luci-app-qos](https://openwrt.org/packages/pkgdata/luci-app-qos)：流量控制，仅适用于 iptables 防火墙，即 OpenWrt 22.03 以前版本。

    - 【?】[luci-app-attendedsysupgrade](https://openwrt.org/packages/pkgdata/luci-app-attendedsysupgrade)：固件在线更新。

    - 【?】[luci-app-frpc](https://openwrt.org/packages/pkgdata/luci-app-frpc) 或 [luci-app-xfrpc](https://openwrt.org/packages/pkgdata/luci-app-xfrpc)：内网穿透Frp客户端。

    - 【?】[luci-app-frps](https://openwrt.org/packages/pkgdata/luci-app-frps)：内网穿透Frp服务端。

    - 【?】[luci-app-samba4](https://openwrt.org/packages/pkgdata/luci-app-samba4)：网络文件共享。

    - 【?】[luci-app-ttyd](https://openwrt.org/packages/pkgdata/luci-app-ttyd)：可视化Web终端。

    - 【?】[luci-app-wol](https://openwrt.org/packages/pkgdata/luci-app-wol)：网络唤醒。

    - 【?】[luci-app-smartdns](https://openwrt.org/packages/pkgdata/luci-app-smartdns)：构建DNS服务器，实测可以替代 dnsmasq。

    - 【?】[luci-app-squid](https://openwrt.org/packages/pkgdata/luci-app-squid) 或 [luci-app-tinyproxy](https://openwrt.org/packages/pkgdata/luci-app-tinyproxy)：代理服务器。

    - 【?】[luci-app-openvpn](https://openwrt.org/packages/pkgdata/luci-app-openvpn)：构建VPN服务器。

    - 【?】[luci-app-wireguard](https://openwrt.org/packages/pkgdata/luci-app-wireguard)：WireGuard VPN。

      

    - 第三方插件：

      -    【?】luci-app-passwall
      -    【?】luci-app-openclash


  ​    

  - Themes：界面主题。

    - 【Y】[luci-theme-bootstrap](https://openwrt.org/packages/pkgdata/luci-theme-bootstrap)：默认主题。
    - 【Y】[luci-theme-argon](https://github.com/jerrykuku/luci-theme-argon)
    - 【?】[luci-theme-material](https://openwrt.org/packages/pkgdata/luci-theme-material)

  - Protocols：

    - 【Y】[luci-proto-bonding](https://openwrt.org/packages/pkgdata/luci-proto-bonding)：链路聚合。

    - 【Y】[luci-proto-vxlan](https://openwrt.org/packages/pkgdata/luci-proto-vxlan)：虚拟可扩展的局域网，是对VLAN的扩展，更适用于云环境。

    - 【?】[luci-proto-ncm](https://openwrt.org/packages/pkgdata/luci-proto-ncm)：外置网卡使用。

    - 【?】[luci-proto-gre](https://openwrt.org/packages/pkgdata/luci-proto-gre)：GRE隧道，用于封装网络层报文的协议，支持IPv4和IPv6。(注意：IPIP协议效果类似，但只支持IPv4)。

    - 【?】[luci-proto-openconnect](https://openwrt.org/packages/pkgdata/luci-proto-openconnect)：OpenConnect VPN专用协议。

    - 【?】[luci-proto-wireguard](https://openwrt.org/packages/pkgdata/luci-proto-wireguard)：WireGuard VPN  专用协议。

      

- **Utilities**

  - 【?】Virtualization：qemu-ga，虚拟机环境使用



- **luci-app-passwall依赖配置**

  - iptables（OpenWrt 22.03以前版本）

    dnsmasq-full，ipset， ipt2socks， iptables(或者iptables-zz-legacy)， iptables-mod-conntrack-extra， iptables-mod-iprange， iptables-mod-socket， iptables-mod-tproxy，ip6tables-mod-nat，kmod-ipt-nat.  

    

  - nftables（OpenWrt 22.03以上版本）

    dnsmasq-full，nftables，kmod-nft-socket，kmod-nft-tproxy，kmod-nft-nat.



## 开始编译

预下载编译依赖包，存放路径在 `/openwrt/dl` ，可备份起来，提高下一次编译的效率。**注意：**需要挂梯子，否则大概率编译失败。

```shell
make download -j4 V=s
```



文件夹授权（为了解决 **#问题3#** 特意加上这一步）

```
sudo chown -R [user]:[group] /openwrt
```



执行交叉编译（交叉编译的意思就是在一种系统编译另一种系统的可执行程序的行为）**注意：**需要挂梯子，否则大概率编译失败。

```
# -j：指定线程数。注意：多线程的情况下，无法捕获详细的报错信息，可以改用单线程编译：make -j1 V=s
make -j4 V=s
```



## 再次编译

如果我们对OpenWrt进行了调整，需要再次编译固件，此时我们就需要清理首次编译时的一系列产物防止对下一次编译造成影响，具体清理命令如下：

```html
# 仅清理编译结果（bin目录）
make clean

# 清理所有编译文件（除了.config、dl文件夹和feeds以外都清理）
# 注意：执行完这一步，即可重新执行编译操作。
make dirclean  

# 清理所有编译文件以及相关依赖（完全清理干净，一键回到刚git clone下来的时候）
make distclean
```

如果您手动或使用make menuconfig对配置文件.config进行了调整，则需要执行make defconfig来自动调整配置文件。



## 问题集



### 问题1：make menuconfig 报错

> make -s -C scripts/config mconf: build failed. Please re-run make with -j1 V=s or V=sc for a higher verbosity ... what's going on
> make: *** [/usr/local/src/openwrt/include/toplevel.mk:105：scripts/config/mconf] 错误 1

**原因：**有部分文件在编译之前已经编译过了，有可能是兼容性问题。

```
cd /openwrt/scripts/config

# 清除旧编译结果
make clean & make

# 问题修复，继续执行定制
make menuconfig
```



### 问题2：button-hotplug引起的错误

> make[4]: Entering directory '/usr/local/src/openwrt/build_dir/target-x86_64_musl/linux-x86_64/linux-5.10.176'
> make[5]: *** No rule to make target '/usr/local/src/openwrt/build_dir/target-x86_64_musl/linux-x86_64/button-hotplug/button-hotplug.o', needed by '/usr/local/src/openwrt/build_dir/target-x86_64_musl/linux-x86_64/button-hotplug/button-hotplug.mod'.  Stop.
> make[4]: *** [Makefile:1826: /usr/local/src/openwrt/build_dir/target-x86_64_musl/linux-x86_64/button-hotplug] Error 2
> make[4]: Leaving directory '/usr/local/src/openwrt/build_dir/target-x86_64_musl/linux-x86_64/linux-5.10.176'
> make[3]: *** [Makefile:53: /usr/local/src/openwrt/build_dir/target-x86_64_musl/linux-x86_64/button-hotplug/.built] Error 2
> make[3]: Leaving directory '/usr/local/src/openwrt/package/kernel/button-hotplug'
> time: package/kernel/button-hotplug/compile#0.69#0.22#2.53
>     ERROR: package/kernel/button-hotplug failed to build.
> make[2]: *** [package/Makefile:116: package/kernel/button-hotplug/compile] Error 1
> make[2]: Leaving directory '/usr/local/src/openwrt'
> make[1]: *** [package/Makefile:110: /usr/local/src/openwrt/staging_dir/target-x86_64_musl/stamp/.package_compile] Error 2
> make[1]: Leaving directory '/usr/local/src/openwrt'
> make: *** [/usr/local/src/openwrt/include/toplevel.mk:230：world] 错误 2

**解决方案：**

在定制环节【make menuconfig】禁用 `button-hotplug` 或者 开启 `gpio-button-hotplug`。

- 【禁用】Kernel modules >> Other modules >>
  - 【N】 button-hotplug（默认选中）
- 【开启】Kernel modules >> Other modules >>
  - 【N】 button-hotplug（默认选中）
  - 【Y】gpio-button-hotplug

### 问题3：error obtaining VCS status: exit status 128

> touch /usr/local/src/v2x/openwrt/build_dir/target-x86_64_musl/v2ray-core-5.4.1/.built_check
> CONFIG_GOLANG_MOD_CACHE_WORLD_READABLE="" GO_BUILD_CACHE_DIR="/usr/local/src/v2x/openwrt/tmp/go-build" GO_MOD_CACHE_DIR="/usr/local/src/v2x/openwrt/dl/go-mod-cache" GO_MOD_ARGS="-modcacherw" GO_PKG="github.com/v2fly/v2ray-core/v5" GO_INSTALL_EXTRA="" GO_INSTALL_ALL="" GO_SOURCE_ONLY="" GO_BUILD_PKG="github.com/v2fly/v2ray-core/v5/main" GO_EXCLUDES="" GO_GO_GENERATE="" GO_INSTALL_BIN_PATH="/usr/bin" BUILD_DIR="/usr/local/src/v2x/openwrt/build_dir/target-x86_64_musl/v2ray-core-5.4.1" GO_BUILD_DIR="/usr/local/src/v2x/openwrt/build_dir/target-x86_64_musl/v2ray-core-5.4.1/.go_work/build" GO_BUILD_BIN_DIR="/usr/local/src/v2x/openwrt/build_dir/target-x86_64_musl/v2ray-core-5.4.1/.go_work/build/bin" GO_BUILD_DEPENDS_PATH="/usr/share/gocode" GO_BUILD_DEPENDS_SRC="/usr/local/src/v2x/openwrt/staging_dir/target-x86_64_musl/usr/share/gocode/src" GOOS="linux" GOARCH="amd64" GO386="" GOAMD64="v1" GOARM="" GOMIPS="" GOMIPS64="" GOPPC64="" CGO_ENABLED=1 CC="x86_64-openwrt-linux-musl-gcc" CXX="x86_64-openwrt-linux-musl-g++" CGO_CFLAGS="-Os -pipe -fno-caller-saves -fno-plt -fhonour-copts -Wno-error=unused-but-set-variable -Wno-error=unused-result -fmacro-prefix-map=/usr/local/src/v2x/openwrt/build_dir/target-x86_64_musl/v2ray-core-5.4.1=v2ray-core-5.4.1 -Wformat -Werror=format-security -fstack-protector -D_FORTIFY_SOURCE=1 -Wl,-z,now -Wl,-z,relro" CGO_CPPFLAGS="-I/usr/local/src/v2x/openwrt/staging_dir/toolchain-x86_64_gcc-11.2.0_musl/usr/include -I/usr/local/src/v2x/openwrt/staging_dir/toolchain-x86_64_gcc-11.2.0_musl/include/fortify -I/usr/local/src/v2x/openwrt/staging_dir/toolchain-x86_64_gcc-11.2.0_musl/include" CGO_CXXFLAGS="-Os -pipe -fno-caller-saves -fno-plt -fhonour-copts -Wno-error=unused-but-set-variable -Wno-error=unused-result -fmacro-prefix-map=/usr/local/src/v2x/openwrt/build_dir/target-x86_64_musl/v2ray-core-5.4.1=v2ray-core-5.4.1 -Wformat -Werror=format-security -fstack-protector -D_FORTIFY_SOURCE=1 -Wl,-z,now -Wl,-z,relro" CGO_LDFLAGS="-L/usr/local/src/v2x/openwrt/staging_dir/toolchain-x86_64_gcc-11.2.0_musl/usr/lib -L/usr/local/src/v2x/openwrt/staging_dir/toolchain-x86_64_gcc-11.2.0_musl/lib -znow -zrelro" GOPATH="/usr/local/src/v2x/openwrt/build_dir/target-x86_64_musl/v2ray-core-5.4.1/.go_work/build" GOCACHE="/usr/local/src/v2x/openwrt/tmp/go-build" GOMODCACHE="/usr/local/src/v2x/openwrt/dl/go-mod-cache" GOENV=off /usr/bin/env bash /usr/local/src/v2x**/openwrt/feeds/packages/lang/golang//golang-build.sh build -v -buildvcs=false** -trimpath -ldflags "all=-buildid '1682627295' -linkmode external -extldflags '-L/usr/local/src/v2x/openwrt/staging_dir/toolchain-x86_64_gcc-11.2.0_musl/usr/lib -L/usr/local/src/v2x/openwrt/staging_dir/toolchain-x86_64_gcc-11.2.0_musl/lib -Wl,-z,now -Wl,-z,relro'"        -ldflags " -X github.com/v2fly/v2ray-core/v5.build=OpenWrt -X github.com/v2fly/v2ray-core/v5.version=5.4.1 -buildid '1682627295' -linkmode external -extldflags '-L/usr/local/src/v2x/openwrt/staging_dir/toolchain-x86_64_gcc-11.2.0_musl/usr/lib -L/usr/local/src/v2x/openwrt/staging_dir/toolchain-x86_64_gcc-11.2.0_musl/lib -Wl,-z,now -Wl,-z,relro'"  
> Finding targets
> error obtaining VCS status: exit status 128
> 	Use -buildvcs=false to disable VCS stamping.
>
> Building targets
> no Go files in /usr/local/src/v2x/openwrt/build_dir/target-x86_64_musl/v2ray-core-5.4.1/.go_work/build
>
> make[3]: *** [Makefile:115: /usr/local/src/v2x/openwrt/build_dir/target-x86_64_musl/v2ray-core-5.4.1/.built] Error 1
> make[3]: Leaving directory '/usr/local/src/v2x/openwrt/package/passwall/v2ray-core'
> time: package/passwall/v2ray-core/compile#3.16#1.56#15.88
>     ERROR: package/passwall/v2ray-core failed to build.
> make[2]: *** [package/Makefile:116: package/passwall/v2ray-core/compile] Error 1
> make[2]: Leaving directory '/usr/local/src/v2x/openwrt'
> make[1]: *** [package/Makefile:110: /usr/local/src/v2x/openwrt/staging_dir/target-x86_64_musl/stamp/.package_compile] Error 2
> make[1]: Leaving directory '/usr/local/src/v2x/openwrt'
> make: *** [/usr/local/src/v2x/openwrt/include/toplevel.mk:230：world] 错误 2



**原因：**这一个报错通常出现的场景是引入了第三方LuCI-App，例如：PassWall。

根据报错信息，可以看到是 Golang的版本控制引起的问题，需要 -buildvcs=false，尝试修改 `/openwrt/feeds/packages/lang/golang/golang-build.sh`，加入 `-buildvcs=false`，如下：

```
vi /openwrt/feeds/packages/lang/golang/golang-build.sh

*****

build() {
 	go install -buildvcs=false ..
}

```

但是问题得不到解决，也有说降低 Golang版本至1.18以下（注：go版本从v1.18开始，为编译的二进制文件加入版本控制），这里不考虑。

进一步分析报错信息，可以从信息中看到这样一段代码：

```
/openwrt/feeds/packages/lang/golang/golang-build.sh build -v -buildvcs=false...
```

上面这段代码说明，默认已经设置了  `-buildvcs=false`，说明不是 Golang的版本控制的问题。



**解决方案：**

最终通过授权解决该问题。

```
sudo chown -R [user]:[group] /usr/local/src/openwrt
```

