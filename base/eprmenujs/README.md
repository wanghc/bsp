# 菜单管理使用linkAdmExp 方法说明（菜单挂接：与就诊相关链接）

菜单维护界面，Js函数选「与就诊相关」自动写入 `linkAdmExp`（与就诊有关，校验全局是否选中EpisodeID;与就诊无关选linkSysExp）。

## 一、参数配置（valueExp / ValueExpression）

参数代码是固定字符（如：admId），值支持 `${key}` 占位符。可用 key 分三类（大小写需与下表一致）：

### 1. 病人 / 就诊相关（linkAdmExp 场景常用）

| key | 说明 |
|---|---|
| `EpisodeId` | 就诊号（=当前 EpisodeID） |
| `PatientId` / `RegNo` | 病人ID / 登记号 |
| `MRNo` | 病案号 |
| `PatientName` / `PatientSex` | 病人姓名 / 性别ID |
| `PatientSexCode` / `PatientSexDesc` | 性别代码 / 性别描述（含翻译） |
| `PatientIDCardNo` / `IDCardNo` / `DVAnumber` | 身份证号（三种取法，IDCardNo 无则回退证件类型=20 的证件号） |
| `PatientAge` | 病人年龄 |
| `PatientTel` | 联系电话 |
| `OldHisNo` | 旧 HIS 登记号（PA_Person 扩展字段） |
| `AdmType` | 就诊类型（I/E/O…） |
| `AdmTimes` | 住院次数 |
| `AdmDate3` / `AdmDate34` | 就诊日期 yyyy-mm-dd / yyyy/mm/dd |
| `ADMADMNo` | 门诊号/急诊号/住院号/体检号 |
| `Inpatno` | 住院号（PAADM 第29段） |
| `IsIP` | 是否住院（1/0） |
| `CurrBed` | 当前床位 |
| `CurrWardCode` / `CurrWardDesc` | 当前病区代码 / 描述 |
| `AdmLocCode` / `AdmLocDesc` | 就诊科室代码 / 描述 |
| `AdmDocID` / `AdmDocCode` / `AdmDocName` / `AdmDocPhone` | 主管医生ID/代码/姓名/电话 |
| `AdmHospId` / `AdmHospCode` / `AdmHospDesc` | 就诊院区ID/代码/描述 |
| `CardRefNo-<卡类型代码>` | 各类型卡号，如 `CardRefNo-01` |

### 2. 登录会话相关（Sess*）

| key | 说明 |
|---|---|
| `SessUserId` / `SessUserCode` / `SessUserName` | 当前用户ID / 代码 / 姓名 |
| `SessLocId` / `SessLocCode` / `SessLocDesc` | 登录科室 |
| `SessGroupId` / `SessGroupDesc` | 登录安全组 |
| `SessPostId` / `SessPostCode` / `SessPostDesc` | 登录岗位 |
| `SessHospId` / `SessHospCode` / `SessHospDesc` | 登录医院 |
| `SessHospInsuNo` / `SessUserInsuNo` | 医院 / 用户医保号 |
| `SessUserCareProvID` / `SessCareTitleDesc` | 医护人员ID / 职称描述 |
| `SessUserCTCPTType` / `CTCPTTypeY` / `CTCPTType1` | 医护类型（DOCTOR…）及其布尔形式 |
| `SessIDCardNo` | 登录用户身份证号 |
| `SessExtSSUSREText1` | 用户扩展信息1 |
| `SessUserRbDeptDesc` | 用户行政科室描述 |
| `Name3` | 用户扩展名称（SSUSR 第107段） |
| `SessCAToken` / `SessCAUserCertCode` / `SessCACertNo` | CA 签名相关 |

### 3. 系统相关

| key | 说明 |
|---|---|
| `SysDate` / `SysTime` | 服务器当前日期 / 时间 |
| `timestamp10` / `timestamp13` | 当前时间戳（秒 / 毫秒） |
| `LocalIPAddr` / `ECPServerIPAddr` / `ECPServerAlias` | 客户端IP / 服务器IP / 服务器别名 |
| `CTLocMedUnit-N` | 当前医护在登录科室的有效医疗业务单元（N 从 1 递增） |
| `OrdDesc` / `OrdDocCode` / `OrdDocName` / `OrdLocCode` / `OrdLocDesc` / `OrdStDT` | 医嘱相关（需医嘱上下文，菜单场景一般为空） |

### 4. 表达式语法扩展

```
${}                       → 空串（key 为空直接替换为空）
BASE64(${IDCardNo})       → 值转 base64（UTF8）
EscapeURL(BASE64(${SessUserCode})) → base64 后再 URL 转义（处理 + 号）
WrapBrackets(${SessExtSSUSREText1}) → 值非空时两侧包裹（）括号
##class(web.DHCDocService).GetLinkEmrArgs(${EpisodeId},"${SessUserCode}")
                          → 表达式含 ##class 时按 COS 表达式求值，返回值整体作为参数
```

要点：
- 未识别的 key 替换为空串；`lnk` 中未被替换的 `${xxx}` 由前端 `openExpByParam` 正则清空。
- `urlParam` 默认 `encodeURI` 转码后拼 URL；参数含中文一般无需处理。

## 二、新窗口打开配置（newwin / ShowInNewWindow）

逗号分隔的 `key=value`，由 `openExpByParam` → `websys_createWindow`处理：

### 1. 打开位置（特殊值，优先级最高）

| 配置 | 行为 |
|---|---|
| `TRAK_hidden` | 在主界面隐藏 Frame 中打开（不可见加载） |
| `wname=TRAK_main` | 在主窗口（TRAK_main）中打开(20261215) |
| （空） | 在主界面 TRAK_main 中打开 |
| 其它非空值 | 弹出独立浏览器窗口：`websys_lu`，默认 `top=100,left=680,width=300,height=380` + 去工具栏/地址栏 |

### 2. 窗口布局（弹出窗口时）

| key | 说明 |
|---|---|
| `width` / `height` | 宽/高；支持数字（px）或百分比（`90%`=屏幕宽的90%；`90%%`=超宽屏下不拉伸的90%） |
| `top` / `left` | 窗口位置；支持百分比；不配置则自动居中 |
| `status` / `scrollbars` / `resizable` / `toolbar` / `location` / `menubar` | window.open 特性；未配置时 createWindow 自动补 `status/scrollbars/resizable=yes` |

### 3. 功能开关 key

| key | 行为 |
|---|---|
| `hisui=true` | 用 `websys_showModal` 弹层（HISUI 模态窗）打开，可配 `iconcls` 指定图标 |
| `addtab=1` | 以主界面页签（websys_addTab）方式打开，可配 `title=页签名` |
| `forceopennew=1` | 强制浏览器新窗口打开（覆盖 addtab） |
| `notEncode=1` | urlParam 不做 encodeURI 转码 |
| `notadddefaultparam=1` | 不自动追加 MWToken 等默认 URL 参数 |
| `notUrlParam=1` | 启动 exe 类程序时参数不加引号包裹 |
| `singlescreendisable=1` | 禁用副屏打开 |
| `screenindex=n` | 打开到第 n 副屏 |
| `alwaysblank=1` | 窗口名追加随机数，强制每次新开窗口（不复用同名窗口） |

### 4. 链接为本地程序时（lnk 含 .exe/.bat/.lnk 或以 start 开头）

- `/` 替换为 `\`，以本地方式启动程序并附加 urlParam 参数。
- lnk 含 `iexplore`/`chrome`/以 `start` 开头时，参数中的 `& | ( )` 转义为 `^& ^| ^( ^)`。
- 前缀 `start` 时直接 `exec(lnk + urlParam)`。

