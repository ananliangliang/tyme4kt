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

## 发布与依赖

后续计划以自己的 Maven group ID `io.github.ananliangliang` 发布。当前的发布配置见 [`module.yaml`](module.yaml)，可先将构建产物发布到本地 Maven 仓库。

```sh
./kotlin publish mavenLocal
```

本地发布后，在使用 Gradle 的 Kotlin Multiplatform 项目中启用 `mavenLocal()`，并在 `commonMain` 的依赖中加入以下坐标。

```kotlin
implementation("io.github.ananliangliang:tyme4kt:1.5.2-kotlin-toolchain")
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
