# 极简记账 - 部署与打包成 App 指南

## 一、先部署到公网（换网络、换设备都能用）

部署后你会得到一个 **https://xxx.vercel.app** 这样的网址，手机在任何网络下打开这个网址都能用。

### 方式 A：Vercel（推荐，免费）

1. 打开 https://vercel.com ，用 GitHub 或邮箱注册并登录。
2. 点击 **Add New** → **Project**。
3. 若用 GitHub：先把自己的项目上传到 GitHub（新建仓库，把 `e:\MyFristAPP` 里的 `index.html` 和 `manifest.json` 上传上去），然后在 Vercel 里 **Import** 这个仓库，直接 **Deploy**。
4. 若不用 GitHub：在电脑上安装 Node.js 后，打开命令行：
   ```bash
   npm i -g vercel
   cd e:\MyFristAPP
   vercel
   ```
   按提示登录、一路回车，最后会给你一个 **https://你的项目名.vercel.app** 的链接。

### 方式 B：Netlify Drop（不用注册，拖拽上传）

1. 打开 https://app.netlify.com/drop
2. 把整个 **MyFristAPP** 文件夹（里面有 index.html 和 manifest.json）拖进页面。
3. 等几秒，会得到一个随机网址，例如 **https://随机名.netlify.app**。

---

记下你的公网网址，后面会用到。

---

## 二、做成真正的 App 后，还能继续改吗？

**可以。** 有两种情况：

| 方式 | 你改完代码之后 |
|------|----------------|
| **网站是“在线版”**（PWA Builder 打包成 TWA / 壳子打开网页） | 你只需**重新部署网站**（例如在 Vercel 再部署一次）。手机上的 App 下次打开时会自动加载新内容，**不用重新装 App**。 |
| **安装包是“离线包”**（网页被打进 apk 里） | 改完代码后需要**重新打包**生成新的 .apk，再安装到手机替换旧版。 |

推荐：用 **PWA Builder 生成 Android 包** 时，选「打开你的网址」那种方式，这样你以后只改网站、重新部署即可，App 里看到的就是最新版。

---

## 三、Android：生成 .apk 安装包

1. 先完成「一、部署到公网」，得到你的 **https://xxx.vercel.app**（或 Netlify 网址）。
2. 打开 https://www.pwabuilder.com
3. 在输入框里填你的**公网网址**，点击 **Start**。
4. 等检测通过后，点击 **Package for stores** 或 **Build My PWA**。
5. 选择 **Android**，按提示下载生成的 **.apk**。
6. 把 .apk 传到手机安装（或用数据线、微信/QQ 发给自己），在 Android 上安装即可。

之后你修改代码并重新部署网站后，若当时选的是「在线打开网址」的打包方式，Android App 打开时会自动用新网站，无需重新装 App。

---

## 四、iPhone：两种用法

| 方式 | 做法 | 换网络能否用 |
|------|------|--------------|
| **添加到主屏幕** | 用 Safari 打开你的**公网网址** → 分享 → **添加到主屏幕**。桌面会出现图标，像 App 一样用。 | ✅ 可以（任何网络都能打开） |
| **上架 App Store** | 需要 Mac 电脑 + 苹果开发者账号（约 $99/年）+ Xcode，用 Capacitor 等把网页打包成 iOS 应用再提交审核。 | ✅ 可以 |

没有 Mac 或不想付费的话，用 **Safari 添加到主屏幕 + 公网网址** 就够用，换网络也能用。

---

## 五、总结

1. **方法一（添加到主屏幕）**：用**公网网址**（如 https://xxx.vercel.app）在手机浏览器打开，再「添加到主屏幕」。**换一个网络也可以继续使用**，因为不再依赖 192.168.x.x。
2. **方法二（做成 App）**：先按「一」部署到公网，再用 PWA Builder 做 Android .apk；iPhone 用同一公网网址「添加到主屏幕」或走 App Store 打包。
3. **做成 App 后还可以继续修改**：改完代码后重新部署网站（或重新打包），即可更新；若 Android 用的是「在线壳子」方式，只需更新网站，不必重新装 App。
