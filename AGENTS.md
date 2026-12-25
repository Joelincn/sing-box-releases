# sing-box-releases — Mustang Build 发布仓

上游源码: Joelincn/sing-box (fork reF1nd/sing-box，含 DNS round_robin)
本仓只做构建发布，不写核心逻辑。

版本号格式: `{主版本}-Mustang.{修订号}` 如 `1.14.0-Mustang.1`
构建环境: Go 1.27.5, tags 来自 `release/DEFAULT_BUILD_TAGS*`, NDK r28, Java 17

常用命令:
- 触发构建: `gh workflow run build-daily-use.yml --repo Joelincn/sing-box-releases -f version=1.14.0-Mustang.1 -f build_windows=true -f build_linux_arm64=true -f build_android=true`
- 看进度: `gh run watch --repo Joelincn/sing-box-releases`
- 查发布: `gh release list --repo Joelincn/sing-box-releases`
- 同步上游改动只改 `.github/workflows/build-daily-use.yml`

本地只有 Go 1.22.2，本地只做 `check` 和脚本改动，重编译一律走 Actions。
大二进制 *.apk/*.tar.gz 不要读进上下文。
