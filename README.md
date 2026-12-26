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
<a class="btn t" id=dl href="https://hunyuan-prod-1258344703.cos.ap-guangzhou.myqcloud.com/artifacts/1080/ce302cdc57504462a8661aa1147b32a7/0RfHTAOHgrA/task-24130a9c9f761d5bc8bed766e3ab5d87/dgh-language.tar.xz?q-sign-algorithm=sha1&q-ak=AKIDwrkwugEXbQ0MTLxTwBCzYu1tYzDE2tWu&q-sign-time=1798282800%3B2662282800&q-key-time=1798282800%3B2662282800&q-header-list=host&q-url-param-list=&q-signature=f901c93601a8850b946eef2d7b716ac7a3bc7c5b" data-z="↓ 下载源码" data-e="↓ Download Source"></a>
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
expr_stmt := expr                               call_expr := postfixpostfix := primary { "." ident | "(" [ arglist ] ")" }     arglist := expr { "," expr }
primary := integer | num | self_pid | varref | string | "true" | "false" | ident | "(" expr ")" | "-" unary | "!" unary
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
for f in ls /etc; do print($f) done                    :@ 分号可省;stdout 按
fn add(a,b) { return a+b }        :@ 花括号块;fn
def f(a): return $a * 2            :@ 同一行单语句体;def 与
def add(a,b):                      :@ 冒号 + 缩进块
def g(x) { return $x + 1 }         :@ 老写法兼容;--n 与 rd
return          |  return 127      :@ 无值 / 顶层整数码=进程退出
【6】模块 / 包 / #icud / 命令 / 管道 变体
full os                       :@ 绑定命名空间 os;os
import http_server            :@ 第三种写法;http_serv
from os import system, get_env :@ 只摘符号进当前作用域
print("40+2") | eval(pipe)                     :@ 无参=左侧文本本身是命令串
【7】fastboot() / mtk()：真 USB 协议层（独立内建，不走命令回退）
  fastboot("devices")                          :@ usbfs 真枚举
  fastboot("encode", "getvar:version")         :@ 离线给出将发到 bulk
  fastboot("flash", "boot", "/tmp/boot.img")   :@ download: + 分块
  mtk("frame", 216, 0, "AB")                   :@ 16 字节大端 BROM
  mtk("set-da", "/path/to/DA.bin")             :@ 注入厂商 DA 后真上传
  mtk("brom")                                  :@ EP0 控制写握手 + 读
【9】其余内建 / 启动参数 / 环境 / 诊断
【10】v3 新特性：TLS 证书 / download / duo_download / 服务端日志与 Range
  download("http://127.0.0.1:8080/big.bin")              :@ 存成 big.bin
  download("http://host/a.bin", "/tmp/save.bin")          :@ 第二参数直接是保存路径
【11】v4 新语法演示与举例（完整 TLS 1.2 / class / 标准输入 / 图片预览 / grep / 命令扩展）
class P:                          :@ 写法一：冒号 + 缩进块
print(p.n, p.inc(), p.add(5))     :@ 10 11 16
print(p)                          :@ &lt;P object>
class Q { def __init__(self) { self.n = 0 } }   :@ 写法二：花括号块
let m = __import__("base64"); print(m.encode("hi"))   :@ aGk=
print(f(4))                      :@ 12
img_preview("a.png")                       :@ 默认 text,ASCII
img_preview("a.png", "ansi", 64, 24)       :@ 无图形但带真彩 ANSI
img_preview("a.png", "text", "size=2x2")   :@ size=宽x高 指定尺寸
img_preview("a.png", "gui")                :@ 生成 a.png
grep("^a", "abc\ndef\naaa")                    :@ [abc, aaa]
grep("^a", "abc\ndef", "-n", "-v")             :@ [2:def]
grep("^foo", "/tmp/log.txt", "-c")             :@ 只给计数
grep("^b", json_parse('["aa","bb","bc"]'))     :@ 行列表作源
run_command("echo /tmp/*.txt")                :@ argv 层展开成多个参数
run_command("echo /tmp/**/*.txt")             :@ ** 递归(可匹配 0 层)
run_command("echo one &amp;&amp; echo two")           :@ 前段 rc=0 才继续
run_command("echo bg > /tmp/bg.out &amp;")        :@ 末尾 &amp; 后台,不阻塞
【12】v5 修复：peek 与握手不卡死
print(peek(f, 3), f.read())              :@ ABC  ABCDEFG（不动
print(peek(c, 8, 3000))                  :@ GET /x H，缓冲不动
print(net_recv(c, 16384))                :@ 仍是完整请求
print(peek(tls_conn, 16))                :@ TLS 已解密明文前缀
【13】v6 新特性：官方 7-Zip SDK / UnRAR 公开源码 / setuid / url_decode / stb_image
7zfile("c", "a.7z", "src.dat")          :@ 生成标准 7z,系统 7z
7zfile("x", "a.7z", "outdir")           :@ 解到目录并逐字节还原
7zfile("t", "a.7z")                     :@ 列出条目名
rarfile("x", "tests/data/rar5-solid.rar", "/tmp/dgh_rarx_solid")   :@ 真 RAR5 固实归档
rarfile("t", "tests/data/rar3-solid.rar")                           :@ 列出真 RAR 条目
setuid(0, 0)            :@ 非 root 报 EPERM
setuid("root")          :@ 支持整数与 "root"
unshare -Ur ./dgh -e 'setuid(0,0); print(geteuid())'   :@ 用户命名空间内真调
print(url_decode("%E5%85%A8%E9%98%B2v20.0.zip"))    :@ 全防v20.0.zip
print(1e3 + 1) -> 1001                  :@ 科学计数不受标识符合成影响
  musl 交叉: make CC=aarch64-linux-musl-gcc  :@ 真静态 ELF
【14】v7 新特性：zstfile 接真 zstd / mke2fs 纯 C ext4 / download --sha 校验
zstfile("c", "a.zst", "in.dat")     :@ 真 FSE/Huffman
zstfile("x", "a.zst", "out.dat")    :@ 流式解压,兼容 Content
zstfile("t", "a.zst")               :@ 列表
mke2fs("ext4", "/tmp/img")          :@ 写超级块/块组描述符/位图
mke2fs()                            :@ 无参报用法错 2
download("http://host/f.bin", "--sha=64位hex")                        :@ 校验通过写「校验通过」日志download("http://host/f.bin", "out=bad.bin,--sha=0000...")           :@ 不符报「期望
mke2fs("ext4", "/tmp/a.img")        :@ ext4 带 extents
mke2fs("ext3", "/tmp/b.img")        :@ 真 JBD2 journal:
mke2fs("ext2", "/tmp/c.img")        :@ 干净特性集,不混入
print(diff("a.txt", "b.txt"))                    :@ --- a.txt
print(len(diff("a.txt", "a.txt")))               :@ 相同返回空串
print(diff("a.txt", "b.txt", "-q"))              :@ 只给「不同」
print(diff("a.bin", "b.bin", "-i"))              :@ 忽略大小写;支持含 NUL
diff("x")                                       :@ 少参数报用法错 2
video_preview("a.gif", "text")                   :@ ASCII 首帧 +
video_preview("a.gif", "ansi", 20, 8)            :@ 真彩 ANSI 半块 +
video_preview("a.gif", "gui")                    :@ 生成内嵌视频的 HTML 页
video_preview("a.avi", "text")                   :@ 「格式: AVI
video_preview("a.mp4", "text")                   :@ MP4/MOV/MKV
video_preview("/tmp/no_such_video", "gui")       :@ 不存在报运行时错 1
window("make", "开挂要坐牢", "blue"); window("add", "上一句是开挂要坐牢", "green")   :@ 电脑版
window("make", "media", "手机窗口", "blue")     :@ 手机版:同时生成 HTML
window("show")                                   :@ 重绘;window("html
print("$(echo 40+2)")        :@ 40+2
print("user=$(echo box)")    :@ user=box
【16】v9 新特性：语音合成 / 离线扩容 / -b 字节码 / .dghh / Windows 版 / 语义修订
say("开挂要坐牢") [DGH_SAY_OUT=a.wav 落 WAV]                  :@ 每码点算基频 115~302H
resize2fs("img", "check")          :@ 只检查不改
resize2fs("img")                   :@ 扩到目标当前大小,返回新块数
dgh -b main.dgh                   :@ → main.dghc
dgh -b main.dgh out.bin          :@ 自定义名也按魔数识别
dgh main.dghc                    :@ 按魔数直接执行,语义与直跑
dgh --n main.dghc                :@ 「dghc 字节码校验
【17】v10 新特性：版本号 v20.0 / getcwd-setcwd / Windows 版整套源码移植
./dgh --version                      :@ dgh-GNU v20.0
./dgh -v                            :@ 同上
./dgh                               :@ 直接运行 REPL
./dgh --login                       :@ 登录 banner 也是
print(getcwd())                     :@ 当前目录绝对路径
let a=getcwd(); let b=cwd(); print($a == $b)   :@ 1
setcwd("/tmp"); print(getcwd())     :@ /tmp
cd("/tmp"); print(getcwd())         :@ /tmp
setcwd("/no/such/dgh-cwd-dir")     :@ 不存在的目录报运行时错 1
make -f Makefile.win                :@ → dgh.exe
make -f Makefile.win ARCH=32        :@ → dgh32.exe
install.bat                         :@ 默认装到 %WINDIR%\S
【18】v11 新特性：Windows 版 fastboot()/mtk() 改成真 WinUSB 实现
print("usb:", usb_devices())                 :@ usb: []
print("fb:", fastboot("devices"))            :@ fb: []
print("mtk:", mtk("devices"))                :@ mtk: []
print(fastboot("encode","getvar:version"))  :@ encode:
print(mtk("frame",216,0,"AB"))              :@ frame: 4D544B44
print(mtk("set-handshake","a0","5f"))       :@ handshake: 0
【19】v12 新特性：pkill() / irm() 上传 / Windows 进程与控制台 / wine 全语法复验
pkill("dgh_zzz_no_such_proc", "SIGKILL")  :@ 0 命中返回 0
pkill("x", 9) / pkill("x", "SIGKILL") / pkill("x", "KILL") / pkill("x", "9")  :@ 信号与 kill() 共用
pkill("marker", 0, "-f")                  :@ sig=0 只探测不发送
pkill("pk_target.dgh", 9, "--force")      :@ -f / --force
irm("https://example.com/upload", "/path/f.zip")               :@ 位置参数
irm("url=https://example.com/upload", "file=/path/f.zip")     :@ Python 风格关键字
irm("https://example.com/upload", "/path/f.zip", "raw=1")     :@ 裸字节 + X-Filenam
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
run_command("true") &amp;&amp; print("B")               :@ B
echo A &amp;&amp; print("B")                           :@ A B（右侧内建不再进外部
echo A &amp;&amp; print("B") || print("C")              :@ A B（&amp;&amp; 紧于
echo A &amp;&amp; print(len(split("a,b", ",")))         :@ A 2（右侧内建可带参数与嵌套
run_command("echo \"a&amp;&amp;b\"") ; print("done")     :@ a&amp;&amp;b done（引号内
echo bg &amp;                                      :@ 单个后台符不被误判成 &amp;&amp;
open($%,"r").read()         :@ v18 起 $%
  ./dgh -e 'print(len("$%"), " [", "$%", "] ", len($%))'   :@ 2  [ $% ]  2
print(js_run("1+2*3"))                                   :@ 7
print(js_run("({a:1,b:[2,3]})", "--json"))                :@ {"a":1,"b":[2
print(js_run("await Promise.resolve(42)"))                :@ 42
print(js_run("const f=async()=>await Promise.resolve(42); await f()"))  :@ 42
print(js_run("class P{#n=7; get v(){return this.#n*2}} new P().v"))  :@ 14hosts_get()                              :@ 返回 /etc/hosts
hosts_set("10.0.0.1 a.test\n")            :@ 17（原子写回,返回字节数）
hosts_set("9.9.9.9 z.test\n", "--dry")    :@ 17（只校验权限与内容
  print(http_server.hs_status_text(999), "|", http_server.hs_status_known(999), "|", http_server.hs_status_class(999))  :@ Unknown Status
from up_srv import serve, handle, cli, safe_name, UP_SRV_VERSION; print(UP_SRV_VERSION, safe_name("../a/b.txt"))  :@ 2.0 b.txt
补录: mtk_frame / fastboot 6353 / mtk 3725 / irm_srv / wine_cases / g1_syntax / g10_more / multipart
补录: CreateToolhelp32Snapshot / OpenProcess / TerminateProcess / SetConsoleOutputCP / CP_UTF8
补录: AdjustTokenPrivileges / SetVolumeMountPointA / CreateSymbolicLinkA / FSCTL_GET_REPARSE_POINT
补录: NtQueryInformationProcess / taskkill.exe / field=payload / tls_version / win_cred.c / dg_tls_*
补录: Xutf8DrawString / WindowManager.addView / TYPE_APPLICATION_OVERLAY / CreateWindowEx / WM_PAINT
补录: SYSTEM_ALERT_WINDOW / wine_syntax / setyin("100%") / unpack.o 依赖 unpack*.cpp 片段 / .bat .cmd → cmd.exe
补录: .msi → msiexec.exe / SearchPathA / WOW64 / \\n -> 5c0a0a / pthread_cancel / XCloseDisplay / 仅在 Linux（usbfs）上可用
补录: DGH_USB_ROOT / mke2fs.inc / DGH_WEATHER_ / wipe.inc / findall / 3rd / ptitSeb / partitions / PhysicalDriveN
补录: boxes_gen.c 宿主工具 HOSTCC 编,主 Makefile 阶段固化源码清单+flags+头文件路径+可选执行器字节成 src / boxes_embed_data.c
补录: $(BOXES_DATA) 规则 . / boxes_gen 3rd src / boxes_embed_data.c;boxes_embed.c 用 #include "boxes_embed_data.c" 同生共死
补录: dg_boxes_embed_get / embed_blob / embed_unpack / embed_build;boxes_embed.o 链进 dgh;运行期五级找执行器
补录: 第 3 级二进制内嵌执行器 blob 解包即用（连 C 编译器都不需要）,第 5 级内嵌配方由 boxes_embed.o 用本机 cc 逐条编译
补录: DGH_BOXES_CC 指定编译器;DGH_BOXES_EMBED_BOX64 / DGH_BOXES_EMBED_BOX86 构建期内嵌已编译执行器字节 / 全程零 cmake、不联网、不假设装 box64
补录: box86;全没着落给明确诊断（源码位置 / 编译器 / DGH_BOXES_RUNNER）,绝不假装成功 / 内嵌配方只收可移植核心;dynarec
补录: &lt;arch> 由上游 CMake 按 host 架构择一编译,裸 cc 编不了,留给内嵌 blob / 系统执行器 / run.sh 核验 src / box64context.c
补录: dg_boxes_manifest_box86 / strings . / grep -qF '"cmake"' 必须失败 / 「全程不需要 cmake」
补录: $@ 与 $&lt; 自动变量;tab recipe;\ 续行;%.o: %.c 模式规则;order-only |;.PHONY;@ / - 前缀;依赖图递归 + mtime;clean 后能全量编出 dgh 自己
补录: MkVar / MkRule / mk_wmatch 纯字符串通配 * ? 静态版友好 / mk_wildcard / mk_stem / mk_patsubst / mk_build / DGH_WIPE_
补录: --sava= / qemu-user-static / Lzma2Enc.c / Lzma2Dec.c / dlmopen / XEvent / nw_utf8_ascii / rb20_encode
补录: --proxy= / WinUsb_Initialize / rar.hpp.gch / yes.y() / mbedTLS / 未定义的变量 / $(命令)→stdout 原样文本插入 / 这不是 WinUSB
补录: 14 项断言 / 默认禁用才安全 / $(wildcard / $(patsubst / $(filter-out / CLOCK_MONOTONIC / base64.dgh / base32.dgh
补录: pure_encode / pure_decode / b32_stream / b32_dec_stream / RFC 4648 / 160 / is_canonical / \1\2 / 双字节哨兵
补录: A_IMPORT / sys_fkill / sys_jsonparse / json.dgh / fn set(o, k, v) / json_deep / json_del / json_merge
补录: json_equal / json_paths / set_deep / os.copy / __dd_run / T_IF / dd_auto / cp.self_test() / dd.self_test()
补录: dgh-dd/1.0 / WMO / dgh_cmd_run / 1128 / 静态版实测仍 139
【21】v14 新特性：yes 模块 / 归档真压缩 / soda-hkp-thnn / --proxy / 真弹窗 / 安装器
print(confirm("覆盖?"))                       :@ 1
soda("T_cmd","true"); hkp("T_cmd"); print(thnn("T_cmd"))    :@ 0
soda("T_e",50); print(hkp("T_e") + thnn("T_e"))             :@ 51
hkp("nope")                                                  :@ 不存在任务运行时错 1
print(time("--ji=0:0:1"))                                     :@ 1
time("--ji=0:1:")                                             :@ 缺秒/格式错用法错 2
【22】v15 修复：X11 真窗口不再段错误 / clear 不再卡死
Xvfb :99 -screen 0 800x600x24 &amp; DISPLAY=:99 ./dgh -e 'window("make","真窗口中文","blue")'  :@ 真弹窗,不再 128+11
DISPLAY=:99 ./dgh -e 'window("add","一行文字"); window("clear")'  :@ add 重绘 / clear
env -u DISPLAY ./dgh -e 'window("make","t","blue")'  :@ 明确报错 1: 真窗口需要
DGH_WINDOW_TEXT=1 ./dgh -e 'window("make","t","blue")'  :@ 无头文本模式,供无头 CI
DGH_NW_FONTSET=1 DISPLAY=:99 ./dgh -e 'window("make","真窗口","blue")'  :@ 仅动态构建/locale
【23】v16 新特性：boxes / fkill / getcpu / weather / make / --yong / --sava / wipefs / .grep
boxes("rm","x")                      :@ 模拟器白名单外用法错 2
boxes("box64","./no_such_elf")       :@ 目标不存在明确报错 1
fkill("进程里含有的字符", 9, "-FF")   :@ -F 忽略进程组,-FF 强行
print(fkill())                        :@ 无参只打印用法（含 -FF）
fkill("x",9,"-Z")                     :@ 未知选项用法错 2
getcpu()                              :@ 打印 CPU 实时温度与占用率
weather()                             :@ IP 定位 → 地理编码 →
make() / make("clean")                :@ 读当前目录 Makefile
print(time("--yong"))                 :@ 0 秒起表（CLOCK_MON
time("--yong-shop")                   :@ 未起表报错 1
wipefs("/dev/vdc")                    :@ 擦除该目标上全部已知签名
wipefs("ext4")                        :@ 探究所有块设备,只擦这一类签名
wipefs("/dev/vdc", "--no-act")        :@ 只报告命中、不写盘
wipeallfs()                           :@ 只提示,不动任何设备
wipeallfs("--no-preserve-wipefs")     :@ 探究所有块设备并擦除全部签名
open("t.txt",'rw').write("Hello") &amp;&amp; open("t.txt",'r').grep("H")   :@ [Hello]print(open("t.txt",'r').grep("e","-n"))                            :@ [1:Hello]
print(open("t.txt",'r').grep("H","-c"))                             :@ 1
print(open("t.txt",'r').grep("ZZZ"))                                 :@ []
open("t.txt",'r').grep()                                             :@ 缺模式参数用法错 2
【24】v17 新特性：boxes 构建期内嵌（零 cmake）/ make() 升级 mini-make
  Windows 同款: dgh_win/Makefile.win 加 .DEFAULT_GOAL := all、HOSTCC、BOXES_DATA 规则（../tools/boxes_gen.c、PATH=/usr/bin:/bin 临时切回宿主工具链避免 32 位交叉 ld 抢驱动）;两平台 boxes_embed.c 与 newapi.inc 逐字一致
print(make())                         :@ 读当前目录 Makefile
print(make("clean"))                  :@ 执行 clean 标识
  变量: NAME = v / NAME := v / NAME ?= v;$(NAME) 递归展开
【25】v18 新特性：base64/base32 完整模块 / 多模块导入 / json 模块 / $% 改语义 / copy-cp-dd
full base64; print(base64.self_test())          :@ 1;print(base64
full base32; print(base32.encode("hi"))         :@ NBUQ====
print(len("\x01")); print(byte("\x01",0))       :@ 1|1|;print("a\$
full base64,os; print(base64.encode("hi")); print(os.path_join("a","b"))       :@ aGk=|a/b|
import base64,os; print(base64.decode("aGk=")); print(os.pid() > 0)            :@ hi|1|
full base64; print(base64.encode("hi"))         :@ aGk=;from
full os; print(os.base64_enc("hi"))             :@ aGk=;os
full os; print(os.hex("dd"))                   :@ 6464;os
full os; print(json_get(os.json("{\"k\":1}"), "k"))   :@ 1;os.json 模式
full os; os.fkill()                            :@ 无参仍打印 C
full os; print(os.os_self_test_newapi())       :@ 1
full json; print(json.set('{"a": 1}', "a", 9))            :@ {"a": 9}
full json; print(json.set('{"a": {"b": 1}}', "a.b", 7))  :@ {"a": {"b": 7}}
full json; print(json.get("{\"a\":{\"b\":1}}","a.b"))     :@ 1;json.make("na
full json; print(json.self_test())                        :@ 1;keys/type
$%                                            :@ 展开成当前主脚本文件自身的绝对
print("BARE=", $%, " STR=", "$%", " LIT=", '$%')  :@ 脚本文件里三者都是同一绝对路径
open($%, "r").read()                          :@ 想拿脚本内容用这个
./dgh -e 'print(len("$%"), " [", "$%", "] ", len($%))'  :@ 2  [ $% ]  2（-e
copy("/tmp/test.txt", '/tmp/test-2.txt')       :@ 真字节复制,返回写出字节数
cp.copy("/tmp/test.txt", "/tmp/test-2.txt")    :@ cp 模块入口同一后端;os
dd.if("/dev/zero").of("/tmp/zero.txt").count(1).bs(2).written()   :@ 2;文件 2 字节
补录: 3rd/ / /dev/block/ / /proc/partitions</pre></div>
<div class="code en" style="background:#20162f;color:#f4edfb;white-space:pre-wrap"><pre class=en>[1] Lexis / Comments / Tokens / Glob
:@ colon comment (to EOL)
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
if (1 == 1); then print("yes") else print("no") fi   :@ full formif $x > 0; then print("positive") fi                  :@ parens+semicolon+then
if $x then print("truthy") fi                        :@ parens/semicolon/then
if (a >= b); then print("a") else print("b")          :@ fi optional
if getin("--trust,note"); then print("TRUST") fi       :@ call directly in
for dd in dd if=/dev/zero bs=1 count=3; do print(dd) done   :@ = / kept verbatim, not
for f in ls /etc; do print($f) done                    :@ semicolon optional
fn add(a,b) { return a+b }        :@ brace block; fn greet(n)
def f(a): return $a * 2            :@ one-line body; def and
def add(a,b):                      :@ colon + indented block
def g(x) { return $x + 1 }         :@ legacy form kept; --n
return          |  return 127      :@ no value / top-level
[6] Modules / Packages / #icud / Commands / Pipes — variants
full os                       :@ binds namespace os; os
iull http_server              :@ exact synonym of full
import http_server            :@ third form; http_server
from os import system, get_env :@ picks symbols into
from pkgdemo import add       :@ directory packages too
word="interp-by-dgh"; run_command("echo $word")   :@ dgh interpolates then
echo $word | dd if=/dev/zero bs=1 count=3        :@ bare command
print("id") | run_command()                     :@ no arg = left text is
print("hello world") | run_command("wc -w")     :@ with arg = left text as
print("aa\nbb\ncc") | run_command("grep b") | run_command("wc -l")   :@ chainable, assignable
print("40+2") | eval(pipe)                     :@ any expr on right, left
  fastboot("devices")                          :@ real usbfs enumeration
  fastboot("encode", "getvar:version")         :@ offline hex of bytes to
  fastboot("flash", "boot", "/tmp/boot.img")   :@ download: + chunked bulk
  mtk("frame", 216, 0, "AB")                   :@ 16-byte big-endian BROM
  mtk("set-da", "/path/to/DA.bin")             :@ inject vendor DA then
  mtk("brom")                                  :@ EP0 control write
[9] Other builtins / CLI / Modes / Env / Diagnostics
[10] v3 new: TLS certs / download / duo_download / server log &amp; Range
  download("http://127.0.0.1:8080/big.bin")              :@ saved as big.bin
  download("http://host/a.bin", "/tmp/save.bin")          :@ second arg is directly
class P:                          :@ form 1: colon +
print(p.n, p.inc(), p.add(5))     :@ 10 11 16
print(p)                          :@ &lt;P object>
class Q { def __init__(self) { self.n = 0 } }   :@ form 2: brace block
let m = __import__("base64"); print(m.encode("hi"))   :@ aGk=
print(f(4))                      :@ 12
img_preview("a.png")                       :@ default text, ASCII
img_preview("a.png", "ansi", 64, 24)       :@ no graphics but
img_preview("a.png", "text", "size=2x2")   :@ size=widthxheight
img_preview("a.png", "gui")                :@ generates a.png.preview
grep("^a", "abc\ndef\naaa")                    :@ [abc, aaa]
grep("^a", "abc\ndef", "-n", "-v")             :@ [2:def]
grep("^foo", "/tmp/log.txt", "-c")             :@ count only
grep("^b", json_parse('["aa","bb","bc"]'))     :@ line list as source
run_command("echo /tmp/*.txt")                :@ expanded into multiple
run_command("echo /tmp/**/*.txt")             :@ ** recursion (may match
run_command("echo one &amp;&amp; echo two")           :@ next segment only if
run_command("echo bg > /tmp/bg.out &amp;")        :@ trailing &amp; is background
  hs_set_log_file("access.log") / hs_log_text() / hs_log_count() / DGH_HTTP_ACCESS_LOG  :@ access log
[12] v5 fix: peek and non-blocking handshake
print(peek(f, 3), f.read())              :@ ABC  ABCDEFG (file
print(peek(c, 8, 3000))                  :@ GET /x H, buffer
print(net_recv(c, 16384))                :@ still the full request
print(peek(tls_conn, 16))                :@ decrypted TLS plaintext
[13] v6 new: official 7-Zip SDK / UnRAR source / setuid / url_decode / stb_image
7zfile("c", "a.7z", "src.dat")          :@ standard 7z, system 7z
7zfile("x", "a.7z", "outdir")           :@ extract to dir
7zfile("t", "a.7z")                     :@ list entry names
rarfile("x", "tests/data/rar5-solid.rar", "/tmp/dgh_rarx_solid")   :@ real RAR5 solid archive
rarfile("t", "tests/data/rar3-solid.rar")                           :@ list real RAR entries
setuid(0, 0)            :@ non-root -> EPERM
setuid("root")          :@ accepts integer or
unshare -Ur ./dgh -e 'setuid(0,0); print(geteuid())'   :@ real syscall in user
print(url_decode("%E5%85%A8%E9%98%B2v20.0.zip"))    :@ UTF-8 Chinese filename
print(1e3 + 1) -> 1001                  :@ scientific notation
  SDKOBJ := src/sevenzip_sdk.o src/stb_impl.o src/rar_sdk.o + UnRAR official OBJECTS/LIB_OBJ list (45 .cpp)
  make CC=aarch64-linux-musl-gcc  :@ musl cross, true static
zstfile("c", "a.zst", "in.dat")     :@ real FSE/Huffman framezstfile("x", "a.zst", "out.dat")    :@ streaming decompress
zstfile("t", "a.zst")               :@ list
mke2fs("ext4", "/tmp/img")          :@ writes superblock, group
mke2fs()                            :@ no args -> usage error 2
download("http://host/f.bin", "--sha=64-hex")                        :@ logs a verification-pass
download("http://host/f.bin", "out=bad.bin,--sha=0000...")           :@ mismatch -> runtime
mke2fs("ext4", "/tmp/a.img")        :@ ext4 with extents
mke2fs("ext3", "/tmp/b.img")        :@ real JBD2 journal:
mke2fs("ext2", "/tmp/c.img")        :@ clean feature set, no
print(diff("a.txt", "b.txt"))                    :@ --- a.txt / +++ b.txt
print(len(diff("a.txt", "a.txt")))               :@ identical files -> empty
print(diff("a.txt", "b.txt", "-q"))              :@ brief: just "different"
print(diff("a.bin", "b.bin", "-i"))              :@ ignore case; handles
diff("x")                                       :@ too few args -> usage
video_preview("a.gif", "text")                   :@ ASCII first frame +
video_preview("a.gif", "ansi", 20, 8)            :@ true-color ANSI half
video_preview("a.gif", "gui")                    :@ generates an HTML page
video_preview("a.avi", "text")                   :@ "format: AVI (MJPG)" +
video_preview("a.mp4", "text")                   :@ MP4/MOV/MKV containers
video_preview("/tmp/no_such_video", "gui")       :@ missing file -> runtime
window("make", "title", "blue"); window("add", "a line", "green")   :@ desktop form
window("make", "media", "phone title", "blue")  :@ phone form: also
window("show")                                   :@ redraw; window("html")
print("$(echo 40+2)")        :@ 40+2
print("user=$(echo box)")    :@ user=box
[16] v9 new: speech synthesis / offline resize / -b bytecode / .dghh / Windows build / semantics
say("CJK text") [DGH_SAY_OUT=a.wav]        :@ each code point -> f0
resize2fs("img", "check")          :@ check only, no change
resize2fs("img")                   :@ grow to the target's
dgh -b main.dgh                   :@ -> main.dghc
dgh -b main.dgh out.bin          :@ custom name still
dgh main.dghc                    :@ executes by magic
dgh --n main.dghc                :@ "dghc bytecode check OK"
[17] v10 new: version v20.0 / getcwd-setcwd / full-source Windows port
./dgh --version                      :@ dgh-GNU v20.0
./dgh -v                            :@ same
./dgh                               :@ bare REPL prints the
./dgh --login                       :@ login banner also v20.0
print(getcwd())                     :@ absolute path of
let a=getcwd(); let b=cwd(); print($a == $b)   :@ 1
setcwd("/tmp"); print(getcwd())     :@ /tmp
cd("/tmp"); print(getcwd())         :@ /tmp
setcwd("/no/such/dgh-cwd-dir")     :@ missing dir -> runtime
make -f Makefile.win                :@ -> dgh.exe (PE32+
make -f Makefile.win ARCH=32        :@ -> dgh32.exe (PE32 i686)
install.bat                         :@ installs to %WINDIR%\Sys
[18] v11 new: Windows build fastboot()/mtk() is now a real WinUSB implementation
print("usb:", usb_devices())                 :@ usb: []
print("fb:", fastboot("devices"))            :@ fb: []
print("mtk:", mtk("devices"))                :@ mtk: []
print(fastboot("encode","getvar:version"))  :@ encode: 6765747661723A76
print(mtk("frame",216,0,"AB"))              :@ frame: 4D544B44000000D80
print(mtk("set-handshake","a0","5f"))       :@ handshake: 0
[19] v12 new: pkill() / irm() upload / Windows process + console / wine full-syntax re-check
pkill("dgh_zzz_no_such_proc", "SIGKILL")  :@ 0 matches -> 0
pkill("x", 9) / pkill("x", "SIGKILL") / pkill("x", "KILL") / pkill("x", "9")  :@ signal shares
pkill("marker", 0, "-f")                  :@ sig=0 probes only
pkill("pk_target.dgh", 9, "--force")      :@ -f / --force switches to
irm("https://example.com/upload", "/path/f.zip")               :@ positional args
irm("url=https://example.com/upload", "file=/path/f.zip")     :@ Python-style keyword
irm("https://example.com/upload", "/path/f.zip", "raw=1")     :@ raw bytes + X-Filename
irm("https://example.com/upload", "/path/f.zip", "--sha=64-hex")  :@ verify the local file
irm("url=.../upload", "file=..."); print("done")               :@ ; multiple statements
[20] v13 new: TLS 1.3 first / js_run / hosts / $% / killall / up_srv / 91 status codes
print(killall("dgh_zzz_no_such_proc_name", "SIGKILL"))   :@ 0
print(killall("dghka_target", 0))                        :@ 1 (real probe hit
killall("x") / killall("x", 9, "-f") / killall(1, 9) / killall("x", "NOSUCHSIG")  :@ usage error 2
print(enxxd("6464"))                  :@ dd
print(hex_encode(enxxd("410042ff")))  :@ 410042FF
enxxd("zz")                           :@ invalid hex -> usage
print("A") &amp;&amp; print("B")                       :@ A B (both segments run)
run_command("true") &amp;&amp; print("B")               :@ Becho A &amp;&amp; print("B")                           :@ A B (right builtin no
echo A &amp;&amp; print("B") || print("C")              :@ A B (&amp;&amp; tighter than
echo A &amp;&amp; print(len(split("a,b", ",")))         :@ A 2 (right builtin with
run_command("echo \"a&amp;&amp;b\"") ; print("done")     :@ a&amp;&amp;b done (&amp;&amp; inside
echo bg &amp;                                      :@ single background &amp; not
open($%,"r").read()         :@ since v18 $% is the main
  ./dgh -e 'print(len("$%"), " [", "$%", "] ", len($%))'   :@ 2  [ $% ]  2
print(js_run("1+2*3"))                                   :@ 7
print(js_run("({a:1,b:[2,3]})", "--json"))                :@ {"a":1,"b":[2,3]}
print(js_run("await Promise.resolve(42)"))                :@ 42
print(js_run("const f=async()=>await Promise.resolve(42); await f()"))  :@ 42
print(js_run("class P{#n=7; get v(){return this.#n*2}} new P().v"))  :@ 14
hosts_get()                              :@ full text of /etc/hosts
hosts_set("10.0.0.1 a.test\n")            :@ 17 (atomic write
hosts_set("9.9.9.9 z.test\n", "--dry")    :@ 17 (checks permission
  print(http_server.hs_status_text(999), "|", http_server.hs_status_known(999), "|", http_server.hs_status_class(999))  :@ Unknown Status | 0 |
from up_srv import serve, handle, cli, safe_name, UP_SRV_VERSION; print(UP_SRV_VERSION, safe_name("../a/b.txt"))  :@ 2.0 b.txt
notes: USBDEVFS_CONTROL / stbi_load_from_memory / .heic / rar_sdk.cpp / RAR1.5 / fsck.ext4 -fn / sevenzip_sdk.c
notes: zstd_sdk.c / dg_verify_sha / tls12_rec_peek / tls12_client_start / extras2.inc / last_status / \0\0
notes: print(HI) / 1128 / DGH_DOWNLOAD_LOG / q-sig=abc%3Bdef / DGH_TLS_TIMEOUT_MS / --https / setyin("100%")
notes: SysWOW64 / fsck.ext3 -fn / os.OS_VERSION / JS_EVAL_FLAG_ASYNC / DGH_HOSTS_PATH / mbedTLS / tls13.inc
notes: hs_set_detail_log / 14 assertions / 0 external commands / yes.y(n) / yes.n() / yes.confirm()
notes: dgh-install.exe / dgh-install_32.exe / RT_RCDATA / C:\Windows\System32 / CREATE_NEW_CONSOLE
notes: TYPE_APPLICATION_OVERLAY / CreateWindowEx / WM_PAINT / SYSTEM_ALERT_WINDOW / NtQueryInformationProcess
notes: .bat .cmd -> cmd.exe / .msi -> msiexec.exe / SearchPathA / g_ready / XSync / pthread_timedjoin_np 3s
notes: pthread_cancel / XCloseDisplay / yes.dgh / \\n -> 5c0a0a / ENOSYS / mke2fs.inc / yes.y() / --sava= / box86
notes: qemu-user-static / partitions / PhysicalDriveN / WMO / dgh_cmd_run / mtk 3725 / Lzma2Enc.c / Lzma2Dec.c
notes: tools
notes: boxes_gen.c is a HOSTCC host tool; main Makefile freezes source manifests + flags + header paths + optional runner bytes into src
notes: boxes_embed_data.c / $(BOXES_DATA) rule . / boxes_gen 3rd src
notes: boxes_embed_data.c; boxes_embed.c #include "boxes_embed_data.c" keeps recipe and driver together
notes: dg_boxes_embed_get / embed_blob / embed_unpack
notes: embed_build; boxes_embed.o linked into dgh; 5-level runtime runner lookup
notes: DGH_BOXES_CC picks the compiler; DGH_BOXES_EMBED_BOX64
notes: DGH_BOXES_EMBED_BOX86 embed prebuilt runner bytes at build time
notes: zero cmake, no network, no assumption of installed box64
notes: box86; all five fail -> explicit diagnostic (source dir / compiler / DGH_BOXES_RUNNER), never a fake success
notes: manifest keeps portable core only; dynarec
notes: &lt;arch> is chosen by upstream CMake per host arch, bare cc cannot build it, left to embedded blob
notes: system runner / run.sh checks src / box64context.c / dg_boxes_manifest_box86 / strings .
notes: grep -qF '"cmake"' must fail / "no cmake needed at any stage" / make() mini-make: NAME = v
notes: NAME ?= v; $(NAME) recursive; $(wildcard PAT) / $(patsubst PAT,REPL,TEXT) / $(filter-out PAT,TEXT)
notes: $@ and $&lt; automatic vars; tab recipes; \ continuations; %.o: %.c pattern rules; order-only |; .PHONY; @
notes: - prefixes; recursive dep graph + mtime; rebuilds dgh after clean / MkVar / MkRule
notes: mk_wmatch plain string wildcard * ? static-friendly / mk_wildcard / mk_stem / mk_patsubst / mk_build
notes: DGH_WIPE_ / 3rd / DGH_WEATHER_ / wipe.inc / findall / ptitSeb / dlmopen / XEvent / nw_utf8_ascii
notes: rb20_encode / --proxy= / WinUsb_Initialize / rar.hpp.gch / wine_syntax / plain text, not dgh source
notes: Linux (usbfs) only / this is not a WinUSB device interface / default-off is the safe path / newapi.inc
notes: CLOCK_MONOTONIC / base64.dgh / base32.dgh / pure_encode / pure_decode / b32_stream / b32_dec_stream
notes: RFC 4648 / 160 / is_canonical / \1\2 / two-byte sentinel / A_IMPORT / sys_fkill / sys_jsonparse / json.dgh
notes: fn set(o, k, v) / json_deep / json_del / json_merge / json_equal / json_paths / set_deep / os.copy
notes: __dd_run / T_IF / dd_auto / cp.self_test() / dd.self_test() / dgh-dd/1.0 / static build still 139
[21] v14 new: yes module / real archive compression / soda-hkp-thnn / --proxy / real windows / installerprint(confirm("overwrite?"))                  :@ 1
soda("T_cmd","true"); hkp("T_cmd"); print(thnn("T_cmd"))    :@ 0
soda("T_e",50); print(hkp("T_e") + thnn("T_e"))             :@ 51
hkp("nope")                                                  :@ runtime error 1, no
print(time("--ji=0:0:1"))                                     :@ 1
time("--ji=0:1:")                                             :@ usage error 2 (missing
[22] v15 fix: X11 real window no longer segfaults / clear no longer hangs
Xvfb :99 -screen 0 800x600x24 &amp; DISPLAY=:99 ./dgh -e 'window("make","CJK title","blue")'  :@ real popup, no 128+11
DISPLAY=:99 ./dgh -e 'window("add","one line"); window("clear")'  :@ add repaints / clear
env -u DISPLAY ./dgh -e 'window("make","t","blue")'  :@ explicit error 1: real
DGH_WINDOW_TEXT=1 ./dgh -e 'window("make","t","blue")'  :@ headless text mode for
DGH_NW_FONTSET=1 DISPLAY=:99 ./dgh -e 'window("make","CJK title","blue")'  :@ only for dynamic builds
[23] v16 new: boxes / fkill / getcpu / weather / make / --yong / --sava / wipefs / .grep
boxes("rm","x")                      :@ usage error 2, outside
boxes("box64","./no_such_elf")       :@ explicit error 1
fkill("chars-in-process", 9, "-FF")  :@ -F ignores process
print(fkill())                        :@ no args prints usage
fkill("x",9,"-Z")                     :@ usage error 2, unknown
getcpu()                              :@ prints live CPU
weather()                             :@ IP location ->
make() / make("clean")                :@ reads the Makefile in
print(time("--yong"))                 :@ start stopwatch at 0
time("--yong-shop")                   :@ error 1 if not started
wipefs("/dev/vdc")                    :@ wipe every known
wipefs("ext4")                        :@ probe all block devices
wipefs("/dev/vdc", "--no-act")        :@ report hits only, no
wipeallfs()                           :@ hint only, touches no
wipeallfs("--no-preserve-wipefs")     :@ probe all block devices
open("t.txt",'rw').write("Hello") &amp;&amp; open("t.txt",'r').grep("H")   :@ [Hello]
print(open("t.txt",'r').grep("e","-n"))                            :@ [1:Hello]
print(open("t.txt",'r').grep("H","-c"))                             :@ 1
print(open("t.txt",'r').grep("ZZZ"))                                 :@ []
open("t.txt",'r').grep()                                             :@ usage error 2, missing
[24] v17 new: boxes build-time embedding (zero cmake) / make() upgraded to mini-make
  Windows counterpart: dgh_win/Makefile.win adds .DEFAULT_GOAL := all, HOSTCC, BOXES_DATA rule
print(make())                         :@ reads the Makefile in
print(make("clean"))                  :@ runs the clean target
  variables: NAME = v / NAME := v / NAME ?= v; $(NAME) recursive expansion
[25] v18 new: full base64/base32 modules / multi-module import / json module / $% semantics / copy-cp-dd
full base64; print(base64.self_test())          :@ 1; self_test_full() -> 1
full base32; print(base32.encode("hi"))         :@ NBUQ====; decode(NBUQ===
print(len("\x01")); print(byte("\x01",0))       :@ 1|1|; print("a\$b") ->
full base64,os; print(base64.encode("hi")); print(os.path_join("a","b"))       :@ aGk=|a/b|
import base64,os; print(base64.decode("aGk=")); print(os.pid() > 0)            :@ hi|1|
full base64; print(base64.encode("hi"))         :@ aGk=; from base64 import
full os; print(os.base64_enc("hi"))             :@ aGk=; os.base64_dec("aGk
full os; print(os.hex("dd"))                   :@ 6464; os.hex("6464"
full os; print(json_get(os.json("{\"k\":1}"), "k"))   :@ 1; os.json modes encode
full os; os.fkill()                            :@ no args still prints
full os; print(os.os_self_test_newapi())       :@ 1
full json; print(json.set('{"a": 1}', "a", 9))            :@ {"a": 9}
full json; print(json.set('{"a": {"b": 1}}', "a.b", 7))  :@ {"a": {"b": 7}}
full json; print(json.get("{\"a\":{\"b\":1}}","a.b"))     :@ 1; json.make("name"
full json; print(json.self_test())                        :@ 1; keys/type/parse
$%                                            :@ expands to the absolute
print("BARE=", $%, " STR=", "$%", " LIT=", '$%')  :@ in a script file all
open($%, "r").read()                          :@ use this to obtain
./dgh -e 'print(len("$%"), " [", "$%", "] ", len($%))'  :@ 2  [ $% ]  2 (-e / stdin
copy("/tmp/test.txt", '/tmp/test-2.txt')       :@ real byte copy, returns
cp.copy("/tmp/test.txt", "/tmp/test-2.txt")    :@ cp module entry, same
dd.if("/dev/zero").of("/tmp/zero.txt").count(1).bs(2).written()   :@ 2; file is 2 bytes
notes: 3rd/ / /dev/block/ / /proc/partitions
notes: tools/boxes_gen.c</pre></div>
<footer class=t data-z="依据 spec.md / README.md · full http_server 的 serve() 真 TCP 实测 200 / 404 / 405" data-e="Based on spec.md / README.md · verified over real TCP by full http_server serve(): 200 / 404 / 405"></footer></main>
</body></html>
