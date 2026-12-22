# 求生手册 更新源

- `version.json`：最新完整安装包清单（version / versionCode / url / size / sha256 / notes）
- `web.json`：轻量内容更新清单（webVersion / minAppVersion / baselineVersion / files[] / bundles[] / delete[]）

App 端多镜像并行读取本仓库 main 分支的清单，取最高版本；内容更新只下改动文件写入本机 overlay，不重装。
