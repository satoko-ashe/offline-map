把这个文件夹里的内容，原样上传到你的 GitHub 仓库（satoko-ashe/offline-map）根目录，最终地址应该是：

  https://satoko-ashe.github.io/offline-map/catalog.json      ← 清单（网页版和 APK 都读它）
  https://satoko-ashe.github.io/offline-map/version.json      ← APK 版本检查
  https://satoko-ashe.github.io/offline-map/metro/gz-metro.geojson
  https://satoko-ashe.github.io/offline-map/transit/bangkok-transit.geojson.gz

上传后等 1–2 分钟（Pages 构建），浏览器直接打开 catalog.json 能看到内容就成功了。

以后新增城市/线路，只做三步，不用重新打包 APK、也不用改 HTML：
  1) 把新的 geojson（或 .geojson.gz）放进 metro/ 或 transit/；
  2) 在 catalog.json 的 cities 里加一条：id、name、bbox、center、files；
  3) 把 catalog.json 顶部的 version 改一下（例如 2026.12.13.2 → 2026.12.14.1）。
网页版打开就自动比对版本号；APK 进「图层 → 城市清单 → 刷新」就能看到新城市，点一下就下载。
已下载过的会存在手机里，清单版本没变不会重复下载。

catalog.json 字段说明
  version   清单版本号，改了就代表“有更新”
  cities[]  城市数组
    id        城市代号（英文，如 gz / bangkok）
    name      显示名
    bbox      [西, 南, 东, 北]
    center    [经度, 纬度]
    files     文件相对路径，键名固定这四种：
              metro      地铁线路+站点
              entrances  地铁出入口
              bus        公交站点
              transit    带站序的公交/地铁线路（能算换乘、能报方向，.gz 也行）
    note      一句说明（会显示在清单卡片上）

文件大小参考：地铁单城约 0.2–2 MB，曼谷带站序全量 3.7 MB。
PMTiles 底图不要放 GitHub Pages：Pages 不支持 Range 请求，拉不动（这个是之前实测过的）。


【cities.json · 按城市名框选下载】
· 文件放在仓库根目录（和 catalog.json 同级），地址：https://satoko-ashe.github.io/offline-map/cities.json
· 结构：{ version, updated, defaults:{zmin,zmax}, cities:[ {id, country, countryEn, name, nameEn, bbox:[w,s,e,n], zmax} ] }
· id 规则：国家英文-城市英文，如 thailand-phuket；下载出来的文件自动命名 countryEn-cityEn-z10-15.pmtiles
· 当前收录 133 个城市（中国 64 / 日韩 12 / 东南亚 33 / 其他 24），已内置的 12 城在 App 里显示为「已内置，不用下载」
· App 优先读线上这份；读不到时退回 APK 内置副本（assets/www/cities.json），断网也能选城市
· 改完只需提交推送，App 下次进「离线区域」自动取新的（no-store，不吃旧缓存）
