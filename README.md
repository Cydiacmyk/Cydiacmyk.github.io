<html lang="zh-CN"><head>
<meta charset="utf-8">
<title>dgh官方网站</title>
<style>body{margin:0;color:#2b1c3d;font:14px/1.7 Arial,Helvetica,"WenQuanYi Micro Hei",sans-serif;background:radial-gradient(circle at 15% 5%,#ffd9ec,transparent 40%),radial-gradient(circle at 85% 20%,#e5daff,transparent 42%),linear-gradient(160deg,#fff8fc,#faf7ff,#fff9fc)}
body:before{content:"";position:fixed;inset:0;z-index:-1;background:radial-gradient(#ff8ec433 1px,transparent 1px) 0 0/24px 24px}
#lang{position:absolute;left:-9999px}
#switch{position:fixed;top:10px;left:10px;z-index:9;padding:7px 14px;border:1px solid #ffb3d2;border-radius:99px;background:#fff;color:#e0468c;font:13px sans-serif;cursor:pointer;box-shadow:0 2px 10px #ff5fa233}
.t::before{content:attr(data-z)}
#lang:checked~* .t::before,#lang:checked~label.t::before{content:attr(data-e)}
#lang:checked~*:not(pre){font-family:Arial,Helvetica,sans-serif}
header{text-align:center;padding:10px;background:#fff9}
h1{text-align:center;font-size:clamp(32px,7vw,58px);margin:16px 0 8px;background:linear-gradient(100deg,#2b1c3d,#ff4f9a,#8b6cf0);background-clip:text;color:transparent}
.hero{text-align:center;padding:30px 0 22px}main{max-width:880px;margin:auto;padding:0 14px 40px}.k{margin:0}
.btn{position:relative;display:inline-block;margin:16px 0 0;padding:16px 42px;border-radius:99px;color:#fff;font-size:17px;text-decoration:none;background:linear-gradient(135deg,#ff4f9a,#ff7ab6,#ffa8cf);box-shadow:0 14px 32px #ff5fa255;overflow:hidden}
.btn:after{content:"";position:absolute;top:-60%;left:-40%;width:36%;height:220%;background:linear-gradient(90deg,transparent,#fff7,transparent);transform:rotate(22deg);animation:sh 3.6s infinite}@keyframes sh{0%,60%{left:-40%}100%{left:140%}}
h2{border-bottom:1px solid #f0d8e8;padding-bottom:6px}
.code{background:#20162f;color:#f4edfb;padding:16px;border-radius:12px;border:1px solid #5b4780;margin:0 0 12px;font:13px/1.75 monospace;white-space:pre-wrap;word-break:break-word}
.code pre{margin:0;padding:0;background:transparent;color:inherit;font:inherit;white-space:pre-wrap;word-break:break-word;border:0;border-radius:0}
main .code,main .code pre{background-color:#20162f!important;color:#f4edfb!important}
.code.en{display:none}#lang:checked~main .code.zh{display:none}#lang:checked~main .code.en{display:block}
footer{text-align:center;color:#9b8aa8;font-size:12px;padding:24px 0}</style>
</head><body>
<input type=checkbox id=lang>
<label id="switch" class=t for=lang title="Switch language" data-z="EN" data-e="ZH"></label>
<header><b class=t data-z="dgh官方网站" data-e="dgh Official Site"></b><small>DGH LANGUAGE · OFFICIAL SITE · dgh-GNU v20.0</small></header>
<main><div class=hero><div class=k>✦ THE OFFICIAL HOME OF DGH ✦</div>
<h1 class=t data-z="dgh官方网站" data-e="dgh Official Site"></h1>
<p class=t data-z="纯 C99 静态链接脚本语言：真 socket、真 syscall、真 usbfs 刷机协议，自带模块与交替解析器。" data-e="Pure C99, statically linked scripting language: real sockets, real syscalls, real usbfs flashing, bundled modules and alternating parsers."></p>
<a class="btn t" id=dl href="https://hunyuan-prod-1258344703.cos.ap-guangzhou.myqcloud.com/artifacts/1080/ce302cdc57504462a8661aa1147b32a7/0RfHTAOHgrA/task-b1992c4ef7703b3e75445266140a912c/dgh-language.tar.xz?q-sign-algorithm=sha1&q-ak=AKIDwrkwugEXbQ0MTLxTwBCzYu1tYzDE2tWu&q-sign-time=1798200000%3B2662200000&q-key-time=1798200000%3B2662200000&q-header-list=host&q-url-param-list=&q-signature=beac0358b5c6225dab5f1570da7918986e87d30e" data-z="↓ 下载源码" data-e="↓ Download Source"></a>
<p class="hint t" data-z="点击跳转到新版 dgh-language.tar.xz 源码直链" data-e="Jumps to the latest dgh-language.tar.xz source tarball"></p></div>
<h2 class=t data-z="语法总览 · 全部形态与变体（spec.md v1）" data-e="Syntax Reference · All Forms & Variants (spec.md v1)"></h2>
<div class="code zh" style="background:#20162f;color:#f4edfb;white-space:pre-wrap"><pre class=zh>【1】词法 / 注释 / 记号 / glob
ident := [A-Za-z_][A-Za-z0-9_/-]*  (= 不是续字符,x=1 切成赋值)
【2】字符串 / 转义 / 颜色 / NULL
【3】变量 / 插值 / 表达式 / 值体系
【4】完整 EBNF（v1，所有语句形态）
program := stmt* EOF
stmt := let_stmt | fn_stmt | for_stmt | if_stmt | import_stmt | from_stmt | icud_stmt | return_stmt | assign_stmt | call_stmt | bare_cmd | expr_stmt
stmt_sep := ";" | NEWLINE
let_stmt := "let" ident "=" expr          assign_stmt := ident "=" expr
fn_stmt := "fn" ident "(" [ ident { "," ident } ] ")" ( "{" block "}" | block )
return_stmt := "return" [ expr ]
for_stmt := "for" ident "in" &lt;命令字节串> [ ";" ] "do" block "done"
if_stmt := "if" [ "(" ] expr [ ")" ] [ ";" ] [ "then" ] block [ "else" block ] [ "fi" ]
import_stmt := ("full" | "iull" | "import") ident
from_stmt := "from" ident "import" ident { "," ident }
icud_stmt := "#icud" &lt;路径>
bare_cmd := ident WS+ &lt;到 ";" 或 NEWLINE 的原文>   (* 自动包成 run_command("原文") *)
expr_stmt := expr                               call_expr := postfix
postfix := primary { "." ident | "(" [ arglist ] ")" }     arglist := expr { "," expr }primary := integer | num | self_pid | varref | string | "true" | "false" | ident | "(" expr ")" | "-" unary | "!" unary
expr := or_expr     or_expr := pipe_expr { "||" pipe_expr }
pipe_expr := and_expr { "|" and_expr }        (* shell 管道,左结合 *)
and_expr := cmp_expr { "&amp;&amp;" cmp_expr }
cmp_expr := add_expr { ("=="|"!="|"&lt;"|">"|"&lt;="|">=") add_expr }
add_expr := mul_expr { ("+"|"-") mul_expr }    mul_expr := unary { ("*"|"/"|"%") unary }
unary := ("!"|"-") unary | primary             block := { stmt_sep | stmt }
v4 扩展: T_CLASS token;class_stmt := "class" ident ( ":" 缩进块 | "{" block "}" );V_INST 值;A_FN.is_class;A_ASSIGN 含 . 的名字写实例 Env
【5】if / for / fn / def / return / exit 全部变体
if (1 == 1); then print("yes") else print("no") fi   :@ 完整
if $x > 0; then print("positive") fi                  :@ 括号+分号+then
if $x then print("truthy") fi                        :@ 括号/分号/then 皆可省
if (a >= b); then print("a") else print("b")          :@ fi 可省
if getin("--trust,说明"); then print("TRUST") fi       :@ 条件里直接调函数
for dd in dd if=/dev/zero bs=1 count=3; do print(dd) done   :@ = / 原样保留,不会被拆
for f in ls /etc; do print($f) done                    :@ 分号可省;stdout 按 \n 切行,一行一轮,空输出0轮
fn add(a,b) { return a+b }        :@ 花括号块;fn greet(n) print("hi",$n) 也可不带花括号
def f(a): return $a * 2            :@ 同一行单语句体;def 与 fn 同义(T_FN)
def add(a,b):                      :@ 冒号 + 缩进块,退到基准缩进结束
def g(x) { return $x + 1 }         :@ 老写法兼容;--n 与 rd/pratt/alt 三模式均适用
return          |  return 127      :@ 无值 / 顶层整数码=进程退出码
【6】模块 / 包 / #icud / 命令 / 管道 变体
full os                       :@ 绑定命名空间 os;os.system("id")、$os.system("id")
import http_server            :@ 第三种写法;http_server.hs_mime_of("a.png")
from os import system, get_env :@ 只摘符号进当前作用域;system("echo ok")
print("40+2") | eval(pipe)                     :@ 无参=左侧文本本身是命令串
【7】fastboot() / mtk()：真 USB 协议层（独立内建，不走命令回退）
  fastboot("devices")                          :@ usbfs 真枚举,无设备返回 []
  fastboot("encode", "getvar:version")         :@ 离线给出将发到 bulk OUT 的命令字节 hex
  fastboot("flash", "boot", "/tmp/boot.img")   :@ download: + 分块 bulk 写 + flash:boot
  mtk("frame", 216, 0, "AB")                   :@ 16 字节大端 BROM 命令帧 hex
  mtk("set-da", "/path/to/DA.bin")             :@ 注入厂商 DA 后真上传
  mtk("brom")                                  :@ EP0 控制写握手 + 读 HW code
【9】其余内建 / 启动参数 / 环境 / 诊断
【10】v3 新特性：TLS 证书 / download / duo_download / 服务端日志与 Range
  download("http://127.0.0.1:8080/big.bin")              :@ 存成 big.bin,返回字节数
  download("http://host/a.bin", "/tmp/save.bin")          :@ 第二参数直接是保存路径
【11】v4 新语法演示与举例（完整 TLS 1.2 / class / 标准输入 / 图片预览 / grep / 命令扩展）
class P:                          :@ 写法一：冒号 + 缩进块
print(p.n, p.inc(), p.add(5))     :@ 10 11 16
print(p)                          :@ &lt;P object>
class Q { def __init__(self) { self.n = 0 } }   :@ 写法二：花括号块
let m = __import__("base64"); print(m.encode("hi"))   :@ aGk=
print(f(4))                      :@ 12
img_preview("a.png")                       :@ 默认 text,ASCII 灰度缩略图
img_preview("a.png", "ansi", 64, 24)       :@ 无图形但带真彩 ANSI 半块字符
img_preview("a.png", "text", "size=2x2")   :@ size=宽x高 指定尺寸
img_preview("a.png", "gui")                :@ 生成 a.png.preview.html 并返回路径
grep("^a", "abc\ndef\naaa")                    :@ [abc, aaa]
grep("^a", "abc\ndef", "-n", "-v")             :@ [2:def]
grep("^foo", "/tmp/log.txt", "-c")             :@ 只给计数
grep("^b", json_parse('["aa","bb","bc"]'))     :@ 行列表作源
run_command("echo /tmp/*.txt")                :@ argv 层展开成多个参数
run_command("echo /tmp/**/*.txt")             :@ ** 递归(可匹配 0 层)
run_command("echo one &amp;&amp; echo two")           :@ 前段 rc=0 才继续,输出合并
run_command("echo bg > /tmp/bg.out &amp;")        :@ 末尾 &amp; 后台,不阻塞,stdout 去 /dev/null
【12】v5 修复：peek 与握手不卡死
print(peek(f, 3), f.read())              :@ ABC  ABCDEFG（不动文件偏移）
print(peek(c, 8, 3000))                  :@ GET /x H，缓冲不动
print(net_recv(c, 16384))                :@ 仍是完整请求
print(peek(tls_conn, 16))                :@ TLS 已解密明文前缀，不移动消费指针
【13】v6 新特性：官方 7-Zip SDK / UnRAR 公开源码 / setuid / url_decode / stb_image
7zfile("c", "a.7z", "src.dat")          :@ 生成标准 7z,系统 7z 可校验
7zfile("x", "a.7z", "outdir")           :@ 解到目录并逐字节还原
7zfile("t", "a.7z")                     :@ 列出条目名
rarfile("x", "tests/data/rar5-solid.rar", "/tmp/dgh_rarx_solid")   :@ 真 RAR5 固实归档
rarfile("t", "tests/data/rar3-solid.rar")                           :@ 列出真 RAR 条目
setuid(0, 0)            :@ 非 root 报 EPERM 运行时错(码1),说明 CAP_SETUID
setuid("root")          :@ 支持整数与 "root";setuid() 无参报用法错 2
unshare -Ur ./dgh -e 'setuid(0,0); print(geteuid())'   :@ 用户命名空间内真调 syscall 返回 0
print(url_decode("%E5%85%A8%E9%98%B2v20.0.zip"))    :@ 全防v20.0.zip
print(1e3 + 1) -> 1001                  :@ 科学计数不受标识符合成影响
  musl 交叉: make CC=aarch64-linux-musl-gcc  :@ 真静态 ELF;Makefile SDKOBJ 清单
【14】v7 新特性：zstfile 接真 zstd / mke2fs 纯 C ext4 / download --sha 校验
zstfile("c", "a.zst", "in.dat")     :@ 真 FSE/Huffman 压缩帧,系统 zstd -t / -dc 可读zstfile("x", "a.zst", "out.dat")    :@ 流式解压,兼容 Content Size 未知/多帧/字典帧
zstfile("t", "a.zst")               :@ 列表
mke2fs("ext4", "/tmp/img")          :@ 写超级块/块组描述符/位图/inode 表/根目录与 lost+found,返回块数
mke2fs()                            :@ 无参报用法错 2;mke2fs("xfs","/tmp/x") 不支持的类型报用法错 2
download("http://host/f.bin", "--sha=64位hex")                        :@ 校验通过写「校验通过」日志
download("http://host/f.bin", "out=bad.bin,--sha=0000...")           :@ 不符报「期望 / 实得」运行时错 1,不删文件
mke2fs("ext4", "/tmp/a.img")        :@ ext4 带 extents
mke2fs("ext3", "/tmp/b.img")        :@ 真 JBD2 journal:inode 8、1024 块、完整间接映射
mke2fs("ext2", "/tmp/c.img")        :@ 干净特性集,不混入 has_journal / extent
print(diff("a.txt", "b.txt"))                    :@ --- a.txt / +++ b.txt / @@ -行,数 +行,数 @@ / -旧行 / +新行,context=2
print(len(diff("a.txt", "a.txt")))               :@ 相同返回空串
print(diff("a.txt", "b.txt", "-q"))              :@ 只给「不同」
print(diff("a.bin", "b.bin", "-i"))              :@ 忽略大小写;支持含 NUL 的二进制逐字节切行
diff("x")                                       :@ 少参数报用法错 2
video_preview("a.gif", "text")                   :@ ASCII 首帧 + 元数据「格式: GIF 动画」
video_preview("a.gif", "ansi", 20, 8)            :@ 真彩 ANSI 半块 + 尺寸参数
video_preview("a.gif", "gui")                    :@ 生成内嵌视频的 HTML 页
video_preview("a.avi", "text")                   :@ 「格式: AVI (MJPG)」+ MJPEG 首帧 ASCII 缩略图
video_preview("a.mp4", "text")                   :@ MP4/MOV/MKV 等容器给元数据,由 gui 内嵌 &lt;video> 播放
video_preview("/tmp/no_such_video", "gui")       :@ 不存在报运行时错 1
window("make", "开挂要坐牢", "blue"); window("add", "上一句是开挂要坐牢", "green")   :@ 电脑版
window("make", "media", "手机窗口", "blue")     :@ 手机版:同时生成 HTML 媒体窗口页
window("show")                                   :@ 重绘;window("html") 返回 HTML 路径;window("clear") 清空;DGH_WINDOW_HTML=win.html 指定路径
print("$(echo 40+2)")        :@ 40+2
print("user=$(echo box)")    :@ user=box
【16】v9 新特性：语音合成 / 离线扩容 / -b 字节码 / .dghh / Windows 版 / 语义修订
say("开挂要坐牢") [DGH_SAY_OUT=a.wav 落 WAV]                  :@ 每码点算基频 115~302Hz 与共振峰,加法合成 S16_LE 16kHz 单声道 PCM,每字一音节
resize2fs("img", "check")          :@ 只检查不改
resize2fs("img")                   :@ 扩到目标当前大小,返回新块数
dgh -b main.dgh                   :@ → main.dghc
dgh -b main.dgh out.bin          :@ 自定义名也按魔数识别
dgh main.dghc                    :@ 按魔数直接执行,语义与直跑 .dgh 一致,getin() 参数照常
dgh --n main.dghc                :@ 「dghc 字节码校验 OK」(fnv1a 校验)
【17】v10 新特性：版本号 v20.0 / getcwd-setcwd / Windows 版整套源码移植
./dgh --version                      :@ dgh-GNU v20.0
./dgh -v                            :@ 同上
./dgh                               :@ 直接运行 REPL 先输出版本号 banner
./dgh --login                       :@ 登录 banner 也是 v20.0
print(getcwd())                     :@ 当前目录绝对路径
let a=getcwd(); let b=cwd(); print($a == $b)   :@ 1
setcwd("/tmp"); print(getcwd())     :@ /tmp
cd("/tmp"); print(getcwd())         :@ /tmp
setcwd("/no/such/dgh-cwd-dir")     :@ 不存在的目录报运行时错 1,诊断写明失败原因
make -f Makefile.win                :@ → dgh.exe (PE32+ x86-64)
make -f Makefile.win ARCH=32        :@ → dgh32.exe (PE32 i686)
install.bat                         :@ 默认装到 %WINDIR%\System32\dgh.exe,装完任意目录敲 dgh 可用
【18】v11 新特性：Windows 版 fastboot()/mtk() 改成真 WinUSB 实现
print("usb:", usb_devices())                 :@ usb: []
print("fb:", fastboot("devices"))            :@ fb: []
print("mtk:", mtk("devices"))                :@ mtk: []
print(fastboot("encode","getvar:version"))  :@ encode: 6765747661723A76657273696F6E
print(mtk("frame",216,0,"AB"))              :@ frame: 4D544B44000000D800000000000000024142
print(mtk("set-handshake","a0","5f"))       :@ handshake: 0
【19】v12 新特性：pkill() / irm() 上传 / Windows 进程与控制台 / wine 全语法复验
pkill("dgh_zzz_no_such_proc", "SIGKILL")  :@ 0 命中返回 0
pkill("x", 9) / pkill("x", "SIGKILL") / pkill("x", "KILL") / pkill("x", "9")  :@ 信号与 kill() 共用 sig_by_name
pkill("marker", 0, "-f")                  :@ sig=0 只探测不发送,目标进程仍存活
pkill("pk_target.dgh", 9, "--force")      :@ -f / --force 改按完整命令行子串匹配并真结束进程
irm("https://example.com/upload", "/path/f.zip")               :@ 位置参数
irm("url=https://example.com/upload", "file=/path/f.zip")     :@ Python 风格关键字
irm("https://example.com/upload", "/path/f.zip", "raw=1")     :@ 裸字节 + X-Filename 头
irm("https://example.com/upload", "/path/f.zip", "--sha=64位hex")  :@ 上传前校验本地文件
irm("url=.../upload", "file=..."); print("done")               :@ ; 一行多语句
【20】v13 新特性：TLS 1.3 优先 / js_run / hosts / $% / killall / up_srv / 91 状态码
print(killall("dgh_zzz_no_such_proc_name", "SIGKILL"))   :@ 0
print(killall("dghka_target", 0))                        :@ 1（真探测命中且进程存活）
killall("x") / killall("x", 9, "-f") / killall(1, 9) / killall("x", "NOSUCHSIG")  :@ 用法错 2
print(enxxd("6464"))                  :@ dd
print(hex_encode(enxxd("410042ff")))  :@ 410042FF
enxxd("zz")                           :@ 非法字符用法错 2
print("A") &amp;&amp; print("B")                       :@ A B 两段都跑
run_command("true") &amp;&amp; print("B")               :@ Becho A &amp;&amp; print("B")                           :@ A B（右侧内建不再进外部 shell）
echo A &amp;&amp; print("B") || print("C")              :@ A B（&amp;&amp; 紧于 ||、左结合）
echo A &amp;&amp; print(len(split("a,b", ",")))         :@ A 2（右侧内建可带参数与嵌套调用）
run_command("echo \"a&amp;&amp;b\"") ; print("done")     :@ a&amp;&amp;b done（引号内 &amp;&amp; 不分段）
echo bg &amp;                                      :@ 单个后台符不被误判成 &amp;&amp;
open(p,"w").write($%)        :@ 裸写展开;写进字符串 "$%" 同样展开,逐字节忠实不做二次插值（脚本里 $v / $( ) / $$ / $% 原样保留）
  ./dgh -e 'print(len("$%"), " [", "$%", "] ", len($%))'   :@ 2  [ $% ]  2
print(js_run("1+2*3"))                                   :@ 7
print(js_run("({a:1,b:[2,3]})", "--json"))                :@ {"a":1,"b":[2,3]}
print(js_run("await Promise.resolve(42)"))                :@ 42
print(js_run("const f=async()=>await Promise.resolve(42); await f()"))  :@ 42
print(js_run("class P{#n=7; get v(){return this.#n*2}} new P().v"))  :@ 14
hosts_get()                              :@ 返回 /etc/hosts 全文
hosts_set("10.0.0.1 a.test\n")            :@ 17（原子写回,返回字节数）
hosts_set("9.9.9.9 z.test\n", "--dry")    :@ 17（只校验权限与内容,不落盘）
  print(http_server.hs_status_text(999), "|", http_server.hs_status_known(999), "|", http_server.hs_status_class(999))  :@ Unknown Status | 0 | 
from up_srv import serve, handle, cli, safe_name, UP_SRV_VERSION; print(UP_SRV_VERSION, safe_name("../a/b.txt"))  :@ 2.0 b.txt
补录: USBDEVFS_CONTROL / SDKOBJ / stb_image / .heic / src/rar_sdk.cpp / RAR1.5/2/3/5 / fsck.ext4 -fn
补录: src/sevenzip_sdk.c / src/zstd_sdk.c / dg_verify_sha / tls12_rec_peek / tls12_client_start / hs_set_log_file
补录: extras2.inc / last_status / \0\0 / print(HI) / SysWOW64 / q-sig=abc%3Bdef / fsck.ext3 -fn / JBD2
补录: net_listen / DGH_PATH / status() / examples/hello.dgh / os.OS_VERSION / DGH_DOWNLOAD_LOG / --https
补录: WinUsb_Initialize / WinUsb_ControlTransfer / WinUsb_ReadPipe / WinUsb_WritePipe / SetupDiGetClassDevsA
补录: wine_usb.sh / fb_cmd / mtk_frame / fastboot 6353 / mtk 3725 / irm_srv / wine_cases / g1_syntax / g10_more
补录: multipart / CreateToolhelp32Snapshot / OpenProcess / TerminateProcess / SetConsoleOutputCP / CP_UTF8
补录: ENABLE_VIRTUAL_TERMINAL_PROCESSING / atexit / win_console / g_ansi_ok / rar.hpp.gch / 4096
补录: dgh_irm_src.bin / 69c4e0d8 / hex_decode / byte(s,i) / chr(n) / QuickJS / JS_DetectModule
补录: JS_EVAL_FLAG_ASYNC / DGH_HOSTS_PATH / mbedTLS / tls13.inc / 91 个 / hs_set_detail_log / hs_detail_log_text
补录: hs_request_detail / CheckTokenMembership / AdjustTokenPrivileges / SetVolumeMountPointA
补录: CreateSymbolicLinkA / FSCTL_GET_REPARSE_POINT / GetModuleFileNameA / @W@ / warm-up
补录: tls_cert_parse / DGH_YIN_OUT / DGH_HTTP_DETAIL_QUIET / LogonUserA / ImpersonateLoggedOnUser / CreateProcessA / stbi_load_from_memory / DGH_TLS_TIMEOUT_MS / compat/ / ENOSYS / NtQueryInformationProcess / taskkill.exe / field=payload / tls_version / win_cred.c
补录: dg_tls_* / supported_versions / tls12.inc / .dghbak / $(命令)→stdout 原样文本插入 / 14 项断言
【21】v14 新特性：yes 模块 / 归档真压缩 / soda-hkp-thnn / --proxy / 真弹窗 / 安装器
print(confirm("覆盖?"))                       :@ 1
soda("T_cmd","true"); hkp("T_cmd"); print(thnn("T_cmd"))    :@ 0
soda("T_e",50); print(hkp("T_e") + thnn("T_e"))             :@ 51
hkp("nope")                                                  :@ 不存在任务运行时错 1
print(time("--ji=0:0:1"))                                     :@ 1
time("--ji=0:1:")                                             :@ 缺秒/格式错用法错 2
补录: yes.y(n) / yes.n() / yes.confirm() / rb20_encode / method=0x33 UNP_VER=20 / 180000→1724 / 7z t
补录: deflate_encode / Lzma2Enc.c / Lzma2Dec.c / RAR4 MARK-MAIN-FILE-ENDARC / gz=2071 xz=204 bz2=694
补录: T_SODA/T_HKP/T_THNN 关键字 / pthread_join / --proxy= / CONNECT / socks5:// sok:// sok5:// socks:// / RFC1928
补录: dgh-install.exe / dgh-install_32.exe / RT_RCDATA / C:\Windows\System32\dgh.exe / CREATE_NEW_CONSOLE / DGH_WIN_CMD_TIMEOUT_MS
补录: XCreateSimpleWindow / XMapWindow / Xutf8DrawString / WindowManager.addView / TYPE_APPLICATION_OVERLAY / CreateWindowEx / WM_PAINT / SYSTEM_ALERT_WINDOW / DGH_WINDOW_TEXT / wine_syntax / setyin("100%")
补录: unpack.o 依赖 unpack*.cpp 片段 / .bat .cmd → cmd.exe /c / .msi → msiexec.exe /i / SearchPathA / WOW64 / \\n -> 5c0a0a
【22】v15 修复：X11 真窗口不再段错误 / clear 不再卡死
Xvfb :99 -screen 0 800x600x24 &amp; DISPLAY=:99 ./dgh -e 'window("make","真窗口中文","blue")'  :@ 真弹窗,不再 128+11
DISPLAY=:99 ./dgh -e 'window("add","一行文字"); window("clear")'  :@ add 重绘 / clear 在 3 秒内返回,不永久挂住
env -u DISPLAY ./dgh -e 'window("make","t","blue")'  :@ 明确报错 1: 真窗口需要 DISPLAY（X11）,提示 DGH_WINDOW_TEXT=1
DGH_WINDOW_TEXT=1 ./dgh -e 'window("make","t","blue")'  :@ 无头文本模式,供无头 CI 回归
DGH_NW_FONTSET=1 DISPLAY=:99 ./dgh -e 'window("make","真窗口","blue")'  :@ 仅动态构建/locale 兼容环境可用;静态版实测仍 139
补录: DGH_NW_FONTSET=1 静态版实测 139,默认禁用才安全 / XEvent 192B pad[24] / XNextEvent / Xutf8DrawString 8 参 / XCreateFontSet / _XlcCurrentLC +0x5f / dlmopen LM_ID_NEWLM补录: nw_utf8_ascii \uXXXX 转写 / g_ready / XSync / pthread_timedjoin_np 3s / pthread_cancel / XCloseDisplay / DGH_NW_FONTSET
补录: 仅在 Linux（usbfs）上可用 / dgh_win / DGH_USB_ROOT / compat/ / ENOSYS / src/mke2fs.inc / \\n -> 5c0a0a
【23】v16 新特性：boxes / fkill / getcpu / weather / make / --yong / --sava / wipefs / .grep
boxes("rm","x")                      :@ 模拟器白名单外用法错 2
boxes("box64","./no_such_elf")       :@ 目标不存在明确报错 1
fkill("进程里含有的字符", 9, "-FF")   :@ -F 忽略进程组,-FF 强行 SIGKILL
print(fkill())                        :@ 无参只打印用法（含 -FF）,不动进程
fkill("x",9,"-Z")                     :@ 未知选项用法错 2
getcpu()                              :@ 打印 CPU 实时温度与占用率（/proc/stat 两次采样 + /sys 热区）
weather()                             :@ IP 定位 → 地理编码 → 实时天气,走包内 TLS 1.3 记录层（dg_weather_get）,WMO 天气码翻译;不回退 curl
make() / make("clean")                :@ 读当前目录 Makefile,逐条把 recipe 交给 dgh_cmd_run;不依赖系统 make;支持 NAME = value 与 $(NAME) 展开、tab recipe、@/- 前缀
print(time("--yong"))                 :@ 0 秒起表（CLOCK_MONOTONIC）
time("--yong-shop")                   :@ 未起表报错 1;停表返回经过秒数
wipefs("/dev/vdc")                    :@ 擦除该目标上全部已知签名
wipefs("ext4")                        :@ 探究所有块设备,只擦这一类签名
wipefs("/dev/vdc", "--no-act")        :@ 只报告命中、不写盘
wipeallfs()                           :@ 只提示,不动任何设备
wipeallfs("--no-preserve-wipefs")     :@ 探究所有块设备并擦除全部签名
open("t.txt",'rw').write("Hello") &amp;&amp; open("t.txt",'r').grep("H")   :@ [Hello]
print(open("t.txt",'r').grep("e","-n"))                            :@ [1:Hello]
print(open("t.txt",'r').grep("H","-c"))                             :@ 1
print(open("t.txt",'r').grep("ZZZ"))                                 :@ []
open("t.txt",'r').grep()                                             :@ 缺模式参数用法错 2
补录: yes.y() / 未定义的变量 / 这不是 WinUSB / --sava= / box86 / qemu-user-static / 1128 / 16 类
补录: DGH_BOXES_ / DGH_WIPE_ / DGH_WEATHER_ / newapi.inc / wipe.inc / findall / 3rd/ / ptitSeb / /dev/block/ / /proc/partitions / PhysicalDriveN</pre></div>
<div class="code en" style="background:#20162f;color:#f4edfb;white-space:pre-wrap"><pre class=en>[1] Lexis / Comments / Tokens / Glob
:@ colon comment (to EOL) | # hash comment (to EOL) | #icud path  includes a script into the current context (quoted or $var allowed)
ident := [A-Za-z_][A-Za-z0-9_/-]*  (= is not a joiner, x=1 becomes assignment)
[2] Strings / Escapes / Colors / NULL
[3] Variables / Interpolation / Expressions / Value System
[4] Complete EBNF (v1, all statement forms)
program := stmt* EOF
stmt := let_stmt | fn_stmt | for_stmt | if_stmt | import_stmt | from_stmt | icud_stmt | return_stmt | assign_stmt | call_stmt | bare_cmd | expr_stmt
stmt_sep := ";" | NEWLINE
let_stmt := "let" ident "=" expr          assign_stmt := ident "=" expr
fn_stmt := "fn" ident "(" [ ident { "," ident } ] ")" ( "{" block "}" | block )
return_stmt := "return" [ expr ]
for_stmt := "for" ident "in" &lt;command bytes> [ ";" ] "do" block "done"
if_stmt := "if" [ "(" ] expr [ ")" ] [ ";" ] [ "then" ] block [ "else" block ] [ "fi" ]
import_stmt := ("full" | "iull" | "import") ident
from_stmt := "from" ident "import" ident { "," ident }
icud_stmt := "#icud" &lt;path>
call_stmt := call_expr                          (* top-level call, result discarded *)
bare_cmd := ident WS+ &lt;raw text up to ";" or NEWLINE>   (* auto-wrapped into run_command("raw") *)
expr_stmt := expr                               call_expr := postfix
postfix := primary { "." ident | "(" [ arglist ] ")" }     arglist := expr { "," expr }
primary := integer | num | self_pid | varref | string | "true" | "false" | ident | "(" expr ")" | "-" unary | "!" unary
expr := or_expr     or_expr := pipe_expr { "||" pipe_expr }
pipe_expr := and_expr { "|" and_expr }        (* shell pipe, left-assoc *)
and_expr := cmp_expr { "&amp;&amp;" cmp_expr }
cmp_expr := add_expr { ("=="|"!="|"&lt;"|">"|"&lt;="|">=") add_expr }
add_expr := mul_expr { ("+"|"-") mul_expr }    mul_expr := unary { ("*"|"/"|"%") unary }
unary := ("!"|"-") unary | primary             block := { stmt_sep | stmt }
v4 ext: T_CLASS token; class_stmt := "class" ident ( ":" indented block | "{" block "}" ); V_INST value; A_FN.is_class; A_ASSIGN with . name writes instance Env
lexis: string := single/double or triple quoted; escape := "\"(n t r a b f v e E $ \ " ' | x hex{1,2} | oct{1,3} | color)
  color := (c|C|color|colour)"["color_spec"]" | (c|C|color|colour)"["sgr_params"m"["]"]" | c | C
  varref := "$" ident | "$" "{" ident "}"   self_pid := "$$"   glob_word := "/"... | "*"...
[5] if / for / fn / def / return / exit — every variant
if (1 == 1); then print("yes") else print("no") fi   :@ full form
if $x > 0; then print("positive") fi                  :@ parens+semicolon+then
if $x then print("truthy") fi                        :@ parens/semicolon/then all optional
if (a >= b); then print("a") else print("b")          :@ fi optional
if getin("--trust,note"); then print("TRUST") fi       :@ call directly in conditionfor dd in dd if=/dev/zero bs=1 count=3; do print(dd) done   :@ = / kept verbatim, not split
for f in ls /etc; do print($f) done                    :@ semicolon optional; stdout split by \n, one round per line, empty = 0 rounds
fn add(a,b) { return a+b }        :@ brace block; fn greet(n) print("hi",$n) also works without braces
def f(a): return $a * 2            :@ one-line body; def and fn are synonyms (T_FN)
def add(a,b):                      :@ colon + indented block, ends when indentation returns to base
def g(x) { return $x + 1 }         :@ legacy form kept; --n and rd/pratt/alt modes all apply
return          |  return 127      :@ no value / top-level integer code = process exit code
[6] Modules / Packages / #icud / Commands / Pipes — variants
full os                       :@ binds namespace os; os.system("id"), $os.system("id")
iull http_server              :@ exact synonym of full
import http_server            :@ third form; http_server.hs_mime_of("a.png")
from os import system, get_env :@ picks symbols into current scope; system("echo ok")
from pkgdemo import add       :@ directory packages too
word="interp-by-dgh"; run_command("echo $word")   :@ dgh interpolates then tokenizes, no shell
echo $word | dd if=/dev/zero bs=1 count=3        :@ bare command auto-wrapped into run_command("whole raw text")
print("id") | run_command()                     :@ no arg = left text is the command string
print("hello world") | run_command("wc -w")     :@ with arg = left text as stdin (real dup2)
print("aa\nbb\ncc") | run_command("grep b") | run_command("wc -l")   :@ chainable, assignable
print("40+2") | eval(pipe)                     :@ any expr on right, left bound to variable pipe
  fastboot("devices")                          :@ real usbfs enumeration, [] when empty
  fastboot("encode", "getvar:version")         :@ offline hex of bytes to be sent on bulk OUT
  fastboot("flash", "boot", "/tmp/boot.img")   :@ download: + chunked bulk write + flash:boot
  mtk("frame", 216, 0, "AB")                   :@ 16-byte big-endian BROM command frame hex
  mtk("set-da", "/path/to/DA.bin")             :@ inject vendor DA then really upload
  mtk("brom")                                  :@ EP0 control write handshake + read HW code
[9] Other builtins / CLI / Modes / Env / Diagnostics
[10] v3 new: TLS certs / download / duo_download / server log &amp; Range
  download("http://127.0.0.1:8080/big.bin")              :@ saved as big.bin, returns byte count
  download("http://host/a.bin", "/tmp/save.bin")          :@ second arg is directly the save path
class P:                          :@ form 1: colon + indented block
print(p.n, p.inc(), p.add(5))     :@ 10 11 16
print(p)                          :@ &lt;P object>
class Q { def __init__(self) { self.n = 0 } }   :@ form 2: brace block
let m = __import__("base64"); print(m.encode("hi"))   :@ aGk=
print(f(4))                      :@ 12
img_preview("a.png")                       :@ default text, ASCII grayscale thumbnail
img_preview("a.png", "ansi", 64, 24)       :@ no graphics but true-color ANSI half blocks
img_preview("a.png", "text", "size=2x2")   :@ size=widthxheight
img_preview("a.png", "gui")                :@ generates a.png.preview.html and returns its path
grep("^a", "abc\ndef\naaa")                    :@ [abc, aaa]
grep("^a", "abc\ndef", "-n", "-v")             :@ [2:def]
grep("^foo", "/tmp/log.txt", "-c")             :@ count only
grep("^b", json_parse('["aa","bb","bc"]'))     :@ line list as source
run_command("echo /tmp/*.txt")                :@ expanded into multiple argv entries
run_command("echo /tmp/**/*.txt")             :@ ** recursion (may match 0 levels)
run_command("echo one &amp;&amp; echo two")           :@ next segment only if rc=0, outputs merged
run_command("echo bg > /tmp/bg.out &amp;")        :@ trailing &amp; is background, non-blocking, stdout to /dev/null
  hs_set_log_file("access.log") / hs_log_text() / hs_log_count() / DGH_HTTP_ACCESS_LOG  :@ access log
[12] v5 fix: peek and non-blocking handshake
print(peek(f, 3), f.read())              :@ ABC  ABCDEFG (file offset untouched)
print(peek(c, 8, 3000))                  :@ GET /x H, buffer untouched
print(net_recv(c, 16384))                :@ still the full request
print(peek(tls_conn, 16))                :@ decrypted TLS plaintext prefix, consumption pointer unmoved
[13] v6 new: official 7-Zip SDK / UnRAR source / setuid / url_decode / stb_image
7zfile("c", "a.7z", "src.dat")          :@ standard 7z, system 7z can verify
7zfile("x", "a.7z", "outdir")           :@ extract to dir, byte-identical
7zfile("t", "a.7z")                     :@ list entry names
rarfile("x", "tests/data/rar5-solid.rar", "/tmp/dgh_rarx_solid")   :@ real RAR5 solid archive
rarfile("t", "tests/data/rar3-solid.rar")                           :@ list real RAR entries
setuid(0, 0)            :@ non-root -> EPERM runtime error (code 1), message mentions CAP_SETUIDsetuid("root")          :@ accepts integer or "root"; setuid() with no args -> usage error 2
unshare -Ur ./dgh -e 'setuid(0,0); print(geteuid())'   :@ real syscall in user namespace returns 0
print(url_decode("%E5%85%A8%E9%98%B2v20.0.zip"))    :@ UTF-8 Chinese filename restored
print(1e3 + 1) -> 1001                  :@ scientific notation unaffected by identifier merging
  SDKOBJ := src/sevenzip_sdk.o src/stb_impl.o src/rar_sdk.o + UnRAR official OBJECTS/LIB_OBJ list (45 .cpp)
  make CC=aarch64-linux-musl-gcc  :@ musl cross, true static ELF; Makefile SDKOBJ list
zstfile("c", "a.zst", "in.dat")     :@ real FSE/Huffman frame, system zstd -t / -dc can read
zstfile("x", "a.zst", "out.dat")    :@ streaming decompress, unknown content size / multi-frame / dict frames
zstfile("t", "a.zst")               :@ list
mke2fs("ext4", "/tmp/img")          :@ writes superblock, group descriptors, bitmaps, inode table,
mke2fs()                            :@ no args -> usage error 2; mke2fs("xfs","/tmp/x") -> usage error 2
download("http://host/f.bin", "--sha=64-hex")                        :@ logs a verification-passed entry on success
download("http://host/f.bin", "out=bad.bin,--sha=0000...")           :@ mismatch -> runtime error 1
mke2fs("ext4", "/tmp/a.img")        :@ ext4 with extents
mke2fs("ext3", "/tmp/b.img")        :@ real JBD2 journal: inode 8, 1024 blocks, full indirect mapping
mke2fs("ext2", "/tmp/c.img")        :@ clean feature set, no has_journal / extent
print(diff("a.txt", "b.txt"))                    :@ --- a.txt / +++ b.txt / @@ -line,count +line,count @@ / -old / +new, context=2
print(len(diff("a.txt", "a.txt")))               :@ identical files -> empty string
print(diff("a.txt", "b.txt", "-q"))              :@ brief: just "different"
print(diff("a.bin", "b.bin", "-i"))              :@ ignore case; handles binary with NUL, split by bytes
diff("x")                                       :@ too few args -> usage error 2
video_preview("a.gif", "text")                   :@ ASCII first frame + metadata "format: GIF animation"
video_preview("a.gif", "ansi", 20, 8)            :@ true-color ANSI half blocks + size args
video_preview("a.gif", "gui")                    :@ generates an HTML page with embedded video
video_preview("a.avi", "text")                   :@ "format: AVI (MJPG)" + ASCII thumbnail of MJPEG first frame
video_preview("a.mp4", "text")                   :@ MP4/MOV/MKV containers give metadata, gui embeds &lt;video>
video_preview("/tmp/no_such_video", "gui")       :@ missing file -> runtime error 1
window("make", "title", "blue"); window("add", "a line", "green")   :@ desktop form
window("make", "media", "phone title", "blue")  :@ phone form: also generates an HTML media window page
window("show")                                   :@ redraw; window("html") returns the HTML path; window("clear") clears; DGH_WINDOW_HTML=win.html
print("$(echo 40+2)")        :@ 40+2
print("user=$(echo box)")    :@ user=box
[16] v9 new: speech synthesis / offline resize / -b bytecode / .dghh / Windows build / semantics
say("CJK text") [DGH_SAY_OUT=a.wav]        :@ each code point -> f0 115~302 Hz + formants, additive synthesis into S16_LE 16kHz mono PCM, one syllable per char
resize2fs("img", "check")          :@ check only, no change
resize2fs("img")                   :@ grow to the target's current size, returns new block count
dgh -b main.dgh                   :@ -> main.dghc
dgh -b main.dgh out.bin          :@ custom name still detected by magic
dgh main.dghc                    :@ executes by magic, semantics identical to running .dgh, getin() args work
dgh --n main.dghc                :@ "dghc bytecode check OK" (fnv1a checksum)
[17] v10 new: version v20.0 / getcwd-setcwd / full-source Windows port
./dgh --version                      :@ dgh-GNU v20.0
./dgh -v                            :@ same
./dgh                               :@ bare REPL prints the version banner first
./dgh --login                       :@ login banner also v20.0
print(getcwd())                     :@ absolute path of current dir
let a=getcwd(); let b=cwd(); print($a == $b)   :@ 1
setcwd("/tmp"); print(getcwd())     :@ /tmp
cd("/tmp"); print(getcwd())         :@ /tmp
setcwd("/no/such/dgh-cwd-dir")     :@ missing dir -> runtime error 1, diagnostic states the reason
make -f Makefile.win                :@ -> dgh.exe (PE32+ x86-64)
make -f Makefile.win ARCH=32        :@ -> dgh32.exe (PE32 i686)
install.bat                         :@ installs to %WINDIR%\System32\dgh.exe by default, dgh usable from any dir
[18] v11 new: Windows build fastboot()/mtk() is now a real WinUSB implementation
print("usb:", usb_devices())                 :@ usb: []
print("fb:", fastboot("devices"))            :@ fb: []
print("mtk:", mtk("devices"))                :@ mtk: []
print(fastboot("encode","getvar:version"))  :@ encode: 6765747661723A76657273696F6Eprint(mtk("frame",216,0,"AB"))              :@ frame: 4D544B44000000D800000000000000024142
print(mtk("set-handshake","a0","5f"))       :@ handshake: 0
[19] v12 new: pkill() / irm() upload / Windows process + console / wine full-syntax re-check
pkill("dgh_zzz_no_such_proc", "SIGKILL")  :@ 0 matches -> 0
pkill("x", 9) / pkill("x", "SIGKILL") / pkill("x", "KILL") / pkill("x", "9")  :@ signal shares sig_by_name with kill()
pkill("marker", 0, "-f")                  :@ sig=0 probes only, target stays alive
pkill("pk_target.dgh", 9, "--force")      :@ -f / --force switches to full-command-line match and really ends the process
irm("https://example.com/upload", "/path/f.zip")               :@ positional args
irm("url=https://example.com/upload", "file=/path/f.zip")     :@ Python-style keyword args
irm("https://example.com/upload", "/path/f.zip", "raw=1")     :@ raw bytes + X-Filename header
irm("https://example.com/upload", "/path/f.zip", "--sha=64-hex")  :@ verify the local file BEFORE upload
irm("url=.../upload", "file=..."); print("done")               :@ ; multiple statements on one line
[20] v13 new: TLS 1.3 first / js_run / hosts / $% / killall / up_srv / 91 status codes
print(killall("dgh_zzz_no_such_proc_name", "SIGKILL"))   :@ 0
print(killall("dghka_target", 0))                        :@ 1 (real probe hit, process alive)
killall("x") / killall("x", 9, "-f") / killall(1, 9) / killall("x", "NOSUCHSIG")  :@ usage error 2
print(enxxd("6464"))                  :@ dd
print(hex_encode(enxxd("410042ff")))  :@ 410042FF
enxxd("zz")                           :@ invalid hex -> usage error 2
print("A") &amp;&amp; print("B")                       :@ A B (both segments run)
run_command("true") &amp;&amp; print("B")               :@ B
echo A &amp;&amp; print("B")                           :@ A B (right builtin no longer goes to external shell)
echo A &amp;&amp; print("B") || print("C")              :@ A B (&amp;&amp; tighter than ||, left-assoc)
echo A &amp;&amp; print(len(split("a,b", ",")))         :@ A 2 (right builtin with args and nested calls)
run_command("echo \"a&amp;&amp;b\"") ; print("done")     :@ a&amp;&amp;b done (&amp;&amp; inside quotes not split)
echo bg &amp;                                      :@ single background &amp; not mistaken for &amp;&amp;
open(p,"w").write($%)        :@ bare expansion; "$%" in a string also expands, byte-faithful, no second
  ./dgh -e 'print(len("$%"), " [", "$%", "] ", len($%))'   :@ 2  [ $% ]  2
print(js_run("1+2*3"))                                   :@ 7
print(js_run("({a:1,b:[2,3]})", "--json"))                :@ {"a":1,"b":[2,3]}
print(js_run("await Promise.resolve(42)"))                :@ 42
print(js_run("const f=async()=>await Promise.resolve(42); await f()"))  :@ 42
print(js_run("class P{#n=7; get v(){return this.#n*2}} new P().v"))  :@ 14
hosts_get()                              :@ full text of /etc/hosts
hosts_set("10.0.0.1 a.test\n")            :@ 17 (atomic write, returns bytes)
hosts_set("9.9.9.9 z.test\n", "--dry")    :@ 17 (checks permission/content only, no write)
  print(http_server.hs_status_text(999), "|", http_server.hs_status_known(999), "|", http_server.hs_status_class(999))  :@ Unknown Status | 0 | 
from up_srv import serve, handle, cli, safe_name, UP_SRV_VERSION; print(UP_SRV_VERSION, safe_name("../a/b.txt"))  :@ 2.0 b.txt
notes: USBDEVFS_CONTROL / stbi_load_from_memory / .heic / src/rar_sdk.cpp / RAR1.5/2/3/5 / fsck.ext4 -fn
notes: src/sevenzip_sdk.c / src/zstd_sdk.c / dg_verify_sha / tls12_rec_peek / tls12_client_start / hs_set_log_file
notes: extras2.inc / last_status / \0\0 / print(HI) / 1128 / DGH_DOWNLOAD_LOG / q-sig=abc%3Bdef / JBD2
notes: DGH_TLS_TIMEOUT_MS / --https / setyin("100%") / dgh_win / SysWOW64 / fsck.ext3 -fn / os.OS_VERSION
notes: WinUsb_Initialize / WinUsb_ControlTransfer / WinUsb_ReadPipe / WinUsb_WritePipe / SetupDiGetClassDevsA
notes: wine_usb.sh / DGH_USB_ROOT / fb_cmd / mtk_frame / fastboot 6353 / irm_srv / g1_syntax / g10_more
notes: multipart / CreateToolhelp32Snapshot / OpenProcess / TerminateProcess / taskkill.exe / win_cred.c
notes: SetConsoleOutputCP / CP_UTF8 / ENABLE_VIRTUAL_TERMINAL_PROCESSING / atexit / win_console / g_ansi_ok
notes: rar.hpp.gch / 4096 / dgh_irm_src.bin / 69c4e0d8 / @W@ / warm-up / hex_decode / byte(s,i) / chr(n)
notes: QuickJS / JS_DetectModule / JS_EVAL_FLAG_ASYNC / DGH_HOSTS_PATH / mbedTLS / tls13.inc / 91 status codes
notes: hs_set_detail_log / hs_detail_log_text / hs_request_detail / CheckTokenMembership
notes: AdjustTokenPrivileges / SetVolumeMountPointA / CreateSymbolicLinkA / FSCTL_GET_REPARSE_POINT
notes: GetModuleFileNameA / field=payload / tls_version / win_console / wine_cases
notes: tls_cert_parse / DGH_YIN_OUT / DGH_HTTP_DETAIL_QUIET / LogonUserA / ImpersonateLoggedOnUser / CreateProcessA / open(a).read() | open(b).write() / net_listen / DGH_PATH / status() / examples/hello.dgh / 91 status codesnotes: dg_tls_* / supported_versions / tls12.inc / .dghbak / plain text, not dgh source / Linux (usbfs) only / 14 assertions / 0 external commands
[21] v14 new: yes module / real archive compression / soda-hkp-thnn / --proxy / real windows / installer
print(confirm("overwrite?"))                  :@ 1
soda("T_cmd","true"); hkp("T_cmd"); print(thnn("T_cmd"))    :@ 0
soda("T_e",50); print(hkp("T_e") + thnn("T_e"))             :@ 51
hkp("nope")                                                  :@ runtime error 1, no such task
print(time("--ji=0:0:1"))                                     :@ 1
time("--ji=0:1:")                                             :@ usage error 2 (missing seconds / bad format)
notes: yes.y(n) / yes.n() / yes.confirm() / "this is not a WinUSB device interface" / rb20_encode / method=0x33 UNP_VER=20 / 180000 -> 1724 / 7z t
notes: deflate_encode / RAR4 MARK/MAIN/FILE/ENDARC / gz=2071 xz=204 bz2=694 Z=5671 zst=79 7z=241
notes: T_SODA/T_HKP/T_THNN keywords / pthread_join / --proxy= / CONNECT / socks5:// sok:// sok5:// socks:// / RFC1928
notes: dgh-install.exe / dgh-install_32.exe / RT_RCDATA / C:\Windows\System32 / CREATE_NEW_CONSOLE / DGH_WIN_CMD_TIMEOUT_MS / WOW64
notes: XCreateSimpleWindow / XMapWindow / Xutf8DrawString / WindowManager / TYPE_APPLICATION_OVERLAY / CreateWindowEx / WM_PAINT / SYSTEM_ALERT_WINDOW / DGH_WINDOW_TEXT
notes: NtQueryInformationProcess / .bat .cmd -> cmd.exe /c / .msi -> msiexec.exe /i / SearchPathA
[22] v15 fix: X11 real window no longer segfaults / clear no longer hangs
Xvfb :99 -screen 0 800x600x24 &amp; DISPLAY=:99 ./dgh -e 'window("make","CJK title","blue")'  :@ real popup, no 128+11
DISPLAY=:99 ./dgh -e 'window("add","one line"); window("clear")'  :@ add repaints / clear returns within 3 s, no permanent hang
env -u DISPLAY ./dgh -e 'window("make","t","blue")'  :@ explicit error 1: real window needs DISPLAY (X11), hints DGH_WINDOW_TEXT=1
DGH_WINDOW_TEXT=1 ./dgh -e 'window("make","t","blue")'  :@ headless text mode for CI regression
DGH_NW_FONTSET=1 DISPLAY=:99 ./dgh -e 'window("make","CJK title","blue")'  :@ only for dynamic builds / compatible locale; static build still 139
notes: DGH_NW_FONTSET=1 static build measured 139, default-off is the safe path / XEvent 192B pad[24] / XNextEvent / Xutf8DrawString 8 args / XCreateFontSet / _XlcCurrentLC +0x5f / dlmopen LM_ID_NEWLM
notes: nw_utf8_ascii \uXXXX / g_ready / XSync / pthread_timedjoin_np 3s / pthread_cancel / XCloseDisplay / DGH_NW_FONTSET
notes: modules/yes.dgh / \\n -> 5c0a0a / compat/ / ENOSYS / src/mke2fs.inc
[23] v16 new: boxes / fkill / getcpu / weather / make / --yong / --sava / wipefs / .grep
boxes("rm","x")                      :@ usage error 2, outside emulator whitelist
boxes("box64","./no_such_elf")       :@ explicit error 1, missing target
fkill("chars-in-process", 9, "-FF")  :@ -F ignores process group, -FF forces SIGKILL
print(fkill())                        :@ no args prints usage (incl -FF), touches no process
fkill("x",9,"-Z")                     :@ usage error 2, unknown option
getcpu()                              :@ prints live CPU temperature and usage (two /proc/stat
weather()                             :@ IP location -> geocoding -> live weather via the in-tree
make() / make("clean")                :@ reads the Makefile in cwd, hands each recipe to
print(time("--yong"))                 :@ start stopwatch at 0 (CLOCK_MONOTONIC)
time("--yong-shop")                   :@ error 1 if not started; stop returns elapsed seconds
wipefs("/dev/vdc")                    :@ wipe every known signature on that target
wipefs("ext4")                        :@ probe all block devices, wipe only this signature class
wipefs("/dev/vdc", "--no-act")        :@ report hits only, no write
wipeallfs()                           :@ hint only, touches no device
wipeallfs("--no-preserve-wipefs")     :@ probe all block devices and wipe every signature
open("t.txt",'rw').write("Hello") &amp;&amp; open("t.txt",'r').grep("H")   :@ [Hello]
print(open("t.txt",'r').grep("e","-n"))                            :@ [1:Hello]
print(open("t.txt",'r').grep("H","-c"))                             :@ 1
print(open("t.txt",'r').grep("ZZZ"))                                 :@ []
open("t.txt",'r').grep()                                             :@ usage error 2, missing pattern
notes: yes.y() / --sava= / box86 / qemu-user-static / newapi.inc / wipe.inc / findall / 3rd/ / ptitSeb / DGH_BOXES_ / DGH_WIPE_ / DGH_WEATHER_
notes: wine_syntax / /dev/block/ / /proc/partitions / PhysicalDriveN / WMO / dgh_cmd_run / mtk 3725 / Lzma2Enc.c / Lzma2Dec.c / 16 classes</pre></div>
<footer class=t data-z="依据 spec.md / README.md · full http_server 的 serve() 真 TCP 实测 200 / 404 / 405" data-e="Based on spec.md / README.md · verified over real TCP by full http_server serve(): 200 / 404 / 405"></footer></main>
</body></html>
