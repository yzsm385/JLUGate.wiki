🌐 [中文](Home) · [English](Privacy.en)

# 🔒 隐私与安全

## Fixtures 脱敏

仓库里的 `Fixtures/` 已经**全部脱敏**（合成账号、保留地址、重算摘要），可以公开。

## 凭据存放

真实凭据和原始抓包只放在 `local/PRIVATE.md`：被 `.gitignore` 排除，而且 `.git/hooks/pre-commit` 会拦下误提交。

## 不入库的东西

- 任何 `*.pcap` / `*.har` 都不入库。
- 任何真实学号、密码、MAC、主机名不入库。

## 隐私扫描

推送前跑 `./scripts/privacy-scan.sh`——它会扫仓库里有没有真实抓包、MAC、学号、私有 IP。

## 发布流程

详见 [docs/PUBLISH.md](https://github.com/yzsm385/JLUGate/blob/main/docs/PUBLISH.md)。

## 给开发者的底线

1. 🚫 **开发机不做任何真实联网验证**。不认证、不抓校园网的包；唯一允许的"联网"是跟 `127.0.0.1` 上的模拟网关说话。
2. 📐 **报文只能照 [docs/CHECKLIST.md](https://github.com/yzsm385/JLUGate/blob/main/docs/CHECKLIST.md) 里的偏移填**，不许自创字段。偏移和抓包对不上时，以抓包为准。
3. 🔍 **先怀疑环境，再怀疑凭据**。接口、MAC、DHCP、路由任何一项不对，都不发认证包。

详见 [SECURITY.md](https://github.com/yzsm385/JLUGate/blob/main/SECURITY.md)。
