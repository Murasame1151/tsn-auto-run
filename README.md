# tsn-auto-run · 校园跑 / 阳光跑 记录工作台

一个**本地运行**的通用校园跑 / 阳光跑记录工作台（体适能类 App 适用，支持全国高校选择）。  
在你的电脑上启动本地服务与地图工作台：**登录选区 → 配置参数 → 对齐/保存操场跑道 → 自动人脸打卡 → 上传**，并提供「今天能不能跑」判定与历史跑步记录查询。

> ⚠️ **仅供学习与个人研究。** 请遵守你所在学校的规定与相关服务条款，使用风险自负。  
> 本仓库不含任何个人凭据、真机设备码、个人轨迹或真实记录号。

## 特性
- **多校通用 & 离线秒开**：内置全国 28 省学校目录快照与本地 Leaflet 地图库（无需外网 CDN），登录时自动拉取学校电子围栏；后台可增量同步学校目录。
- **参数配置与一键随机**：
  - 性别置顶并联动默认距离（男默认 `2 km`、女默认 `1.6 km`，均可手动修改）。
  - 配速下方提供**随机**按钮：按所填配速在 `±30 秒`、目标距离在 `+0~0.5 km` 范围内生成随机参数并显示在步长行；点击后按随机值执行，不点击或点击「还原」/重新编辑输入则按所填参数执行。
- **操场跑道保存与自动定位**：内部坐标口径 **WGS-84**（对外交换 GCJ-02）；保存轨迹时一并记录操场坐标、地图视角与默认轨迹（落盘至 `routes/`），下次登录自动加载并定位到上次保存的操场位置，无需重复拖拽。
- **「今天能不能跑」与历史记录**：登录后自动检测当日可跑状态（透传所选学校编码并优先使用本校围栏坐标），支持按月汇总查看历史记录（只读，不写入）。
- **自动人脸打卡**：按学校下发的设置自动完成起 / 中 / 末打卡（优先使用服务器已注册底片加噪，也支持本地照片或摄像头现拍）。
- **固定机型管理**：内置常见机型目录（带搜索）+「设为默认」+ 自定义机型 / 粘贴 JSON 一键填入。
- **防多开保护**：单实例锁防止重复启动多个本地服务。

## 快速上手方式
下载源码启动 app.py 或下载打开打包好的 tsn-auto.exe
填写信息并登录
手动绘制线路（可选，如果你想跑不规则路线）
填写参数（随机功能可在指定范围内随机一个数值）
点击生成跑道，在地图上手动调整轨迹位置
保存轨迹，开跑，等待完成，建议结束后手动登录app检查

## 运行
```bash
pip install -r requirements.txt
python app.py              # 启动本地 mock + 工作台 + 桌面窗口
python app.py --no-window  # 仅启动本地服务（无桌面环境 / 手动用浏览器打开）
python app.py --self-test  # 启动本地 mock 自动跑通全流程自测后退出
```

## 打包（Windows 单文件）
```powershell
pip install pyinstaller
pyinstaller --noconfirm --clean route_studio.spec
# 产物：dist/tsn-auto.exe（onefile，无控制台，已内置 static/ 静态资源）
```

## 依赖
- Python 3.10+
- `pycryptodome`（请求信封与签名加解密，必需）
- `pywebview`（桌面窗口；可选，缺失时自动回退系统浏览器）
- `Pillow`（人脸图随机像素加噪；可选，缺失时原样上传）

## 目录结构
```text
app.py                一键启动：本地 mock + 工作台服务 + 窗口 + 单实例锁
server.py             本地 HTTP 后端（页面、学校目录、轨迹存取、检测与历史 API）
tracklib.py           轨迹生成与校验（几何 / 配速 / 噪声 / 电子围栏检查）
flow.py               登录与跑步全流程编排（配置 / 打卡 / 上传 / 读回）
v2client.py           v2 协议客户端（信封 / 签名 / 表单）
v2_chain.py           v2 签名与 AES/RSA 加解密工具
w8b_sign_probe.py     老链路（v1）签名工具
mock_boxkj.py         本地 mock 服务器（仅监听 127.0.0.1，用于离线自测）
device_profile.py     设备身份归一化与默认档
device_catalog.py     内置机型目录
envlib.py             环境载荷构造与校验
route_studio.spec     PyInstaller 单文件打包配置
TROUBLESHOOTING.md    常见问题与排查记录
docs/ios-notes.md     iOS 客户端协议信封说明（已脱敏）
static/index.html     工作台前端页面
static/geo.js         跑道几何与 WGS-84 / GCJ-02 坐标转换
static/leaflet.js     本地 Leaflet 地图库
static/leaflet.css    本地 Leaflet 样式
static/schools.json   全国高校目录快照
```

运行时生成的本地目录：
- `routes/`：保存在项目目录内的操场轨迹与默认轨迹记录（`_default.json`）。
- `30-logs/`：本地调试与运行日志。

## 安全与隐私
- **账号密码不在代码中**：仅在登录时由用户输入；勾选「记住密码」后以明文保存在当前用户目录下的 `~/.tsn_run_creds.json`（仅本机可读，取消勾选即可删除）。
- **机型与设备码本地持久化**：选定机型与自定义机型保存在 `~/.tsn_run_device*.json`，iOS 设备码首启随机生成并保存在 `~/.tsn_run_ios_code`（一账号固定一机）。
- **默认本地监听**：工作台与内置 mock 仅监听 `127.0.0.1`，不对外暴露端口。
## License
MIT

## 致谢与来源声明

本项目基于开源项目 [blackpineapple114514/tsn-auto-run](https://github.com/blackpineapple114514/tsn-auto-run)（MIT License）进行二次开发与通用化改造，在此向原作者及各位贡献者致以诚挚感谢！

同时感谢以下开源项目提供的底层支持：
- [Leaflet](https://leafletjs.com/)（地图展示与交互）
- [pywebview](https://pywebview.flowrl.com/)（桌面端窗口容器）
- [PyCryptodome](https://www.pycryptodome.org/)（加解密支持）
