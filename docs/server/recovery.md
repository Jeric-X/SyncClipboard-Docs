---
outline: [2, 3]
---

<script setup>
import ServerScreenshot from '../.vitepress/theme/ServerScreenshot.vue'
</script>

# 密码重置

> [!NOTE]
> 重置密码后，必须先使用临时密码登录网页并设置新密码，才能使用同步功能。

## 普通用户

站长可以在用户管理页面重置其他用户的密码，重置后将临时密码发给本人。

## 站长 {#reset}

重置站长密码会同时生成新的用户名，原有数据和设置会保留。

### 桌面内置服务器

开启内置服务器后，在「服务器 → 服务器管理」中点击「重置凭据」并确认。离开页面前记下新用户名和临时密码。

<ServerScreenshot name="recovery" alt="内置服务器管理中的重置凭据按钮" :width="700" :height="126" />

### 独立服务器

1. 停止服务器。
2. 在服务器数据目录（`appsettings.json` 所在目录）下创建空文件 `reset-password`，不加扩展名。
3. 启动服务器，在终端查看新用户名（`Reset username`）和临时密码（`Temporary password`）。
