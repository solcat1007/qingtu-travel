# 晴途旅游网站 - 3D中国地图开发指令
# 给本地AI阅读后直接生成代码

## 项目路径
- 网站源码: ./网站源码
- 数据库: ./数据库/travel.db (SQLite, better-sqlite3)
- API服务器: localhost:3001
- 本地Three.js库: ./网站源码/public/js/lib/

## 数据库数据

### 城市 (192个, API: /api/cities)
- 字段: id, name, latitude, longitude
- 包含国内外城市，国际城市有: 文莱, 普吉, 芭提雅, 胡志明市, 岘港, 芽庄, 马尼拉, 京都, 北海道, 名古屋, 福冈, 釜山, 济州岛, 垦丁, 布里斯班, 珀斯, 奥克兰, 慕尼黑, 法兰克福, 拉斯维加斯, 芝加哥, 西雅图, 温哥华, 多伦多, 蒙特利尔, 悉尼, 墨尔本等
- 所有城市经纬度已完整

### 地铁线路 (313条, API: /api/metro-lines)
- 字段: id, city_id, line_name, color
- 覆盖69个城市 (city_id: 1-22, 54, 61, 63, 65, 67, 70, 72, 74-100, 155-168)
- color字段: 大量为null，有值的多为中文颜色名(蓝色/红色/绿色/紫色等)
- 注意: 地铁站点metro_stations表存在，但所有站点的latitude/longitude均为null
- 因此地铁线画法: 从城市坐标发出，按 line_name 中的序号/方向插值画曲线

### 公交线路 (20条，仅西安, API: /api/bus-lines)
- 字段: id, city_id, line_name, start_station, end_station, first_bus, last_bus, price
- city_id全部=1 (西安)
- 没有中间站点数据，只有起终点站名

## API端点 (localhost:3001/api/)
- /cities → 所有城市列表
- /cities/:id → 城市详情
- /cities/:id/bus → 城市公交线路 (西安有效)
- /cities/:id/metro → 城市地铁线路
- /cities/:id/attractions → 城市景点
- /attractions/:id → 景点详情
- /search?q=xxx → 搜索
- /metro-lines → 所有地铁线路 (313条)
- /metro-stations?city_id=X → 某城市地铁站点
- /bus-lines → 所有公交线路 (20条)

## 坐标转换 (经纬度 → Three.js)
```
const COORD_SCALE = 1.8;
function geoTo3D(lat, lng) {
  return {
    x: (lng - 105) * COORD_SCALE,
    y: 0,
    z: (36 - lat) * COORD_SCALE
  };
}
```

## Three.js本地文件
- three.min.js: public/js/lib/three.min.js (199,997字节, three@0.137.0)
- OrbitControls.js: public/js/lib/OrbitControls.js (three@0.137.0, CommonJS版)
- 不依赖任何CDN

## 沐晴角色代码位置
- 文件: ./网站源码/public/js/mascot.js
- 已有的沐晴3D几何体不需要重写
- 只需要在地图右下角添加文字气泡对话

## 地标建筑类型 (12种)
电视塔/古塔/楼阁/圆顶建筑/宫殿/体育场馆/吊脚楼/灯塔/石窟/摩天轮/欧式教堂/现代大厦

## 配色方案 (二次元水彩风格)
- 主色: #3B82F6 (水彩蓝)
- 辅色: #F8FAFC (米白)
- 强调色: #F472B6 (水彩粉), #34D399 (水彩绿), #FBBF24 (水彩黄)
- 文字: #1E293B (深蓝灰)
- 背景: #F0F9FF (淡蓝) 渐变到 #FDF2F8 (淡粉)
- CSS文件: public/css/anime-watercolor.css

## 航班数据 (30条，需要写在代码中)
国内航线:
1. 北京-上海, 2. 北京-广州, 3. 北京-深圳, 4. 北京-成都, 5. 北京-西安
6. 上海-广州, 7. 上海-深圳, 8. 上海-成都, 9. 上海-重庆, 10. 上海-昆明
11. 广州-深圳, 12. 广州-成都, 13. 广州-杭州, 14. 广州-南京, 15. 广州-厦门
16. 深圳-成都, 17. 深圳-重庆, 18. 杭州-西安, 19. 成都-昆明, 20. 成都-拉萨

国际航线:
21. 北京-东京, 22. 上海-大阪, 23. 广州-曼谷, 24. 深圳-新加坡, 25. 成都-加德满都
26. 北京-首尔, 27. 上海-台北, 28. 广州-吉隆坡, 29. 北京-新加坡, 30. 昆明-曼德勒

高铁数据 (20条线路，连接主要城市)
1. 京沪高铁: 北京-天津-济南-南京-上海
2. 京广高铁: 北京-石家庄-郑州-武汉-长沙-广州-深圳
3. 沪昆高铁: 上海-杭州-南昌-长沙-贵阳-昆明
4. 哈大高铁: 哈尔滨-长春-沈阳-大连
5. 兰新高铁: 兰州-西宁-乌鲁木齐
... (共20条，写代码时补充)

## 页面规划

### 页面1: china-map.html (3D中国地图总览)
- 全屏Three.js Canvas
- 底部: 3D地图 (地形起伏+省界轮廓)
- 中层: 192个城市的3D地标 (12种类型)
- 航线: 30条大弧线动画
- 高铁: 20条曲线动画
- 公交: 西安20条射线
- 右侧/左下: 沐晴角色 + 文字气泡
- 顶部: 标题 "晴途" + 装饰
- 左上: 筛选按钮 (全部/公交/地铁/航线/高铁)
- 所有数据从 /api/cities 和 /api/metro-lines 动态加载

### 页面2: flight-route.html (航线详情)
- 30条航线列表
- 每条显示: 航线名, 起终点, 距离, 所需时间
- 点击一条航线，3D地图跳转到该航线的视角

### 页面3: high-speed.html (高铁详情)
- 20条高铁线路
- 每条显示: 线路名, 站点列表, 全长
- 点击一条，3D地图跳转到该线路视角

### 页面4: city.html (城市详情，已有)
- 保持现有二次元水彩风格
- 景点/公交/地铁标签页
- 3D公交/地铁动画

### 页面5: attraction.html (景点详情，需创建)
- 景点全3D立体展示
- 图片轮播
- 文字介绍
- 相关公交/地铁信息

## 代码风格要求
1. 所有代码用 **中文注释**
2. 不依赖任何外部CDN (已本地化的库除外)
3. 所有数据通过 fetch() 从 localhost:3001/api/ 加载
4. 60FPS流畅动画
5. 响应式适配
6. 错误处理完善 (加载失败时显示友好提示)
7. 模块化: 一个功能一个函数，清晰可维护
8. 代码量: china-map.js 预计 800-1200 行

## 禁止事项
1. 不要引入任何在线CDN链接
2. 不要hardcode城市坐标 (从API加载)
3. 不要写死所有地铁线路数据 (从API加载313条)
4. 不要跳过已有代码直接重写 (优先复用public/js/下的现有文件)

## 执行顺序建议
1. 先写 china-map.js (最核心)
2. 再写 china-map.html (引用china-map.js)
3. 然后写 flight-route.html 和 high-speed.html
4. 最后美化 anime-watercolor.css
