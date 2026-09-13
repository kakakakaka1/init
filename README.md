source <(curl -sL https://raw.githubusercontent.com/kakakakaka1/init/main/init.sh)
source <(curl -sL https://raw.githubusercontent.com/kakakakaka1/init/refs/heads/main/claude.sh)

bash <(curl -sL https://raw.githubusercontent.com/kakakakaka1/init/refs/heads/main/kejilion_no_tracking.sh)

## SSH 端口怎么改

`init.sh` / `init_no_clash.sh` 的 SSH 端口现在是**变量驱动**，默认 50000，只需改一处：

```bash
# 想用 22 端口（例如给 GitLab 的 git-over-ssh 让路）
SSH_PORT=22 bash init_no_clash.sh
```

脚本会把同一个值同时写进 `sshd_config` 的 `Port` 和 `fail2ban jail.local` 的 `port`。
**这两个必须一致** —— 否则 fail2ban 会把封禁规则打在没人监听的端口上，
日志里显示"已封禁 N 个 IP"但实际一个攻击者都没挡住。


一键下载 curl wget telnet iperf3 然后 bbr内核调优  然后安装233boy的singbox 会自动新建一个 ss 128gcm 密码都是固定的端口是19999  然后下载安装snell 端口20000  这个密码不固定 然后就是 安装gost一键转发脚本

问就是自己用 
