# 私人投票：开通、查看与管理

## 当前状态

表单和后台代码已准备，尚未部署后台。`vote-config.js` 的地址为空时，网站显示“暂未开放”，不能提交。GitHub Pages 继续托管前台；Cloudflare Workers 接收提交，D1 私人数据库保存记录。没有连接 Cloudflare 账号，因此目前无法代你在账号下创建服务。

这是昵称支持记录，不是实名选举。访客可填写真实姓名或昵称，提交前必须主动勾选同意。页面公开区不展示名单，也没有读取名单的 API。只有能访问你 Cloudflare 账号的人能通过 D1 后台查看数据库；Cloudflare 作为托管服务也会处理数据。

## 1. 开通 Cloudflare 后台

需要一个你自己的 Cloudflare 账号。以下命令在你电脑的 PowerShell 中执行，首次 `npx` 使用时会提示从 npm 安装官方 Wrangler。登录过程在浏览器中由你完成，不需要把密码或密钥发给我。

```powershell
cd D:\TianchengWeb\backend
npx wrangler login
npx wrangler d1 create tiancheng-votes
```

命令输出新数据库 ID。将该 ID 填入 `backend/wrangler.jsonc` 的 `database_id`，替换 `REPLACE_WITH_YOUR_D1_DATABASE_ID`。`ALLOWED_ORIGIN` 保持为 `https://mtcofcentury.github.io`，不加结尾斜杠。这里的 ID 不是访问密码，前台无需任何后台管理密钥。

接着初始化数据库并部署：

```powershell
npx wrangler d1 execute tiancheng-votes --remote --file=./schema.sql
npx wrangler deploy
```

成功后得到类似 `https://tiancheng-private-votes.YOUR-SUBDOMAIN.workers.dev` 的 Worker 地址。将该地址填入网站根目录 `vote-config.js`：

```javascript
export const VOTE_API_URL = 'https://tiancheng-private-votes.YOUR-SUBDOMAIN.workers.dev';
```

用实际返回的地址替换示例，不要加 `/votes` 或结尾斜杠。网站脚本会自动添加 `/votes`。

## 2. 更新 GitHub Pages

上传更新后的 `index.html`、`style.css`、`script.js`，以及新增的 `vote.js` 和 `vote-config.js`。保留原有 `assets`、`.nojekyll` 等文件。Worker 的源代码可以存入仓库，但 Pages 不会运行它；需要上述独立部署。

页面需要通过 HTTP/HTTPS 打开，不能通过双击 `file://` 测试 ES modules。真实提交应在部署的 `https://mtcofcentury.github.io` 页面测试，因为后台只允许这个网站的浏览器来源。

## 3. 你在哪里查看谁投过票

登录 Cloudflare 后台 → **Workers & Pages / Storage & databases → D1 → tiancheng-votes → Console**，执行：

```sql
SELECT id, nickname, created_at FROM votes ORDER BY id DESC;
```

这里只在你已登录的账号后台展示。你可看到姓名或昵称以及 UTC 提交时间。不要把查询结果发布到 GitHub 或网站。

如果需要删除某条记录，先查询确认其 `id`，然后在私人后台执行（将 123 换成对应记录的 ID）：

```sql
DELETE FROM votes WHERE id = 123;
```

## 4. 上线验收

1. 未填昵称或未勾选同意时，提交应被阻止。
2. 填昵称并同意后提交，页面显示已保存。查询数据库应出现一条记录。
3. 同一浏览器再次提交，页面应显示已记录，数据库不新增第二条。
4. 断网提交时应显示无法确认，不能显示已保存；恢复网络后可以重试。
5. 浏览器访问 Worker 的 `/votes` 地址应看不到名单。服务只开放提交，不提供名单查询或公开统计。

## 数据与边界

- 数据库保存昵称、UTC 时间、同意文案版本，以及随机浏览器 ID 的 SHA-256 哈希。不保存邮箱、IP 地址或指纹；托管平台仍可能有自身的访问日志。
- 浏览器本地只保存随机 ID，不保存昵称。数据库的唯一约束避免同一浏览器重复保存，也避免网络重试造成重复。
- 这不验证身份。不同人使用同一浏览器会共用一次机会；清除网站存储、更换浏览器或设备可以再次提交。相同昵称允许出现，因为不同人可能同名。
- 来源检查限制正常浏览器跨站提交，不是身份认证或完整的防机器人措施。需要更强防刷时，可以后续加入 Turnstile 或登录验证。
- 名单仅通过你的 Cloudflare 账号访问。账号权限应由你管理，不要在前台放置任何管理密钥。
- 不需要继续保留记录时，可在私人后台删除。若访客希望撤回记录，可通过你已有的联络方式告知昵称和大致提交时间，再由你核对删除；当前没有公开的联系地址或自助删除入口。

官方参考：

- https://developers.cloudflare.com/d1/get-started/
- https://developers.cloudflare.com/d1/tutorials/build-an-api-to-access-d1/
- https://developers.cloudflare.com/workers/wrangler/commands/workers/
