# zContainer 打包经验台账

## 2026-12-14 GitHub Actions：Swift 类型歧义导致 Archive 失败

- **失败运行**：`49234263884`
- **失败阶段**：`Archive` → `CompileSwift`（target `LiveContainerSwiftUI`）
- **报错位置**：
  - `LiveContainerSwiftUI/Home/Style/HomeMetrics.swift`：除法运算符 `/` 类型歧义。
  - `LiveContainerSwiftUI/Home/Widgets/HomeWidgetResize.swift`：三角函数 `cos` 类型歧义。
- **根因**：源码在同一表达式中混用 `CGFloat` 与 `Double`；Xcode 26.2 / 当前 Swift 编译模式下，算术运算符和三角函数重载无法唯一推断类型。
- **修复**：
  - `HomeMetrics.swift`：先把高度、中心点偏移显式转成 `CGFloat`，除法除数使用 `CGFloat`，结果再转回 `Double`。
  - `HomeWidgetResize.swift`：坐标差先转 `Double`，角度使用 `atan2(dy, dx)`，`cos/sin` 结果再转 `CGFloat`。
- **预防规则**：
  1. `CGFloat` 与 `Double` 不要在同一个除法、乘法或三角函数表达式里混用。
  2. 跨类型边界必须显式转换；不要依赖编译器隐式数值提升。
  3. 三角函数优先使用 `Double` 计算，最后再转成 `CGFloat`。
  4. 改完无法在 Linux 本地编译时，以 macOS Actions 的 `Archive` 日志为准；先定位 `error:` 所在文件、行列号和类型，再做最小改动。

## 2026-12-14 GitHub Actions：构建成功

- **成功运行**：`49235705678`
- **产物**：`LiveContainer.ipa`，大小 `8,542,213` 字节；归档产物 `archive.xcarchive.tar`。
- **汉化核验**：IPA 内存在 `zh-Hans.lproj/Localizable.strings`，编译后的简体中文文案可被读取。
- **注意**：fork 仓库首次需要让工作流位于默认分支对应的提交上；GitHub Actions 注册到工作流后，`push` 与 `workflow_dispatch` 都可触发。重复排队的运行可取消，不影响成功构建。

## 2026-12-14 GitHub Actions：隐蔽错误提示汉化后构建成功

- **成功运行**：`49250744662`
- **运行环境**：`macos-15-intel`；`macos-latest` 在免费集群上等待时间更长，本项目继续优先使用 Intel 镜像。
- **产物**：`LiveContainer.ipa`，大小 `8,584,506` 字节；归档产物 `archive.xcarchive.tar`。
- **汉化核验**：IPA 内 `Payload/LiveContainer.app/zh-Hans.lproj/Localizable.strings` 是二进制 plist；用 `plistlib` 读取后，新增的 LiveProcess 扩展缺失、启动失败、诊断页和证书错误键均已有简体中文值。
- **预防规则**：
  1. 弹窗/报错不只检查 Swift `Text` 和 `.loc`，还要扫描 ObjC `NSError.userInfo[NSLocalizedDescriptionKey]`、签名 completion 的错误参数、`errorInfo`、`launchProblem`、`entitlementContent` 等直接赋值的字符串。
  2. 新增本地化键后必须核对英文与中文的 `%@`、`%d`、`%lld` 占位符数量一致。
  3. Linux 本地无 Xcode，编译结论以 macOS Actions 为准；出包后再解压 IPA 核验 `zh-Hans.lproj` 中的新增键。
