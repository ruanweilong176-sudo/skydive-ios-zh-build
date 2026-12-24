# Skydive 中文版 IPA 构建

为 JuanQuenga/skydive-ios（Apache-2.0，见 UPSTREAM-LICENSE.txt）做简体中文
界面汉化，并编译成免费 Apple 账号可签名的未签名 IPA。

- 汉化：`patch_zh.py` 对用户可见界面文案做精确整串替换（约 290 处），
  不改逻辑、协议字段和给模型的提示词。
- 免费账号补丁：复用 moabd58/skydive-ios-build 的
  `patch_free_account.py`（构建时克隆其仓库执行，不复制其代码）：
  移除内置 packet-tunnel 扩展与 Network Extension 权限，
  bundle ID `com.moabd58.skydive`，靠外部回环 VPN
  （LocalDevVPN / Clash Mi loopback2）提供 10.7.0.1 路由。
- 编译：GitHub Actions `xcode-27` runner，上游锁定提交
  `10456012c84261a648005dc594c07bde4c5a5370`（v0.30.0 build 76），
  产物 `Skydive-zh-unsigned.ipa` 发布为本仓库 Release。

安装：全能签以自己的免费 Apple ID 签名（7 天有效），iOS 27 +
开发者模式；与英文版同 bundle ID，可覆盖安装保留配对/登录。
仅界面汉化，不含中文输入与 CarPlay。非官方项目，需要有
Skydive 权限的 ChatGPT 账号。

重试说明：run #1 因 xcode-27 runner 未抢到而失败（非代码问题），本次推送触发重新编译。
