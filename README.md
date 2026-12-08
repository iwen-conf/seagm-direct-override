# SEAGM 直连分流（Stash 覆写）

让 `member.seagm.com`、`seagm.com` 及相关 CDN / API 域名在 Stash 中直连（`DIRECT`），不走代理，并归类到 Stash 覆写的 **「分流」** 分类下。规则写在覆写插件中，订阅更新不会丢失。

## 下载与安装

导入地址优先使用 jsDelivr。GitHub raw（`raw.githubusercontent.com`）在国内经常拉取失败，Stash 会报「下载文件失败」。

### 方式一：Stash 远程覆写（推荐）

在 Stash 里：**覆写 → ＋ → 远程**，URL 填入下面这条文件地址：

```text
https://cdn.jsdelivr.net/gh/iwen-conf/seagm-direct-override@main/seagm-direct.stoverride
```

不要把 `link.stash.ws/...` 填进「远程覆写 URL」输入框。`link.stash.ws` 是给浏览器打开唤起 Stash 用的，填进输入框拿到的是网页而不是 YAML。

### 方式二：浏览器一键唤起安装

在 Safari / 手机浏览器中打开：

```text
https://link.stash.ws/install-override/cdn.jsdelivr.net/gh/iwen-conf/seagm-direct-override@main/seagm-direct.stoverride
```

### 备用：GitHub Raw 地址

```text
https://raw.githubusercontent.com/iwen-conf/seagm-direct-override/main/seagm-direct.stoverride
```

## 覆写内容

- **分类**：`category: 分流`（在 Stash 覆写列表中自动归入「分流」分组）
- **图标**：覆写列表使用 [SEAGM 官方 apple-touch-icon](https://cdn.jsdelivr.net/gh/iwen-conf/seagm-direct-override@main/icon.png)
- **前置直连规则**（插入到现有订阅 `rules` 最前面，优先于订阅自带规则）：
  - `DOMAIN-SUFFIX,seagm.com,DIRECT`（覆盖 `member.seagm.com`、`www.seagm.com`、`seagm.com` 等）
  - `DOMAIN-SUFFIX,seagmcdn.com,DIRECT`（覆盖 `seagm-media.seagmcdn.com` 等静态资源 CDN）
  - `DOMAIN-SUFFIX,seagm.io,DIRECT`（覆盖 `openapi.seagm.io` 等接口域名）

## 验证方法

1. 在 Stash 中启用「SEAGM 直连分流」覆写，并确认主模式为**规则模式**（Rule）。
2. 访问 `https://member.seagm.com/ucp/security/info`。
3. 在 Stash 的**连接 / 请求日志**里搜索 `seagm`，确认策略显示为：命中 `DOMAIN-SUFFIX,seagm.com,DIRECT` → `DIRECT`。
4. 若之前打开过页面且浏览器缓存了旧连接或旧结果，建议关闭标签页后重新打开；如浏览器开启了内置安全 DNS（DoH），建议改为使用系统 DNS 以免绕过 Stash 域名分流。

## 许可

MIT
