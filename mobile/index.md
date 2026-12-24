---
layout: none
permalink: /mobile/
title: "Z Monitor 隐私政策"
---
<html lang="zh-CN" markdown="0">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<meta name="referrer" content="no-referrer" />
<meta name="color-scheme" content="light dark" />
<title>Z Monitor · 隐私政策 · 鸿蒙手机版 1.5.1</title>
<style>
*{box-sizing:border-box}
:root{--bg:#fcfdfc;--ink:#122c2b;--text:#253a3b;--muted:#516865;--accent:#007260;--rule:#d5e4df;--tint:#ecf6f2;--soft:#f4f8f6}
body{margin:0;background:var(--bg);color:var(--text);font:16px/1.9 -apple-system,BlinkMacSystemFont,"HarmonyOS Sans SC","PingFang SC","Microsoft YaHei",sans-serif;-webkit-text-size-adjust:100%}
a{color:var(--accent);text-underline-offset:.22em;text-decoration-thickness:1px;overflow-wrap:anywhere}
a:focus-visible,summary:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
a:hover,summary:hover{text-decoration:underline}
header{border-bottom:1px solid var(--rule);background:var(--bg)}
.bar,.wrap{margin:0 auto;max-width:1152px;padding:0 40px}
.bar,.identity,.tabs,footer{display:flex;align-items:center}
.bar,footer{justify-content:space-between;gap:16px}
.bar.standalone{padding-block:14px}
.identity{font-size:21px;font-weight:750;letter-spacing:-.4px;gap:10px;color:var(--ink);white-space:nowrap}
.lens{width:31px;height:31px;position:relative;border:2px solid var(--accent);border-radius:10px;display:inline-block}
.lens:before,.lens:after{position:absolute;content:"";border-radius:50%}
.lens:before{inset:5px;border:2px solid var(--accent)}
.lens:after{width:5px;height:5px;left:11px;top:11px;background:var(--accent);box-shadow:8px -8px 0 -1px var(--accent)}
.platform{font-size:13px;letter-spacing:.02em;font-weight:450;color:var(--muted);border-left:1px solid var(--rule);padding-left:13px;margin-left:4px}
.tabs{gap:28px;font-size:15px}
.tabs a{display:block;text-decoration:none;color:var(--muted);line-height:1.5;padding:24px 0 22px;border-bottom:3px solid transparent}
.tabs a[aria-current],.tabs a:hover{color:var(--accent);border-color:var(--accent);font-weight:650}
.wrap{display:grid;grid-template-columns:250px minmax(0,1fr);gap:clamp(28px,5vw,76px);padding-top:48px;padding-bottom:55px}
aside{min-width:0}
.toc{position:sticky;top:26px;max-height:calc(100vh - 52px);overflow:auto;padding-right:9px}
.toc strong{display:block;font-size:14px;color:var(--ink);margin-bottom:12px;letter-spacing:.08em}
:is(.toc,details) nav a{display:flex;align-items:baseline;gap:10px;padding:8px 4px;text-decoration:none;line-height:1.65;color:var(--muted);font-size:14px}
:is(.toc,details) nav a:hover{color:var(--accent);text-decoration:underline}
:is(.toc,details) b{font-size:12px;letter-spacing:.04em;color:var(--accent);font-weight:550;min-width:18px;font-variant-numeric:tabular-nums}
main{min-width:0;max-width:752px;overflow-wrap:anywhere;word-break:normal}
h1,h2,h3{color:var(--ink);text-wrap:balance;line-height:1.45;font-weight:700}
h1{font-size:clamp(26px,3.3vw,36px);letter-spacing:-.025em;margin:0 0 22px}
.meta{display:grid;grid-template-columns:1fr 1fr;gap:6px 20px;font-size:14px;color:var(--muted);line-height:1.7;background:var(--tint);border-radius:14px;padding:19px 24px;margin-bottom:28px}
.meta span{min-width:0}
.meta span:last-child,.meta span:nth-child(3),.meta span:nth-child(4){grid-column:1/-1}
details{display:none}
h2{font-size:23px;border-top:1px solid var(--rule);margin:38px 0 14px;padding-top:28px;scroll-margin-top:12px}
h2:target{color:var(--accent)}
h3{font-size:18px;color:var(--accent);margin:28px 0 8px}
h3#time{scroll-margin-top:24px}
p{margin:0 0 15px}
p.lead{color:var(--ink)}
p.lead:first-of-type{font-weight:550}
.source{margin:14px 0 0;color:var(--muted);font-size:14px}
.contact-link{margin-top:6px;border-top:1px solid var(--rule)}
#contact{margin:34px 0 0;padding:14px 18px;background:var(--tint);border-radius:0 12px 12px 0;border-left:3px solid var(--accent);scroll-margin-top:20px;font-size:15px}
#contact:target{outline:2px solid var(--accent);outline-offset:5px}
#contact strong{font-size:18px;color:var(--ink)}
#contact a{display:inline-block;padding-block:4px}
#contact p{margin:5px 0}
.channels{display:flex;flex-wrap:wrap;gap:0 18px}
.channels a{padding:3px 0}
.services{border-collapse:collapse;margin:18px 0 24px;table-layout:fixed;width:100%;font-size:15px;text-align:left;line-height:1.75}
.services th,.services td{padding:12px;vertical-align:top;border:1px solid var(--rule);text-align:left}
.services th{color:var(--ink)}
.services thead th{background:var(--tint)}
.services th:first-child{width:24%}
@media(max-width:720px){
 .services,.services tr,.services tbody,.services th,.services td{display:block}
 .services thead{display:none}
 .services tr{margin:16px 0;border:1px solid var(--rule);border-radius:12px;overflow:hidden}
 .services th:first-child{width:100%;background:var(--tint)}
 .services th,.services td{border:none;padding:10px 14px}
 .services td+td{padding-top:0}
}
.url{font:14px/1.7 system-ui,sans-serif;margin:1px 0 14px}
footer{font-size:13px;border-top:1px solid var(--rule);padding-top:24px;margin-top:38px;color:var(--muted)}
@media(max-width:940px){
 .wrap{display:block;max-width:816px;padding-top:32px}
 .bar,.wrap{padding-left:28px;padding-right:28px}
 aside{display:none}
 details{display:block;margin:0 0 22px;border-block:1px solid var(--rule);padding:0 4px}
 summary{cursor:pointer;color:var(--accent);font-size:15px;font-weight:650;padding:10px 0;min-height:46px}
 details nav{margin:0 0 10px}
 details nav a{min-height:42px}
 details+h2{margin-top:0;border:0;padding-top:0}
}
@media(max-width:705px){
 .bar,.wrap{padding-left:20px;padding-right:20px}
 .bar{flex-wrap:wrap;gap:0;padding-top:14px}
 .identity{width:100%;font-size:20px}
 .tabs{width:100%;justify-content:space-between;gap:6px;font-size:14px;margin-top:6px}
 .tabs a{padding:10px 0 11px;text-align:center}
 .wrap{padding-top:22px}
 h1{font-size:clamp(23px,6.1vw,28px);margin:0 0 16px}
 h2{font-size:20px;margin-top:28px;padding-top:20px}
 h3{font-size:17px}
 .meta{display:flex;flex-direction:column;font-size:13.5px;line-height:1.65;gap:5px;padding:14px 16px;margin-bottom:16px}
 .meta a{overflow-wrap:anywhere}
 body{line-height:1.85}
}
@media(max-width:350px){.bar,.wrap{padding-inline:14px}.tabs{font-size:13px}.platform{font-size:12px}}
@media(prefers-color-scheme:dark){:root{--bg:#10211f;--ink:#f4f9f6;--text:#d9e7e2;--muted:#b6cbc5;--accent:#75dfc4;--tint:#1b3430;--rule:#324a46;--soft:#162c28}}
@media print{body{background:white;font-size:11pt;color:black;--ink:black;--text:black;--muted:#333;--accent:#12473d;--rule:#ddd}header,aside,footer,details{display:none}.wrap{display:block;padding:0}main{max-width:none}.meta{padding:0;font-size:10pt;background:none}h2,h3,.source{break-after:avoid}p{orphans:2;widows:2}}
</style>
</head>
<body id="top"><header><div class="bar standalone"><div class="identity"><span class="lens" aria-hidden="true"></span>Z Monitor<span class="platform">鸿蒙手机版</span></div>
</div></header>
<div class="wrap"><aside><div class="toc"><strong>本页目录</strong><nav aria-label="章节导航"><a href="#s1"><b>01</b>相机与网络连接</a>
<a href="#s2"><b>02</b>监看、拍摄和相机照片</a>
<a href="#s3"><b>03</b>本地设置与系统权限</a>
<a href="#s4"><b>04</b>说明确认及可选服务</a>
<a href="#s5"><b>05</b>华为账号、头像和昵称</a>
<a href="#s6"><b>06</b>永久会员、订单与退款</a>
<a href="#s7"><b>07</b>专属码、通用码、体验码与网络校时</a>
<a href="#s8"><b>08</b>密钥与敏感数据保护</a>
<a href="#s9"><b>09</b>开发者收到的申请与签发记录</a>
<a href="#s10"><b>10</b>保存、退出、升级与删除</a>
<a href="#s11"><b>11</b>第三方服务、未成年人及政策更新</a>
<a class="contact-link" href="#contact"><b aria-hidden="true">@</b>联系方式</a></nav></div></aside>
<main><article><h1 class="line">Z Monitor V1.5.1 隐私政策</h1>
<div class="meta"><span class="line">更新日期：2026 年 12 月 24 日</span>
<span class="line">说明版本：2026-12-24.9</span>
<span class="line">适用范围：Z Monitor V1.5.1 鸿蒙手机版（系统接口版本 26 及以上），仅面向中国大陆年满 16 周岁的用户（16+）。</span>
<span class="line">生效时间：您首次同意本版政策时生效。</span>
<span class="line">运营者：胡绍阳</span>
<span class="line">隐私政策页面：<a href="./" rel="noreferrer">https://lover-yang.github.io/z-monitor-privacy/mobile/</a></span></div>
<details><summary>查看目录</summary><nav aria-label="章节导航"><a href="#s1"><b>01</b>相机与网络连接</a>
<a href="#s2"><b>02</b>监看、拍摄和相机照片</a>
<a href="#s3"><b>03</b>本地设置与系统权限</a>
<a href="#s4"><b>04</b>说明确认及可选服务</a>
<a href="#s5"><b>05</b>华为账号、头像和昵称</a>
<a href="#s6"><b>06</b>永久会员、订单与退款</a>
<a href="#s7"><b>07</b>专属码、通用码、体验码与网络校时</a>
<a href="#s8"><b>08</b>密钥与敏感数据保护</a>
<a href="#s9"><b>09</b>开发者收到的申请与签发记录</a>
<a href="#s10"><b>10</b>保存、退出、升级与删除</a>
<a href="#s11"><b>11</b>第三方服务、未成年人及政策更新</a>
<a class="contact-link" href="#contact"><b aria-hidden="true">@</b>联系方式</a></nav></details>
<p class="line lead">本政策适用于 Z Monitor 鸿蒙手机版。您可以不登录使用部分相机功能。使用会员服务时，需要登录华为账号。永久会员可以通过华为应用内购买或有效兑换码开通。领取体验、查看价格、核对订单和恢复购买不会扣款。</p>
<p class="line lead">相机画面和照片在本机处理，应用不会自动上传给运营者。登录验证、获取华为公钥、加载头像、查询价格、购买、查单和手动检查更新需要联网。应用内扫码和识图在本机进行。使用外部扫码工具或华为聚合链接可能联网，详见第七节。</p>
<p class="line lead">您同意本政策后，应用可能在登录前向国内授时服务商请求时间，用于核对通用码期限、体验期和订单查询间隔。授时服务商会收到您的网络出口 IP 地址。专属码兑换和已兑换永久会员的恢复无需联网校时。</p>
<p class="line lead">如果您主动向开发者发送申请码，开发者会收到您的账号绑定标识和设备公钥。申请码的内容和使用方式见第七、九节。</p>
<h2 class="line" id="s1">一、相机与网络连接</h2>
<p class="line">进入或恢复 Wi-Fi 连接页时（含按启动偏好进入），应用只核对当前网络，不读取附近网络列表。切换或维持相机 Wi-Fi 连接时，应用也会按需核对当前网络。应用使用系统网络标识和相机局域网地址建立连接。</p>
<p class="line">打开 Wi-Fi 网络选择窗口、手动刷新或从蓝牙切换到 Wi-Fi 查找相机时，应用可请求系统扫描并读取附近网络列表，包括网络名称、接入点标识、信号强度和加密类型。窗口打开期间，若系统扫描结果或 Wi-Fi 开关状态变化，应用会更新列表。</p>
<p class="line">准备蓝牙连接时（含您开启的自动连接），应用会核对当前 Wi-Fi 的连接状态、网络名称、接入点标识和信号强度，并与本机热点记录比对，避免与相机热点冲突。此操作不读取附近网络列表。</p>
<p class="line">输入的 Wi-Fi 密码用于请求系统连接，应用自己的连接历史不保存密码。系统可能按您的选择保存网络配置。本机历史可保存已成功连接的网络名称、加密类型、系统配置编号、相机地址和最近连接时间，用于下次重连。</p>
<p class="line">使用蓝牙时，应用按系统授权进行发现、配对和遥控，处理设备名称、系统设备引用、信号、相机型号、能力、必要识别信息和拍摄状态。首次配对需按系统或相机提示确认。本机最多保存最近三台已完整核对相机的档案，包括名称、系统设备引用、连接类型、最近连接时间和用于核对相机的加盐摘要。原始相机识别字段、配对码和配对密钥不作为该档案持久保存。恢复连接前仍核对设备，不只凭名称认定同一相机。</p>
<p class="line">您主动从蓝牙切换至 Wi-Fi 时，应用尝试唤醒相机 Wi-Fi，再按本次扫描结果查找热点。已配对但不支持蓝牙拍摄的相机也可尝试切换。相机不支持唤醒时，请按提示手动开启。应用不读取相机保存的热点密码。删除应用历史不会自动删除系统网络配置或解除系统配对。</p>
<p class="line">USB 连接使用系统提供的设备名称、接口及访问状态，按提示取得设备访问授权。手机热点由您在系统中管理，应用在本地网络发现相机或连接您指定的地址，不会自动开启手机热点。热点配对 PIN 仅在本轮内存中核对，不写入日志或历史。用于重连的本机连接标识、相机地址和已核对的授权记录保存在应用私有空间。热点连接历史最多保留 20 条，包含地址、端口和验证标记。</p>
<h2 class="line" id="s2">二、监看、拍摄和相机照片</h2>
<p class="line">应用在本机显示实时画面，计算直方图、峰值和斑马纹。触屏对焦时，应用用点击坐标生成相机指令。拍照、录像、延迟、间隔和长曝光操作会处理指令、计时及相机返回的状态。应用不利用这些画面识别个人身份或建立广告画像。</p>
<p class="line">会员连接相机后可在相机控制设置中开启快速拍照。应用按账号标识的摘要在本机保存开关偏好。使用支持的拍摄模式时，会员长按快门约 1 秒可请求连拍，松手后应用停止继续发出拍摄请求，实际拍摄以机身状态为准。</p>
<p class="line">已登录且有预览保存权限时，在非精简监看等条件满足的情况下，普通拍照会自动尝试把提交拍照指令时的 JPEG 预览帧保存到应用私有空间。索引包含文件路径、时间、大小、格式及尺寸。预览画面可能与曝光瞬间不同。快速拍照和长按连拍不逐张保存预览。您可按第十节的步骤清空本机副本。</p>
<p class="line">打开相机相册时，应用读取文件目录、标识、名称、类型、大小、拍摄时间及可得参数，按需取得缩略图和较大预览。您主动下载时，应用接收所选 JPG 或 RAW／NEF 照片，经完整性校验后保存到您选择的目录，不删除相机原片、不覆盖目标目录中的已有文件。</p>
<p class="line">原片可能包含人物影像、拍摄参数、机身或镜头信息、序列号及嵌入的位置。原样导出会保留这些信息。分享前请检查照片及其元数据。</p>
<p class="line">系统文件选择器向应用授予本次会话所需的目录访问权限，批量保存共用该授权。重新进入传图时需重新选择目录。应用不保留供下次直接访问的目录授权或选择历史。</p>
<p class="line">应用在本机保存分组和命名偏好、最多 1000 条导出回执及另行管理的清理记录，用于避免重复导出、核对结果和清理未完成文件。记录可能包含来源标识、目录或文件地址、名称、大小、校验值和完成状态。相机来源标识可能由厂商、型号和序列号计算得出，部分照片的拍摄标识还可能直接包含机身序列号、快门计数和拍摄时间。</p>
<p class="line">同一相机的目录和缩略图可在内存中复用。传输队列不跨应用重启保留。应用会清理预览缓存和未完成的自有临时文件，清理失败时保留必要记录以便重试。</p>
<p class="line">已导出的原片由您在接收目录中管理，清除应用数据或卸载不一定删除它们。接收目录如由云盘或同步服务管理，相关服务可能按您的设置同步文件，这不属于本应用主动上传。</p>
<h2 class="line" id="s3">三、本地设置与系统权限</h2>
<p class="line">应用在本机保存外观、监看、拍摄、传图偏好及本次政策确认版本。应用不自动上传运行诊断记录。连接历史、导出回执和未完成文件清理记录用于重连、核对传图结果和清理临时文件。</p>
<p class="line">启动偏好按本机访客和各登录账号分别保存。应用用账号与应用标识的摘要区分用户，记录默认启动页面、最近使用的功能与连接方式、蓝牙自动连接开关。成功核对蓝牙相机后，即使开关关闭，也会保存由当前用户标记和系统设备引用计算的最近目标摘要，以便下次开启时匹配相机。摘要仍可能关联账号或设备，不是匿名信息。启动偏好及目标摘要不发送给会员服务。</p>
<p class="line">“启动时自动连接蓝牙”默认关闭。开启后，仅在启动进入蓝牙页面、当前身份允许、已有系统授权且能匹配已核对的相机时，应用才会尝试连接。不会自动配对新设备或拍照。在设置中关闭开关可停止后续自动尝试。关闭开关不清除偏好或连接历史。</p>
<p class="line">应用按功能使用以下权限。</p>
<p class="line">网络访问权限用于连接相机，以及登录账号、查询订单、联网校时和检查更新。</p>
<p class="line">网络状态权限用于判断手机是否已连接网络。无线网络信息权限用于识别当前网络和发现相机。无线网络配置权限用于向系统请求连接您选择的网络。</p>
<p class="line">蓝牙权限用于发现相机、配对、建立连接和遥控拍摄。</p>
<p class="line">USB 访问、目录选择、扫码、选图和保存图片通过系统授权或相应系统组件完成。与卸载后保留记录有关的系统权限见第八节。拒绝或撤回某项授权会影响依赖它的功能。您可在系统设置中管理可撤回的权限。兑换无需手机真实 MAC 地址、通讯录、短信、手机号或定位权限。</p>
<p class="line">只有您点击设置中的“版本信息”时，应用才调用华为应用市场更新服务（AppGallery Kit），使用应用标识、已安装版本和服务所需的设备、系统及网络信息检查可用更新。是否更新由您在系统界面确认。应用不会为检查更新提交相机照片、连接历史、兑换码或购买凭据。</p>
<h2 class="line" id="s4">四、说明确认及可选服务</h2>
<p class="line">首次启动或本机记录与新版说明不一致时，您可分别阅读隐私政策、用户协议和第三方服务清单。点击“同意并继续”后，应用开始提供服务。本机的同意记录只保存说明版本号。点击“暂不使用并退出”，再确认“拒绝并退出”，应用不会写入本次同意记录。阅读或同意这些文件不会代替华为账号授权、设备权限申请或购买确认，也不会改变已有会员资格。</p>
<p class="line">首次登录、生成申请码、复制申请码、兑换及领取体验均由您主动操作。您登录过的原账号按第五节自动核对和恢复。您可在设置中退出登录，停止该账号的自动恢复。您可以继续使用未登录功能。</p>
<h2 class="line" id="s5">五、华为账号、头像和昵称</h2>
<p class="line">您在设置中主动登录，或者应用为原账号自动续期时，应用通过华为账号服务取得身份凭据，并通过互联网取得华为官方公钥，在本机验证签名、应用标识、请求校验值及有效期。应用使用验证后的账号标识辨认用户，登录流程无需向开发者提供华为账号密码、手机号、邮箱或地址。公钥读取请求不附带您的账号标识或身份令牌。</p>
<p class="line">首次登录时，应用会同时申请基础身份和可选的头像、昵称授权。您同意提供资料后，应用处理昵称及头像地址，用于账号页展示。您可以补充授权或更新资料。未授权资料时仍可进行基础登录。加载头像会请求华为账号服务提供的 HTTPS 地址，图片服务会接收到提供图片所需的网络信息，例如 IP 地址和请求信息。应用不会随登录或头像请求附带相机照片、连接密码或文件目录。</p>
<p class="line">应用将经验证的账号标识、应用标识、签发和到期时间、可得的账号范围标识、资料授权状态及可选的昵称、头像地址保存在本机系统安全资产存储。相关资产需解锁设备后访问，并关闭云同步。启动或返回前台时，应用核对当前系统华为账号与本机记录。原账号匹配且登录记录仍有效时，可离线恢复。</p>
<p class="line">登录凭据到期后，若系统确认仍是原账号，应用在前台向华为账号服务尝试免交互续期，使用原有授权范围。新凭据经联网验证并确认属于原账号后，应用恢复登录。</p>
<p class="line">如果手机仅连接无法上网的相机热点、设备尚未解锁、账号服务暂不可用，或自动核对账号、续期超时，应用会保留已有的登录恢复记录和会员凭证，在前台重试。您也可以在账号页点击“重新核对账号”。身份待核对期间，您可使用未登录功能，原账号资料和需要登录的新操作待核对通过后开放。自动续期不弹出授权页，也不会为登录切换相机网络。首次登录、主动退出、确认更换系统账号或需要重新授权时，由您在设置中主动登录。</p>
<p class="line">本版通过华为服务和本机校验核对会员资格，未启用运营者自建的在线会员查询。应用不向运营者发送华为身份令牌或订单凭据，不在登录恢复记录或购买记录中保存原始身份令牌。退出应用内登录不影响系统华为账号，系统头像缓存由相应组件管理。</p>
<h2 class="line" id="s6">六、永久会员、订单与退款</h2>
<p class="line">应用启动和返回前台时核对本机登录，不会为查询会员自动弹出登录授权。每次冷启动确认当前账号时，应用先核验本机购买记录，再尝试向华为查询未完成订单和当前权益。登录、返回前台、打开会员页、购买或恢复购买时，应用也会按需查询商品和订单。若优惠结束时会员页仍打开，应用可能重新核对订单和价格。</p>
<p class="line">有待处理订单时，应用可在前台每隔约 30 秒补查一次，确认付款和发货结果。没有待处理订单时，应用不会仅因停留在前台或查询失败而定时查单或获取价格。</p>
<p class="line">通过华为购买的永久会员属于非消耗型商品，一次买断，不自动续费。您主动选择“开通永久会员”或“支持开发”时，应用才会发起华为应用内支付。两种入口购买的是同一商品，购买记录与兑换记录分开核验。</p>
<p class="line">冷启动自动恢复原账号时，如果本机有有效或已暂停的购买记录，且没有待处理订单，应用会先核对未完成订单和当前权益。两项查询均成功后，若仍未核实该笔购买是否有效或已撤销，应用会进一步查询历史订单。历史订单用于核对撤销状态，不能单凭历史记录开通会员。为判断是否需要暂停该笔购买权益，应用在本机按账号和订单保存连续查空次数、首次和最近一次查空时间及核对状态。</p>
<p class="line">同一账号、同一订单在至少 3 次不同的冷启动中连续查空，且首次与末次间隔满 24 小时，应用才会暂停该笔购买权益。每次均须确认联网、取得可信网络时间，且三项查询全部成功、结果均为空。核实有效购买，或冷启动时三项查询均成功且至少一项有订单，都会中断连续查空。只有冷启动自动恢复原账号时的核对才计数，每次冷启动最多计一次。断网、超时、无法确认时间或查询失败不计入次数。主动登录、返回前台、手动查询和切换账号不增加次数。</p>
<p class="line">华为应用内支付服务（IAP Kit）处理交易所需的应用、账号、商品、交易及退款信息，向应用提供商品名称、价格和购买结果。发起购买时，应用向华为提交订单关联标识，其中包含一次性随机值和根据该随机值、当前账号、应用、商品及交易环境等信息计算的摘要，用于核对订单归属。应用在本机验证华为签名，核对订单号、购买令牌、购买时间、商品、账号关联及撤销状态等信息。有效权益保存成功后，应用按需向华为提交商品类型、订单号和购买令牌，确认发货。应用不获取支付密码或银行卡号，也不向华为支付服务提交相机照片、热点密码或兑换码。</p>
<p class="line">为避免重复发放、支持离线使用及核对退款，应用按账号、应用、商品和交易环境在本机系统安全资产中保存最近一笔购买的权益状态、由订单号和购买令牌计算的摘要、购买和签名时间、核对版本及待处理标记。摘要仍按可关联个人的信息保护。购买记录和用于重装恢复的购买凭证均不保存原始订单凭据、完整订单号或购买令牌。退出登录后本机保留原账号的购买记录，供再次登录时核对。</p>
<p class="line">升级后，应用首次读取相应账号的购买记录时，会尝试清理旧版单独保存的查单统计。清理不影响购买凭证、订单撤销记录或判断是否暂停购买权益所需的连续查空记录。</p>
<p class="line">付款后未及时开通或购买权益暂停时，请用原购买账号联网选择“恢复购买”，无需再次支付。暂停期间不能重复购买，再次查到并核验有效订单即可恢复，已激活的兑换权益不受影响。没有其他永久会员权益且无待确认购买时，仍可使用有效兑换码。</p>
<p class="line">网络中断或订单列表暂时为空不会直接取消已核实的权益。应用不接收实时退款通知，也不会将查空认定为退款。核验华为签名的对应订单撤销信息后，应用仅撤销该笔订单的购买权益，其他有效授权继续适用。</p>
<p class="line">退款与本机权益更新之间可能存在延迟。退出、卸载或清除本机数据不会取消华为订单或删除华为持有的交易记录。如需查阅、更正或删除相关信息，可按第十一节的说明联系运营者。</p>
<p class="line">应用按账号分开保存专属码（定向兑换）凭证和通用码激活回执。核对原凭证时，应用验证记录的完整性以及与当前账号、应用和本机的绑定，并对专属码核对签发方签名和设备密钥。重装后，应用还可使用第十节所述的本机恢复凭证。在本次运行中，同一账号的资格已经完整核验且当前身份仍可确认时，遇到临时读取或系统服务错误可继续使用已核验的资格，应用会再次核对。首次核验或重新启动后，核验通过才开放相应权益。签名、完整性或绑定校验失败的记录不能用于恢复。</p>
<p class="line">退出或切换账号后不将原账号权益赋给其他账号。权益变化后不再开始超出当前权限的新操作，已经开始的拍摄或传图按原有规则完成或取消，不因权益变化删除已经保存的照片。体验须由您主动领取，应用不提供云相册服务。</p>
<h2 class="line" id="s7">七、专属码、通用码、体验码与网络校时</h2>
<h3 class="line">1. 生成和分享申请码</h3>
<p class="line">登录后，在“设置 → 账号 → 兑换码激活”中点击“申请永久激活码”，应用会读取设备公钥。只有在本机没有本应用的专用密钥时，才会创建密钥。申请码包含应用包名、应用 Client ID、已验证的账号绑定标识和设备公钥，用于将授权绑定到本应用、账号和设备。</p>
<p class="line">申请码可解码还原，账号字段未加密。收到申请码的人可能识别同一账号或设备的多次申请，请勿公开。设备绑定使用本应用的密钥，无需读取手机 IMEI、序列号或真实 MAC 地址。重置系统可能使密钥失效。</p>
<p class="line">华为扫码服务（Scan Kit）在本机生成申请码二维码。图片与文字包含相同的账号绑定信息和设备公钥，请只发给负责签发的开发者。</p>
<p class="line">只有点击“复制文字”或“复制图片”，应用才会将申请码或卡片写入本机剪贴板。应用不主动读取或清空剪贴板，不请求跨设备同步。您可自行清除或覆盖内容。粘贴到输入框的内容只用于本次兑换。</p>
<p class="line">复制或保存图片时，应用只截取申请码卡片。点击“保存图片”并通过系统保存控件临时授权后，应用将 PNG 图片写入相册。截图和保存的图片可能随相册设置同步到云端，退出账号或卸载应用后仍可能保留。您可在相册中删除。</p>
<p class="line">应用不会自动上传申请码。您发送后，开发者会收到码内信息，邮件或聊天服务按各自规则处理发送内容。申请码本身无法证明华为账号归属。开发者签发前会核对授权对象，无需您提供账号密码、设备私钥或无关信息。</p>
<h3 class="line">2. 扫码、识别图片和打开激活链接</h3>
<p class="line">点击“扫码激活”或“扫码”后，华为 Scan Kit 才会调用手机摄像头识别二维码。选择“从文件识别”“相册”或“文件”时，应用只在本机识别您通过系统选择器选定的图片，不遍历相册或文件夹，不另存图片或路径，不向运营者上传摄像头画面、所选图片或识别结果。</p>
<p class="line">应用在本机识别码的类型，按需预检格式、签名及账号和设备绑定关系。识别结果只填入输入框。您点击“确认激活专属码”“确认激活通用码”或“确认领取体验”后，应用通过校验并保存成功，权益才会生效。取消扫码或选图后仍可手动输入。</p>
<p class="line">应用不会为扫码或识图联网、打开码中的网址或下载云端图片。使用华为扫一扫、微信、浏览器等外部工具时，相应工具可能读取完整码值并联网。华为聚合链接（App Linking）用于唤起应用并进入兑换界面，链接服务可能收到访问地址、IP 地址和跳转所需的请求信息。请勿公开专属码图片或链接。</p>
<p class="line">应用在本机解析系统传入的激活链接。等待启动、阅读隐私提示或登录时，激活信息在内存中最多暂存 2 分钟。超时可重新扫码，不影响兑换码本身的有效期。核对账号、订单和时间可能另行联网。</p>
<h3 class="line">3. 兑换专属码和通用码</h3>
<p class="line">点击“确认激活专属码”后，应用在本机解密，核验签名及应用、账号和设备绑定关系。校验通过并保存成功后，会员生效。专属码没有兑换期限，不能跨账号或跨设备密钥使用。若能确认当前账号且原设备密钥可用，您可离线兑换。首次登录华为账号通常需要联网。</p>
<p class="line">通用码按平台和批次签发。登录后可直接输入鸿蒙通用码，无需提供个人申请码。应用在本机核对通用码和激活期限。本批通用码自北京时间（东八区）2027 年 1 月 31 日 23:59:59 起停止新激活。激活成功后，本机保存与当前华为账号和设备绑定的永久会员回执。恢复时不再检查激活期限。</p>
<h3 class="line">4. 领取和恢复会员体验</h3>
<p class="line">登录后可用体验码领取会员体验，无需提交个人申请码。应用在本机核验签名。按北京时间每两个月一期，同一手机、同一系统用户、同一华为账号每期限领一次。体验从领取起连续 15 天（360 小时），可跨期使用。体验不能叠加，跨期使用不占用下一期的领取资格。到期不扣款，不影响永久会员权益。</p>
<p class="line">领取或恢复体验时，应用优先使用近期可信网络时间。若无可用结果，应用会联网交叉核对两个不同来源的时间。核对成功后，只要应用进程未结束、账号未变，断网时也能按手机开机计时计算剩余体验时间。</p>
<h3 class="line" id="time">5. 什么时候会联网校时</h3>
<p class="line">首次同意本政策后，即使您还没登录或输入兑换码，应用也可能提前联网校时，减少等待。此后，启动应用、返回前台、登录、打开会员页、生成或复制申请码、提交通用码、领取或恢复体验时，应用会按需校时。</p>
<p class="line">只有第六节所述三项订单查询均成功且结果均为空，本机又没有可用的近期校时结果时，应用才会为这次查询单独通过 HTTPS 核对两个不同来源的时间。通用码截止后，仍可能需要核对订单连续查空的间隔。</p>
<h3 class="line">6. 校时会发送和保存哪些信息</h3>
<p class="line">校时无需定位权限。授时服务商会收到您的网络出口 IP 地址、随机值和必要的网络请求信息。校时请求不附带账号、身份令牌、设备密钥、申请码、激活码、体验码、体验记录、订单、相机信息或照片。</p>
<p class="line">网络出口 IP 地址可能与您或您的网络相关联。如需核对请求，可通过官网隐私政策页的“联系方式”联系运营者。请说明请求时间和服务名称，无需发送密码、申请码或照片。</p>
<p class="line">为核对通用码期限，应用在本机只保存最近一次核实的时间，不保存各服务器的校时历史。订单和体验记录的保存方式见第六、八节。</p>
<h3 class="line">7. 应用如何核对时间</h3>
<p class="line">应用只使用国内授时源，先通过网络时间协议（NTP/SNTP）向腾讯云（ntp.tencent.com）和中国计量科学研究院（ntp1.nim.ac.cn）请求时间。计量院首个地址无有效回复时，可改用 ntp2.nim.ac.cn。计量院的两个地址只算一个来源。请求通过 UDP 端口 123 发送，用一次性随机值匹配回复。请求和回复未经加密，也不提供服务器身份认证。</p>
<p class="line">如未及时取得一致结果，或需复核通用码是否截止，应用会启用备用校时来源。应用通过 HTTPS HEAD 请求读取响应头中的时间，用随机参数避免使用缓存。先请求华为云（www.huaweicloud.com）、腾讯云（cloud.tencent.com）和百度（www.baidu.com），必要时再请求 WPS（www.wps.cn）和哔哩哔哩（www.bilibili.com）。</p>
<p class="line">应用分别核对两种方式的结果。同一种方式下，两个不同来源的时间对齐后相差不超过 5 秒，才采用其中较新的时间。</p>
<h3 class="line">8. 校时失败有什么影响</h3>
<p class="line">校时失败不影响定向兑换和已有永久会员权益。无法核实时间的订单查询不计入连续查空次数。若暂时无法确认当前时间，您需要联网重试，才能激活新的通用码或领取体验。</p>
<p class="line">应用进程或手机重启后，若无法核对时间，体验会暂停。联网核验成功后可以继续使用剩余时间，原到期时间不变。</p>
<h2 class="line" id="s8">八、密钥与敏感数据保护</h2>
<p class="line">设备公钥、申请码、与账号或设备关联的摘要和恢复凭证，可能单独或结合其他记录关联到您。应用将这些资料用于绑定授权、验证及恢复权益。泄露可能使他人关联申请记录或冒用授权。我们限制资料的使用范围，按下述方式分别保护。请勿将完整申请码、专属码或凭证截图公开发布。</p>
<p class="line">开发者使用签发私钥为兑换凭证签名。手机应用仅配置验签公钥。签发私钥由开发者加密保管，与手机设备密钥、应用安装签名和华为账号密钥分开管理。</p>
<p class="line">应用使用 HarmonyOS 系统密钥服务生成和保管专属码所需的设备私钥，不导出该私钥，也不将其发送给开发者。设备公钥用于生成申请码和核对绑定关系。专属码在签发端加密，手机在本机解密并核对完整性和签发方签名。</p>
<p class="line">验证过程中，应用会在内存中短暂处理临时密钥，不将其写入持久存储或日志。实际保护能力取决于设备及系统。</p>
<p class="line">登录记录、已确认会员记录、定向兑换凭证、通用码激活回执及最新校时时间戳使用系统安全资产存储保护，相关资产设为设备解锁时访问并关闭资产云同步。兑换记录按账号隔离，使用时重新验证。JSON、Base64 或摘要本身不等于加密或匿名化。</p>
<p class="line">为在本机卸载重装后恢复永久会员，应用使用系统持久化存储权限。应用请求系统安全资产存储在普通卸载后保留恢复凭证和随机生成的本机恢复校验密钥。购买和兑换分别使用独立的凭证和密钥。这些数据仅在设备解锁后供本应用在本机核验，关闭云同步，不上传给运营者，也不能用于登录。</p>
<p class="line">华为购买恢复凭证按账号、应用、商品和交易环境隔离，包含订单摘要、购买和签名时间、记录修订号、权益状态（有效、暂停或撤销）及校验信息。同一范围内仅保留最近一笔购买状态。确认退款后，记录该笔订单的撤销状态，防止旧凭证再次开通该笔权益。</p>
<p class="line">同一账号的专属码和通用码共用一条永久会员兑换恢复凭证，包含账号和应用绑定信息、本机校验信息，以及专属码的签发证明或通用码的激活记录。兑换恢复凭证不含华为支付订单。</p>
<p class="line">为核对剩余体验时间和避免同一期重复领取，应用使用上述持久化存储权限，在系统安全资产中单独保存体验记录和校验密钥。记录按应用标识和账号标识的摘要区分，每个账号只保留最近一次领取的期号、领取时间、最后核对时间及完整性校验信息，不保存完整体验码。摘要仍可能关联个人。相关资产仅在设备解锁时访问，关闭云同步，不上传给运营者。</p>
<p class="line">应用使用系统密钥服务保护校验密钥，以发现本机记录的内容、用途或账号绑定被修改的情况。完整性验证失败时，应用保留记录供后续核对，不凭该记录授予权益。</p>
<p class="line">普通设置、相机照片和传输文件不适用专属码的加密机制。相机通信的保护能力取决于机身和连接协议，请使用可信的网络。华为账号和购买服务通过华为官方接口处理，网络校时方式见第七节。</p>
<h2 class="line" id="s9">九、开发者收到的申请与签发记录</h2>
<p class="line">您主动申请定向授权时，开发者接收申请码及必要的沟通信息，用于核对授权对象、交付兑换码和处理后续问题。独立签发工具解析申请码，并保存凭证编号、申请码摘要、账号和设备公钥指纹、权益类型、签发时间、兑换码摘要及完整兑换码文件。这里的“指纹”指用于核对账号或公钥的数字摘要，手机应用不会为此采集您的生物指纹。签发时间用于核对记录，不代表兑换到期时间。</p>
<p class="line">开发者使用批量管理或导出功能时，还可能保存人工填写的备注、指纹、完整兑换码和输出文件位置等清单。备注只应用于授权管理，不应包含与申请无关的身份资料。申请码、指纹、摘要和备注可能与个人关联，仍按个人信息及授权资料保护，不因使用摘要而视为匿名。</p>
<p class="line">这些资料由开发者在其控制的签发设备及受保护备份中管理，不由手机应用自动上传到会员服务器。您无需向开发者提供设备私钥、华为账号密码或相机照片以完成通常的兑换申请。通信渠道中由您主动提供的其他信息，按处理本次请求所必需的范围使用。</p>
<p class="line">开发者按授权核对、交付、权益证明和实际争议处理所需的最短期限保留相关记录。申请交付完成后，删除不再需要的申请码副本和沟通资料。仍需核实权益或处理争议的，只保留必要资料，直至相应事项处理完毕。会员永久有效不代表沟通资料永久保留。</p>
<p class="line">签发工具没有自动定期删除功能。开发者在交付完成、争议处理结束或收到删除请求时，人工复核签发记录、导出清单、文件和备份。保存目的已实现、无法实现或不再必要时，删除或匿名化相应内容。依法必须保留或因技术原因暂时难以删除的，仅进行存储和必要的安全保护。</p>
<p class="line">您可通过官网隐私政策页列出的联系方式，请求查阅、复制、更正或删除开发者收到的申请与签发资料。我们仅在处理请求所必需时核对申请或凭证信息。如依法需保留，会说明原因，并停止超出存储和安全保护所必需的处理。删除开发者记录不会远程清除您手机或通信服务中的副本，可能影响后续凭证核对或问题处理，但不作为拒绝您行使权利的理由。</p>
<h2 class="line" id="s10">十、保存、退出、升级与删除</h2>
<p class="line">已验证的本机登录记录用于恢复同一账号。凭据到期后，可保留原账号标识等恢复信息以便免交互续期。您在应用内退出登录，或应用确认已经换号、需要重新授权时，会清理相应登录恢复记录。退出登录后，应用立即停用当前账号权益，清空页面中的兑换输入，并保留原账号的本机激活凭证、通用码激活回执和设备密钥，供再次登录原账号时核验。</p>
<p class="line">通过专属码或通用码激活永久会员后，应用在本机保留原凭证，并另存恢复凭证。老用户请先在原手机上覆盖升级，登录原华为账号。应用核验原记录后自动保存恢复凭证，保留原记录。若原记录在迁移前已丢失，仅凭账号无法补建凭证。</p>
<p class="line">华为购买的永久会员在本机核验通过后，应用另存购买恢复凭证。若会员页提示恢复凭证待保存，当前购买权益仍然有效，请暂勿卸载，以免影响重装后的本机恢复。老用户请在原手机上覆盖升级并登录原购买账号，以便应用核验已有购买记录。若本机没有可核验的记录，可联网选择“恢复购买”。</p>
<p class="line">普通卸载后，若系统仍保有相应凭证和校验密钥，且您在原手机的同一系统用户下重装应用身份相同的 Z Monitor 并登录原华为账号，应用会自动核验本机恢复凭证。登录及账号核对可能需要联网。核验通过且权益仍有效时，应用恢复永久会员，无需再次付款或输入激活码。退出或换号不清除恢复凭证，其他账号不能使用。换机、删除系统用户或恢复出厂设置后，无法通过本机凭证恢复。清除数据或应用身份变化也可能导致恢复失败。</p>
<p class="line">如无可用的恢复凭证，原设备密钥仍可用时，可登录原账号并用保留的专属码重新验证。通用码只能在该批次截止前重新激活。通过华为购买的会员可在新设备登录原购买账号后联网选择“恢复购买”。</p>
<p class="line">体验到期、退出账号或普通卸载后，系统可能继续保留体验记录和校验密钥。下次领取成功后，新记录覆盖该账号的上次记录。在原手机、同一系统用户下重装应用身份相同的版本，登录原华为账号并完成核验后，若记录仍有效，可以继续剩余体验，不会重新获得 15 天。换机后不能从原手机恢复体验记录。应用不设体验登记服务器，无法跨设备核对是否已领取。</p>
<p class="line">应用请求系统在普通卸载后继续保留购买和兑换的恢复凭证、订单撤销记录、体验记录及相应校验密钥，用于恢复权益、防止重复恢复退款订单或重复领取体验。实际保留情况取决于设备与系统。应用内暂未提供单独删除这些记录的按钮。清除数据或卸载可能删除应用私有照片和设置，请提前备份重要文件。开发者无法远程读取、恢复或擦除仅保存在您手机上的密钥及凭证。</p>
<p class="line">本机用最新核实的校时时间戳替换旧值，退出账号不清除该记录。启动和快速拍照偏好保留至被修改、相关本机数据被清除或不再需要时。登录其他账号不会沿用原账号的启动偏好。</p>
<p class="line">退出账号不清除连接历史或拍照预览，共用手机时请留意。您可在连接页长按管理记录，热点记录也可滑动删除。删除蓝牙最近连接时，应用同步移除匹配的本机档案。系统配对和 Wi-Fi 配置需在系统中另行管理。</p>
<p class="line">从监看页点击相片缩略图进入“拍照预览”，选择“清空本机副本”（横屏为“清空副本”），再点“确认清空”。此操作一次删除全部本机副本，包括旧版保留的原图和缩略图，不影响相机存储卡或已导出的文件。剪贴板、相册、通信渠道及云盘中的副本由您分别管理。</p>
<p class="line">Z Monitor 使用华为账号登录，无需另行注册。退出登录、撤回系统权限与撤回个人信息处理同意的操作和影响各不相同。</p>
<h3 class="line">1. 退出登录</h3>
<p class="line">在“设置 → 账号”中退出后，应用停止自动恢复该账号。此操作不撤回已授予的系统权限或隐私同意，也不会注销华为账号或取消已购权益。</p>
<h3 class="line">2. 撤回系统权限</h3>
<p class="line">在手机系统设置中找到 Z Monitor 的权限管理页面，关闭您不再希望授予的权限。相应功能可能无法继续使用。系统蓝牙配对、Wi-Fi 配置和已导出的文件需另行管理。</p>
<h3 class="line">3. 撤回个人信息处理同意</h3>
<p class="line">在“设置 → 隐私与协议 → 撤回隐私同意”中，点击“撤回并退出”即可确认。点击“取消”会保留当前设置和同意记录。</p>
<p class="line">确认后，应用立即停用各项功能，停止后续自动请求，断开相机连接，删除本机保存的同意版本记录并自动退出。如果删除记录或退出失败，应用会保持锁定，请点击“重试”。撤回成功后再次打开应用，您可以阅读三份文件或退出，重新同意后才能继续使用各项功能。</p>
<p class="line">撤回不会退出登录、注销账号或更改系统权限，也不会删除会员凭证、照片或开发者已收到的签发记录。体验期不顺延。如需退出登录或撤回系统权限，请按本节前两项分别操作。</p>
<p class="line">如需撤回对运营者处理您已提交资料的同意，请通过官网隐私政策页的“联系方式”提出请求。我们会核实并停止依赖该同意的处理。撤回不影响撤回前基于同意所作处理的效力。</p>
<h3 class="line">4. 行使其他个人信息权利</h3>
<p class="line">如需查阅、复制、更正、补充、删除、限制处理个人信息，或在符合法定条件时申请转移个人信息，请按第十一节联系运营者。涉及华为账号管理、授权和注销的，请使用华为账号提供的相应功能。</p>
<h2 class="line" id="s11">十一、第三方服务、未成年人及政策更新</h2>
<p class="line">以下列明本应用直接使用的主要华为服务和系统组件。服务提供方按中国大陆使用场景列出。各项服务仅在相应场景下使用。</p>
<table class="services" aria-label="主要华为服务与系统组件"><thead><tr><th>服务</th><th>提供方、用途与处理方式</th><th>涉及的信息</th></tr></thead><tbody><tr><th scope="row" class="line">1. 华为账号服务（Account Kit）</th><td class="line">提供方为华为软件技术有限公司。应用在您登录、更新资料、核对或续期时调用系统账号接口，验证身份并恢复原账号。</td><td class="line">涉及应用和账号标识、授权范围、身份凭据、签发和到期时间，以及您授权的昵称和头像地址。加载头像时图片服务还会收到 IP 地址等请求信息。详见第五节。</td></tr><tr><th scope="row" class="line">2. 华为应用内支付（IAP Kit）</th><td class="line">提供方为华为软件技术有限公司。应用通过华为接口查询商品与订单、发起购买、确认发货、恢复权益和核对退款。</td><td class="line">涉及应用、账号和商品标识、订单关联摘要、价格、订单号、购买令牌、交易时间及撤销状态。支付密码和银行卡号不交给本应用。详见第六节。</td></tr><tr><th scope="row" class="line">3. 华为扫码服务（Scan Kit）</th><td class="line">由华为提供的 HarmonyOS 系统扫码组件负责生成申请码二维码、使用摄像头扫码及识别您选定的本机图片。</td><td class="line">涉及申请码、扫码画面或所选图片及识别结果。应用在本机识别，不向运营者上传这些内容。外部扫码工具与聚合链接可能联网。详见第七节。</td></tr><tr><th scope="row" class="line">4. 华为应用市场更新服务（AppGallery Kit）</th><td class="line">提供方为华为软件技术有限公司。仅在您点击“版本信息”时，应用调用系统更新接口查询版本，是否继续更新由您决定。</td><td class="line">涉及应用标识、当前版本以及检查更新需要的设备、系统和网络信息。详见第三节。</td></tr></tbody></table>
<p class="line source">华为隐私声明入口（账号、支付及系统服务的具体说明也可在相应授权页或服务内查阅）</p>
<p class="line url"><a href="https://consumer.huawei.com/cn/privacy/" rel="noreferrer">https://consumer.huawei.com/cn/privacy/</a></p>
<p class="line source">华为应用市场隐私声明</p>
<p class="line url"><a href="https://consumer.huawei.com/minisite/cloudservice/hiapp/CN/b2/latest/default/privacy-statement-zh-cn.htm" rel="noreferrer">https://consumer.huawei.com/minisite/cloudservice/hiapp/CN/b2/latest/default/privacy-statement-zh-cn.htm</a></p>
<h3 class="line">5. 链接、授时和网页服务</h3>
<p class="line">华为聚合链接（App Linking）用于从外部进入兑换页。外部扫码器、浏览器或链接服务可能处理链接、扫码内容及网络请求信息。应用内识别、外部唤起、授时服务的提供方和数据范围见第七节。完整的服务清单可在应用内“设置 → 隐私与协议 → 第三方服务清单”中离线查阅。</p>
<p class="line">三份文件均可离线阅读。只有您在应用内点击“联系方式”时，系统才会打开浏览器，前往官网隐私政策页。访问官网时，托管方 GitHub Pages 会出于安全目的记录您的 IP 地址。网页交付还涉及访问路径、请求时间等信息，相关处理可能在境外进行。浏览器可能按自身设置保存访问记录和缓存。发送申请码、邮件或文件时，您选择的沟通服务会按自身规则处理提交的内容。</p>
<p class="line">本版未接入广告、营销分析、推送或自动诊断上传 SDK，运营者未建立自动接收相机照片的服务。若新增服务或变更跨境提供个人信息的范围，我们会另行告知实际接收方、目的和规则，并依法履行相应义务。</p>
<h3 class="line" id="age">6. 未成年人和监护人</h3>
<p class="line">Z Monitor 仅向年满 16 周岁的用户开放。未满 16 周岁，请勿使用本应用。</p>
<p class="line">本应用在应用市场的年龄分级为 16+。已满 16 周岁但未满 18 周岁的用户，请在监护人指导下阅读本政策和使用本应用，并在购买前取得监护人同意。</p>
<p class="line">本版未设置年龄核验，不会为核实年龄收集身份证件、出生日期或人脸信息。</p>
<p class="line">请勿提交不必要的儿童信息。如发现运营者误收不满十四周岁儿童的个人信息，监护人可通过官网隐私政策页的“联系方式”申请核查或删除，首次联系无需发送儿童证件或照片。如确认未取得必要授权，我们会停止相关处理并依法删除或采取其他保护措施。</p>
<h3 class="line">7. 更新与反馈</h3>
<p class="line">信息处理目的、方式、范围或重要规则变化时，我们会更新政策并在应用内提示，依法需要时重新取得同意。您可在“设置 → 隐私与协议”随时阅读本机保存的三份文件。</p>
<p class="line">如需咨询、投诉或行使个人信息权利，请通过官网隐私政策页的“联系方式”联系运营者。请说明涉及的功能和请求事项，无需提供账号密码或设备私钥。我们会在必要范围内核对身份，在 15 个工作日内受理并处理您的请求，向您反馈处理结果。若需补充材料或依法无法满足请求，我们会说明原因。</p>
<section id="contact" aria-label="联系方式" tabindex="-1"><strong>联系方式</strong><p>运营者隐私联系邮箱　<a href="mailto:hu.shaoyang@qq.com">hu.shaoyang@qq.com</a></p><p>如需查询、更正或删除信息，请说明涉及的功能和请求事项。请勿发送密码、私钥或完整激活码。</p><p>服务提供方的隐私说明及权利申请渠道</p><div class="channels"><a rel="noreferrer" href="https://consumer.huawei.com/cn/legal/privacy-questions/">华为隐私问题</a> <a rel="noreferrer" href="https://docs.github.com/zh/site-policy/privacy-policies/github-general-privacy-statement">GitHub</a></div></section>
</article><footer><span>Z Monitor　·　鸿蒙手机版 1.5.1</span><a href="#top">返回顶部 ↑</a></footer></main></div></body></html>
