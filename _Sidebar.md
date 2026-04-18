# CSL-2026-0008-0412

> [!IMPORTANT]
> ## CVSS - 3.1：7.4 (High)
>
> ### `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:N/I:N/A:H`
> 影响版本：V1.15.31.3042 之前版本

## 问题描述：

域名拦截规则仅匹配二级域名（如 `example.com`），未匹配三级及以上子域名（如 `xxx.example.com`）。攻击者可通过注册或使用子域名绕过网站访问限制，访问本应被拦截的内容。

## 问题来源：[ClassScreenLock V1.15.31.3042 发布说明](https://github.com/ClassScreenLock/ClassScreenLock/releases/tag/V1.15.31.3042)