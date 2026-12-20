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
<a class="btn t" id=dl href="https://hunyuan-prod-1258344703.cos.ap-guangzhou.myqcloud.com/artifacts/1080/ce302cdc57504462a8661aa1147b32a7/0RfHTAOHgrA/task-16a38204727d3db40d4874cfd2cc273a/dgh-language.tar.xz?q-sign-algorithm=sha1&q-ak=AKIDwrkwugEXbQ0MTLxTwBCzYu1tYzDE2tWu&q-sign-time=1797739200%3B2661739200&q-key-time=1797739200%3B2661739200&q-header-list=host&q-url-param-list=&q-signature=ec907c2e9a538ee159dad9610b043f77e48c323f" data-z="↓ 下载源码" data-e="↓ Download Source"></a>
<p class="hint t" data-z="点击跳转到新版 dgh-language.tar.xz 源码直链" data-e="Jumps to the latest dgh-language.tar.xz source tarball"></p></div>
<h2 class=t data-z="语法总览 · 全部形态与变体（spec.md v1）" data-e="Syntax Reference · All Forms & Variants (spec.md v1)"></h2>
<div class="code zh" style="background:#20162f;color:#f4edfb;white-space:pre-wrap"><pre class=zh>【1】词法 / 注释 / 记号 / glob
ident := [A-Za-z_][A-Za-z0-9_/-]*  (= 不是续字符,x=1 切成赋值)
字符串 4 种: "…" '…' """…""" '''…'''
符号: ( ) { } , ; . : = == != &lt; > &lt;= >= + - * / % &amp;&amp; || ! |
【2】字符串 / 转义 / 颜色 / NULL
print("""跨行 "引号" '和' 换行都原样;只有连续三个同类引号收尾""")   print('''三单引号同理''')
裸 NULL 与字符串内独立词 NULL→单个 0x00 字节;\$(id) 不执行;未闭合三引号报「三引号字符串未闭合」
【3】变量 / 插值 / 表达式 / 值体系
插值: $name ${name}→值, $$→pid, \$→字面$, 孤立$→字面$, $(命令)→stdout 原样文本插入(不再当 dgh 源码执行);括号嵌套≤8;\$(id) 不执行
优先级(低→高): || &lt; | &lt; &amp;&amp; &lt; == != &lt; > &lt;= >= &lt; + - &lt; * / % &lt; ! 一元- ( )
glob /* /etc/* *.txt ? [abc] [a-z] ** 仅句首/(/,/|后,字符串/注释/乘除不展开
值: null int·bool num(double) dict(有序键值) str(含\0) file module fn list
【4】完整 EBNF（v1，所有语句形态）
program := stmt* EOF
stmt := let_stmt | fn_stmt | for_stmt | if_stmt | import_stmt | from_stmt | icud_stmt | return_stmt | assign_stmt | call_stmt | bare_cmd | expr_stmt
stmt_sep := ";" | NEWLINE
let_stmt := "let" ident "=" expr          assign_stmt := ident "=" exprfn_stmt := "fn" ident "(" [ ident { "," ident } ] ")" ( "{" block "}" | block )
return_stmt := "return" [ expr ]
for_stmt := "for" ident "in" &lt;命令字节串> [ ";" ] "do" block "done"
if_stmt := "if" [ "(" ] expr [ ")" ] [ ";" ] [ "then" ] block [ "else" block ] [ "fi" ]
import_stmt := ("full" | "iull" | "import") ident
from_stmt := "from" ident "import" ident { "," ident }
icud_stmt := "#icud" &lt;路径>
bare_cmd := ident WS+ &lt;到 ";" 或 NEWLINE 的原文>   (* 自动包成 run_command("原文") *)
expr_stmt := expr                               call_expr := postfix
postfix := primary { "." ident | "(" [ arglist ] ")" }     arglist := expr { "," expr }
primary := integer | num | self_pid | varref | string | "true" | "false" | ident | "(" expr ")" | "-" unary | "!" unary
expr := or_expr     or_expr := pipe_expr { "||" pipe_expr }
pipe_expr := and_expr { "|" and_expr }        (* shell 管道,左结合 *)
and_expr := cmp_expr { "&amp;&amp;" cmp_expr }
cmp_expr := add_expr { ("=="|"!="|"&lt;"|">"|"&lt;="|">=") add_expr }
add_expr := mul_expr { ("+"|"-") mul_expr }    mul_expr := unary { ("*"|"/"|"%") unary }
unary := ("!"|"-") unary | primary             block := { stmt_sep | stmt }
歧义消解: = → assign_stmt;( 或 . → postfix;;/NL/EOF/)/,/then/else/fi/done/} → expr_stmt;其它 → bare_cmd
v4 扩展: T_CLASS token;class_stmt := "class" ident ( ":" 缩进块 | "{" block "}" );V_INST 值;A_FN.is_class;A_ASSIGN 含 . 的名字写实例 Env
【5】if / for / fn / def / return / exit 全部变体
if (1 == 1); then print("yes") else print("no") fi   :@ 完整
if $x > 0; then print("positive") fi                  :@ 括号+分号+then
if $x then print("truthy") fi                        :@ 括号/分号/then 皆可省
if (a >= b); then print("a") else print("b")          :@ fi 可省
if getin("--trust,说明"); then print("TRUST") fi       :@ 条件里直接调函数
for line in echo hello; do print("got:", line) done
for dd in dd if=/dev/zero bs=1 count=3; do print(dd) done   :@ = / 原样保留,不会被拆
for f in ls /etc; do print($f) done                    :@ 分号可省;stdout 按 \n 切行,一行一轮,空输出0轮
fn add(a,b) { return a+b }        :@ 花括号块;fn greet(n) print("hi",$n) 也可不带花括号
def f(a): return $a * 2            :@ 同一行单语句体;def 与 fn 同义(T_FN)
def add(a,b):                      :@ 冒号 + 缩进块,退到基准缩进结束
    let t = $a + $b
    return $t
def g(x) { return $x + 1 }         :@ 老写法兼容;--n 与 rd/pratt/alt 三模式均适用
return          |  return 127      :@ 无值 / 顶层整数码=进程退出码
【6】模块 / 包 / #icud / 命令 / 管道 变体
full os                       :@ 绑定命名空间 os;os.system("id")、$os.system("id")
import http_server            :@ 第三种写法;http_server.hs_mime_of("a.png")
from os import system, get_env :@ 只摘符号进当前作用域;system("echo ok")
#icud examples/sub.dgh | #icud "带空格的路径.dgh" | #icud "$dir/helper.dgh"
print("id") | run_command()
print("40+2") | eval(pipe)                     :@ 无参=左侧文本本身是命令串
【7】fastboot() / mtk()：真 USB 协议层（独立内建，不走命令回退）
  fastboot("devices")                          :@ usbfs 真枚举,无设备返回 []
  fastboot("encode", "getvar:version")         :@ 离线给出将发到 bulk OUT 的命令字节 hex
  fastboot("flash", "boot", "/tmp/boot.img")   :@ download: + 分块 bulk 写 + flash:boot
  mtk("frame", 216, 0, "AB")                   :@ 16 字节大端 BROM 命令帧 hex
  mtk("set-da", "/path/to/DA.bin")             :@ 注入厂商 DA 后真上传
  mtk("brom")                                  :@ EP0 控制写握手 + 读 HW code
fastboot 子命令白名单: devices encode getvar flash boot update erase oem flashing set_active;usbfs ioctl USBDEVFS_CONTROL / USBDEVFS_BULK
  reboot reboot-bootloader reboot-recovery continue
【8】本版新增（纯 C，零第三方库；features.inc / features2.inc / usb_flash.inc 由 src/dgh.c 单点 #include）
【9】其余内建 / 启动参数 / 环境 / 诊断
【10】v3 新特性：TLS 证书 / download / duo_download / 服务端日志与 Range
接口: tls_cert_parse / tls_cert_chain / tls_cert_check / hs_set_log_file / hs_log_text;Range 返回 206 + Content-Range
download / duo_download(src/download.inc):
  download("http://127.0.0.1:8080/big.bin")              :@ 存成 big.bin,返回字节数
  download("http://host/a.bin", "/tmp/save.bin")          :@ 第二参数直接是保存路径
  download("http://host/a.bin", "out=/tmp/s.bin,timeout=8000")
  duo_download("http://host/big.bin", "out=/tmp/b.bin,threads=4")
【11】v4 新语法演示与举例（完整 TLS 1.2 / class / 标准输入 / 图片预览 / grep / 命令扩展）
class（Python 风格,新增 T_CLASS token 与 V_INST 值类型）:
class P:                          :@ 写法一：冒号 + 缩进块
    def __init__(self, v) { self.n = v }
    def inc(self) { self.n = self.n + 1; return self.n }
    def add(self, x) { return self.n + x }
let p = P(10)
print(p.n, p.inc(), p.add(5))     :@ 10 11 16
print(p)                          :@ &lt;P object>
class Q { def __init__(self) { self.n = 0 } }   :@ 写法二：花括号块
__import__("base64") 返回模块对象,与 full base64 共用同一份模块缓存:
let m = __import__("base64"); print(m.encode("hi"))   :@ aGk=
标准输入当脚本（文件名 -）:
dgh - &lt;&lt;'EOF'
def f(x){ return x*3 }
print(f(4))                      :@ 12
EOF
图片预览 img_preview(路径[,模式[,宽,高]]):
img_preview("a.png")                       :@ 默认 text,ASCII 灰度缩略图
img_preview("a.png", "ansi", 64, 24)       :@ 无图形但带真彩 ANSI 半块字符
img_preview("a.png", "text", "size=2x2")   :@ size=宽x高 指定尺寸img_preview("a.png", "gui")                :@ 生成 a.png.preview.html 并返回路径
grep(正则, 源 [, 选项...])（POSIX ERE,regex.h,全是 C 层实现不 fork grep）:
grep("^a", "abc\ndef\naaa")                    :@ [abc, aaa]
grep("^a", "abc\ndef", "-n", "-v")             :@ [2:def]
grep("^foo", "/tmp/log.txt", "-c")             :@ 只给计数
grep("^b", json_parse('["aa","bb","bc"]'))     :@ 行列表作源
run_command("echo /tmp/*.txt")                :@ argv 层展开成多个参数
run_command("echo /tmp/**/*.txt")             :@ ** 递归(可匹配 0 层)
run_command("echo one &amp;&amp; echo two")           :@ 前段 rc=0 才继续,输出合并
run_command("echo bg > /tmp/bg.out &amp;")        :@ 末尾 &amp; 后台,不阻塞,stdout 去 /dev/null
完整 TLS 1.2（src/tls12.inc 纯 C,零第三方库、零外部命令）:
  对称: AES-128 / AES-256 块加解密、CBC 显式 IV,FIPS-197 向量自测通过
http_server 的 https 模式（serve 新增 o1/o2/o3 选项解析 --https 与 --ssl=）:
full http_server
http_server.serve(8443, "./", 10000, '--https', '--ssl=证书与私钥合一.pem')
【12】v5 修复：peek 与握手不卡死
peek / net_peek 是非破坏性窥视,三种句柄都支持:
let f = open("/tmp/x.txt", "r")
print(peek(f, 3), f.read())              :@ ABC  ABCDEFG（不动文件偏移）
let c = net_accept(l)
print(peek(c, 8, 3000))                  :@ GET /x H，缓冲不动
print(net_recv(c, 16384))                :@ 仍是完整请求
print(peek(tls_conn, 16))                :@ TLS 已解密明文前缀，不移动消费指针
  参数 peek(conn [, 最大字节数 [, 等待毫秒]]);等待毫秒默认 0 表示不等待,poll 限时,超时/无数据返回空串
  记录头先 poll + MSG_PEEK 验类型(明文立即判非法),每次 recv 前 poll 限时;DGH_TLS_TIMEOUT_MS 默认 10000
  解密应用数据进缓存,peek 不消费 / recv 消费;hs_next alert 即失败、CCS 有限次、步数上限 64
  tls_server_accept 失败关 fd,serve_loop 跳过 handle,handle 前置 peek 限时
配合 DGH_TLS_TIMEOUT_MS(默认 10000)与 tls12_rec_peek / tls12_wait,客户端和服务端握手都不会无限阻塞:
  对端不响应、明文打到 https 口、alert、CCS 风暴都在有限时间内失败并关连接
  验证 DGH_TLS_TIMEOUT_MS=400 timeout 6 ./dgh -e 'download("https://127.0.0.1:端口/x")'
  timeout 6 不触发、进程以 1 退出,就是没卡死
【13】v6 新特性：官方 7-Zip SDK / UnRAR 公开源码 / setuid / url_decode / stb_image
7zfile(动作, 归档, ...) 接官方 7-Zip C SDK（源码随包 src/7z/,桥接 src/sevenzip_sdk.c）:
7zfile("c", "a.7z", "src.dat")          :@ 生成标准 7z,系统 7z 可校验
7zfile("x", "a.7z", "outdir")           :@ 解到目录并逐字节还原
7zfile("t", "a.7z")                     :@ 列出条目名
  断言: 7zfile t 列出系统归档的中文条目 中文.txt
rarfile(动作, 归档, ...) 的 x/t 接 RARLAB 公开 UnRAR 源码（src/unrar/,C++11 官方 makefile 清单,桥接 src/rar_sdk.cpp）:
rarfile("x", "tests/data/rar5-solid.rar", "/tmp/dgh_rarx_solid")   :@ 真 RAR5 固实归档
rarfile("t", "tests/data/rar3-solid.rar")                           :@ 列出真 RAR 条目
  真 RAR1.5/2/3/5 固实归档都能解;c 因压缩源码未公开仍是自有单流容器,解时先试 UnRAR 再回落;不调用 rar / unrar
setuid(uid [, gid]) 先 setgid(2) 再 setuid(2):
setuid(0, 0)            :@ 非 root 报 EPERM 运行时错(码1),说明 CAP_SETUID
setuid("root")          :@ 支持整数与 "root";setuid() 无参报用法错 2
unshare -Ur ./dgh -e 'setuid(0,0); print(geteuid())'   :@ 用户命名空间内真调 syscall 返回 0
url_decode(s) 百分号解码（%XX -> 字节,+ 不转空格,URL path 语义）:
print(url_decode("%E5%85%A8%E9%98%B2v20.0.zip"))    :@ 全防v20.0.zip
download("http://127.0.0.1:8080/%E5%85%A8%E9%98%B2v20.0.zip?q-sig=abc%3Bdef")
duo_download("http://127.0.0.1:8080/%E5%85%A8%E9%98%B2v20.0.zip", "out=...,threads=2")
  download / duo_download 推导文件名时自动调用: 百分号 URL 落地成中文文件名,query 不进文件名;http_server 也用它还原请求路径
下载日志 dg_log: 默认 stderr;DGH_DOWNLOAD_LOG=路径 追加(O_APPEND 单次 write);DGH_NO_DOWNLOAD_LOG=1 关闭
  请求/分块/汇总都记,含 dgh-download 前缀、GET 与字节数、duo_download 完成
img_preview 升级 stb_image 全格式解码（stbi_load_from_memory,src/stb_image.h + src/stb_impl.c）:
  gui mime 表含 .avif .heic .jxl;未识别格式仍明确报错并建议 img_preview(路径,"gui")
print(1e3 + 1) -> 1001                  :@ 科学计数不受标识符合成影响
Makefile 与构建（纯 C99 主体 + C++ 编译器只负责链接）:
  musl 交叉: make CC=aarch64-linux-musl-gcc  :@ 真静态 ELF;Makefile SDKOBJ 清单
TLS1.2 接口: tls12_client_start tls12_server_accept tls12_app_send tls12_app_recv tls12_close
【14】v7 新特性：zstfile 接真 zstd / mke2fs 纯 C ext4 / download --sha 校验
zstfile 接 7-Zip 源码包内 zstd 段（src/7z/zstd/,zstd 1.6.0 lib,桥接 src/zstd_sdk.c）:
zstfile("c", "a.zst", "in.dat")     :@ 真 FSE/Huffman 压缩帧,系统 zstd -t / -dc 可读
zstfile("x", "a.zst", "out.dat")    :@ 流式解压,兼容 Content Size 未知/多帧/字典帧
zstfile("t", "a.zst")               :@ 列表
  与系统 zstd 双向互通: zstfile c 产物 zstd -t 能校验;zstd -1~-19、随机二进制、多帧都能被 zstfile x 逐字节解出
mke2fs(类型, 设备/镜像) 纯 C ext4 格式化（src/mke2fs.inc）:
mke2fs("ext4", "/tmp/img")          :@ 写超级块/块组描述符/位图/inode 表/根目录与 lost+found,返回块数
mke2fs()                            :@ 无参报用法错 2;mke2fs("xfs","/tmp/x") 不支持的类型报用法错 2
  交叉验证: fsck.ext4 -fn 零错误,dumpe2fs 识别 extent / huge_file 特性,多种镜像尺寸 fsck 干净
download / duo_download 的 --sha=hex 下载后校验（src/download.inc 的 dg_verify_sha）:
download("http://host/f.bin", "--sha=64位hex")                        :@ 校验通过写「校验通过」日志
download("http://host/f.bin", "out=bad.bin,--sha=0000...")           :@ 不符报「期望 / 实得」运行时错 1,不删文件
duo_download("http://host/f.bin", "out=duo.bin,threads=4,--sha=sha256:64位hex")
  长度不合法(如 --sha=deadbeef)报用法错 2;复用 features.inc 的纯 C 摘要 dg_digest,失败写日志;duo 分块合并后才校验
【15】v8 新特性（src/extras2.inc）：mke2fs 三类型 / diff / video_preview / window / $() 回归 shell 语义
mke2fs 支持 ext4 / ext3 / ext2（src/mke2fs.inc）:mke2fs("ext4", "/tmp/a.img")        :@ ext4 带 extents
mke2fs("ext3", "/tmp/b.img")        :@ 真 JBD2 journal:inode 8、1024 块、完整间接映射
mke2fs("ext2", "/tmp/c.img")        :@ 干净特性集,不混入 has_journal / extent
diff(文件A, 文件B [, "-q"][, "-i"]) unified 风格逐行差异（LCS,纯 C）:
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
window(动作, ...) 终端 ANSI 彩色窗口 + 图形 HTML 页（不链接 GUI 库）:
window("make", "开挂要坐牢", "blue"); window("add", "上一句是开挂要坐牢", "green")   :@ 电脑版
window("make", "media", "手机窗口", "blue")     :@ 手机版:同时生成 HTML 媒体窗口页
window("show")                                   :@ 重绘;window("html") 返回 HTML 路径;window("clear") 清空;DGH_WINDOW_HTML=win.html 指定路径
语义变化: $() 改回 shell 语义,命令 stdout 原样插入文本,不再当 dgh 源码执行
print("$(echo 40+2)")        :@ 40+2
print("user=$(echo box)")    :@ user=box
管道与接龙补充: open(a).read() | open(b).write() 把左侧文本传给 write;链式 open(p).write() 自动按写模式创建文件
【16】v9 新特性：语音合成 / 离线扩容 / -b 字节码 / .dghh / Windows 版 / 语义修订
say(文本) 动态按 UTF-8 码点实时合成语音（src/audio.inc,无字表/录音/拼音表）:
say("开挂要坐牢") [DGH_SAY_OUT=a.wav 落 WAV]                  :@ 每码点算基频 115~302Hz 与共振峰,加法合成 S16_LE 16kHz 单声道 PCM,每字一音节
  say(1) 非字符串报用法错 2;断言: 「开挂要坐牢」与「坐牢要开挂」波形不同、字数越多样本越长、audio.inc 0 外部命令
setyin("100%") 按百分比设播放音量（支持 0%~100% 与 +10%/-10% 相对调整）:
setyin("50%"); setyin("+10%"); setyin("-10%")  [DGH_YIN_OUT / SOUND_MIXER_WRITE_PCM]
resize2fs(设备/镜像 [, "check"]) 纯 C 离线扩容（src/resize2fs.inc,复用 me16/me32/me_write）:
mke2fs("ext3", "img"); truncate -s 16M img
resize2fs("img", "check")          :@ 只检查不改
resize2fs("img")                   :@ 扩到目标当前大小,返回新块数
  缩容与跨 reserved-GDT 容量明确报错;非 ext 目标报运行时错 1;0 外部命令
dgh -b 编译 .dgh → .dghc（src/bc.inc,AST 先序二进制编码）:
dgh -b main.dgh                   :@ → main.dghc
dgh -b main.dgh out.bin          :@ 自定义名也按魔数识别
dgh main.dghc                    :@ 按魔数直接执行,语义与直跑 .dgh 一致,getin() 参数照常
dgh --n main.dghc                :@ 「dghc 字节码校验 OK」(fnv1a 校验)
  .dghh 公共头文件: 编译/直跑 .dgh 时同目录所有 *.dghh 按名字顺序拼到主源码前;源码里 #dghh "extra.dghh" 显式引入
  dgh -b common.dghh 单独编译报用法错 2 且不产出
dgh_win/ Windows 版（原生精简实现,随包预编译 dgh.exe）:
  与 Linux 版共用同一套语言设计与 .dghc 字节码格式,简单脚本产物跨平台互认
  [PE32+] dgh.exe --version / -b script.dgh / script.dghc / getin();make CC=x86_64-w64-mingw32-gcc
语义修订: 未定义的变量 «HI» 报用法错 2;print(HI) 不再回退小写名
  || / &amp;&amp; shell 式短路: 按 last_status==0 判成功,运行时错误视为失败继续右侧;print(0 || 9, 1 &amp;&amp; 2) -> 1 1
  裸 NULL 与字符串里独立词 NULL 都转译成单个 \0 字节;print(NULL) 输出 000a、len(NULL)=1;NULLIFY 不误伤;顶层裸 NULL 回显 NUL
  \0\0 按长度展开成两个 NUL 字节,v_cstr / 拼接 / 回显全链路保真;print("A\0\0B") -> 410000420a
  \\n -> 反斜杠 + 换行(5c0a0a,len=2);\\x41 -> \ + A;\n / \x41 / \101 单转义不变
回归: make check 1128 项断言,编译 0 警告,仍是 statically linked 与 0 个 NEEDED/INTERP
回归补记: 三种 fsck.ext3 -fn 零错误
【17】v10 新特性：版本号 v20.0 / getcwd-setcwd / Windows 版整套源码移植
版本号升级为 dgh-GNU v20.0（src/dgh.c 的 DGH_VERSION）:
./dgh --version                      :@ dgh-GNU v20.0
./dgh -v                            :@ 同上
./dgh                               :@ 直接运行 REPL 先输出版本号 banner
./dgh --login                       :@ 登录 banner 也是 v20.0
  full os; print(os.OS_NAME, os.OS_VERSION) -> dgh dgh-GNU v20.0
getcwd() / setcwd(路径) 显名接口（与 cwd() / cd() 同义）:
print(getcwd())                     :@ 当前目录绝对路径
let a=getcwd(); let b=cwd(); print($a == $b)   :@ 1
setcwd("/tmp"); print(getcwd())     :@ /tmp
cd("/tmp"); print(getcwd())         :@ /tmp
setcwd("/no/such/dgh-cwd-dir")     :@ 不存在的目录报运行时错 1,诊断写明失败原因
Windows 版 dgh_win/ 从精简实现改成整套源码复制再按平台改造:
make -f Makefile.win                :@ → dgh.exe (PE32+ x86-64)
make -f Makefile.win ARCH=32        :@ → dgh32.exe (PE32 i686)
install.bat                         :@ 默认装到 %WINDIR%\System32\dgh.exe,装完任意目录敲 dgh 可用
  CC/CXX 换 MinGW-w64 驱动,额外链 -lws2_32(Winsock) / -lwinpthread(pthread);64 位系统把 32 位版放进 SysWOW64
  compat/ 薄兼容层: 无 syscall 的部分返回 ENOSYS 明确诊断,不改官方 SDK 源码
  PowrProf.h 等是头文件名大小写桥接;Makefile.win 注释说明不能打桩
wine 6.0.3 在 Linux 沙盒实跑过 64 位 exe:
  --version -> v20.0;-e 'let x=1+2; print($x)' -> 3;getcwd();"A NULL B" 真 NUL;exit(127)
  -b 编出 dghc 魔数的 .dghc 并可直接执行;UTF-8 脚本文件 print("成功") 读回/回显/写文件都是完整六字节
  wine 侧边界: -e 的 UTF-8 argv 转 MSVCRT ANSI 会丢字,写成 .dgh 脚本即正常
  SDK 闭环实跑: 7zfile 产出的 7z 系统 7z l 能读,zstfile 产出的 zst 系统 zstd -d 能解接口补录: net_listen status() examples/hello.dgh; mkdir mkfile remove listdir mount umount
环境补录: DGH_PATH DGH_MODULE_ROOT DGH_USB_ROOT DGH_NO_COLOR DGH_NO_INIT
启动补录: make | ./dgh (REPL) | -e 'print(1)' | examples/hello.dgh
【18】v11 新特性：Windows 版 fastboot()/mtk() 改成真 WinUSB 实现
旧 dgh_win/src/usb_flash.inc 被 #ifdef __linux__ 排除,走「仅在 Linux（usbfs）上可用」报错桩
按「整套源码复制后再按平台改造」重做: 协议层与 Linux 版共用同一份代码
  协议层共用: download: / OKAY FAIL DATA INFO / MTK BROM + 16 字节大端帧;fb_cmd / mtk_frame
  平台差异只落在枚举、打开、控制传输、bulk 读写四个原语;「仅在 Linux（usbfs）上可用」桩已删净
Windows 原语走系统自带 WinUSB（0 第三方库链接）:
  SetupDiGetClassDevsA / SetupDiEnumDeviceInterfaces / SetupDiGetDeviceInterfaceDetailA 枚举设备接口
  WinUsb_GetDescriptor 拼出与 usbfs 同构的描述符交给 usb_parse
  WinUsb_Initialize / WinUsb_ControlTransfer / WinUsb_ReadPipe / WinUsb_WritePipe 做真传输
  setupapi.dll / winusb.dll 用 LoadLibraryA 动态加载,缺驱动不影响 dgh.exe 其他功能启动
绝不假装成功:
  DGH_USB_ROOT 离线描述符文件只用于枚举与协议自检;真传输时明确报「这不是 WinUSB 设备接口」
  真机需装 WinUSB 兼容驱动,无设备时报「已枚举 0 个设备」而不是「请求已登记」
随包 sh tests/wine_usb.sh [wine64路径] [exe路径] 是 wine 复验脚本（14 项断言,本机实跑 0 失败）:
print("usb:", usb_devices())                 :@ usb: []
print("fb:", fastboot("devices"))            :@ fb: []
print("mtk:", mtk("devices"))                :@ mtk: []
print(fastboot("encode","getvar:version"))  :@ encode: 6765747661723A76657273696F6E
print(mtk("frame",216,0,"AB"))              :@ frame: 4D544B44000000D800000000000000024142
print(mtk("set-handshake","a0","5f"))       :@ handshake: 0
DGH_USB_ROOT=Z:/usbdev 离线枚举: n: 2 / fb: fastboot 6353 0 129 1 / mtk: mtk 3725 0
fastboot("flash","boot",...) 无设备报「找不到 fastboot USB 设备」并提示「WinUSB 兼容驱动」
fastboot("getvar","version") 在离线描述符上明确报「这不是 WinUSB 设备接口」
tests/run.sh 静态断言: 无报错桩 / WinUSB 传输 / SetupAPI / fb_cmd+mtk_frame / 0 外部命令 / wine_usb.sh
边界如实说明: wine 沙盒无真 USB 设备,控制/批量传输的硬件往返未做实机验证;真机刷写需 WinUSB 驱动与设备访问权限
【19】v12 新特性：pkill() / irm() 上传 / Windows 进程与控制台 / wine 全语法复验
pkill(子串, 信号 [, "-f"/"--force"])（src/pkill.inc,由 features.inc 单点包含）:
pkill("dgh_zzz_no_such_proc", "SIGKILL")  :@ 0 命中返回 0
pkill("x", 9) / pkill("x", "SIGKILL") / pkill("x", "KILL") / pkill("x", "9")  :@ 信号与 kill() 共用 sig_by_name
pkill("marker", 0, "-f")                  :@ sig=0 只探测不发送,目标进程仍存活
pkill("pk_target.dgh", 9, "--force")      :@ -f / --force 改按完整命令行子串匹配并真结束进程
  按进程名匹配: Linux /proc/<pid>/comm、Windows exe 名;-f 时 Linux 拼 cmdline、Windows 读 PEB 命令行
  解释器自身 pid 永远排除（防 pkill("dgh") 自杀）;0 处外部命令（不调系统 pkill / taskkill）
  pkill() 无参 / 非整数非信号名 / 未知选项 -z / 未知信号 NOSUCHSIG 均报用法错 2
irm(链接, 文件路径 [, 选项串])（src/download.inc,把本地文件 POST 给服务器,返回成功发出的字节数）:
irm("https://example.com/upload", "/path/f.zip")               :@ 位置参数
irm("url=https://example.com/upload", "file=/path/f.zip")     :@ Python 风格关键字
irm("https://example.com/upload", "/path/f.zip", "raw=1")     :@ 裸字节 + X-Filename 头
irm("https://example.com/upload", "/path/f.zip", "--sha=64位hex")  :@ 上传前校验本地文件
irm("url=.../upload", "file=..."); print("done")               :@ ; 一行多语句
  默认 multipart/form-data（字段名 file,文件名取 basename,文件名里引号/换行会替换）;field=payload 改字段名
  http:// 明文、https:// 走完整 TLS 1.2;选项 timeout= / redirects= / field= / --sha=
  与 download 对称: 共用连接层、TLS 记录层、状态码检查、302 重定向解析、DGH_DOWNLOAD_LOG 日志
  非 2xx 报运行时错并写日志（含响应正文）;重定向次数用尽拒绝把跳板响应当成功
  本地夹具实测: multipart 与 raw=1 都返回 4096 且服务端逐字节一致,文件名 dgh_irm_src.bin;302 跟随、500 拒绝、--sha 正确 rc=0/不符报错、field=payload、https 真 TLS 1.2 均通过
Windows 版进程/控制台真实现（与 Linux 版同一份内建源码）:
  kill() / SIGKILL(pid) / pkill(): OpenProcess + TerminateProcess 真结束进程,非零信号统一强制结束(退出码沿用信号编号),sig=0 只探测存在性
  pkill 用 CreateToolhelp32Snapshot 枚举,-f/--force 经 NtQueryInformationProcess 读 PEB 完整命令行;只调系统 DLL,不调 taskkill.exe
  win_console.c: SetConsoleOutputCP(CP_UTF8) / ENABLE_VIRTUAL_TERMINAL_PROCESSING / atexit 恢复;dgh_win/src/dgh.c 接 dgh_win_console_init 与 g_ansi_ok;Makefile.win 编入 win_console.o
  win_power.c / win_proc.c 同步编入;irm() 在 Windows 版同样是同一份 src/download.inc
wine_syntax.sh + wine_cases/ 10 组全部语法用例逐字节比对期望输出:
  g1_syntax(算术/fn/def/class/eval/三引号/转义/颜色/管道) g2_file(findall/splice/diff-len/url_decode/grep/peek)
  g3_archive(zip/7z/zst/gz/bz2/xz/z/rar/tar/tgz) g4_hash(sha/hmac/pbkdf2/b64/b32/hex/json) g5_media(jpeg/img_preview/video_preview/window)
  g6_net(tls 自测 69c4e0d8...) g7_platform(setuid) g8_misc(模块/import/json/setcwd) g9_cmd(替换/管道/重定向) g10_more(os/patch/dnsdgh/http_server/json/diff)
  同一脚本还复验 download/duo_download 的 302 与 500、kill/pkill 探测与 -f 真结束、irm 全套夹具
  @W@ 替换为 Z: 临时目录,固定目录长度避免 diff-len 断言字节漂移;wine 首次启动先 warm-up 一次
Makefile 编译加速: 生成 src/unrar/rar.hpp.gch（GCC 同目录自动采用）,48 个 C++ 单元每单元从近 100 秒降到约 1.5 秒;order-only 依赖避免 PCH 更新触发全量重编;官方编译单元清单一个不少,Windows 版 Makefile.win 同一做法
回归: make check 1128 项断言（README 未改）,编译 0 警告;版本号仍 dgh-GNU v20.0
【19】v12 新特性：pkill() / irm() 上传 / Windows 进程与控制台 / wine 全语法复验
pkill(子串, 信号 [, "-f"/"--force"])（src/pkill.inc,由 features.inc 单点包含）:
pkill("dgh_zzz_no_such_proc", "SIGKILL")  :@ 0 命中返回 0
pkill("x", 9) / pkill("x", "SIGKILL") / pkill("x", "KILL") / pkill("x", "9")  :@ 信号与 kill() 共用 sig_by_name
pkill("marker", 0, "-f")                  :@ sig=0 只探测不发送,目标进程仍存活
pkill("pk_target.dgh", 9, "--force")      :@ -f / --force 改按完整命令行子串匹配并真结束进程
  按进程名匹配: Linux /proc/<pid>/comm、Windows exe 名;-f 时 Linux 拼 cmdline、Windows 读 PEB 命令行
  解释器自身 pid 永远排除（防 pkill("dgh") 自杀）;0 处外部命令（不调系统 pkill / taskkill）
  pkill() 无参 / 非整数非信号名 / 未知选项 -z / 未知信号 NOSUCHSIG 均报用法错 2
irm(链接, 文件路径 [, 选项串])（src/download.inc,把本地文件 POST 给服务器,返回成功发出的字节数）:
irm("https://example.com/upload", "/path/f.zip")               :@ 位置参数
irm("url=https://example.com/upload", "file=/path/f.zip")     :@ Python 风格关键字
irm("https://example.com/upload", "/path/f.zip", "raw=1")     :@ 裸字节 + X-Filename 头
irm("https://example.com/upload", "/path/f.zip", "--sha=64位hex")  :@ 上传前校验本地文件
irm("url=.../upload", "file=..."); print("done")               :@ ; 一行多语句
  默认 multipart/form-data（字段名 file,文件名取 basename,文件名里引号/换行会替换）;field=payload 改字段名
  http:// 明文、https:// 走完整 TLS 1.2;选项 timeout= / redirects= / field= / --sha=
  与 download 对称: 共用连接层、TLS 记录层、状态码检查、302 重定向解析、DGH_DOWNLOAD_LOG 日志
  非 2xx 报运行时错并写日志（含响应正文）;重定向次数用尽拒绝把跳板响应当成功
  本地夹具实测: multipart 与 raw=1 都返回 4096 且服务端逐字节一致,文件名 dgh_irm_src.bin;302 跟随、500 拒绝、--sha 正确 rc=0/不符报错、field=payload、https 真 TLS 1.2 均通过
Windows 版进程/控制台真实现（与 Linux 版同一份内建源码）:
  kill() / SIGKILL(pid) / pkill(): OpenProcess + TerminateProcess 真结束进程,非零信号统一强制结束(退出码沿用信号编号),sig=0 只探测存在性
  pkill 用 CreateToolhelp32Snapshot 枚举,-f/--force 经 NtQueryInformationProcess 读 PEB 完整命令行;只调系统 DLL,不调 taskkill.exe
  win_console.c: SetConsoleOutputCP(CP_UTF8) / ENABLE_VIRTUAL_TERMINAL_PROCESSING / atexit 恢复;dgh_win/src/dgh.c 接 dgh_win_console_init 与 g_ansi_ok;Makefile.win 编入 win_console.o
  win_power.c / win_proc.c 同步编入;irm() 在 Windows 版同样是同一份 src/download.inc
wine_syntax.sh + wine_cases/ 10 组全部语法用例逐字节比对期望输出:
  g1_syntax(算术/fn/def/class/eval/三引号/转义/颜色/管道) g2_file(findall/splice/diff-len/url_decode/grep/peek)
  g3_archive(zip/7z/zst/gz/bz2/xz/z/rar/tar/tgz) g4_hash(sha/hmac/pbkdf2/b64/b32/hex/json) g5_media(jpeg/img_preview/video_preview/window)
  g6_net(tls 自测 69c4e0d8...) g7_platform(setuid) g8_misc(模块/import/json/setcwd) g9_cmd(替换/管道/重定向) g10_more(os/patch/dnsdgh/http_server/json/diff)
  同一脚本还复验 download/duo_download 的 302 与 500、kill/pkill 探测与 -f 真结束、irm 全套夹具
  @W@ 替换为 Z: 临时目录,固定目录长度避免 diff-len 断言字节漂移;wine 首次启动先 warm-up 一次
Makefile 编译加速: 生成 src/unrar/rar.hpp.gch（GCC 同目录自动采用）,48 个 C++ 单元每单元从近 100 秒降到约 1.5 秒;order-only 依赖避免 PCH 更新触发全量重编;官方编译单元清单一个不少,Windows 版 Makefile.win 同一做法
回归: make check 1128 项断言（README 未改）,编译 0 警告;版本号仍 dgh-GNU v20.0 </pre></div>
<div class="code en" style="background:#20162f;color:#f4edfb;white-space:pre-wrap"><pre class=en>[1] Lexis / Comments / Tokens / Glob
:@ colon comment (to EOL) | # hash comment (to EOL) | #icud path  includes a script into the current context (quoted or $var allowed)
ident := [A-Za-z_][A-Za-z0-9_/-]*  (= is not a joiner, x=1 becomes assignment)
strings 4 forms: "..." '...' """...""" '''...'''
symbols: ( ) { } , ; . : = == != &lt; > &lt;= >= + - * / % &amp;&amp; || ! |
[2] Strings / Escapes / Colors / NULL
print("double ' single")   print('single " double')
[3] Variables / Interpolation / Expressions / Value System
declare (= spaces optional): x = 1 | x=1 | let x = 1 | x = expr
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
ambiguity (ident start, peek next token): = -> assign_stmt; ( or . -> postfix;
  ; NEWLINE EOF ) , then else fi done } -> expr_stmt; otherwise (more args follow) -> bare_cmd
v4 ext: T_CLASS token; class_stmt := "class" ident ( ":" indented block | "{" block "}" ); V_INST value; A_FN.is_class; A_ASSIGN with . name writes instance Env
lexis: string := single/double or triple quoted; escape := "\"(n t r a b f v e E $ \ " ' | x hex{1,2} | oct{1,3} | color)
  color := (c|C|color|colour)"["color_spec"]" | (c|C|color|colour)"["sgr_params"m"["]"]" | c | C
  varref := "$" ident | "$" "{" ident "}"   self_pid := "$$"   glob_word := "/"... | "*"...
[5] if / for / fn / def / return / exit — every variant
if (1 == 1); then print("yes") else print("no") fi   :@ full formif $x > 0; then print("positive") fi                  :@ parens+semicolon+then
if $x then print("truthy") fi                        :@ parens/semicolon/then all optional
if (a >= b); then print("a") else print("b")          :@ fi optional
if getin("--trust,note"); then print("TRUST") fi       :@ call directly in condition
for line in echo hello; do print("got:", line) done
for dd in dd if=/dev/zero bs=1 count=3; do print(dd) done   :@ = / kept verbatim, not split
for f in ls /etc; do print($f) done                    :@ semicolon optional; stdout split by \n, one round per line, empty = 0 rounds
fn add(a,b) { return a+b }        :@ brace block; fn greet(n) print("hi",$n) also works without braces
def f(a): return $a * 2            :@ one-line body; def and fn are synonyms (T_FN)
def add(a,b):                      :@ colon + indented block, ends when indentation returns to base
    let t = $a + $b
    return $t
def g(x) { return $x + 1 }         :@ legacy form kept; --n and rd/pratt/alt modes all apply
return          |  return 127      :@ no value / top-level integer code = process exit code
while is a reserved token but v1 has no while_stmt: loop with for or recursion (e.g. serve_loop)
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
$(echo hi) -> hi | $(echo 40+2) -> 40+2 (plain text, not dgh source) | literal \$(id) does not execute
in src/usb_flash.inc now drive Linux usbfs directly:
examples:
  fastboot("devices")                          :@ real usbfs enumeration, [] when empty
  fastboot("encode", "getvar:version")         :@ offline hex of bytes to be sent on bulk OUT
  fastboot("flash", "boot", "/tmp/boot.img")   :@ download: + chunked bulk write + flash:boot
  mtk("frame", 216, 0, "AB")                   :@ 16-byte big-endian BROM command frame hex
  mtk("set-da", "/path/to/DA.bin")             :@ inject vendor DA then really upload
  mtk("brom")                                  :@ EP0 control write handshake + read HW code
fastboot subcommands: devices encode getvar flash boot update erase oem flashing set_active; usbfs USBDEVFS_CONTROL / USBDEVFS_BULK
  reboot reboot-bootloader reboot-recovery continue
  reboot/erase/read/write send frame and read ACK
  hex_encode hex_decode byte(s,i) chr(n) for binary protocols
  into the interpreter, avoiding races
  identify / djpeg / PIL; no libjpeg / libm
  all-timeout returns a constructed SERVFAIL (RCODE=2), never hangs
  dns_info (returns a JSON object) dns_query probe
[9] Other builtins / CLI / Modes / Env / Diagnostics
  f.close(); numeric fd / bare arg / already-closed -> usage error
[10] v3 new: TLS certs / download / duo_download / server log &amp; Range
download / duo_download (src/download.inc):
  download("http://127.0.0.1:8080/big.bin")              :@ saved as big.bin, returns byte count
  download("http://host/a.bin", "/tmp/save.bin")          :@ second arg is directly the save path
  download("http://host/a.bin", "out=/tmp/s.bin,timeout=8000")
  duo_download("http://host/big.bin", "out=/tmp/b.bin,threads=4")
class (Python-style, new T_CLASS token and V_INST value type):
class P:                          :@ form 1: colon + indented block
    def __init__(self, v) { self.n = v }
    def inc(self) { self.n = self.n + 1; return self.n }
    def add(self, x) { return self.n + x }
let p = P(10)
print(p.n, p.inc(), p.add(5))     :@ 10 11 16
print(p)                          :@ &lt;P object>
class Q { def __init__(self) { self.n = 0 } }   :@ form 2: brace block
let m = __import__("base64"); print(m.encode("hi"))   :@ aGk=
standard input as script (filename -):
dgh - &lt;&lt;'EOF'
def f(x){ return x*3 }
print(f(4))                      :@ 12
EOF
image preview img_preview(path[, mode[, width, height]]):
img_preview("a.png")                       :@ default text, ASCII grayscale thumbnail
img_preview("a.png", "ansi", 64, 24)       :@ no graphics but true-color ANSI half blocks
img_preview("a.png", "text", "size=2x2")   :@ size=widthxheightimg_preview("a.png", "gui")                :@ generates a.png.preview.html and returns its path
grep("^a", "abc\ndef\naaa")                    :@ [abc, aaa]
grep("^a", "abc\ndef", "-n", "-v")             :@ [2:def]
grep("^foo", "/tmp/log.txt", "-c")             :@ count only
grep("^b", json_parse('["aa","bb","bc"]'))     :@ line list as source
run_command("echo /tmp/*.txt")                :@ expanded into multiple argv entries
run_command("echo /tmp/**/*.txt")             :@ ** recursion (may match 0 levels)
run_command("echo one &amp;&amp; echo two")           :@ next segment only if rc=0, outputs merged
run_command("echo bg > /tmp/bg.out &amp;")        :@ trailing &amp; is background, non-blocking, stdout to /dev/null
  interface: tls12_client_start tls12_server_accept tls12_app_send tls12_app_recv tls12_close
http_server https mode (serve gained o1/o2/o3 parsing --https and --ssl=):
full http_server
http_server.serve(8443, "./", 10000, '--https', '--ssl=cert-and-key.pem')
  hs_set_log_file("access.log") / hs_log_text() / hs_log_count() / DGH_HTTP_ACCESS_LOG  :@ access log
[12] v5 fix: peek and non-blocking handshake
let f = open("/tmp/x.txt", "r")
print(peek(f, 3), f.read())              :@ ABC  ABCDEFG (file offset untouched)
let c = net_accept(l)
print(peek(c, 8, 3000))                  :@ GET /x H, buffer untouched
print(net_recv(c, 16384))                :@ still the full request
print(peek(tls_conn, 16))                :@ decrypted TLS plaintext prefix, consumption pointer unmoved
  from the decrypted cache without consuming it
timeout/peek group (spec section 11): tls12_timeout_ms tls12_now_ms tls12_wait tls12_rec_peek tls12_read_exact(fd,...,timeout) tls12_app_fill tls12_app_peek bif_net_peek
  DGH_TLS_TIMEOUT_MS defaults to 10000
[13] v6 new: official 7-Zip SDK / UnRAR source / setuid / url_decode / stb_image
7zfile(action, archive, ...) uses the official 7-Zip C SDK (bundled src/7z/, bridge src/sevenzip_sdk.c):
7zfile("c", "a.7z", "src.dat")          :@ standard 7z, system 7z can verify
7zfile("x", "a.7z", "outdir")           :@ extract to dir, byte-identical
7zfile("t", "a.7z")                     :@ list entry names
  object list, bridge src/rar_sdk.cpp):
rarfile("x", "tests/data/rar5-solid.rar", "/tmp/dgh_rarx_solid")   :@ real RAR5 solid archive
rarfile("t", "tests/data/rar3-solid.rar")                           :@ list real RAR entries
setuid(uid [, gid]) calls setgid(2) then setuid(2):
setuid(0, 0)            :@ non-root -> EPERM runtime error (code 1), message mentions CAP_SETUID
setuid("root")          :@ accepts integer or "root"; setuid() with no args -> usage error 2
unshare -Ur ./dgh -e 'setuid(0,0); print(geteuid())'   :@ real syscall in user namespace returns 0
url_decode(s) percent-decoding (%XX -> byte, + is NOT a space, URL path semantics):
print(url_decode("%E5%85%A8%E9%98%B2v20.0.zip"))    :@ UTF-8 Chinese filename restored
download("http://127.0.0.1:8080/%E5%85%A8%E9%98%B2v20.0.zip?q-sig=abc%3Bdef")
duo_download("http://127.0.0.1:8080/%E5%85%A8%E9%98%B2v20.0.zip", "out=...,threads=2")
download log dg_log: defaults to stderr; DGH_DOWNLOAD_LOG=path appends (O_APPEND single write);
  byte counts and the duo_download completion summary
img_preview upgraded to stb_image full-format decoding (src/stb_image.h + src/stb_impl.c, separate unit):
  stbi_load_from_memory -> unified RGB24: JPEG / PNG / GIF / BMP / TGA / PSD / HDR / PIC / PNM and
  first frame of animations; own PNG/PPM/BMP decoder as fallback
  gui mime table adds .jpe .svgz .avif .ico .tif .tiff .tga .psd .hdr .ppm .pgm .pnm .apng .heic .jxl
print(1e3 + 1) -> 1001                  :@ scientific notation unaffected by identifier merging
Makefile and build (pure C99 core, C++ compiler links only):
  SDKOBJ := src/sevenzip_sdk.o src/stb_impl.o src/rar_sdk.o + UnRAR official OBJECTS/LIB_OBJ list (45 .cpp)
  make CC=aarch64-linux-musl-gcc  :@ musl cross, true static ELF; Makefile SDKOBJ list
  make CPPFLAGS="-DDGH_MODULE_ROOT_DEFAULT=\"$HERE/modules\""
zstfile now uses the zstd section of the 7-Zip source (src/7z/zstd/, zstd 1.6.0 lib, bridge src/zstd_sdk.c):
zstfile("c", "a.zst", "in.dat")     :@ real FSE/Huffman frame, system zstd -t / -dc can read
zstfile("x", "a.zst", "out.dat")    :@ streaming decompress, unknown content size / multi-frame / dict frames
zstfile("t", "a.zst")               :@ list
  via ZSTD_decompressStream + a sink callback into codec.inc's CBuf
  23 .c files plus xxhash.o, built with -DZSTD_DISABLE_ASM
mke2fs(type, device/image) pure C ext4 formatter (src/mke2fs.inc):
mke2fs("ext4", "/tmp/img")          :@ writes superblock, group descriptors, bitmaps, inode table,
mke2fs()                            :@ no args -> usage error 2; mke2fs("xfs","/tmp/x") -> usage error 2
  never fork/execve/popen, never calls system mke2fs / mkfs.ext4
download / duo_download --sha=hex post-download verification (dg_verify_sha in src/download.inc):download("http://host/f.bin", "--sha=64-hex")                        :@ logs a verification-passed entry on success
download("http://host/f.bin", "out=bad.bin,--sha=0000...")           :@ mismatch -> runtime error 1
duo_download("http://host/f.bin", "out=duo.bin,threads=4,--sha=sha256:64-hex")
  prefixes; --sha1=/--sha256=/--sha512= also accepted
  bad length (e.g. --sha=deadbeef) -> usage error 2; reuses the pure C dg_digest from features.inc;
new builtins live in src/extras2.inc (single #include by features.inc, after extras.inc, reusing img_text /
  img_load; pure libc, 0 external commands, 0 third-party libs)
mke2fs supports ext4 / ext3 / ext2 (src/mke2fs.inc):
mke2fs("ext4", "/tmp/a.img")        :@ ext4 with extents
mke2fs("ext3", "/tmp/b.img")        :@ real JBD2 journal: inode 8, 1024 blocks, full indirect mapping
mke2fs("ext2", "/tmp/c.img")        :@ clean feature set, no has_journal / extent
diff(fileA, fileB [, "-q"][, "-i"]) unified line diff (LCS, pure C):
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
semantic change: $() is back to shell semantics, command stdout inserted as plain text, no longer executed
  as dgh source
print("$(echo 40+2)")        :@ 40+2
print("user=$(echo box)")    :@ user=box
pipe/chaining notes: open(a).read() | open(b).write() passes the left-side text to write;
[16] v9 new: speech synthesis / offline resize / -b bytecode / .dghh / Windows build / semantics
say(text) synthesizes speech dynamically per UTF-8 code point (src/audio.inc, no table/recordings/pinyin):
say("CJK text") [DGH_SAY_OUT=a.wav]        :@ each code point -> f0 115~302 Hz + formants, additive synthesis into S16_LE 16kHz mono PCM, one syllable per char
setyin("100%") sets playback volume by percent (0%~100% and +10%/-10% relative):
setyin("50%"); setyin("+10%"); setyin("-10%")  [DGH_YIN_OUT / SOUND_MIXER_WRITE_PCM]
  OSS /dev/mixer SOUND_MIXER_WRITE_PCM or ALSA controlC0 Master Playback Volume; DGH_YIN_OUT records it;
  setyin("abc") / setyin("200%") invalid values error
resize2fs(device/image [, "check"]) pure C offline grow (src/resize2fs.inc, reuses me16/me32/me_write):
mke2fs("ext3", "img"); truncate -s 16M img
resize2fs("img", "check")          :@ check only, no change
resize2fs("img")                   :@ grow to the target's current size, returns new block count
dgh -b compiles .dgh -> .dghc (src/bc.inc, AST preorder binary encoding):
dgh -b main.dgh                   :@ -> main.dghc
dgh -b main.dgh out.bin          :@ custom name still detected by magic
dgh main.dghc                    :@ executes by magic, semantics identical to running .dgh, getin() args work
dgh --n main.dghc                :@ "dghc bytecode check OK" (fnv1a checksum)
  .dghh headers: same-dir *.dghh auto-concat in name order;
  #dghh "extra.dghh" in source includes explicitly; dgh -b common.dghh alone -> usage error 2, no output
dgh_win/ Windows build (native slim implementation, bundled prebuilt dgh.exe):
  [PE32+] dgh.exe --version / -b script.dgh / script.dghc / getin
  - stdin / rebuild: make CC=x86_64-w64-mingw32-gcc
semantics changes: undefined variable «HI» -> usage error 2; print(HI) no longer falls back to lowercase
  || / &amp;&amp; are now shell-style short-circuit: command-style left side uses last_status==0 (only on failure the
  continues to the right; print(0 || 9, 1 &amp;&amp; 2) -> 1 1
  bare/standalone NULL -> one \0; print(NULL) -> 000a, len(NULL)=1;
  NULLIFY unaffected; top-level bare NULL echoes a NUL
  \0\0 -> two NUL bytes through v_cstr / concat / echo; print("A\0\0B") -> 410000420a\\n expands to backslash + newline, two bytes (the \ does not consume the next char's escape eligibility):
  print("\\n") -> 5c0a0a; \\x41 -> \ + A; \n / \x41 / \101 unchanged
regression: make check 1128, 0 warnings, static, 0 NEEDED/INTERP; fsck.ext4 -fn; tls_cert_parse
extra check: all three pass fsck.ext3 -fn; RAR1.5/2/3/5 solid archives extract
[17] v10 new: version v20.0 / getcwd-setcwd / full-source Windows port
version bumped to dgh-GNU v20.0 (DGH_VERSION in src/dgh.c):
./dgh --version                      :@ dgh-GNU v20.0
./dgh -v                            :@ same
./dgh                               :@ bare REPL prints the version banner first
./dgh --login                       :@ login banner also v20.0
  full os; print(os.OS_NAME, os.OS_VERSION) -> dgh dgh-GNU v20.0; Server: dgh-http/1.1-tls (dgh-GNU v20.0)
getcwd() / setcwd(path) explicit-name builtins (synonyms of cwd() / cd()):
print(getcwd())                     :@ absolute path of current dir
let a=getcwd(); let b=cwd(); print($a == $b)   :@ 1
setcwd("/tmp"); print(getcwd())     :@ /tmp
cd("/tmp"); print(getcwd())         :@ /tmp
setcwd("/no/such/dgh-cwd-dir")     :@ missing dir -> runtime error 1, diagnostic states the reason
Windows build dgh_win/ changed from a slim rewrite to a full source copy adapted per platform:
make -f Makefile.win                :@ -> dgh.exe (PE32+ x86-64)
make -f Makefile.win ARCH=32        :@ -> dgh32.exe (PE32 i686)
install.bat                         :@ installs to %WINDIR%\System32\dgh.exe by default, dgh usable from any dir
  32-bit build into SysWOW64
  compat/ thin shim: no syscall -> ENOSYS
  PowrProf.h etc are header-name case bridges; Makefile.win header
  "unsupported on this platform")
wine 6.0.3 real-run of the 64-bit exe in the Linux sandbox:
  --version -> v20.0; -e 'let x=1+2; print($x)' -> 3; getcwd(); "A NULL B" NUL;
  exit(127) really exits 127
  -b -> .dghc (dghc magic) runs directly; UTF-8 script reads back and
  writes all six bytes intact
  wine limit: -e UTF-8 argv -> MSVCRT ANSI drops chars;
  to MSVCRT ANSI argv; writing a .dgh script file instead works
regression: make check 1128 assertions, 0 compile warnings, still statically linked with 0 NEEDED/INTERP
interface notes: net_listen status() examples/hello.dgh; mkdir mkfile remove listdir
env notes: DGH_PATH DGH_MODULE_ROOT DGH_USB_ROOT DGH_NO_BANNER DGH_NO_ECHO DGH_NO_COLOR DGH_NO_INIT
startup: make | ./dgh (REPL) | -e 'print(1)' | ./dgh examples/hello.dgh | script.dgh --trust --name=alice 7
[18] v11 new: Windows build fastboot()/mtk() is now a real WinUSB implementation
old dgh_win/src/usb_flash.inc excluded by #ifdef __linux__; #else stub "Linux (usbfs) only"
rebuilt: protocol layer same code as Linux; fastboot download: / OKAY FAIL DATA INFO / MTK BROM
  16-byte BE frame + DA upload; fb_cmd / mtk_frame; platform diff: 4 primitives
Windows primitives use the system WinUSB (0 third-party libs linked):
  SetupDiGetClassDevsA / SetupDiEnumDeviceInterfaces / SetupDiGetDeviceInterfaceDetailA enumerate device interfaces
  WinUsb_GetDescriptor -> usbfs-shaped descriptor for usb_parse
  WinUsb_Initialize / WinUsb_ControlTransfer / WinUsb_ReadPipe / WinUsb_WritePipe do real transfers
  setupapi.dll / winusb.dll via LoadLibraryA; missing driver does not stop other features
never pretend success:
  DGH_USB_ROOT offline descriptors: enumeration/protocol self-check only;
  "this is not a WinUSB device interface" explicitly
bundled sh tests/wine_usb.sh [wine64 path] [exe path] is the wine re-check script (14 assertions, 0 failures locally):
print("usb:", usb_devices())                 :@ usb: []
print("fb:", fastboot("devices"))            :@ fb: []
print("mtk:", mtk("devices"))                :@ mtk: []
print(fastboot("encode","getvar:version"))  :@ encode: 6765747661723A76657273696F6E
print(mtk("frame",216,0,"AB"))              :@ frame: 4D544B44000000D800000000000000024142
print(mtk("set-handshake","a0","5f"))       :@ handshake: 0
DGH_USB_ROOT=Z:/usbdev offline enumerate: n: 2 / fb: fastboot 6353 0 129 1 /
  mtk: mtk 3725 0 (same as Linux)
fastboot("flash","boot",...) no device: "fastboot USB device not found" + WinUSB hint;
fastboot("getvar","version") offline -> "this is not a WinUSB device interface"
tests/run.sh static: no stub / WinUSB control+bulk / SetupAPI /
  mtk("download-flash",...) reports "MediaTek USB device not found"
  fb_cmd/mtk_frame shared / 0 external commands / wine_usb.sh bundled
honest limit: no real USB in wine; control/bulk round-trips and real flashing unverified
[19] v12 new: pkill() / irm() upload / Windows process + console / wine full-syntax re-check
pkill(substring, signal [, "-f"/"--force"]) (src/pkill.inc, single #include by features.inc):
pkill("dgh_zzz_no_such_proc", "SIGKILL")  :@ 0 matches -> 0
pkill("x", 9) / pkill("x", "SIGKILL") / pkill("x", "KILL") / pkill("x", "9")  :@ signal shares sig_by_name with kill()
pkill("marker", 0, "-f")                  :@ sig=0 probes only, target stays alive
pkill("pk_target.dgh", 9, "--force")      :@ -f / --force switches to full-command-line match and really ends the process
  name match: Linux /proc/<pid>/comm, Windows exe name; -f joins cmdline (Linux) or reads PEB (Windows)
  interpreter's own pid always excluded (so pkill("dgh") cannot kill itself); 0 external commands (no system pkill / taskkill)
  pkill() with no args / non-int non-signal-name / unknown option -z / unknown signal NOSUCHSIG -> usage error 2
irm(url, file path [, option string]) (src/download.inc, POSTs a local file, returns bytes sent):
irm("https://example.com/upload", "/path/f.zip")               :@ positional args
irm("url=https://example.com/upload", "file=/path/f.zip")     :@ Python-style keyword args
irm("https://example.com/upload", "/path/f.zip", "raw=1")     :@ raw bytes + X-Filename header
irm("https://example.com/upload", "/path/f.zip", "--sha=64-hex")  :@ verify the local file BEFORE upload
irm("url=.../upload", "file=..."); print("done")               :@ ; multiple statements on one line
  default multipart/form-data (field name file, filename = basename; quotes/newlines in filename replaced);
  field=payload changes the field name
  http:// plaintext, https:// full TLS 1.2; options timeout= / redirects= / field= / --sha=
  symmetric with download: shared connection layer, TLS record layer, status check, 302 redirect parsing, DGH_DOWNLOAD_LOG
  non-2xx -> runtime error plus log (with response body); redirects exhausted -> refuses to treat the hop page as success
  local fixture: multipart and raw=1 both return 4096 with byte-identical server side, filename dgh_irm_src.bin;
  302 follow, 500 reject, --sha correct rc=0 / mismatch error, field=payload, https real TLS 1.2 all pass
Windows build process/console really implemented (same builtin sources as Linux):
  kill() / SIGKILL(pid) / pkill(): OpenProcess + TerminateProcess really ends the process, non-zero signals all
  force-terminate (exit code keeps the signal number), sig=0 probes existence only
  pkill enumerates with CreateToolhelp32Snapshot, -f/--force reads the PEB full command line via
  NtQueryInformationProcess; system DLLs only, never taskkill.exe
  win_console.c: SetConsoleOutputCP(CP_UTF8) / ENABLE_VIRTUAL_TERMINAL_PROCESSING / atexit restore;
  dgh_win/src/dgh.c wires dgh_win_console_init and g_ansi_ok; Makefile.win compiles win_console.o
  win_power.c / win_proc.c compiled in too; irm() on Windows is the same src/download.inc
wine_syntax.sh + wine_cases/ 10 groups of full-syntax cases, byte-compared against expected output:
  g1_syntax (arith/fn/def/class/eval/triple quotes/escapes/color/pipe) g2_file (findall/splice/diff-len/url_decode/grep/peek)
  g3_archive (zip/7z/zst/gz/bz2/xz/z/rar/tar/tgz) g4_hash (sha/hmac/pbkdf2/b64/b32/hex/json)
  g5_media (jpeg/img_preview/video_preview/window) g6_net (tls self-test 69c4e0d8...) g7_platform (setuid)
  g8_misc (module/import/json/setcwd) g9_cmd (subst/pipe/redirect) g10_more (os/patch/dnsdgh/http_server/json/diff)
  same script also checks download/duo_download 302 + 500, kill/pkill probe and -f real termination, the full irm fixture
  @W@ replaced by a Z: temp dir, fixed dir length avoids diff-len byte drift; wine warm-up before assertions
Makefile build speedup: generate src/unrar/rar.hpp.gch (GCC auto-adopts in the same dir); the 48 C++ units drop
  from nearly 100 s each to about 1.5 s; order-only dependency avoids PCH updates triggering a full rebuild;
  the official unit list is untouched and Makefile.win uses the same trick
regression: make check 1128 assertions (README unchanged), 0 compile warnings; version still dgh-GNU v20.0
[19] v12 new: pkill() / irm() upload / Windows process + console / wine full-syntax re-check
pkill(substring, signal [, "-f"/"--force"]) (src/pkill.inc, single #include by features.inc):
pkill("dgh_zzz_no_such_proc", "SIGKILL")  :@ 0 matches -> 0
pkill("x", 9) / pkill("x", "SIGKILL") / pkill("x", "KILL") / pkill("x", "9")  :@ signal shares sig_by_name with kill()
pkill("marker", 0, "-f")                  :@ sig=0 probes only, target stays alive
pkill("pk_target.dgh", 9, "--force")      :@ -f / --force switches to full-command-line match and really ends the process
  name match: Linux /proc/<pid>/comm, Windows exe name; -f joins cmdline (Linux) or reads PEB (Windows)
  interpreter's own pid always excluded (so pkill("dgh") cannot kill itself); 0 external commands (no system pkill / taskkill)
  pkill() with no args / non-int non-signal-name / unknown option -z / unknown signal NOSUCHSIG -> usage error 2
irm(url, file path [, option string]) (src/download.inc, POSTs a local file, returns bytes sent):
irm("https://example.com/upload", "/path/f.zip")               :@ positional args
irm("url=https://example.com/upload", "file=/path/f.zip")     :@ Python-style keyword args
irm("https://example.com/upload", "/path/f.zip", "raw=1")     :@ raw bytes + X-Filename header
irm("https://example.com/upload", "/path/f.zip", "--sha=64-hex")  :@ verify the local file BEFORE upload
irm("url=.../upload", "file=..."); print("done")               :@ ; multiple statements on one line
  default multipart/form-data (field name file, filename = basename; quotes/newlines in filename replaced);
  field=payload changes the field name
  http:// plaintext, https:// full TLS 1.2; options timeout= / redirects= / field= / --sha=
  symmetric with download: shared connection layer, TLS record layer, status check, 302 redirect parsing, DGH_DOWNLOAD_LOG
  non-2xx -> runtime error plus log (with response body); redirects exhausted -> refuses to treat the hop page as success
  local fixture: multipart and raw=1 both return 4096 with byte-identical server side, filename dgh_irm_src.bin;
  302 follow, 500 reject, --sha correct rc=0 / mismatch error, field=payload, https real TLS 1.2 all pass
Windows build process/console really implemented (same builtin sources as Linux):
  kill() / SIGKILL(pid) / pkill(): OpenProcess + TerminateProcess really ends the process, non-zero signals all
  force-terminate (exit code keeps the signal number), sig=0 probes existence only
  pkill enumerates with CreateToolhelp32Snapshot, -f/--force reads the PEB full command line via
  NtQueryInformationProcess; system DLLs only, never taskkill.exe
  win_console.c: SetConsoleOutputCP(CP_UTF8) / ENABLE_VIRTUAL_TERMINAL_PROCESSING / atexit restore;
  dgh_win/src/dgh.c wires dgh_win_console_init and g_ansi_ok; Makefile.win compiles win_console.o
  win_power.c / win_proc.c compiled in too; irm() on Windows is the same src/download.inc
wine_syntax.sh + wine_cases/ 10 groups of full-syntax cases, byte-compared against expected output:
  g1_syntax (arith/fn/def/class/eval/triple quotes/escapes/color/pipe) g2_file (findall/splice/diff-len/url_decode/grep/peek)
  g3_archive (zip/7z/zst/gz/bz2/xz/z/rar/tar/tgz) g4_hash (sha/hmac/pbkdf2/b64/b32/hex/json)
  g5_media (jpeg/img_preview/video_preview/window) g6_net (tls self-test 69c4e0d8...) g7_platform (setuid)
  g8_misc (module/import/json/setcwd) g9_cmd (subst/pipe/redirect) g10_more (os/patch/dnsdgh/http_server/json/diff)
  same script also checks download/duo_download 302 + 500, kill/pkill probe and -f real termination, the full irm fixture
  @W@ replaced by a Z: temp dir, fixed dir length avoids diff-len byte drift; wine warm-up before assertions
Makefile build speedup: generate src/unrar/rar.hpp.gch (GCC auto-adopts in the same dir); the 48 C++ units drop
  from nearly 100 s each to about 1.5 s; order-only dependency avoids PCH updates triggering a full rebuild;
  the official unit list is untouched and Makefile.win uses the same trick
regression: make check 1128 assertions (README unchanged), 0 compile warnings; version still dgh-GNU v20.0 </pre></div>
<footer class=t data-z="依据 spec.md / README.md · full http_server 的 serve() 真 TCP 实测 200 / 404 / 405" data-e="Based on spec.md / README.md · verified over real TCP by full http_server serve(): 200 / 404 / 405"></footer></main>
</body></html>
