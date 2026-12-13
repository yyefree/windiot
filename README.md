# windiot · 视云风电物联网监控系统

基于若依（RuoYi 4.0）脚手架二次开发的风电场远程监控与数据统计平台。后端 Spring Boot + Shiro + MyBatis，前端 Thymeleaf + Bootstrap + ECharts，支持风机矩阵总览、全场地图、运行数据、电量/风速/风向/功率统计、报警处理与多级报表查询。

## 功能模块

- **主页**：风场关键指标概览、实时运行状态入口。
- **全场监控**
  - 风机矩阵：以块状矩阵排列机组，一屏查看全部风机概要信息与状态。
  - 风机列表：表格化展示机组配置（编号、品牌、功率、所属电厂、安装时间等）。
  - 全场地图：基于百度地图离线 API 按坐标标注风机位置。
- **数据统计**
  - 运行数据：风场实时数据的汇总展示。
  - 电量统计：日/月/年发电量的柱状图对比。
  - 风速统计、风向统计：十六方位玫瑰图，按持续时间统计风速区间与风向频次。
  - 功率曲线：日/月/年功率区间折线，含持续时间与占比。
- **报表管理**：电量、风速风向、风机偏航、风机报警的日/月/年查询。
- **报警管理**：报警列表与处理回填（负责人、处理状态、处理时间、描述），报警次数与故障类型统计。
- **机舱实时信息**：机舱温度/角度、齿轮箱油温油压、低速轴/高速轴温度、交流电压、发电机输出与频率、功率因数、瞬时功率等。
- **系统管理**：用户、角色、菜单、部门、字典、参数、通知公告、操作日志、登录日志、在线用户、定时任务、代码生成（若依自带）。

## 技术栈

| 层次 | 选型 |
| --- | --- |
| 运行环境 | JDK 8、MySQL 5.7 / 8.0 |
| 后端框架 | Spring Boot 2.1.1、Apache Shiro 1.4.1、MyBatis 1.3.2 + PageHelper |
| 数据源 | Druid 1.1.14（多数据源，从库默认关闭） |
| 视图 | Thymeleaf、Bootstrap、jQuery |
| 图表与地图 | ECharts 4.1.2（本地）、百度地图离线 API（本地瓦片） |
| 构建 | Maven 多模块，打包为可执行 jar |

## 目录结构

```
windiot
├── data-admin        # 启动模块：控制器、Thymeleaf 页面、静态资源（端口 8082）
├── data-framework    # 核心：Shiro 配置、拦截器、数据源、AOP 日志
├── data-system       # 系统管理：用户/角色/菜单/字典/日志
├── data-biz          # 风电业务：机组、机舱、风速风向、电量、功率、故障
├── data-quartz       # 定时任务
├── data-generator    # 代码生成器
├── data-common       # 通用工具、常量、注解
├── doc               # 设计文档（需求说明、数据库 PDM）
├── sql/iot.sql       # 建库脚本与演示数据（43 张表）
├── bin               # Windows 下清理/打包/运行脚本
├── package.sh        # Linux 打包脚本
└── start.sh / stop.sh
```

## 快速开始

1. 准备环境：JDK 8、Maven 3.6+、MySQL 5.7 或 8.0。

2. 初始化数据库：

```sql
CREATE DATABASE `iot` DEFAULT CHARACTER SET utf8mb4;
```

```bash
mysql -uroot -p iot < sql/iot.sql
```

3. 修改 `data-admin/src/main/resources/application-druid.yml` 中的数据库地址、账号与密码（默认 `127.0.0.1:3306/iot`，`root/123456`）；如需文件上传，确认 `application.yml` 中 `ruoyi.profile` 指向的目录存在且可写（默认 `D:/ruoyi/uploadPath`）。

4. 打包并启动：

```bash
mvn clean package -DskipTests
java -jar data-admin/target/data-admin.jar
```

Windows 可直接运行 `bin/package.bat`、`bin/run.bat`；Linux 使用 `./package.sh`、`./start.sh`。

5. 浏览器访问 `http://localhost:8082`，默认账号 `admin / admin123`。

## 数据模型

业务表共 11 张，覆盖风场-机组-测点三层：

- `biz_power_plant`：电厂/风场信息（编号、风机总数、总装机量）。
- `biz_fan`：风机配置（品牌、功率、实际功率、坐标、所属电厂、启停与安装时间、运行状态）。
- `biz_cabin`：机舱实时测点（温度、角度、油温油压、轴温、电压、频率、功率因数等）。
- `biz_wind_data` / `biz_wind_datatotal`：风速风向原始数据与区间统计。
- `biz_fan_speed`：风轮与发电机转速。
- `biz_power_data`：瞬时功率与功率分段数据。
- `biz_fan_datatotal_day/month/year`：风机发电量日/月/年统计。
- `biz_fan_failure`：故障记录（叶片、转向、发电机、其他四类）与处理状态。

系统表沿用若依 4.0 结构，详见 `sql/iot.sql`。

## 文档

- `doc/风电监控系统.doc`：需求与设计说明（系统设计原则、数据设计、菜单设计、功能说明）。
- `doc/windData.pdm`：PowerDesigner 数据库模型。
- `doc/若依环境使用手册.docx`：若依脚手架的使用说明。
- `docs/code-review.md`：代码审查记录（问题分级、已修复项、待处理项与改法）。

## 已知问题

- 前端依赖已全部本地化（ECharts、百度地图、jQuery、bootstrap-select），无需外网即可渲染，适合内网部署。
- 项目定型于 2020 年，依赖偏旧：Spring Boot 2.1.1、Shiro 1.4.1、fastjson 1.2.47 均存在公开漏洞或已停止维护，迁移环境前建议先升级。
- `/druid/**` 在 Shiro 中放行且监控台未设口令，任何人都能打开 Druid 控制台；生产环境务必配置账号或限制访问来源。
- 口令存储为单轮 MD5（用户名 + 口令 + 盐），不适合生产直接沿用。
- 演示模式 `ruoyi.demoEnabled: true` 与 Swagger 默认开启，上线前关闭。
- 上传目录与日志路径写死为 `D:/ruoyi/uploadPath`、`D:/java_project/*.log`，换机器需同步修改。

完整清单和修复建议见 `docs/code-review.md`。

## 许可

Eclipse Public License 2.0，见 [LICENSE](LICENSE)。