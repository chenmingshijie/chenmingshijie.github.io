# edupulse.cc 主站源码

家庭博弈学总门户 `edupulse.cc` 的静态站点源码。纯 HTML + 图片，无构建步骤、无后端、无统计代码。

## 结构

```
index.html    首页（单文件，CSS 内联在 <style> 中）
assets/       图片：门光、一张桌、路径图、十张卡面
```

## 部署

两处同时上线，内容必须一致：

1. **主站**：服务器 `aliyun`（8.217.29.149）的 `/var/www/edupulse.cc/`，nginx 站点配置 `edupulse-main`。
   更新方式：改完本地 → `scp` 上传 `index.html` 与 `assets/` → 权限 `www-data:www-data`。
2. **GitHub Pages 镜像**：`https://chenmingshijie.github.io/`
   仓 `chenmingshijie/chenmingshijie.github.io`，`main` 分支根目录直接发布，无构建步骤。
   更新方式：本地 commit → `git push origin main`，一分钟内自动生效。

改完一处记得推另一处，两边页面要能逐字对上。

## 口径

- 四条线：底册（内参）→ 工具（十张卡）→ 边界（七条不做的事）→ 开源（公开仓库可查）。
- 授权：工具卡与站点页面 CC BY-NC-SA 4.0；**书稿正文著作权全部保留，不在授权范围内**（为正式出版留权）。
- 页脚必须保留：边界（非临床诊断）、隐私（无统计无 Cookie）、授权、© 版权行。
- 配色：纸底 `#F7F1E3`，正文 `#241F1A`，品牌赭红 `#8C4A3F`。

## 备份

E 盘同步盘 `E:\BaiduSyncdisk\个人随笔\外网访问服务\_备份_代码仓库\09_主站_edupulse.cc.bundle` 为异地副本（git bundle，单文件）。

---

宸铭视界 · 破壁小海马