# Tyme4kt [![Kotlin](https://img.shields.io/badge/kotlin-2.5.0-blue.svg?logo=kotlin)](http://kotlinlang.org)

Tyme4kt 是一个 Kotlin Multiplatform 日历库，支持公历、农历、藏历、回历，以及节气、月相、干支、生肖、星座和法定假日等。

## 项目由来

本项目派生自 6tail 的 [Tyme4kt](https://github.com/6tail/tyme4kt)。我曾向上游提交添加 Kotlin/JS target 的 PR，上游未采纳，因此创建了这个分支继续维护 JS 支持。最近在研究 Kotlin Toolchain，也借此机会把项目的构建从 Gradle 迁移到了 Kotlin Toolchain。

目前的目标平台包括 Android、JVM、iOS 真机（ARM64）、iOS 模拟器（ARM64）、Kotlin/JS 和 Kotlin/Wasm（`wasmJs`）。

## 从源码构建

在仓库根目录使用随项目提供的 Kotlin Toolchain 脚本。Windows 下将命令中的 `./kotlin` 替换为 `kotlin.bat`。

```sh
./kotlin build --platform=js
./kotlin test --platform=jvm
```

GitHub Actions 会在推送分支或更新 PR 时运行 `./kotlin test`。参见[测试工作流](.github/workflows/test.yml)。

## 发布与依赖

推送 `v<主版本>.<次版本>.<修订号>` 格式的 Git 标签后，GitHub Actions 会构建、签名并发布所有目标平台的产物。发布版本取自标签，例如 `v1.5.2` 对应 `io.github.ananliangliang:tyme4kt:1.5.2`。发布后，使用方可在 Gradle 仓库配置中启用 `mavenCentral()`。参见[发布工作流](.github/workflows/publish.yml)和[模块配置](module.yaml)。

首次发布前，在 [Central Portal](https://central.sonatype.com/) 验证 `io.github.ananliangliang` 命名空间并生成 User Token。将签名公钥上传到 [Maven Central 支持的公钥服务器](https://central.sonatype.org/publish/requirements/gpg/)，然后在 GitHub 仓库的 **Settings → Secrets and variables → Actions** 中添加以下 Repository Secrets。

| Secret | 值 |
| --- | --- |
| `MAVEN_CENTRAL_USERNAME` | Central Portal User Token 的用户名 |
| `MAVEN_CENTRAL_PASSWORD` | Central Portal User Token 的密码 |
| `MAVEN_CENTRAL_SIGNING_KEY` | `gpg --armor --export-secret-keys <KEY_ID>` 导出的 ASCII 格式私钥 |
| `MAVEN_CENTRAL_SIGNING_KEY_PASSPHRASE` | 私钥口令，未设口令时可省略 |
| `MAVEN_CENTRAL_SIGNING_KEY_ID` | 签名密钥 ID，有多个可用的签名子密钥时填写 |

确认待发布提交的测试通过后，创建并推送标签。

```sh
git tag -a v1.5.2 -m "Release 1.5.2"
git push origin v1.5.2
```

也可以将构建产物发布到本地 Maven 仓库。

```sh
./kotlin publish mavenLocal
```

本地发布后，在使用 Gradle 的 Kotlin Multiplatform 项目中启用 `mavenLocal()`，并在 `commonMain` 的依赖中加入以下坐标。

```kotlin
implementation("io.github.ananliangliang:tyme4kt:1.5.2")
```

## 示例

```kotlin
import com.tyme.solar.SolarDay

fun main() {
    val solarDay = SolarDay.fromYmd(1986, 5, 29)

    println(solarDay)                   // 1986年5月29日
    println(solarDay.getLunarDay())      // 农历丙寅年四月廿一
    println(solarDay.getRabByungDay())   // 第十七饶迥火虎年四月廿一
    println(solarDay.getHijriDay())      // 1406年赖买丹月20日
}
```

## 文档与许可

日历功能和 API 用法可参考 [Tyme 上游文档](https://6tail.cn/tyme.html)。本项目沿用 [MIT 许可证](LICENSE)。

## 致谢

- 感谢 6tail 开发和维护 Tyme4kt。
- 感谢许剑伟老师分享寿星天文历，节气算法引自 [寿星天文历](https://github.com/sxwnl/sxwnl)。
- 感谢 stonelf 分享藏历数据，数据引自 [stonelf/zangli](https://github.com/stonelf/zangli)。
