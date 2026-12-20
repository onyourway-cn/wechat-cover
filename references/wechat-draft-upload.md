# 替换公众号草稿箱封面（可选备忘）

整理自社交媒体 bot 2026-12 的实际操作记录。微信公众号后台接口是网页端非公开接口，可能随时变化；这份备忘只用于**替换已有草稿的封面**，且默认只保存草稿、**不群发不发表**。

## 前置：登录态

- 公众号后台登录态由本机浏览器（Quark）保存；需要从当前登录态实时读取 cookies，换出当前账号的 `token`、`user_name`、`ticket`。
- **不要把 cookie、token、ticket 写进技能文件、脚本或仓库**，每次运行时重新读取。
- 登录过期时接口会返回「登录超时」，需要让用户在浏览器里重新扫码登录后再继续。

## 1. 上传两版封面

封面图用素材上传接口：

- 路径：`cgi-bin/filetransfer?action=upload_material&f=json&scene=8&writetype=doublewrite&groupid=1...`（带上 `token` 等当前登录参数）
- 请求：multipart，文件字段名 `file`
- 响应：`content`（素材 file_id）与 `cdn_url`

分别上传 `cover-<编号>-235.png` 和 `cover-<编号>-11.png`，拿到两版的结果。

## 2. 更新草稿

- 路径：`cgi-bin/operate_appmsg?t=ajax-response&sub=update&type=77&token=...`（新建草稿用 `sub=create`）
- 表单字段是扁平化的：`AppMsgId`（更新时传草稿 ID）、`title0`、`author0`、`digest0`、`content0`、`sourceurl0`、`fileid0`、`cdn_url0`、`cdn_235_1_url0`、`cdn_1_1_url0`、`cdn_16_9_url0`、`cdn_url_back0` 等，再加 `req`、`data_seq`、`msg_index_id_list`。
- **必须同时给 2.35:1 和 1:1 两个封面 URL**（`cdn_235_1_url0` 与 `cdn_1_1_url0`）；只给一个会返回 `cover_check_info` 格式错误。
- 新建草稿成功返回草稿 ID；之后更新都带 `AppMsgId`。
- 保存后打开草稿编辑页回读标题和封面 URL，确认替换成功。

## 3. 安全边界

- 只保存到草稿箱，不点击发表；用户明确要求发表时才另说。
- 上传前用 `Read` 检查两版 PNG 尺寸分别为 1350×575 与 900×900，且画面无截断。
