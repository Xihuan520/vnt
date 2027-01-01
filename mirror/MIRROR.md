# vnt 完整镜像归档

- 上游仓库：https://github.com/vnt-dev/vnt
- 镜像仓库：https://github.com/Xihuan520/vnt
- 归档生成时间：2027-01-01 15:51:17 UTC
- 上游默认分支：`main`
- 上游 HEAD：`eacf686f9be25d839242f03ac97238d83c48b638`
- 镜像归档 Release：https://github.com/Xihuan520/vnt/releases/tag/mirror-archive-20270101-233222

## 已保留内容

- Git 提交总数（含全部可达引用）：**959**
- 分支：**7**；标签：**59**；PR 引用：**61**
- Issue：**181**；PR：**58**；评论、时间线、Review、Review 评论、改动文件和提交均已导出。
- 外部链接：**12560**；成功下载的可识别附件：**1019**；失败：**8**。
- Wiki：`上游无可用 Wiki 或已关闭`。
- GitHub Actions 运行记录、工作流定义和可取得的日志已保存。
- 归档 Release 包含 Git Bundle、源码包、完整元数据包、SHA256 校验和与机器可读验证报告。

## 目录

```text
mirror/github/           # 仓库、Release、标签、分支、Actions 等 API 元数据
mirror/issues/           # Issue 正文、评论和时间线
mirror/pulls/            # PR 正文、评论、Review、文件和提交
mirror/attachments/       # 可直接下载的图片、文档、压缩包和 Release 附件
mirror/wiki/             # Wiki Git 历史（如存在）
mirror/external-urls.json # 源码中提取的全部外部 URL
mirror/INDEX.md          # Issue/PR 总索引
mirror/scripts/          # 可复跑的自动化脚本
```

## 复跑与校验

```bash
python3 mirror/scripts/vnt_full_github_mirror.py \
  --up vnt-dev/vnt --target Xihuan520/vnt --repo vnt \
  --run-root /home/user
sha256sum -c SHA256SUMS.txt
git bundle verify <bundle-file>
```

## 边界与失败记录

本镜像不在线创建或改写上游 Issue/PR；协作数据以 JSON、补丁和 Git 引用形式归档。
若附件因上游删除、签名过期、权限不足或第三方限流无法取得，会保留 URL、HTTP 错误和失败清单，不会伪造文件或删除既有归档。

### 本次抓取失败/不可用项

- `attachment:https://deepwiki.com/badge.svg`：  0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0     0    0     0    0     0      0      0 --:--:--  0:00:01 --:--:--     0
  0     0    0     0    0     0      0      0 --:--:--  0:00:02 --:--:--     0
  0     0    0     0    0     0      0      0 --:--:--  0:00:03 --:--:--     0
  0    91    0     0    0     0      0      0 --:--:--  0:00:04 --:--:--     0
curl: (22) The requested URL returned error: 503
- `attachment:https://github.com/lbl8603/vnt/assets/29120060/9120edd2-fc12-4fd1-80c0-bd5057bb2da2`：% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0

  0     9    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
curl: (22) The requested URL returned error: 404
- `attachment:https://github.com/rustp2p/musl-cross/releases/download/0.0.1/$MUSL_URI.tgz`：% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0     9    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
curl: (22) The requested URL returned error: 404
- `attachment:https://mjmwired.net/kernel/Documentation/networking/tuntap.txt`： : HTTP error. Will retry in 1 seconds. 1 retries left.

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0     0    0     0    0     0      0      0 --:--:--  0:00:01 --:--:--     0
  0     0    0     0    0     0      0      0 --:--:--  0:00:02 --:--:--     0
  0     0    0     0    0     0      0      0 --:--:--  0:00:03 --:--:--     0
  0    91    0     0    0     0      0      0 --:--:--  0:00:04 --:--:--     0
curl: (22) The requested URL returned error: 503
- `attachment:https://musl.cc/$MUSL_URI.tgz`：% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0   146    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
curl: (22) The requested URL returned error: 404
- `attachment:https://raw.githubusercontent.com/lbl8603/vnt/dev/documents/img/ssh.jpg`：% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0    14    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
curl: (22) The requested URL returned error: 404
- `attachment:https://raw.githubusercontent.com/lbl8603/vnt/main/documents/img/ssh.jpg`：% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0    14    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
curl: (22) The requested URL returned error: 404
- `attachment:https://raw.githubusercontent.com/vnt-dev/vnt/main/documents/img/ssh.jpg`：% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0    14    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
curl: (22) The requested URL returned error: 404

## 许可证

上游许可证：**Apache-2.0**；源码与历史的版权归属原作者，详见上游 `LICENSE`。

## 最终镜像提交

`6ead1cd1eed4371621141837806a0116d8125bd9`
