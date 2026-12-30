# A站广告号名单

A 站（AcFun）广告号 uid 黑名单，由 acfun_momo 插件自动举报广告时收集。

- `ad-accounts.json`：`{"updatedAt": 毫秒时间戳, "accounts": {"<uid>": {"name": "...", "reason": "广告评论", "at": 毫秒时间戳}}}`

每天 23:00 左右更新一次。插件在启用时、登录时会拉一次这份名单；登录或发评论时会对比账号 uid，命中名单里的 uid 就禁用。
