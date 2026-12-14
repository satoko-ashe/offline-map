# 离线地名索引 places/

村庄级地名索引，供离线搜索用。App 启动后会自动拉取 `places/manifest.json`，
把版本号比本地新的文件下载到 IndexedDB，之后不再重复下载。

- `manifest.json`：`v` 是整体版本号，改完数据一定要 +1，App 才会更新缓存
- `<城市id>.json`：`{"id","name","bbox","p":[["名称",经度,纬度,"kind"],...]}`
- 当前覆盖：中国 12 个内置城市 + 20 个重点城市，泰国 3 个城市
- 想加城市：把对应 bbox 的 pmtiles 里 places 图层导出成同样结构，改 manifest 的 files 和 v 即可
