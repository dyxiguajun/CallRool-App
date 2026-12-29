<p align="center">
  <img src="android/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="76" alt="快捷考勤喵 Android 图标">
</p>

<h1 align="center">快捷考勤喵</h1>

<p align="center">用一份名单完成点名、筛选缺勤人员，再把考勤记录复制到班级群。</p>

<p align="center">
  <a href="pubspec.yaml"><img src="https://img.shields.io/badge/Flutter-115EAC?style=flat&amp;logo=flutter&amp;logoColor=white" alt="Flutter"></a>
  <a href="lib/main.dart"><img src="https://img.shields.io/badge/Dart-026994?style=flat&amp;logo=dart&amp;logoColor=white" alt="Dart"></a>
  <a href="android/app/build.gradle.kts"><img src="https://img.shields.io/badge/Android-157555?style=flat&amp;logo=android&amp;logoColor=white" alt="Android"></a>
  <a href="windows/"><img src="https://img.shields.io/badge/Windows-1264A3?style=flat" alt="Windows"></a>
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#导入名单格式">导入名单</a> ·
  <a href="#wakeup-课程表同步">课表同步</a> ·
  <a href="#开发命令">开发命令</a> ·
  <a href="#技术栈与源码">技术栈与源码</a>
</p>

首次打开即可用内置的 10 人示例名单试点名。换成自己的班级时，导入每行一个姓名的 TXT 即可。名单和考勤数据保存在本机。

## 功能

- 名单管理：添加、删除、批量选择，按姓名拼音或扩展字段排序。切回“默认顺序”升序并退出多选后，可长按拖拽调整顺序。
- 快速点名：一键标记“正常”或选择“旷课、迟到、早退、公假、事假、病假”。
- 批量操作：全选、反选，并为已选人员批量设置考勤状态。
- 搜索与筛选：支持按姓名、拼音全拼和拼音首字母搜索；筛选栏显示全部、未点名、正常、异常和请假人数。
- 扩展字段：可为名单成员自定义字段（默认提供“宿舍”“学号”），字段名可增删，搜索也能命中字段值。
- 随机点人：在“工具箱 > 随机点人”中从标记为“正常”的人员里抽签，支持批量抽取和不重复抽取。
- 名单导入/导出：支持按“一行一个名字”的格式导入或导出 `.txt` 文件，可追加或替换现有名单，并自动忽略空行和重复姓名。
- 考勤记录：可随时保存一份当前考勤快照，之后在“工具箱 > 考勤记录”里回看、复制或删除。
- 记录筛选：考勤记录支持按课程（多选）、日期范围（今天 / 近 7 天 / 近 30 天 / 自定义）和关键词组合筛选。
- 编辑名单：可在设置页逐人修改姓名与扩展字段，并自由增删字段。
- 考勤汇总：从考勤页右下角菜单选择“复制考勤情况”，可在“设置 > 自定义复制格式”中编辑汇总模板。
- 课程关联：同步 WakeUp 分享课程表后，默认汇总会附带当前课程、教师、教室和时间。
- 便捷收尾：选择“未点名标记旷课”只处理尚未点名的人员；“重置考勤”则将所有人恢复为“未点名”。
- 备份与还原：可将名单、考勤状态、扩展字段、考勤记录和课程信息导出为 JSON，换机后一键恢复。
- 响应式界面：适配窄屏和宽屏窗口，适合 Android 与 Windows 使用。

## 默认行为与数据保存

首次启动时会自动创建 10 人示例名单：

```text
刘一 陈二 张三 李四 王五 赵六 孙七 周八 吴九 郑十
```

名单和考勤状态通过 `shared_preferences` 保存在本机，日常点名不需要联网或登录。**导出 TXT 只保留姓名。** 换机、卸载或清除应用数据前，请在“设置 > 备份与还原”导出 JSON，以保留名单、考勤状态、扩展字段、历史记录、复制模板和课表。还原会覆盖对应的本地数据，备份中不含 WakeUp 的 `authToken`。

## WakeUp 课程表同步

1. 打开“设置 > 同步 WakeUp 课程表”。若页面提示需要 `authToken`，点右上角的设置按钮填写并保存。
2. 输入 `shareCode` 或直接粘贴完整的 WakeUp 分享口令，点“预览课程”。
3. 核对课程后点“同步此课程表”。仅预览或分享码失效时，不会覆盖原来的课表。

本仓库的[默认实现](lib/services/quick_import/api_quick_import_backend.dart)会在预览时把 `authToken` 和分享码发送到 `wakeup.api.pmnet.work` 获取课表。请先确认信任该服务。应用会在本机保存 `authToken`，不保存分享码。

本分支按日历日期计算教学周，切换夏令时不会改变周次。跨午夜的课按**开课日**判断星期、单双周和学期范围。例如周日 23:00 至周一 00:30 的课，周一 00:15 点名时仍算周日的课。见[课程匹配测试](test/course_schedule_test.dart)。

## 环境要求

- Flutter SDK，且 Dart SDK 满足 `pubspec.yaml` 中的约束：`^3.13.2`
- Android 开发环境（运行 Android 版本时）
- Windows 桌面开发环境（运行 Windows 版本时）

查看本机 Flutter 环境：

```bash
flutter doctor
```

## 快速开始

本仓库从 [Pimeng/CallRool-App](https://github.com/Pimeng/CallRool-App) 派生，以下命令使用本仓库的 `master` 分支。

```bash
git clone https://github.com/dyxiguajun/CallRool-App.git
cd CallRool-App
flutter pub get
flutter run
```

如果电脑连接了多个设备，可以先查看设备列表，再指定目标设备：

```bash
flutter devices
flutter run -d <device-id>
```

## 开发命令

```bash
# 运行静态检查
flutter analyze

# 运行测试
flutter test

# 本地调试 APK（不需要正式签名）
flutter build apk --debug

# 正式 APK（需先配置下方的 Android 签名）
flutter build apk --release

# 构建 Windows 应用
flutter build windows --release
```

## 导入名单格式

在“设置 > 导入名单”中粘贴文本或选择 UTF-8 编码的 TXT 文件，每行一个姓名。例如：

```text
张三
李四
王五
```

导入时可以选择：

- **追加**：保留现有名单，并加入新姓名；与现有名单重复的姓名会被跳过。
- **替换现有**：清空当前名单后导入文件内容。

## 技术栈与源码

| 功能 | 实现 |
| --- | --- |
| 名单与点名 | [Flutter 主界面](lib/main.dart) 使用 [Dart 考勤状态](lib/models/attendance.dart) 统计出勤、请假和异常。 |
| 历史记录 | [历史页](lib/widgets/attendance_history_page.dart) 按条件筛选记录并生成可复制的名单。 |
| 本地备份 | [shared_preferences](pubspec.yaml) 保存本机数据。[备份服务](lib/services/backup_service.dart) 负责 JSON 导入与导出。 |

## 项目结构（主要文件）

```text
lib/
├── main.dart                         # 应用入口、页面状态和主要交互逻辑
├── models/
│   ├── attendance.dart                # 考勤状态、颜色、图标和筛选枚举
│   ├── attendance_record.dart         # 考勤历史记录及单次快照模型
│   ├── attendance_record_filter.dart  # 考勤记录的课程 / 日期 / 关键词筛选条件
│   ├── course_schedule.dart           # 课表解析、当前和后续课程匹配
│   └── person.dart                    # 人员模型（含扩展字段）及本地存储序列化
├── services/
│   ├── attendance_history_store.dart  # 考勤历史的本地读写
│   ├── backup_service.dart            # 备份导出与还原
│   ├── quick_import/                  # WakeUp 分享口令处理与课表获取
│   └── storage_keys.dart              # 本地存储键与备份白名单
└── widgets/
    ├── attendance_history_page.dart   # 考勤记录列表与详情页
    ├── attendance_widgets.dart        # 人员行、状态按钮和空名单组件
    ├── backup_restore_page.dart       # 备份与还原页
    └── roster_editor_page.dart        # 编辑名单与扩展字段管理
test/
├── attendance_record_filter_test.dart # 考勤记录筛选条件测试
├── backup_history_test.dart           # 扩展字段、考勤记录与备份还原测试
├── course_schedule_test.dart          # 课程匹配、跨午夜和夏令时边界测试
└── widget_test.dart                   # 界面交互测试
```

## 依赖

主要依赖包括：

- [`file_picker`](https://pub.dev/packages/file_picker)：选择和保存 TXT 文件
- [`lpinyin`](https://pub.dev/packages/lpinyin)：姓名拼音及首字母搜索
- [`shared_preferences`](https://pub.dev/packages/shared_preferences)：本地保存名单和考勤状态

## Android 签名

正式 Release 必须使用固定密钥，缺少配置会使构建失败，不会回退到 Debug 签名。
本地可以创建已被 Git 忽略的 `android/key.properties`（UTF-8），填写
`storeFile`、`storePassword`、`keyAlias`、`keyPassword`。
`storeFile` 建议使用绝对路径，Windows 路径使用正斜杠。中文别名原样填写。

也可以设置环境变量 `ANDROID_KEYSTORE_PATH`、`ANDROID_KEYSTORE_PASSWORD`、
`ANDROID_KEY_ALIAS`、`ANDROID_KEY_PASSWORD`，它们优先于本地配置。

上游发布流程的 Android 签名步骤使用四个仓库 Secrets：`ANDROID_KEYSTORE_BASE64`、
`ANDROID_KEYSTORE_PASSWORD`、`ANDROID_KEY_ALIAS`、`ANDROID_KEY_PASSWORD`。
密钥文件仅在 Runner 临时目录恢复，发布前会验证所有 APK 的证书与配置的密钥一致，
Release 附件 `signing-certificate.txt` 提供证书 SHA-256 指纹供核对。

现有[发布工作流](.github/workflows/android-release.yml)仅在上游仓库的 `master` 分支执行，不会从本分叉发布 APK。无 Secrets 的 PR/本地测试可使用
`flutter build apk --debug`，不会要求正式密钥。请勿将正式密钥提交到仓库。
