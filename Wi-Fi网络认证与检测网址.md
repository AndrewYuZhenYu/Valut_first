# Wi-Fi 网络认证与检测网址

## 简介

校园、机场、酒店、商场等场所的公共 Wi-Fi，经常采用 Portal 认证机制（Captive Portal，强制门户认证）。这类网络通常允许设备直接连接 Wi-Fi，但必须通过网页输入账号、密码、手机验证码或同意使用协议后，才能正常访问互联网。

如果连接 Wi-Fi 后没有自动弹出认证窗口，可以通过浏览器访问下列 HTTP 网址，尝试触发网络网关的认证页面跳转。这些网址并非通用的认证服务器，而是网络连通性检测地址或普通 HTTP 网站；是否能够跳转取决于当前网络的认证机制。

$${\color{red}\Large原则上来说，只要访问任意http开头的网站，都会自动跳转认证界面。}$$
**http://baidu.com 就可以**

## 常用网络认证触发网址

| 名称 | 访问地址 | 用途 |
| --- | --- | --- |
| Apple 网络检测 | [http://captive.apple.com/hotspot-detect.html](http://captive.apple.com/hotspot-detect.html) | Apple 设备网络连通性检测，Mac 优先尝试 |
| NeverSSL | [http://neverssl.com](http://neverssl.com) | 普通 HTTP 网站，适合触发门户认证 |
| Microsoft 网络检测 | [http://www.msftconnecttest.com/connecttest.txt](http://www.msftconnecttest.com/connecttest.txt) | Windows 网络连通性检测 |
| Microsoft 网络跳转 | [http://www.msftconnecttest.com/redirect](http://www.msftconnecttest.com/redirect) | Windows 网络检测相关跳转入口 |
| Firefox 网络检测 | [http://detectportal.firefox.com/canonical.html](http://detectportal.firefox.com/canonical.html) | Firefox 门户认证检测 |
| Google 网络检测 | [http://connectivitycheck.gstatic.com/generate_204](http://connectivitycheck.gstatic.com/generate_204) | Google / Android 网络连通性检测 |

## 使用方法与注意事项

1. 连接需要网页认证的 Wi-Fi。
2. 打开浏览器（macOS 建议使用 Safari），优先访问 Apple 网络检测地址或 NeverSSL。
3. 若未跳转，依次尝试其他网址，并确认浏览器没有将 HTTP 强制升级为 HTTPS。
4. 若仍无法进入认证页面，可暂时关闭 VPN、系统代理、TUN 模式及自定义 DNS，重新连接 Wi-Fi 后再尝试。
5. 必要时，在 Wi-Fi 的 TCP/IP 设置中续租 DHCP，或者忽略该网络后重新连接。

> [!IMPORTANT]
> 必须注意网址使用的是 `http://`，而不是 `https://`。传统 Portal 网关通常通过拦截 HTTP 请求实现认证跳转。这些网址不能保证在所有网络中生效；Google 等检测地址的可达性也可能受到当地网络环境影响。输入账号、密码或验证码前，应确认跳转后的页面属于可信的网络运营方。

## macOS 快捷命令

在终端中执行以下任意一条命令，即可通过 Safari 打开相应的检测网址：

```bash
open -a Safari "http://captive.apple.com/hotspot-detect.html"
```

```bash
open -a Safari "http://neverssl.com"
```


### 清除 DNS 缓存

如果认证页面无法打开、域名解析异常，或者切换 Wi-Fi 后仍使用旧的 DNS 缓存，可以在 macOS 终端中依次执行：

```bash
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

- 第一条命令清除系统目录服务缓存。
- 第二条命令向 mDNSResponder 发送 HUP 信号，刷新 DNS 解析缓存。
- `sudo` 需要管理员权限，输入密码时终端不会显示字符，这是正常现象。

执行后重新连接 Wi-Fi，再访问上面的 HTTP 网络检测网址。

## Windows 快捷命令

### 清除 DNS 缓存

以管理员身份打开命令提示符（CMD）或 PowerShell，执行：

```cmd
ipconfig /flushdns
```

该命令清除 Windows 系统的 DNS 客户端解析缓存，相当于 macOS 上刷新 DNS 缓存的操作。

### 重新获取 IP 地址（DHCP）

如果连接 Wi-Fi 后无法正常获取 IP 地址，且网络使用 DHCP 自动分配地址，可以在管理员命令提示符中依次执行：

```cmd
ipconfig /release
ipconfig /renew
```

- `ipconfig /release`：释放通过 DHCP 获取的 IPv4 地址。
- `ipconfig /renew`：重新向 DHCP 服务器申请 IPv4 地址。

> [!WARNING]
> 不指定网络适配器时，上述命令可能影响多个启用 DHCP 的网络适配器，并短暂中断网络连接。正常获取 IP 地址时，无须执行这两条命令。

### 手动触发网络认证

在命令提示符（CMD）中执行以下任意一条命令，通过默认浏览器打开 HTTP 检测网址：

```cmd
start "" "http://www.msftconnecttest.com/redirect"
```

```cmd
start "" "http://neverssl.com"
```

## DNS 缓存清理命令速查

| 操作系统 | 命令 |
| --- | --- |
| macOS | `sudo dscacheutil -flushcache`，随后执行 `sudo killall -HUP mDNSResponder` |
| Windows | `ipconfig /flushdns` |

> [!NOTE]
> 清除 DNS 缓存不会修改 DNS 服务器设置，也不会解除网络认证限制。如果故障来自代理、VPN、DHCP 或 Portal 服务器本身，仍需针对相应原因排查。
