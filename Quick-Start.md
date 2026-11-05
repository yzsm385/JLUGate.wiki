🌐 [中文](Home) · [English](Quick-Start.en)

# 🚀 快速开始

## make 命令

```bash
make test            # 193 条单元测试（编码器黄金向量 + 状态机 + 通道 + 探针/选路/网页认证/路由守卫）
make self-test       # 对 127.0.0.1 的模拟网关跑 challenge → 登录 → 保活 全流程
make portal-self-test# 对 127.0.0.1 的模拟门户跑 302 → 登录页 → POST → 204
make ci              # 上面三件 + 隐私扫描（和 GitHub Actions 跑的一致）
make dump-login      # 离线打印 342 字节登录包，人工核对偏移
```

## 只读诊断（不改任何系统状态，随时能跑）

```bash
swift run jlugate-probe --interfaces     # 网卡 / MAC / IPv4
swift run jlugate-probe --route-check    # 10.100.61.3 的出口是不是被 TUN 接管、ConfigMethod 是不是 Manual
swift run jlugate-probe --detect         # 只判定走哪条链路（发 1 个 challenge，不认证；真机用）
swift run jlugate-probe --net-detail     # 网口 / 路由 / DNS / VPN 快照，每个字段都带一句白话解释
swift run jlugate-probe --ping           # 网关、公网延迟（直连 vs 默认出口含 VPN）
swift run jlugate-probe --speed          # 下载测速（直连 vs VPN）
```

> 这些命令都是**只读**的，不会改系统状态，随时能跑。
