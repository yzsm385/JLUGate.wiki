🌐 [中文](Home) · [English](Real-Device-Test.en)

# 🧪 真机验证

> 这只能在那台插着校园网线的 Mac 上做。开发机（环境 A）只做编译、单测、模拟网关；这份流程假设你坐在**那台有校园网的有线 Mac**（环境 B）前。

## 0. 准备

```bash
# 在开发机上打包 universal 二进制，拷到真机
make release-probe
#   → .build/apple/Products/Release/jlugate-probe
lipo -info .build/apple/Products/Release/jlugate-probe
```

真机只需要这一个二进制 + 一个终端窗口，**不需要装 Xcode**。

## 1. 先做只读诊断（3 秒，不影响上网）

```bash
./jlugate-probe --interfaces
./jlugate-probe --route-check
```

要确认四件事：

| 看什么 | 期望 | 不对的话 |
|---|---|---|
| 有线口的 MAC | 与学校平台登记的一致 | 换卡/换口后要重新登记 |
| `ConfigMethod` | `Manual` | 是 DHCP 就必须先改手动，否则认证必失败 |
| 路由出口 | 物理口（`en7` 之类） | 是 `utunN` → 代理接管了校园网段 |
| 默认网关 | 你档案里那个 | 不一致说明网络参数抄错了 |

再补三条原始命令（结果贴回时更有说服力）：

```bash
sudo lsof -nP -iUDP:61440     # 谁占着认证端口
arp -an | grep 10.100.61.3    # 网关 ARP 在不在
scutil --dns | grep nameserver | head -5
```

## 2. 判链路（发 1 个 challenge，不认证）

```bash
./jlugate-probe --detect
```

## 3. 登录 + 保活

```bash
./jlugate-probe --login \
    --account <学号> --password <密码> --mac <登记MAC> --seconds 60
```

## 判定标准

**能登录、能撑 10 分钟不掉线** ✅。

把终端输出和 `tcpdump -i en7 -n "udp port 61440"` 的抓包贴回来就行。完整流程见 [docs/runbook.md](https://github.com/yzsm385/JLUGate/blob/main/docs/runbook.md)。

> ⚠️ 贴日志和抓包前**记得脱敏**——别贴明文密码、别贴原始学号。脱敏规则见 [SECURITY.md](https://github.com/yzsm385/JLUGate/blob/main/SECURITY.md)。
