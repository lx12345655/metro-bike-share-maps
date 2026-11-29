# 洛杉矶共享单车出行特征与站点空间聚类
## 课堂汇报项目说明与交互地图

> **项目主题：** 基于共享单车出行数据，分析站点的时空出行特征与空间集聚情况，并识别具有潜在调度关注价值的站点。  
> **研究区域：** 美国加利福尼亚州洛杉矶  
> **数据时段：** 2026 年第三季度（2026-07-01 至 2026-09-30）

本页面按照课堂汇报顺序组织。汇报时可以从上到下介绍项目背景、数据、分析方法和结果；讲到地图时，点击相应链接进行现场演示。

---

## 01｜项目简介：我们想研究什么？

共享单车站点分布在城市不同区域，不同站点在不同时段可能呈现不同的借车和还车特征。如果某个站点长期表现为出发次数明显多于到达次数，它就可能是值得关注的潜在补车站点；反之，如果到达次数明显多于出发次数，则可能存在车辆集中回流的现象。

本项目主要围绕三个问题展开：

1. **站点在哪里？** 共享单车站点在洛杉矶城市空间中呈现怎样的分布特征？
2. **站点如何集聚？** 从整体空间分区和局部密度两个角度观察，能发现哪些空间结构？
3. **哪些站点值得关注？** 不同时段的出发量、到达量和净流出情况，能否提供潜在调度需求的线索？

本项目的重点是利用历史出行数据识别空间与流量特征，为理解共享单车运营问题提供分析线索，而不是直接计算实际调度车辆数量。

## 02｜数据来源与基本情况

数据来自 [Metro Bike Share 官方数据页面](https://bikeshare.metro.net/about/data/)。

| 项目 | 数据情况 |
|---|---|
| 数据类型 | 共享单车历史行程记录 |
| 时间范围 | 2026-07-01 至 2026-09-30 |
| 行程记录 | 103,106 条 |
| 原始字段 | 15 个 |
| 有效出发站点 | 228 个 |
| 有效到达站点 | 228 个 |

行程记录包含出发站点、到达站点、出发时间、到达时间等信息。通过整理行程记录，可以统计不同站点在不同时间段的出发次数和到达次数，并结合站点地理坐标开展空间分析。


### 2.1 拿到原始数据后，第一步怎么处理？

原始数据是一张“骑行明细表”，一行代表一趟骑行。分析时不能一开始就直接聚类，需要先读取数据、确认字段、检查缺失和异常，再根据任务整理成站点表或分时段统计表。

**第一步：读取压缩包中的 CSV。** 以下是本项目实际采用的读取方式示例：

~~~python
import zipfile
import pandas as pd

zip_path = "metro-trips-2026-q3.zip"
with zipfile.ZipFile(zip_path) as z:
    csv_name = max(
        [name for name in z.namelist() if name.lower().endswith(".csv")],
        key=lambda name: z.getinfo(name).file_size
    )
    with z.open(csv_name) as f:
        df = pd.read_csv(f, dtype={
            "trip_id": "string",
            "start_station": "string",
            "end_station": "string"
        })

print(df.shape)       # 查看行数和列数
print(df.head())      # 查看前几行
print(df.columns)     # 查看字段名称
~~~

**代码解释：** zipfile 负责读取压缩包；pd.read_csv() 把 CSV 转换为 DataFrame；shape、head() 和 columns 用来检查数据规模和字段。读取后，一行仍然是一趟骑行，不是一座站点。

**第二步：检查数据质量。** 主要检查字段是否齐全、站点名称和坐标是否缺失、经纬度是否落在洛杉矶的宽松范围内、行程编号是否重复，以及起止时间是否存在明显异常。下面是空间分析中坐标检查的典型写法：

~~~python
for col in ["start_lat", "start_lon", "end_lat", "end_lon"]:
    df[col] = pd.to_numeric(df[col], errors="coerce")

# 分别检查出发、到达侧坐标缺失
print(df[["start_lat", "start_lon", "end_lat", "end_lon"]].isna().sum())

# 洛杉矶范围的宽松坐标筛查，不等同于官方服务区边界
start_valid = df["start_lat"].between(32, 36) & df["start_lon"].between(-120, -116)
end_valid = df["end_lat"].between(32, 36) & df["end_lon"].between(-120, -116)
print("出发侧坐标范围内记录：", int(start_valid.sum()))
print("到达侧坐标范围内记录：", int(end_valid.sum()))
~~~

**这里有一个重要原则：** 出发坐标缺失，只影响这条记录参与出发侧空间分析；到达坐标缺失，只影响到达侧空间分析。不能因为某一侧坐标缺失，就把整条骑行从所有时间统计中删除。本项目对可疑时间记录和候选重复模式先标记、核查，不凭一个可疑特征就随意删除。

**第三步：根据任务生成不同的数据表。** 空间聚类需要“一行一个站点”的站点表；时间分析需要“站点 × 小时”或“站点 × 时段”的流量统计表。后面分别展示这两种整理方式。

---

**汇报时可以这样介绍：**  
“我们使用的是 Metro Bike Share 官方公开的 2026 年第三季度行程数据，共有约 10.3 万条记录。我们先整理行程和站点信息，再从时间特征、空间分布和站点流量差异三个方面开展分析。”

## 03｜总体分析思路

项目的分析过程可以概括为：

**原始行程数据 → 数据整理与站点统计 → 空间聚类分析 → 分时段流量分析 → 潜在调度关注站点识别 → 交互地图展示**

其中，两种聚类方法解决的问题不同：

- **K-Means：** 从整体上将站点划分为若干空间区域，帮助观察总体分区结构。
- **DBSCAN：** 根据站点之间的空间距离和局部密度，识别密集站点群，并标记相对孤立的站点。

两种方法不是谁取代谁，而是从不同角度描述站点空间分布。

## 04｜K-Means：整体空间分区

K-Means 是一种常见的聚类方法。它根据站点的空间位置，将站点划分为预先设定数量的类别。

本项目分别对出发站点和到达站点进行分析，采用 K=2 的分组设置，并以站点出行量作为样本权重。

**它主要回答：**
- 如果从整体上概括站点空间分布，可以划分出怎样的区域？
- 出发站点和到达站点的整体空间分区是否存在差异？

### 4.1 从行程明细生成站点表

聚类对象不是十万多条骑行记录，而是站点。因此，先按站点汇总：每个站点只保留一行，记录代表经纬度和出行次数。

~~~python
def station_table(data, side):
    # 分别选择出发侧或到达侧字段
    lat, lon, station = (
        ("start_lat", "start_lon", "start_station")
        if side == "start"
        else ("end_lat", "end_lon", "end_station")
    )
    d = data[[station, lat, lon]].copy()
    d[lat] = pd.to_numeric(d[lat], errors="coerce")
    d[lon] = pd.to_numeric(d[lon], errors="coerce")
    d = d.dropna(subset=[station, lat, lon])

    # 洛杉矶宽松范围筛查，去掉明显异常坐标
    d = d[d[lat].between(32, 36) & d[lon].between(-120, -116)]

    # 同一站点合并为一行：坐标取中位数，trips 为出现次数
    return d.groupby(station).agg(
        lat=(lat, "median"),
        lon=(lon, "median"),
        trips=(station, "size")
    ).reset_index()

origin_stations = station_table(df, "start")
destination_stations = station_table(df, "end")
~~~

**这段代码的意义：** groupby(station) 把同一站点的行程放在一起；median 取坐标中位数，减少轻微坐标抖动；size 统计站点出发或到达次数。出发站表与到达站表分别生成，不能混为一张表。

### 4.2 K-Means 核心代码

本项目将经纬度近似转换为洛杉矶局部范围内的米制坐标，再使用 K-Means。最终采用 K=2，站点出行量作为样本权重。

~~~python
import numpy as np
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score

st = origin_stations.copy()  # 到达侧分析时换成 destination_stations

# 将经纬度近似换算为米，便于计算局部空间距离
lat0 = np.deg2rad(st.lat.mean())
coords = np.column_stack((
    st.lon.to_numpy() * 111320 * np.cos(lat0),
    st.lat.to_numpy() * 111320
))

# 依次尝试 K=2 至 K=10，计算站点层面的轮廓系数
scores = []
for k in range(2, 11):
    model = KMeans(n_clusters=k, random_state=42, n_init=20)
    labels = model.fit_predict(coords, sample_weight=st.trips.to_numpy())
    scores.append((k, silhouette_score(coords, labels)))

# 选择轮廓系数最高的 K；本项目出发侧和到达侧最终均选出 K=2
best_k = max(scores, key=lambda item: item[1])[0]
km = KMeans(n_clusters=best_k, random_state=42, n_init=20)
st["kmeans_cluster"] = km.fit_predict(
    coords, sample_weight=st.trips.to_numpy()
)
~~~

**逐行理解：**
- coords：每个站点的空间坐标，模型根据坐标计算距离。
- K=2：将站点划分为两个整体空间组别。
- random_state=42：固定随机种子，方便重复运行。
- n_init=20：尝试不同的初始聚类中心，降低初始位置带来的偶然性。
- sample_weight=st.trips：出行量越大的站点，对聚类中心的影响越大。
- fit_predict()：训练模型，并返回每个站点所属的类别编号。

**参数口径提醒：** 本项目比较 K 值时使用站点层面的未加权轮廓系数；最终拟合使用站点出行量作为样本权重。经纬度转换是洛杉矶局部范围的近似换算，不是全球通用投影。

**在线地图：**
- [查看出发站点 K-Means 地图](./origin_kmeans_map.html)
- [查看到达站点 K-Means 地图](./destination_kmeans_map.html)

**汇报提示：**  
展示地图时，先说明不同颜色代表不同聚类类别，再观察各类别在城市中的大致空间范围。不要把聚类类别直接解释成行政区或真实功能区；它们是算法根据输入数据划分出的空间组别。

## 05｜DBSCAN：局部密集站点群与孤立站点

DBSCAN 是一种基于密度的空间聚类方法。与 K-Means 不同，它不需要预先指定聚类数量，可以根据设定的邻域距离和最少邻居数量识别密集区域。

本项目使用 Haversine 地理距离，参数设置为：
- 邻域半径 eps：1,000 米
- 最小样本数 min_samples：4（包含站点自身）
- 出发站点和到达站点分别进行聚类
- DBSCAN 本身不使用出行量权重

本次分析中，出发站点和到达站点分别识别出 8 个空间簇，并各有 41 个噪声站点。

**它主要回答：**
- 哪些站点在地理位置上形成局部密集的站点群？
- 哪些站点相对孤立，没有被划入密度簇？

**对实际运营管理的意义：**

1. **识别站点密集区域：** 如果多个站点在较小的地理范围内形成密度簇，说明这些站点空间上较为集中。运营管理者可以据此了解站点密集分布的区域，在安排日常巡查、设备维护和区域运营管理时，将这些区域作为整体进行观察。
2. **关注相对孤立的站点：** 没有被划入密度簇的站点，说明它们在当前距离和密度参数下周边缺少足够近的站点。管理者可以进一步检查这些站点的服务覆盖、周边交通接驳条件和实际使用情况，判断是否需要采取有针对性的维护或运营措施。
3. **辅助安排区域化运营：** 将密集站点群与相对孤立站点区分开来，可以帮助管理者认识不同站点的空间环境差异，为巡查路线安排、维护资源配置以及后续调度分析提供空间参考。
4. **与出发、到达特征结合：** 分别观察出发站点和到达站点的密度簇，可以进一步比较借车和还车活动在空间上的集聚差异，为分析车辆流动不平衡提供线索。

**需要说明的是：** DBSCAN 识别的是地理位置上的局部密度，不代表某个簇内站点的出行需求一定更高；噪声点也不代表无效站点、低使用量站点或不重要站点。是否需要优先维护或调度，还应结合出发量、到达量、净流出和实际运营信息判断。

### 5.1 DBSCAN 核心代码

DBSCAN 直接使用站点经纬度，但 Haversine 距离要求经纬度先转换为弧度。这里设置邻域半径为 1,000 米，最小样本数为 4 个站点（包含站点自身）。

~~~python
import numpy as np
from sklearn.cluster import DBSCAN

st = origin_stations.copy()  # 到达侧分析时换成 destination_stations

# 经纬度转为弧度；顺序为纬度、经度
radians = np.radians(st[["lat", "lon"]].to_numpy())

db = DBSCAN(
    eps=1000 / 6371000,  # 1,000 米换算为地球半径对应的弧度
    min_samples=4,       # 至少 4 个站点，包含站点自身
    metric="haversine"
)
st["dbscan_cluster"] = db.fit_predict(radians)

# -1 表示噪声站点；其余编号代表密度簇
cluster_count = len(set(st["dbscan_cluster"]) - {-1})
noise_count = int((st["dbscan_cluster"] == -1).sum())
print("密度簇数量：", cluster_count)
print("噪声站点数量：", noise_count)
~~~

**逐行理解：**
- np.radians()：角度制经纬度转弧度，Haversine 距离必须使用弧度。
- eps：把 1,000 米除以地球平均半径约 6,371,000 米，得到弧度距离。
- min_samples=4：指附近至少有 4 个站点（含自身），不是 4 次骑行。
- metric="haversine"：使用球面距离计算站点间地理距离。
- 标签 -1：当前参数下未达到密度簇条件的噪声站点，不代表无效站点。

**本项目结果：** 出发站点和到达站点分别识别出 8 个密度簇、各有 41 个噪声站点。DBSCAN 不使用出行量作为聚类权重；出行量只在聚类完成后用于解释各簇的使用强度。

**在线地图：**
- [查看出发站点 DBSCAN 地图](./origin_dbscan_map.html)
- [查看到达站点 DBSCAN 地图](./destination_dbscan_map.html)

**汇报提示：**  
DBSCAN 中的噪声点不代表无效站点或没有使用价值，只表示在当前参数设置下，它没有达到被划入某个密度簇的条件。

## 06｜潜在调度需求：从站点流量差异寻找线索
### 6.1 从完整行程记录生成站点分时段统计表

空间聚类回答站点“在哪里、如何集聚”；分时段流量统计则回答站点“什么时候有人借车、什么时候有人还车”。这里必须分别使用出发时间和到达时间，不能把一趟骑行的出发小时当成还车小时。

~~~python
df["start_dt"] = pd.to_datetime(df["start_time"], format="%m/%d/%Y %H:%M", errors="coerce")
df["end_dt"] = pd.to_datetime(df["end_time"], format="%m/%d/%Y %H:%M", errors="coerce")

# 出发事件：按出发站 + 出发小时统计
dep = df.dropna(subset=["start_station", "start_dt"]).copy()
dep["station"] = dep["start_station"].astype(str)
dep["hour"] = dep["start_dt"].dt.hour
departures = dep.groupby(["station", "hour"]).size().rename("departures")

# 到达事件：按到达站 + 到达小时统计
arr = df.dropna(subset=["end_station", "end_dt"]).copy()
arr["station"] = arr["end_station"].astype(str)
arr["hour"] = arr["end_dt"].dt.hour
arrivals = arr.groupby(["station", "hour"]).size().rename("arrivals")

# 合并两侧统计；没有出发或到达记录的组合补 0
hourly = pd.concat([departures, arrivals], axis=1).fillna(0).reset_index()
hourly[["departures", "arrivals"]] = hourly[["departures", "arrivals"]].astype(int)
hourly["net_outflow"] = hourly["departures"] - hourly["arrivals"]
~~~

**代码解释：** pd.to_datetime() 将时间文本转换为日期时间；.dt.hour 提取小时；groupby(...).size() 统计每个站点每小时的事件次数；最后计算净流出。出发统计用 start_time，到达统计用 end_time，这是避免时间归属错误的关键。

### 6.2 把小时进一步归并为早高峰、日间、晚高峰和其他时段

~~~python
def classify_period(hour):
    if 7 <= hour <= 9:
        return "早高峰 07:00-09:59"
    if 10 <= hour <= 15:
        return "日间 10:00-15:59"
    if 16 <= hour <= 18:
        return "晚高峰 16:00-18:59"
    return "其他时段"

dep["period"] = dep["hour"].map(classify_period)
arr["period"] = arr["hour"].map(classify_period)
dep_period = dep.groupby(["station", "period"]).size().rename("departures")
arr_period = arr.groupby(["station", "period"]).size().rename("arrivals")
period_flows = pd.concat([dep_period, arr_period], axis=1).fillna(0).reset_index()
period_flows["net_outflow"] = period_flows["departures"] - period_flows["arrivals"]
~~~

这里的时段划分是本项目为分析方便采用的操作性定义，并非官方标准。正净流出提示历史出发次数较多，可作为潜在补车关注线索；负值提示历史到达次数较多，可关注车辆回流。它不是实时库存变化，也不能直接换算成实际调度车辆数。

---


仅知道站点在哪里、如何集聚，还不足以理解站点的运营特征。因此，本项目进一步比较站点在不同时段的出发次数和到达次数。

核心指标为：

**净流出 = 出发次数 − 到达次数**

| 指标表现 | 含义 | 可关注的运营线索 |
|---|---|---|
| 净流出为正 | 出发次数多于到达次数 | 历史上车辆流出倾向较明显，可关注潜在补车需求 |
| 净流出为负 | 到达次数多于出发次数 | 历史上车辆流入倾向较明显，可关注车辆回流与再平衡 |
| 净流出接近 0 | 出发与到达次数较为接近 | 历史出入流量相对平衡 |

综合交互地图还通过圆点大小展示站点活动总量。圆点越大，表示该站点出发与到达活动次数之和越高。

### 综合交互地图

**[打开：站点潜在调度需求综合交互地图](./station_dispatch_interactive_map.html)**

地图颜色含义：

- **红色：** 净流出为正，历史出发次数多于到达次数。
- **蓝色：** 净流出为负，历史到达次数多于出发次数。
- **灰色：** 出发与到达次数接近或基本平衡。

地图支持按时段查看站点特征，并可点击站点查看相应统计信息。汇报时建议先切换时段，再选择一个红色站点和一个蓝色站点，解释二者的流量差异。

### 特别注意：净流出不等于实际缺车数量

净流出是历史行程次数的差额，并不等于某一时刻站点的实际车辆库存变化，也不能直接说明站点缺少多少辆车或需要调度多少辆车。实际调度还受到车辆库存、调度记录、车辆周转和运营规则等因素影响。

因此，本项目使用“潜在调度需求”或“潜在调度关注线索”的表述，不将历史流量差额直接称为实际调度量。

### 6.3 交互地图如何把统计结果显示出来？

交互地图的核心逻辑是：把已经统计好的站点指标与站点坐标合并，再按净流出方向设置颜色、按活动总量设置圆点大小。下面是简化后的核心判断：

~~~python
net = int(row["departures"] - row["arrivals"])
total_activity = int(row["departures"] + row["arrivals"])

if net > 0:
    color = "#dc2626"   # 红色：净流出
elif net < 0:
    color = "#2563eb"   # 蓝色：净流入
else:
    color = "#64748b"   # 灰色：接近平衡

radius = max(4, min(13, 4 + total_activity ** 0.5 / 8))
~~~

实际地图还会把这些信息写入站点弹窗，显示站点编号、时段、出发次数、到达次数和净流出值。红蓝灰颜色表达的是历史行程次数差额，而不是实时车辆数量。

---

### 6.4 从站点数据到交互式 HTML 地图：Folium 的实现

本项目使用 **Python + Folium** 制作交互地图。Folium 会把地图、站点标记、提示框和图层控制等内容组织成一个 HTML 文件；浏览器打开 HTML 后，就能进行缩放、拖动、切换图层和点击站点等操作。

可以把地图制作理解为四步：

1. **准备位置数据：** 每个站点至少要有站点编号、纬度和经度。
2. **准备展示指标：** 聚类地图需要聚类标签；综合地图需要各站点在各时段的出发次数、到达次数和净流出。
3. **把数据画到地图上：** 用 CircleMarker 在经纬度位置绘制圆点，并设置颜色、半径、提示信息和弹窗。
4. **保存网页：** 用 `m.save(...)` 生成 HTML 文件，再通过浏览器或 GitHub Pages 展示。

#### A. 四张聚类地图：用颜色区分聚类类别

下面是项目中聚类地图的核心逻辑。出发侧和到达侧分别传入站点表；`method` 决定读取 K-Means 还是 DBSCAN 的聚类标签。

~~~python
import folium
import math

def map_clusters(result, method, file):
    # 取出已经完成聚类的站点表
    st = result["station_table"]

    # 决定使用哪一列作为地图颜色分类依据
    col = "kmeans_cluster" if method == "kmeans" else "dbscan_cluster"

    # 用站点坐标的平均值作为地图初始中心
    center = [float(st.lat.mean()), float(st.lon.mean())]

    # 创建地图；tiles=None 表示先不自动添加底图
    m = folium.Map(location=center, zoom_start=11, tiles=None)

    # 添加街道底图图层，便于观察站点周边地理环境
    folium.TileLayer(
        "OpenStreetMap",
        name="OpenStreetMap",
        control=True
    ).add_to(m)

    # 为不同聚类类别准备颜色
    palette = [
        "#2563eb", "#dc2626", "#059669", "#7c3aed",
        "#d97706", "#0891b2", "#be185d", "#4d7c0f"
    ]

    # 一行站点数据对应地图上的一个圆点
    for _, row in st.iterrows():
        label = int(row[col])

        # DBSCAN 的 -1 是噪声站点，使用灰色；其他类别按编号取色
        color = "#9ca3af" if label == -1 else palette[label % len(palette)]

        folium.CircleMarker(
            location=[row.lat, row.lon],       # 圆点的纬度、经度
            radius=max(3, min(10, 2 + math.sqrt(row.trips) / 8)),
            color=color,
            fill=True,
            fill_color=color,
            fill_opacity=0.78,
            popup=f"站点 {row.iloc[0]}｜行程数 {int(row.trips)}｜类别 {label}"
        ).add_to(m)

    # 允许使用者切换底图图层
    folium.LayerControl(collapsed=False).add_to(m)

    # 保存成可以用浏览器打开的 HTML 文件
    m.save(file)
~~~

**这段代码要看懂的地方：**

| 代码或变量 | 通俗解释 |
|---|---|
| `folium.Map()` | 创建一张地图 |
| `location=[row.lat, row.lon]` | 决定站点圆点画在哪里 |
| `kmeans_cluster` | K-Means 给站点分配的类别编号 |
| `dbscan_cluster` | DBSCAN 给站点分配的类别编号，-1 表示噪声点 |
| `color` | 根据类别编号决定圆点颜色 |
| `radius` | 根据站点行程量调整圆点大小 |
| `popup` | 点击圆点后显示的信息 |
| `m.save(file)` | 把地图保存为 HTML 文件 |

> 注：上面是用于课堂理解的简化示例，保留了项目聚类地图的核心绘制逻辑。实际地图还可以配置不同底图、图例和更多站点信息。

#### B. 综合交互地图：按时段切换站点流量

综合地图比聚类地图多了一层“时段图层”。例如早高峰、日间、晚高峰和其他时段分别生成一个图层，使用者可以在地图右上角勾选或取消图层，观察不同时间段的站点流量差异。

~~~python
import folium
import math

# geo 保存站点编号及其经纬度
# station_period 保存每个站点、每个时段的出发量和到达量
dispatch_map = folium.Map(
    location=[float(geo.lat.mean()), float(geo.lon.mean())],
    zoom_start=11,
    tiles=None
)

# 发布版使用 OpenStreetMap 作为基础地图
folium.TileLayer(
    "OpenStreetMap",
    name="OpenStreetMap",
    control=True
).add_to(dispatch_map)

# 每个时段单独建立一个可开关的图层
for period in order:
    layer = folium.FeatureGroup(
        name=period,
        show=(period == "早高峰 07:00-09:59")
    )

    # 把该时段的流量统计与站点经纬度按站点编号合并
    part = station_period[station_period.period == period].merge(
        geo, on="station", how="inner"
    )

    for _, row in part.iterrows():
        net = int(row.net_outflow)
        total = int(row.departures + row.arrivals)

        # 净流出为正：红色；净流入为负：蓝色；相等：灰色
        color = (
            "#dc2626" if net > 0
            else "#2563eb" if net < 0
            else "#64748b"
        )

        # 鼠标提示和点击弹窗分别展示站点流量信息
        tooltip = (
            f"{row.station}｜出发 {int(row.departures)}"
            f"｜到达 {int(row.arrivals)}｜净流出 {net:+d}"
        )
        popup = (
            f"<b>{row.station}</b><br>"
            f"时段：{period}<br>"
            f"出发（借车）：{int(row.departures)} 次<br>"
            f"到达（还车）：{int(row.arrivals)} 次<br>"
            f"净流出：{net:+d} 次<br>"
            "注：净流出是行程次数差额，不等于实时库存变化。"
        )

        folium.CircleMarker(
            location=[float(row.lat), float(row.lon)],
            radius=max(4, min(13, 4 + math.sqrt(total) / 8)),
            color=color,
            fill=True,
            fill_color=color,
            fill_opacity=0.78,
            tooltip=tooltip,
            popup=folium.Popup(popup, max_width=300)
        ).add_to(layer)

    # 把当前时段的站点圆点加入该时段图层
    layer.add_to(dispatch_map)

# 添加图层控制器，用户可以切换早高峰、日间、晚高峰等图层
folium.LayerControl(collapsed=False).add_to(dispatch_map)

# 输出最终交互地图网页
dispatch_map.save("station_dispatch_interactive_map.html")
~~~

**综合地图的几个关键设计：**

- `FeatureGroup`：把同一时段的站点放进一个图层，便于单独显示或隐藏。
- `merge(..., on="station")`：按站点编号把流量统计表和经纬度表合并，否则程序只知道流量，不知道圆点应该画在哪里。
- `net > 0`：红色，代表历史净流出；`net < 0`：蓝色，代表历史净流入；等于 0：灰色。
- `total = departures + arrivals`：站点活动总量，决定圆点大小。
- `tooltip`：鼠标移到圆点附近时显示简短信息。
- `popup`：点击圆点后显示更完整的信息。
- `LayerControl`：提供时段图层开关。

**特别说明：** 项目原始脚本中曾配置 CARTO 等备用底图；为避免在线展示时出现底图加载异常，公开发布的综合地图调整为保留 OpenStreetMap。上面的综合地图示例按当前发布版的底图配置编写，重点展示数据合并、时段图层和站点标记的实现逻辑。

#### C. Python 代码怎样变成可以访问的网址？

地图生成和地图发布是两个不同步骤：

~~~text
Python 分析程序
      ↓
Folium 生成 HTML 文件
      ↓
将 HTML 文件上传到 GitHub 仓库
      ↓
GitHub Pages 发布网页
      ↓
浏览器通过网址打开交互地图
~~~

本项目的五张地图都是独立的 HTML 文件。GitHub Pages 负责把仓库中的网页文件发布到互联网上；它不负责重新计算 K-Means、DBSCAN 或站点流量。

**汇报时可以这样解释：**

“我们先用 Python 完成数据处理和聚类，再用 Folium 把站点经纬度、聚类标签和分时段流量指标绘制成地图。每个站点通过 CircleMarker 显示，颜色和大小由分析指标决定；点击站点可以查看详细数据。对于综合地图，我们还用 FeatureGroup 把不同时段分别组织成可切换图层。最后把生成的 HTML 文件放到 GitHub，通过 GitHub Pages 在线展示。”

---

## 07｜两种聚类方法有什么互补作用？

| 对比角度 | K-Means | DBSCAN |
|---|---|---|
| 主要视角 | 整体空间分区 | 局部空间密度 |
| 需要预先设定簇数 | 需要 | 不需要 |
| 能否识别噪声点 | 通常不能直接识别 | 可以 |
| 主要用途 | 概括总体空间结构 | 发现密集站点群和相对孤立站点 |

可以把它们理解为两种不同的观察方式：K-Means 更像是从城市整体看站点可以怎样分组；DBSCAN 更像是从局部看哪些站点彼此靠近并形成密集区域。

再结合分时段出发量、到达量和净流出，就能同时观察站点的空间位置、集聚情况和历史流量方向。

## 08｜课堂现场演示建议

建议按以下顺序演示，控制在 2—3 分钟：

1. **先打开 K-Means 出发站点地图：** 说明整体空间分区的含义。
2. **再打开 DBSCAN 出发站点地图：** 对比整体分区与局部密度识别的区别。
3. **最后打开综合交互地图：** 切换一个时段，点击红色、蓝色站点，说明出发量、到达量和净流出的含义。
4. **最后强调研究边界：** 这些结果用于识别潜在调度关注线索，并不等于实际库存或真实调度量。

如果课堂时间有限，可以重点展示综合交互地图，再用前两类聚类地图解释空间分析是如何完成的。

## 09｜项目工作与 AI 辅助说明

本项目的工作包括研究问题与分析需求梳理、公开数据整理、空间聚类分析、分时段站点流量统计、地图制作和在线展示。

项目实施过程中使用了 AI 工具辅助代码编写、数据处理、分析实现和交互地图制作。项目汇报者参与了研究方向和分析需求的确定、方法与结果的讨论、成果检查、展示方案确定以及 GitHub 仓库和网页发布配置。

课堂介绍时，应如实区分个人参与的工作与 AI 辅助完成的技术实现。对分析方法、指标定义、地图图例和结论边界，应能够结合项目结果作出解释。

## 10｜项目总结

本项目以洛杉矶共享单车公开行程数据为基础，依次开展了站点空间分布分析、K-Means 整体空间分区、DBSCAN 局部密度识别，以及基于分时段出发量、到达量和净流出的潜在调度关注分析。

项目形成了五张可交互地图，并通过 GitHub Pages 提供在线展示。其主要价值在于把历史行程数据转化为可观察、可比较和可交互的空间信息，为理解共享单车站点的空间集聚与流量不平衡提供直观依据。

---

## 在线地图总入口

**[打开全部交互地图导航首页](https://lx12345655.github.io/metro-bike-share-maps/)**

## 数据来源与使用说明

- 数据来源：[Metro Bike Share 官方数据页面](https://bikeshare.metro.net/about/data/)
- 地图网页需要浏览器支持 JavaScript，并联网加载底图及部分组件资源。
- 本公开仓库用于展示地图成果，不包含原始行程数据、完整分析代码或论文材料。
