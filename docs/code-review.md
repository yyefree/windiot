# 代码审查记录（2026-12-14）

审查范围：`master` 全量代码（1966 个文件），重点为启动配置、权限配置、模板与静态资源引用、依赖版本、仓库卫生。
方法：配置与源码静态检查、模板资源引用逐个解析、编码与重复文件检测、口令哈希反推验证。

## 结论

项目可读性和结构清晰（若依标准分层），主要问题集中在**默认配置的安全性**和**前端资源已失效**两类。本轮已修复资源与编码问题，安全项给出改法但未擅自改动行为。

## 已修复

| 级别 | 位置 | 问题 | 处理 |
| --- | --- | --- | --- |
| 高 | `templates/windpower/*.html` 等 8 处 | 图表依赖 `cdn.bootcss.com`，该 CDN 已停服，电量/风速/风向/功率等页面图表全部加载失败 | 改为本地 `js/echarts.min.js`（4.1.2）；`functionaltest.html` 的 jQuery、bootstrap-select 同步本地化 |
| 中 | `static/js/bmap_offline_api_v3.0_min.js` | 与 `static/baidumap/` 下同名文件重复（333 KB），模板只经 `map_load.js` 引用 `baidumap` 目录 | 删除未使用副本 |
| 中 | `templates/demo/form/grid.html`、`templates/demo/table/batteryleftselect.html` | 文件为 GBK 编码，UTF-8 环境下中文乱码 | 转为 UTF-8（无 BOM），内容不变 |
| 低 | 仓库根 | 无换行符策略，Windows 提交易产生整文件 diff | 新增 `.gitattributes`，源码 LF、脚本按平台 |

## 待处理（需决策或改动行为）

| 级别 | 位置 | 问题 | 建议 |
| --- | --- | --- | --- |
| 高 | `ShiroConfig.java` + `application-druid.yml` | `/druid/**` 为 `anon` 且 `login-username` 为空，任何人可直接打开 Druid 监控台，看到数据源、SQL 与 Session 统计 | 配置监控台账号口令，或改为仅内网/IP 白名单访问 |
| 高 | `pom.xml` | `fastjson 1.2.47` 存在反序列化 RCE（CVE 系列），`shiro 1.4.1` 存在路径绕过（CVE-2020-1957 等），`Spring Boot 2.1.1` 已停止维护 | 最低升到 fastjson 1.2.83 / shiro 1.7+ / Spring Boot 2.7.x；升级前先补一组回归用例 |
| 中 | `SysPasswordService.java` | 口令为单轮 `MD5(username + password + salt)`，离线爆破成本极低 | 换 BCrypt/Argon2；老用户首次登录时静默升级哈希 |
| 中 | `application.yml` | `demoEnabled: true`、Swagger `@EnableSwagger2` 默认开启，演示控制器会写入测试数据 | 生产环境关闭演示模式，Swagger 加 `@Profile` 或开关 |
| 中 | `application.yml`、`start.sh` | 上传目录 `D:/ruoyi/uploadPath`、日志 `D:/java_project/*.log` 为写死的绝对路径 | 抽成环境变量或相对路径，避免换机器即失败 |
| 低 | 271 个 Java 文件头部 | 注释含「技术支持微信：17725354261」，属个人联系方式，公开仓库可见 | 确认是否为授权方署名：保留则加说明，不需要则批量删除 |
| 低 | 全仓 | 仅 1 个测试类，无 CI、无 Dockerfile | 至少给风场统计接口补集成测试；加 GitHub Actions 跑 `mvn -B package` |

## 未能验证

本机只有 JDK 17 且未安装 Maven，无法执行 `mvn package` 验证编译；改动均为模板引用、编码与删除未引用文件，不涉及 Java 编译路径。建议在 JDK 8 环境跑一次完整构建后再合并发布。

## 版本与运行参数（已核对）

- 服务端口 `8082`，上下文路径 `/`，数据源库名 `iot`，连接 `127.0.0.1:3306`。
- 默认账号 `admin`，口令 `admin123`：由 `MD5("admin" + "admin123" + "111111") = 29c67a30398638269fe600f73a054934` 反推验证，与 `sys_user` 中记录一致。
- 数据库脚本共 43 张表，其中业务表 11 张。