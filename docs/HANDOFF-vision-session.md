# 给「能读图会话」的交接说明

> 目的：同一个工作区里，另一个会话（模型支持图像输入）可以直接读图 + 读代码，
> 把官方 App 截图与我们 1.9.4 的实现逐页对照，并直接改代码。

## 1. 工作区与路径

```
/vol2/@appshare/Harness/1/build_src/fntv      # FNTV 源码（git 仓库，分支 master）
/vol2/@appshare/Harness/1/shots               # 官方「飞牛播放器」5 张截图（只读参考，不入库）
/vol2/@appshare/Harness/1/dist                # 本地 APK 副本
/vol2/@appshare/Harness/1/official            # 官方 APK（com.trim.media 1.13.0，79MB，可删）
```

截图（按页面顺序）：

| 文件 | 页面 |
|---|---|
| `screenshot_20261206_212507_com.trim.media.ohar.jpg` | 首页 |
| `screenshot_20261206_212542_com.trim.media.ohar.jpg` | 在线资源 / 线路选择页 |
| `screenshot_20261206_212545_com.trim.media.ohar.jpg` | 单线路详情 |
| `screenshot_20261206_212549_com.trim.media.ohar.jpg` | 作品详情 + 选集 + 演职人员 |
| `screenshot_20261206_212629_com.trim.media.ohar.jpg` | 线路详情下滚 / 特别篇 |

## 2. 代码入口（改哪里）

| 关注点 | 文件 |
|---|---|
| 首页、详情、选集、单集详情、线路 chip | `app/src/main/java/com/fntv/app/HomeActivity.java` |
| 首页/详情/底部导航布局 | `app/src/main/res/layout/activity_home.xml` |
| 颜色 Token（浅色 / 深色） | `app/src/main/res/values/colors.xml`、`values-night/colors.xml` |
| 播放器 | `app/src/main/java/com/fntv/app/PlayerActivity.java` |
| 主题切换 | `app/src/main/java/com/fntv/app/ThemeManager.java` |
| 版本号 | `app/build.gradle`（当前 versionCode 89 / 1.9.4）、仓库根 `update.json` |

## 3. 已实现（1.9.4 现状）

- 底部导航：首页 / 媒体库 / 我
- 首页顺序：快捷入口（取真实媒体库）→ 继续观看 → 分类统计胶囊（全部/电影/电视节目）→ 媒体库分区
- 详情页：固定顶栏（← 返回 + 片名）、线路 chip 行、来源说明、简介折叠（展开/收起）、底部常驻播放按钮
- 选集：5 列（电视 8 列）数字格 + 文件名两行、三态（当前蓝底 / 已播灰字 / 未播浅底）
- 单集详情：文件名 / 时长 / 进度 / 播出 / 简介 + 播放入口
- 多源条目：先选线路再进剧集，返回逐级（详情栈 max 10）

## 4. 待决策的四项（需看图的人先判断值不值得做）

1. **线路墙**：官方是 2 列海报式线路卡；我们只有横向 chip（扩展接口不给线路封面）。
2. **详情页圆形图标按钮**：收藏 / 下载 / 已看（已看可由播放记录推导，成本最低）。
3. **选集 2 列大卡**：官方 2 列带封面；我们 5 列数字格（一屏 20 集 vs 6 集）。
4. **演职人员**：需要影视 API 返回 cast，当前接口没有。

## 5. 构建

```bash
export HOME=/vol2/@appshare/Harness/1/build_env/home \
  JAVA_HOME=/vol2/@appshare/Harness/1/build_env/jdk-11.0.33+10 \
  GRADLE_USER_HOME=/vol2/@appshare/Harness/1/build_env/gradle_home \
  ANDROID_SDK_ROOT=/vol2/@appshare/Harness/1/build_env/sdk \
  ANDROID_HOME=/vol2/@appshare/Harness/1/build_env/sdk \
  ANDROID_USER_HOME=/vol2/@appshare/Harness/1/build_env/android_home/.android \
  ANDROID_PREFS_ROOT=/vol2/@appshare/Harness/1/build_env/android_home
cd /vol2/@appshare/Harness/1/build_src/fntv
/vol2/@appshare/Harness/1/build_env/gradle-7.5/bin/gradle --no-daemon --console=plain assembleRelease
```

产物：`app/build/outputs/apk/release/FNTV_release_v<ver>_<ts>.apk`

## 6. 发布流程（发版时用）

1. bump `app/build.gradle` 的 versionCode/versionName；
2. 改仓库根 `update.json`（versionCode、versionName、apkUrl、apkUrls 四个源、changelog）；
3. 构建 → 计算 sha256 → 写回 `update.json` 的 `sha256`；
4. commit & push（远端 `mine` = tianlmm/fnos_tv_danmu，master）；
5. GitHub Release 建 tag `v<ver>`，上传 `FNTV_<ver>.apk`。

## 7. 发布地址

- 仓库：https://github.com/tianlmm/fnos_tv_danmu
- 更新源：`https://raw.githubusercontent.com/tianlmm/fnos_tv_danmu/master/update.json`
- 当前版本：1.9.4（versionCode 89）
