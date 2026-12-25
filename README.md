# ZhuaTech TAX｜企业税务管理系统

## 导入核算台账并核对覆盖范围

入口：登录 /operations.html，打开「台账导入与校验」。本项目字段：记录编号、含税金额、输入税率%、登记税额、税额容差、发票凭证齐备。

1. 下载空白模板或填写示例。保存为 UTF-8 CSV，首行为表头，可重新排序。编号和数值务必按文本保存，日期用 YYYY-MM-DD，枚举用字段格式中列出的编码。最多 100 条，1 MiB。现有结果 CSV 与导入模板用途不同。
2. 仅追加会拒绝已有编号；按编号更新并新增会保留未提到的明细；替换全部可能移出旧记录。编号忽略大小写。点击「校验并预览」，核对新增、更新、相同与移出，查看调整前后值。有错误时可下载错误清单，修正原文件后再选取，整批不改动原表。
3. 涉及覆盖时先勾选确认。导入后执行核算；如已设基线可继续对照两期。仍在同一会话、未改变录入或核对日期时可撤销最近一次导入。切换账号、结束本次核算或刷新会清除预览和撤销缓存。

文件解析在当前浏览器完成，只有主动执行核算才向当前服务提交业务字段。此操作不向业务数据库写单，不执行审批或过账。导出文件需自行妥善保管。实现：[ledger-import.js](frontend/public/ledger-import.js)。

## 价税分离与输入发票税额差异复核 · 两期差异复核

**共用电脑交接：** 点击「结束本次核算」清除本页凭据、输入、基线和结果。接口返回 401 或 403 时也会清除。此操作不退出原业务系统；交接前请另行退出原系统并妥善处理已下载文件。

登录 [专项业务核算](/operations.html)，核算后点击「设为基线」，调整本期明细或日期，重新核算并点击「对照两期」。同一编号忽略大小写，按结论定位恶化、改善及持续异常，展开指标即可核对反算不含税金额、反算税额、登记税额差异。支持按变化类型筛选、导出带原值和新值的 CSV。缺失不等于整改完成，改善也可能仍待复核。

登录后 POST `/api/operations-review/movement`，提交 `{"baseline":原核算输入,"current":本期核算输入}`（两份均使用 evaluate 的请求格式，整体 256 KiB 及原解析预算）。服务端独立重算，不接受外部指定结论；无审批或业务写入。页面基线只在本次会话中暂存，重新加载后清除。

**追溯录入变化：** 对照两期时，可按编号、核算变化、录入变化联合筛选。录入对照按编号匹配，数值按十进制比较，1.00 与 1 视为相同。核对日期单列，新增和缺失不推算输入差值。CSV 按当前筛选分别列出输入和输出，差值为本期减基线。指标未变化不代表原始输入相同。

## 本次升级：价税分离与输入发票税额差异复核

按用户输入税率及含税金额反算不含税金额和税额，与登记税额比对；不内置税率、不申报、不提供税务结论。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

这是**只读核算**：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。

[简体中文](README.md) | [English](README.en.md)

[![Community Source](https://img.shields.io/badge/edition-community_source-315f91)](LICENSE) [![Spring Boot](https://img.shields.io/badge/Spring_Boot-Java_21-6db33f)](backend/) [![Vue 3](https://img.shields.io/badge/Vue-3-42b883)](frontend/) [![Official](https://img.shields.io/badge/官网-zhuatech.cn-bb6b4a)](https://www.zhuatech.cn/)

ZhuaTech TAX 将多主体、税种申报、底稿、规则校验、税务风险和台账记录集中到一个工作空间。项目由知华科技（上海如静知华信息科技有限公司）维护，官网：[https://www.zhuatech.cn/](https://www.zhuatech.cn/)。

## 一张驾驶舱掌握征期进度

![ZhuaTech TAX 企业税务驾驶舱](docs/images/tax-filing-dashboard.png)

管理端可查看主体申报进度、税务规则提醒、底稿复核、临期任务和税会差异；税务会计 H5 端适合处理申报准备、规则校验、结果录入与风险上报。

![ZhuaTech TAX 税务会计 H5 工作台](docs/images/tax-accountant-h5.png)

## 适用流程

1. 维护纳税主体、税种、征期与责任人。
2. 建立申报任务并准备底稿和凭证索引。
3. 执行销项进项、税会一致性、研发费用等规则校验。
4. 完成复核、申报、回执登记与台账归档。
5. 跟踪发票、申报差异、单证时限和风险事项。

## 技术目录

```text
zhuatech-tax/
├── backend/   Java 21 / Spring Boot / Security / JPA / Flyway
├── frontend/  Vue 3 / Pinia / Router / Axios / Vite
├── docs/      架构、接口、数据库和界面图片
└── compose.yaml
```

Java 根包：`cn.zhuatech.tax`；业务数据库：`zhuatech_tax`；生产数据库为 MySQL 8，测试使用 H2。

## 快速体验

```bash
cd frontend
npm install
npm run dev:demo
```

地址 `http://localhost:5173`，主管端 `planner / Demo@2026`，税务会计端 `operator / Demo@2026`。完整部署请复制 `.env.example`、修改数据库密码及 `JWT_SECRET`，然后执行 `docker compose up --build`。仓库内主体、申报、发票、金额和指标全部为虚构演示数据。

## 个人学习许可

本工程仅允许个人、非商业性的学习、研究与技术交流，**不得商用**。企业内部使用、生产部署、SaaS、客户项目交付、收费培训、咨询实施及品牌替换，均须事先取得上海如静知华信息科技有限公司书面授权。请以 [LICENSE](LICENSE) 为准。

需要税务系统深度开发、数据集成、私有化部署或商业授权，可访问[知华科技官网](https://www.zhuatech.cn/)并扫码咨询：

| 微信咨询 | 微信咨询 |
| --- | --- |
| ![微信二维码 1](docs/images/zhuatech-wechat-consulting.png) | ![微信二维码 2](docs/images/zhuatech-wechat-consulting-2.png) |

SEO：企业税务管理系统源码、税务申报管理、税务风险管理、Java TAX、Vue 税务系统、知华科技。

## 税务申报准备度

新增 `POST /api/tax/insights/filing-readiness`，检查台账核对、发票匹配、申报附表、未决风险、截止时间和缴税资金，输出 `READY`、`REMEDIATE` 或 `BLOCK`。

## 企业级税务申报发布

新增 `POST /api/enterprise/tax/filing-release`，覆盖关账、台账、发票、关联交易、审批、资金、电子签章及逾期例外，返回 `FILE / REVIEW / BLOCKED`。详见 [申报发布说明](docs/ENTERPRISE_FILING_RELEASE.md)。
