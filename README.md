# 全勤抽奖抓球机

前台全勤抽奖专用单文件抓球机（100% 中奖、20 颗球盲抓、内置 411 位学员名单打字联想）。

## 网页链接
- GitHub Pages（可直接在前台平板打开）：https://liiqy.github.io/attendance-claw-machine/
- 仓库地址：https://github.com/LIIqy/attendance-claw-machine
- 内网 Gitea 仓库：https://git.qonnwolf.com/xiaoq/attendance-claw-machine

> `index.html` 只是跳转到 `全勤抽奖抓球机.html` 的网页入口；真正的程序是 `全勤抽奖抓球机.html`，单文件自包含，可直接双击离线运行，不依赖任何其他文件。

## 老师使用说明
1. 首次进入后台（右上角「老师后台」），初始密码 **1234**，首次登录会要求设置新密码，请牢记。
2. 在后台可修改每个球位的显示号码、奖品名称、图片（支持上传自定义图片），以及勾选是否「可抽」。
3. 某奖品发完后取消其「可抽」勾选，其余可抽号码会自动均分 100% 中奖概率，球池始终保持 20 颗球。
4. 建议每次调整后点「导出备份」保存一份 JSON；换设备或换浏览器时先用「导入备份」恢复（中奖记录与设置保存在本机浏览器 localStorage 中，不会自动跨设备同步）。
5. 后台 5 分钟无操作会自动锁定，防止前台无人值守时被误改。

## 同步到两个仓库
```bash
git push            # 推送到 GitHub（默认 origin）
git push gitea main # 推送到内网 Gitea
```
