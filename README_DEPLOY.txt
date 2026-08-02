================================================================================
  FIBERGEL (Hubei Union-Fiber Technology Co., Ltd.) 企业网站部署说明
================================================================================

版本日期：2026-07-21
部署大小：约 736 MB


【一、文件夹结构】

deploy-fibergel/
├── index.html                 首页
├── technology.html            技术页面
├── applications.html          应用领域页面
├── products.html              产品页面（含 9 大分类 31 个产品，PDF 规格书下载）
├── quality-control.html       质量控制页面
├── about.html                 关于我们页面
├── contact.html               联系我们页面
├── documents.html             文档下载页面（49 个 PDF 规格书表格）
├── ServiceWorker.js           浏览器 Service Worker
└── assets/
    ├── common/                公共资源（favicon 等）
    └── pages/
        ├── home/              首页资源（CSS/JS/图片）
        ├── technology/        技术页面资源
        ├── applications/      应用页面资源
        ├── products/          产品页面资源
        │   ├── product-images/    产品图片（31 张）
        │   ├── datasheets/        产品规格书 PDF（49 个）
        │   └── *.css / *.js      页面样式与脚本
        ├── quality-control/   质量控制页面资源
        ├── about/             关于我们页面资源
        └── contact/           联系我们页面资源


【二、部署方式】

方式一：Nginx（推荐）
--------------------------
1. 将 deploy-fibergel 文件夹内所有内容上传到服务器，例如：
   /var/www/fibergel/

2. Nginx 配置示例（/etc/nginx/sites-available/fibergel）：
   ```
   server {
       listen       80;
       server_name  your-domain.com;
       root         /var/www/fibergel;
       index        index.html;

       location / {
           try_files $uri $uri/ =404;
       }

       # 允许 PDF 文件下载
       location ~* \.pdf$ {
           add_header Content-Disposition 'inline';
       }

       # 静态资源缓存
       location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
           expires 30d;
           add_header Cache-Control "public, immutable";
       }
   }
   ```

3. 启用配置并重载：
   sudo ln -s /etc/nginx/sites-available/fibergel /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl reload nginx

方式二：Apache HTTPD
--------------------------
1. 将 deploy-fibergel 文件夹内容上传到：
   /var/www/html/fibergel/

2. 确保 .htaccess 或 VirtualHost 配置中 index.html 为默认首页

方式三：任何静态文件服务器
--------------------------
- Node.js:  npx serve deploy-fibergel -p 80
- Python:   python -m http.server 80 -d deploy-fibergel
- IIS:      在 IIS 中创建站点，物理路径指向 deploy-fibergel 文件夹
- Caddy:    caddy file-server --root deploy-fibergel

方式四：云平台一键部署
--------------------------
- 阿里云 OSS / 腾讯云 COS：上传整个文件夹，开启静态网站托管
- Vercel / Netlify：拖拽 deploy-fibergel 文件夹即可部署
- GitHub Pages：推送文件夹内容到仓库 gh-pages 分支


【三、页面导航】

所有页面顶部统一导航栏：

  Home | Technology | Applications | Products | Quality Control |
  About Us | Contact | Documents Download

每个页面对应链接：
  index.html          → Home（首页）
  technology.html     → Technology（技术）
  applications.html   → Applications（应用）
  products.html       → Products（产品，含 PDF 下载）
  quality-control.html→ Quality Control（质量控制）
  about.html          → About Us（关于我们）
  contact.html        → Contact（联系我们）
  documents.html      → Documents Download（文档下载）


【四、网站功能说明】

1. 产品页面 (products.html)
   - 9 大产品分类，Tab 切换浏览
   - 31 个产品，每个产品卡片含图片、名称、描述
   - 23 个收发器产品配有 "PDF Datasheet" 按钮，点击在新窗口打开规格书
   - 8 个材料类产品（光纤膏、绑扎纱等）无 PDF 规格书

2. 文档下载页面 (documents.html)
   - 49 个 PDF 规格书按类别表格罗列
   - 点击文件名在新窗口打开 / 下载 PDF

3. PDF 文件位置
   所有 PDF 存放在 assets/pages/products/datasheets/ 目录下，
   文件名格式：{类别}__{原始文件名}.pdf


【五、注意事项】

1. 网站为纯静态 HTML，无需 PHP/数据库等后端支持
2. 所有资源使用相对路径引用，可部署在任意子目录下
3. 页面基于 1200px 宽度设计，移动端有响应式适配（768px 断点）
4. 浏览器要求：现代浏览器（Chrome/Firefox/Safari/Edge 最新版）
5. PDF 文件可在浏览器中直接预览（现代浏览器内置 PDF 阅读器）


【六、SSL/HTTPS 配置（可选）】

推荐使用 Let's Encrypt 免费 SSL 证书：
  sudo apt install certbot python3-certbot-nginx
  sudo certbot --nginx -d your-domain.com


================================================================================
如有部署问题，请联系技术支持。
================================================================================
