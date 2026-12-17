# My Shoe Shop / 我的鞋店

Shoes and clothes showcase. Bilingual (English / 中文), photo zoom, search,
categories, lazy loading (24 at a time, supports up to ~500 groups).
鞋衣服展示站，中英文切换，照片放大，搜索分类，一次加载24组，支持约500组。

## Website / 网站地址

After GitHub Pages is enabled:
https://youmeng00000.github.io/shoes-shop/

Admin / 后台:
https://youmeng00000.github.io/shoes-shop/admin/

## Enable GitHub Pages / 开启网站（只需一次）

1. Open the repo on GitHub: https://github.com/youmeng00000/youmeng520520
2. Click **Settings** (top right of the repo).
3. Left menu: **Pages**.
4. Source: **Deploy from a branch**. Branch: **main**, folder: **/ (root)**. Click **Save**.
5. Wait 1-2 minutes, refresh. The site address appears at the top.

中文：打开仓库 → Settings → 左边 Pages → Source 选 Deploy from a branch →
Branch 选 main、文件夹 / (root) → Save → 等1-2分钟刷新。

## Admin login limit / 后台登录限制（如实说明）

Decap CMS (`/admin/`) needs an OAuth proxy service to log in with GitHub
on GitHub Pages. This repo does NOT include that proxy, so the admin
Login button will NOT work until a proxy is set up
(see commented `base_url` in `admin/config.yml`).

Decap 后台在 GitHub Pages 上登录需要 OAuth 代理服务，这个仓库没配，
所以后台暂时登录不了。不要以为点登录就能用。

## Backup way to add products (no OAuth) / 备用加商品（不用后台登录）

1. Compress photos first (each photo under ~300KB is best; 500 groups
   of big photos will fill the repo and load slowly).
2. On GitHub, open the `images` folder → **Add file → Upload files** →
   pick the photos → **Commit changes**.
3. Open `data/products.json` → pencil icon (Edit) → copy one product
   block `{ ... }`, paste it, change title/price/sizes, and put photo
   paths like `"images/your-photo.jpg"` in `photos`.
4. **Commit changes**. Wait 1-2 minutes, the website updates itself.

中文大白话：
1. 照片先压缩，一张300KB以内最好。
2. GitHub 打开 images 文件夹 → Add file → Upload files → 选照片 → Commit changes。
3. 打开 data/products.json → 点铅笔编辑 → 复制一整块商品，改名字价格尺码，
   photos 里写 "images/照片文件名.jpg"。
4. 点 Commit changes，等1-2分钟网站自动更新。

## Rules / 注意

- Only sell unbranded / your own products. No counterfeit brands.
- 只卖无牌或自己的货，不要卖仿牌，会被封。
- Do not put your phone number in public files unless you accept
  strangers contacting you.
