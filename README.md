<html lang="zh-CN"><head>
<meta charset="utf-8">
<title>dgh官方网站</title>
<style>body{margin:0;color:#2b1c3d;font:14px/1.7 sans-serif;background:radial-gradient(circle at 15% 5%,#ffd9ec,transparent 40%),radial-gradient(circle at 85% 20%,#e5daff,transparent 42%),linear-gradient(160deg,#fff8fc,#faf7ff,#fff9fc)}
body:before{content:"";position:fixed;inset:0;z-index:-1;background:radial-gradient(#ff8ec433 1px,transparent 1px) 0 0/24px 24px}
#lang{position:absolute;left:-9999px}
#switch{position:fixed;top:10px;left:10px;z-index:9;padding:7px 14px;border:1px solid #ffb3d2;border-radius:99px;background:#fff;color:#e0468c;font:13px sans-serif;cursor:pointer;box-shadow:0 2px 10px #ff5fa233}
#switch .zh,#switch .en{display:none}#lang:not(:checked)~#switch .zh{display:inline}#lang:checked~#switch .en{display:inline}
header{text-align:center;padding:10px;background:#fff9}
h1{text-align:center;font-size:clamp(32px,7vw,58px);margin:16px 0 8px;background:linear-gradient(100deg,#2b1c3d,#ff4f9a,#8b6cf0);background-clip:text;color:transparent}
.hero{text-align:center;padding:30px 0 22px}main{max-width:880px;margin:auto;padding:0 14px 40px}
.btn{position:relative;display:inline-block;margin:16px 0 0;padding:16px 42px;border-radius:99px;color:#fff;font-size:17px;text-decoration:none;background:linear-gradient(135deg,#ff4f9a,#ff7ab6,#ffa8cf);box-shadow:0 14px 32px #ff5fa255;overflow:hidden}
.btn:after{content:"";position:absolute;top:-60%;left:-40%;width:36%;height:220%;background:linear-gradient(90deg,transparent,#fff7,transparent);transform:rotate(22deg);animation:sh 3.6s infinite}@keyframes sh{0%,60%{left:-40%}100%{left:140%}}
h2{border-bottom:1px solid #f0d8e8;padding-bottom:6px}
pre{padding:14px;white-space:pre-wrap;word-break:break-word;background:#20162f;color:#efe6f7;border-radius:12px;font:12px/1.7 monospace}
pre.en{display:none}#lang:checked~main pre.zh{display:none}#lang:checked~main pre.en{display:block}
footer{text-align:center;color:#9b8aa8;font-size:12px;padding:24px 0}</style>
</head><body>
<input type=checkbox id=lang>
<label id=switch for=lang><span class=zh>EN</span><span class=en>中</span></label>
<header><b>dgh官方网站</b><small>DGH LANGUAGE · OFFICIAL SITE · dgh-GNU 10.0</small></header>
<main><div class=hero><span class=k>✦ THE OFFICIAL HOME OF DGH ✦</span><h1>dgh官方网站</h1>
<p>纯 C99 静态链接脚本语言：真 socket、真 syscall、真 usbfs 刷机协议，自带模块与交替解析器。</p>
<a class=btn id=dl href="https://hunyuan-prod-1258344703.cos.ap-guangzhou.myqcloud.com/artifacts/1080/ce302cdc57504462a8661aa1147b32a7/0RfHTAOHgrA/task-4a363d8befc198c3dd2b60cf5a7eeffb/dgh-language.tar.xz?q-sign-algorithm=sha1&q-ak=AKIDwrkwugEXbQ0MTLxTwBCzYu1tYzDE2tWu&q-sign-time=1797120000%3B2661120000&q-key-time=1797120000%3B2661120000&q-header-list=host&q-url-param-list=&q-signature=1363d17901b4097b9f99a6880b2d5e43a5071c71">↓ 下载源码</a>
<p class=hint>点击跳转到新版 dgh-language.tar.xz 源码直链</p></div>
<h2>语法总览 · 全部形态与变体（spec.md v1）</h2>
<pre class=zh>【1】词法 / 注释 / 记号 / glob
ident := [A-Za-z_][A-Za-z0-9_/-]*  (= 不是续字符,x=1 切成赋值)
整数 digit+ | 浮点 1.5 / -9.8 / 1e3 (T_NUM / A_NUM) | 布尔 true false | 自身pid $$ | 变量 $name ${name}
字符串 4 种: "…" '…' """…""" '''…'''
关键字: let fn def for in do done if then else fi while return true false full iull import from
符号: ( ) { } , ; . : = == != &amp;lt; > &amp;lt;= >= + - * / % &amp;amp;&amp;amp; || ! |
:@ 与 # 都在词法层整行剥离，行首带空格或把 >> 提示符连着粘进去一样吞掉；注释里写中文、emoji、@ ? ~ ^ [ ] &amp; 甚至反引号都不会触发「无法识别的字符」。UTF-8 中文注释在脚本、-e、REPL 三种入口都实测通过。非 ASCII 字节不再能当标识符起始（id_start 只收 ASCII 字母与 _），但中文出现在注释、字符串、命令参数原文里完全不受影响。id 里允许 / 与 -，所以 /usr/bin/dgh 这类路径形裸词能作为单个 T_ID 进来；= 不是续字符，x=1 一律切成 assign_stmt。glob 自己按 / 拆段、逐段 opendir+fnmatch，纯 libc 字符串匹配，不用 glibc glob(3)（内部可能碰 NSS/dlopen，Android 静态版不稳）；默认跳过点开头的隐藏文件，除非模式自己以 . 开头；展开用完的内存登记在池里，报错 longjmp 跳过局部释放也不泄漏。裸输 /* 会像 shell 一样在词法层展开成根目录下所有条目，逐条按普通变量语义报错（证据在 stderr 的诊断），print(/*) 则展开成 print(/bin; /boot; …) 报「期望 )」。
【2】字符串 / 转义 / 颜色 / NULL
print("""跨行 "引号" '和' 换行都原样;只有连续三个同类引号收尾""")   print('''三单引号同理''')
转义: \n \t \r \a \b \f \v \e \E \\ \" \' \$ \xHH(1~2位) \NNN(≤255) \0 \uXXXX(代理对)
颜色: \c[31m \c[0m \c[1;32m \c[red] \c[reset] \c[bold] \c[#ff0000] \c[bg:blue];\C/\color/\colour同义;裸\c=reset;\e[31m/\x1b[31m 等价;DGH_NO_COLOR=1 剥离
独立词 NULL→一个 0x00 字节(仅字面量含三引号);\$(id) 不执行;未闭合三引号报「三引号字符串未闭合」
三引号跨行、内含单双引号都原样，只有连续三个同类引号收尾；未闭合报「三引号字符串未闭合」且错 2。\xHH 支持 1~2 位十六进制，\NNN 支持 1~3 位八进制且超 255 报错，\x 后无数字同样报语法错 2。颜色读到 m 结束，\c[31m] 的尾括号可省；未知颜色、非法真彩 #RRGGBB、缺 ] 各有独立诊断路径且 longjmp 不泄漏。\e 与 \E 都是 ESC(0x1b)。NULL 只在字面量层（含三引号）转成一个 0x00 字节，注释、裸标识符、命令参数都不转，NULLIFY 之类的词不误伤；字符串里可含 \0，print / write / mkfile / 顶层回显 / b64enc / b32enc / read 全按 Str.n 长度处理不截断，len() 也用显式长度。
【3】变量 / 插值 / 表达式 / 值体系
插值: $name ${name}→值, $$→pid, \$→字面$, 孤立$→字面$, $(命令)→stdout(输出是合法 dgh 源码则执行);括号嵌套≤8;\$(id) 不执行
优先级(低→高): || &lt; | &lt; &amp;&amp; &lt; == != &lt; > &lt;= >= &lt; + - &lt; * / % &lt; ! 一元- ( )
glob /* /etc/* *.txt ? [abc] [a-z] ** 仅句首/(/,/|后,字符串/注释/乘除不展开
值: null int·bool num(double) dict(有序键值) str(含\0) file module fn list$(命令) 的实现是 interp_str_ex 在插值阶段调 cmd_output_text 取 stdout，再交给 run_source_capture：先 parse_program 只解析不执行，用 g_syntax_errors 增量与 src_is_executable()（顶层不能含裸 A_VAR）判断输出是否像 dgh 源码；是源码则 eval_block 捕获 stdout、单条纯值表达式走 eval_expr 快路径，替换成执行结果；不是源码（普通文本、路径、裸变量、语法错）则回退成原始文本原样嵌入，所以 $(whoami) 仍是用户名而不是一条「未定义变量」诊断。来源名 &lt;$( )>，嵌套上限 8，--n 只解析不求值故 $( ) 不执行。eval(源码) 走 bif_eval，call_builtin 为此新增 Env *env 形参；保存/恢复 g_parse_name 与 g_parse_src，自建 setjmp 恢复点，诊断来源显示 &lt;eval>；单条纯值表达式走快路径。字符串在 A_STR 求值时先 interp_str 插值，所以 eval("$l") 天然是「展开后执行」，源码里要保留 $a 得写 \$a。管道右侧是 run_command / run_cammand / system 的 A_CALL 时按 stdin / 命令串语义处理，返回 cmd_output_text(..., trailing=0) 即右侧 stdout 文本（每行保留 \n），顶层回显一次；右侧是其它任意表达式时用 env_new(env) 造子环境、把左侧文本绑到变量 pipe 再求值，V_NULL 原样返回不打印空行。左侧输出用 g_capture_fd 写临时文件捕获，不 dup2 全局 stdout，左侧报错 longjmp 时一次整数赋值即恢复，stdout 不会永久丢失。
【4】完整 EBNF（v1，所有语句形态）
program := stmt* EOF
stmt := let_stmt | fn_stmt | for_stmt | if_stmt | import_stmt | from_stmt | icud_stmt | return_stmt | assign_stmt | call_stmt | bare_cmd | expr_stmt
stmt_sep := ";" | NEWLINE
let_stmt := "let" ident "=" expr          assign_stmt := ident "=" expr
fn_stmt := "fn" ident "(" [ ident { "," ident } ] ")" ( "{" block "}" | block )
return_stmt := "return" [ expr ]
for_stmt := "for" ident "in" &amp;lt;命令字节串> [ ";" ] "do" block "done"
if_stmt := "if" [ "(" ] expr [ ")" ] [ ";" ] [ "then" ] block [ "else" block ] [ "fi" ]
import_stmt := ("full" | "iull" | "import") ident
from_stmt := "from" ident "import" ident { "," ident }
icud_stmt := "#icud" &amp;lt;路径>
bare_cmd := ident WS+ &amp;lt;到 ";" 或 NEWLINE 的原文>   (* 自动包成 run_command("原文") *)
expr_stmt := expr                               call_expr := postfix
postfix := primary { "." ident | "(" [ arglist ] ")" }     arglist := expr { "," expr }
primary := integer | num | self_pid | varref | string | "true" | "false" | ident | "(" expr ")" | "-" unary | "!" unary
expr := or_expr     or_expr := pipe_expr { "||" pipe_expr }
pipe_expr := and_expr { "|" and_expr }        (* shell 管道,左结合 *)
and_expr := cmp_expr { "&amp;amp;&amp;amp;" cmp_expr }
cmp_expr := add_expr { ("=="|"!="|"&amp;lt;"|">"|"&amp;lt;="|">=") add_expr }
add_expr := mul_expr { ("+"|"-") mul_expr }    mul_expr := unary { ("*"|"/"|"%") unary }
unary := ("!"|"-") unary | primary             block := { stmt_sep | stmt }
歧义消解: = → assign_stmt;( 或 . → postfix;;/NL/EOF/)/,/then/else/fi/done/} → expr_stmt;其它 → bare_cmd
-P 三模式共用同一套 primary()：rd 为分层递归下降（默认）、pratt 为绑定力表、alt 按语句序号逐句交替，可交叉校验，管道输出逐字一致。歧义消解在 ident 开头只看下一 token：= 归 assign_stmt；( 或 . 回退交 postfix；; NEWLINE EOF ) , then else fi done } 归 expr_stmt；后面还有参数则归 bare_cmd。block := { stmt_sep | stmt } 意味着 ; 与换行可任意混排，函数体、if/else、for/do/done 都用同一 block。expr_stmt 顶层求值结果按回显规则处理，call_stmt 结果丢弃。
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
exit(127) | exit("127") | code="127"; exit(code) | exit("abc")→用法错2 | exit()→退0
【6】模块 / 包 / #icud / 命令 / 管道 变体
full os                       :@ 绑定命名空间 os;os.system("id")、$os.system("id")
import http_server            :@ 第三种写法;http_server.hs_mime_of("a.png")
from os import system, get_env :@ 只摘符号进当前作用域;system("echo ok")
#icud examples/sub.dgh | #icud "带空格的路径.dgh" | #icud "$dir/helper.dgh"
run_command("echo ok") | run_cammand("echo ok")(旧拼写别名) | system("echo ok") | os.system(...)
print("id") | run_command()
print("40+2") | eval(pipe)                     :@ 无参=左侧文本本身是命令串模块解析到的是普通 .dgh 源码，加载时 parse_program → rt_eval_program 在 env_new(g_global) 里执行，因此模块能看见全局内建与全局变量；10 个文件全部可跑，没有 TODO / 占位分支。目录包优先 _init_.dgh，其次 __init__.dgh；from 只摘符号进当前作用域，full / iull / import 绑定命名空间，字段调用 $os.system(...) 与 os.system(...) 等价。命令搜索 src/cmdpath.c 在启动时逐条 stat() 探测，不存在的静默跳过；不读系统 PATH、不碰 /lib /lib64、不 dlopen；设了 DGH_PATH 就只听你的（: 分隔）。表覆盖 /debug_ramdisk/{su,magisk,resetprop}、Magisk busybox、/system/bin、/system/xbin、/vendor/bin、/apex/*/bin（运行时 opendir 现扫）、/data/local/tmp、Termux 与 MT 管理器各一条、桌面 /sbin /usr/sbin /usr/local/sbin /usr/local/bin /bin /usr/bin。找不到命令向 stderr 打印 command not found: xxx 并退 127，绝不回落 system() 或任何 shell。./dgh -t 可打印这张表及每条是否探测到。重定向由 dgh 自己解析：引号内 > 不解析、foo2>bar 不误判、文件名 * 按字面、2>&amp;1 与 >&amp;2 合并到对应 fd；shell 的 &amp;&amp; / ; 组合不做。环境变量 envp 只给 PATH 与 DGH=1，stderr 继承。
【7】fastboot() / mtk()：真 USB 协议层（独立内建，不走命令回退）
旧 flash_iface() + g_flash_log 登记式实现已整体删除。现在 bif_fastboot_real / bif_mtk_real 在 src/usb_flash.inc 直接操作 Linux usbfs:
  open("/dev/bus/usb/...", O_RDWR) + ioctl(USBDEVFS_CONTROL / USBDEVFS_BULK / CLAIMINTERFACE / SETINTERFACE)
  fastboot 认 interface 0xff/0x42/0x03,MTK 认 VID 0x0e8d;usb_devices() 返回枚举列表
  fastboot("devices")                          :@ usbfs 真枚举,无设备返回 []
  fastboot("encode", "getvar:version")         :@ 离线给出将发到 bulk OUT 的命令字节 hex
  fastboot("flash", "boot", "/tmp/boot.img")   :@ download: + 分块 bulk 写 + flash:boot
  mtk("frame", 216, 0, "AB")                   :@ 16 字节大端 BROM 命令帧 hex
  mtk("set-da", "/path/to/DA.bin")             :@ 注入厂商 DA 后真上传
  mtk("brom")                                  :@ EP0 控制写握手 + 读 HW code
fastboot 子命令白名单: devices encode getvar flash boot update erase oem flashing set_active
  reboot reboot-bootloader reboot-recovery continue
mtk 子命令白名单: devices set-da set-handshake frame brom download download-flash reboot erase read write
fastboot/mtk流程: fb_cmd()状态机OKAY/FAIL/DATA/INFO;mtk frame=16字节大端(MTKD+cmd+arg+长度+payload)
mtk 流程: set-da 注入厂商 DA 路径、set-handshake 注入 BROM 握手字节、frame 生成 16 字节大端命令帧
边界: 无设备报运行时错(码1)并列出枚举数与权限要求,绝不「已登记」假装成功;
【8】本版新增（纯 C，零第三方库；features.inc / features2.inc / usb_flash.inc 由 src/dgh.c 单点 #include）
JSON(纯C递归下降): json_parse / json_valid / json_encode / json_type / json_keys / json_get(v,"a.b.0"点分路径);object→V_DICT有序字典,小数→V_NUM(浮点字面量 3.14 / -9.8),数组→list,\uXXXX与代理对,深度≤64;at(对象,"键")取值,len(对象)给键数;失败报字节位置
HMAC/PBKDF2/SHA: sha1 sha256 sha512(默认hex,"raw"原始字节) hmac("sha256",key,msg) pbkdf2(pw,salt,iter,dklen,"sha256") 纯C对照RFC/Python标准向量;hex_encode hex_decode byte(s,i) chr(n)
浮点物理/tick: V_NUM 承载 double;phys_now phys_vec phys_add phys_scale phys_dot phys_norm phys_gravity phys_spring phys_step phys_verlet phys_collide phys_energy(欧拉/Verlet/弹簧/碰撞);tick_start(Hz)真pthread,tick_wait(ms),tick_count(),tick_stop();线程只计时不回调解释器
JPEG baseline 编码器: jpeg_encode(rgb24, 宽, 高 [, 质量]) 纯 C 完成 RGB→YCbCr、4:2:0 下采样、8×8 FDCT、质量缩放量化、zigzag、标准 Huffman 熵编码与 0xFF 字节填充,产出完整 JFIF;不依赖 libjpeg / libm
UDP: net_udp_bind / net_udp_recvfrom / net_udp_sendto / net_poll(poll(2)),只认 IPv4 点分字面量
电源: poweroff() 无参、sync() 后 reboot(2) 的 RB_POWER_OFF;reboot() 用 RB_AUTOBOOT;带任何参数报用法错 2;需要 CAP_SYS_BOOT,无权限如实报 EPERM,绝不「假关机」
dnsdgh报文: 桥接+ID校验+多上游failover+全超时回SERVFAIL(RCODE=2);dns_id dns_flags dns_qname dns_qtype dns_qclass dns_servfail dns_info dns_query probe
DNS 代理模块 dnsdgh: full dnsdgh; dnsdgh.serve("5353,5354", "8.8.8.8,1.1.1.1,114.114.114.114", 100, 1500)
其它: + 拼接两侧 V_STR 按 Str.n(含\0不截断);浮点字面量 1.5 / -9.8 / 1e3 → A_NUM/T_NUM,三种解析模式共用 primary();V_DICT/V_NUM 进入 v_copy/v_free/v_truthy/v_cstr/len()/at()/顶层回显/二元运算;17个examples,10个可跑模块;make仍cc -static,0个NEEDED/INTERP
json_parse 的字符串支持 \uXXXX 与代理对，object 为有序键值表（键为 C 串），失败报运行时错并给出字节位置；json_get 的点分路径也可直接传 JSON 文本。V_DICT / V_NUM 已进入 v_copy / v_free / v_truthy / v_cstr / len() / at() / 顶层回显 / 二元运算全部支持。tick 线程用 clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME) + pthread_cond_timedwait，只做计时不回调解释器。dnsdgh 上游只认 IPv4 点分字面量（可写 ip:port），内建不做 getaddrinfo，测试用纯 dgh 三进程（mock 上游 / 代理 / 客户端）端到端验证 UDP 双端口、SERVFAIL、TCP DNS 与主动探测，不依赖外网与 Python。危险操作两处默认拦截都改成「必须显式写出选项才解除」：kill(pid,sig) 的 pid&lt;=0 与 remove_dir 的 / . .. 空串；选项可与 0/1、信号参数任意顺序混用，未知选项一律报用法错 2 不静默忽略；SIG* 常量取自 &lt;signal.h>，SIGKILL(pid) / sigkill(pid) 是 kill(pid,SIGKILL) 的别名。remove_dir("/", "--no-preserve-root") 走 GNU rm --no-preserve-root 同款语义：清空根下所有内容但根 inode 本身不 rmdir（EBUSY 时跳过最后一步返回 0）。make check 用 ASAN_OPTIONS=detect_leaks=1 跑遍全部 17 个 examples、目录包、交替模式、fork/exec、语法错/用法错/运行时错、open 接龙、glob 展开、SIG* 与选项路径、颜色转义、三引号、压缩层、zipfile、shell 管道与 $( )、eval()、patch 与 server 模块、模块缓存与循环依赖、60 行 REPL、200 语句长脚本，均无 LeakSanitizer 报告。
【9】其余内建 / 启动参数 / 环境 / 诊断
-P rd|pratt|alt|--n|-n;环境 DGH_PATH DGH_MODULE_ROOT DGH_USB_ROOT DGH_NO_ECHO=1
输出/求值: print(...) eval(源码) len str int status() sleep(sec) exit(码) which(cmd)
命令/进程: run_command run_cammand system cd cwd kill(pid[,sig][,"--no-preserve-0"]) SIG* SIGKILL(pid) sigkill(pid) getpid geteuid文件: open(path,"w|a|r|rw|wr|r+|w+") 唯一合法句柄;read write(fd,str) write(fd,str,off)纯插入 write(fd,str,off,oldlen)不等长替换 findall at close;接龙 open(p,"rw").write("x")、f.read()、f.findall()、f.close();数字fd/裸参数/已close 一律用法错
【10】v3 新特性：TLS 证书 / download / duo_download / 服务端日志与 Range
TLS(纯 C ASN.1 DER / X.509 递归下降,src/tls_cert.inc): tls_cert_parse(PEM文本或裸DER) 返回字典,与 json_parse / json_get / at() 直接联动
  字段: version serial sig_alg sig_oid issuer subject not_before not_after pubkey_alg pubkey_oid pubkey_bits sha1_fingerprint sha256_fingerprint der_bytes is_ca extensions(每项 oid/name/critical/bytes) san valid_now
  配套: tls_cert_chain(拆 PEM bundle) tls_cert_fingerprint(可选 sha1/sha256/sha512) tls_cert_pem_to_der / tls_cert_der_to_pem(往返) tls_cert_check(真查结构字段齐全+有效期+基础约束)
  例 let c = tls_cert_parse(open("cert.pem","r").read()); print(at(c,"subject"), at(c,"sha256_fingerprint"))
  tls_hello(主机,端口[,SNI]) 真发 TLS 1.2 ClientHello(带 server_name / signature_algorithms / supported_groups / ec_point_formats),读回 ServerHello 与 Certificate 握手消息,逐张解析证书链,返回含 server_hello / cipher / cert_count / certs 的对象;测试用 openssl s_server -tls1_2 起真服务,subject 与 sha256 指纹同 openssl x509 逐字一致
  边界: tls_hello 只走到 Certificate 阶段取证书,不完成密钥交换、不实现 TLS 记录层加密;证书验签(RSA/ECDSA 大数运算)本版不做,tls_cert_check() 不冒充验签
download / duo_download(src/download.inc):
  download("http://127.0.0.1:8080/big.bin")              :@ 存成 big.bin,返回字节数
  download("http://host/a.bin", "/tmp/save.bin")          :@ 第二参数直接是保存路径
  download("http://host/a.bin", "out=/tmp/s.bin,timeout=8000")
  duo_download("http://host/big.bin", "out=/tmp/b.bin,threads=4")
  选项: out= / --output= / -o、threads=1..16、timeout=、redirects=、range=起点-终点
  duo_download 先发 Range: bytes=0-0 探测大小与 Content-Range,再按 threads 切块,每块一个真 pthread(pthread_create + pwrite 到预分配文件),逐块校验 206 与长度,最后 ftruncate 到实收字节数;不完整明确报错不假装成功;服务端不支持 Range 时如实退化为单线程完整下载
  自带纯 C UDP DNS A 查询 dns_resolve(),读 /etc/resolv.conf 或 DGH_DNS_SERVER,域名链接也能下载,不依赖 glibc NSS / getaddrinfo
  0 处 fork/execve/popen、0 处 libcurl / 外部 SSL 库,手机上 make 即可
  https 边界: 会真发 ClientHello 取回并解析服务端证书,但本版不实现 TLS 记录层加密,应用数据无法解密,因此明确报错而不是假装下载成功;看证书请用 tls_hello() / tls_cert_parse()
http_server 模块 v3: 访问日志真正接进 serve 循环(旧版只有 hs_access_log() 格式化函数,跑服务时一行都不打)
  每个请求输出一行 Common Log Format 到 stdout;hs_set_log_file("access.log") 后同时追加写文件;hs_log_text() / hs_log_count() 可查回;DGH_HTTP_ACCESS_LOG 环境变量跨进程指定日志路径(setenv/getenv 内建)
  net_accept() 不返回对端地址,所以无 X-Forwarded-For / X-Real-IP 时 remote host 按 CLF 写 -
  新增 Range 支持: GET 带 Range: bytes=a-b 返回 206 + Content-Range + Accept-Ranges,正好给 duo_download 分块;respond_partial 用 slice(body,start,end+1) 按字节长度切,含 \0 不截断
  闭环 full http_server; http_server.hs_set_log_file("/tmp/access.log"); http_server.serve(8080,"/tmp/www",6),另进程 download() 与 duo_download(...,"threads=4"),200000 字节文件逐字节一致;日志 6 行其中 5 行 206、4 行各 50000 字节,对应 1 次探测 + 4 个真线程分块
install.sh: ./install.sh 默认 PREFIX=/usr/local;PREFIX=/data/local/tmp ./install.sh 为 Android 常用可写前缀
  把运行时源码目录烧成 DGH_MODULE_ROOT_DEFAULT,并把 modules/*.dgh 拷到二进制旁,装完从任意目录敲 dgh 都能 full dnsdgh / full http_server;dgh --version 报 dgh-GNU 10.0
实现: tls_cert.inc / download.inc 由 features.inc 单点 #include(都在 call_builtin 之前,全 static),不新增链接项;Makefile 仍 cc -static src/dgh.c src/cmdpath.c,0 个 NEEDED/INTERP;两文件 0 处 fork/execve/popen/curl_easy/SSL_connect、0 处 OpenSSL 头
边界: 线程体只用 libc,不碰解释器 Val / pooled_alloc / longjmp,避免跨线程竞态;make check 本版断言覆盖 TLS 证书全套、download/duo_download 分块闭环、服务端日志与 Range、install.sh 临时前缀复跑</pre>
<pre class=en>[1] Lexis / Comments / Tokens / Glob
:@ colon comment (to EOL) | # hash comment (to EOL) | #icud path  includes a script into the current context (quoted or $var allowed)
>> / :>>  REPL prompt (ignored in scripts, legacy :>> kept); statement separator: NEWLINE or ;;comments/blank lines/prompts = empty stmt
ident := [A-Za-z_][A-Za-z0-9_/-]*  (= is not a joiner, x=1 becomes assignment)
integer digit+ | float 1.5 / -9.8 / 1e3 (T_NUM / A_NUM) | bool true false | self pid $$ | var $name ${name}
strings 4 forms: "..." '...' """...""" '''...'''
keywords: let fn def for in do done if then else fi while return true false full iull import from
symbols: ( ) { } , ; . : = == != &lt; > &lt;= >= + - * / % &amp;&amp; || ! |
illegal chars @ ? ~ ^ [ ] ` lone$ single&amp; control bytes bare non-ASCII -> syntax error 2 (file:line:col + source line + ^)
bare undefined variable x -> usage error 2 "undefined variable"; only that stmt is skipped, script/REPL continues
glob bare words: /* /etc/* *.txt ? [abc] [a-z] [!a] multi-segment gt/*/*.txt ** recursion (depth&lt;=6)
expands only at stmt start / ( / , / | ; never in strings, comments, or 1+2*3 arithmetic; unmatched stays literal
[2] Strings / Escapes / Colors / NULL
print("double ' single")   print('single " double')
print("""multi-line "quotes" 'and' newlines verbatim; only three same quotes close""")   print('''triple single likewise''')
escapes (lexer restores real bytes, Str carries length, \0 and 0xFF never truncate):\n \t \r \a \b \f \v \e \E \\ \" \' \$ \xHH(1-2) \NNN(1-3 octal&lt;=255) \0 \uXXXX(surrogate pairs)
colors (expand to real ANSI SGR, read up to m): \c[31m \c[0m \c[1;32m \c[31m]
  \c[red] \c[reset] \c[bold] \c[#ff0000] \c[#f00] \c[bg:blue] \c[bg#0000ff]
  \C[...] \color[...] \colour[...] synonyms; bare \c = \c[reset]; \e[31m / \x1b[31m equivalent
  DGH_NO_COLOR=1 strips colors; unknown color / bad #RRGGBB -> syntax error 2
standalone word NULL -> one 0x00 byte (literals incl. triple quotes only; comments, bare idents and command args untouched, NULLIFY is safe)
interpolation: $name ${name} $$ \$ lone$ $(cmd) all active; \$(id) does not execute; unterminated triple quote -> "unterminated triple-quoted string"
[3] Variables / Interpolation / Expressions / Value System
declare (= spaces optional): x = 1 | x=1 | let x = 1 | x = expr
read (3 equivalent): x | $x | ${x}; chain . and ( ): $os.system("id"), $x + 1, if ($x == 1)
$ is read-only, $x = 1 is a syntax error; interpolation name [A-Za-z_][A-Za-z0-9_]*
interpolation applies to: all strings (incl. triple), run_command command text, for ... in command text, #icud paths
  $name ${name} -> value (undefined = empty string) | $$ -> self pid | \$ -> literal $ | lone$ -> literal $
  $(cmd) -> stdout with trailing newlines stripped; if output is valid dgh source, execute and take result; nesting&lt;=8; failure = empty, no abort
concat: "ab" + "cd" -> "abcd"; "n=" + 7 -> "n=7"; == != on strings = byte memcmp
  when both sides are V_STR, join by Str.n length, embedded \0 no longer truncates (DNS packets / JPEG pixels / usbfs descriptors use this path)
precedence (low->high): || &lt; | &lt; &amp;&amp; &lt; == != &lt; > &lt;= >= &lt; + - &lt; * / % &lt; ! unary- ( )
values: null / int·bool(64bit) / num(double·float literal) / dict(ordered·JSON object) / str(may contain \0) / file / module / fn / list
truthiness: null false; int nonzero, str nonempty true; everything else true
fields: open(p,"r").read equals .read() (read/close may omit parens); .write/.findall require parens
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
lexis: string := single/double or triple quoted; escape := "\"(n t r a b f v e E $ \ " ' | x hex{1,2} | oct{1,3} | color)
  color := (c|C|color|colour)"["color_spec"]" | (c|C|color|colour)"["sgr_params"m"["]"]" | c | C
  varref := "$" ident | "$" "{" ident "}"   self_pid := "$$"   glob_word := "/"... | "*"...
[5] if / for / fn / def / return / exit — every variant
if (1 == 1); then print("yes") else print("no") fi   :@ full form
if $x > 0; then print("positive") fi                  :@ parens+semicolon+then
if $x then print("truthy") fi                        :@ parens/semicolon/then all optional
if (a >= b); then print("a") else print("b")          :@ fi optional
if getin("--trust,note"); then print("TRUST") fi       :@ call directly in condition
for line in echo hello; do print("got:", line) done
for dd in dd if=/dev/zero bs=1 count=3; do print(dd) done   :@ = / kept verbatim, not split
for f in ls /etc; do print($f) done                    :@ semicolon optional; stdout split by \n, one round per line, empty = 0 rounds
fn add(a,b) { return a+b }        :@ brace block; fn greet(n) print("hi",$n) also works without bracesdef f(a): return $a * 2            :@ one-line body; def and fn are synonyms (T_FN)
def add(a,b):                      :@ colon + indented block, ends when indentation returns to base
    let t = $a + $b
    return $t
def g(x) { return $x + 1 }         :@ legacy form kept; --n and rd/pratt/alt modes all apply
return          |  return 127      :@ no value / top-level integer code = process exit code
exit(127) | exit("127") | code="127"; exit(code) | exit("abc") -> usage error 2 | exit() -> 0
while is a reserved token but v1 has no while_stmt: loop with for or recursion (e.g. serve_loop)
[6] Modules / Packages / #icud / Commands / Pipes — variants
full os                       :@ binds namespace os; os.system("id"), $os.system("id")
iull http_server              :@ exact synonym of full
import http_server            :@ third form; http_server.hs_mime_of("a.png")
from os import system, get_env :@ picks symbols into current scope; system("echo ok")
from pkgdemo import add       :@ directory packages too
#icud examples/sub.dgh | #icud "path with spaces.dgh" | #icud "$dir/helper.dgh"
module shapes: &lt;root>/&lt;name>.dgh | &lt;root>/&lt;name>/_init_.dgh | &lt;root>/&lt;name>/__init__.dgh
root order: DGH_MODULE_ROOT -> compile-time default -> modules/ beside binary (via /proc/self/exe) -> script dir/modules -> script dir -> ./modules -> ./
script-dir _init_.dgh / __init__.dgh auto-run first (DGH_NO_INIT=1 disables); a one-shot -e does not load them
cache: registered before top-level stmts run; A->B->A gets partly-initialized Env, no error, no infinite loop; repeated full does not re-run
10 runnable modules: os http_server server(v3.1) patch base64 base32 dnsdgh pkgdemo pkgdemo2
run_command("echo ok") | run_cammand("echo ok") (legacy spelling alias) | system("echo ok") | os.system(...)
word="interp-by-dgh"; run_command("echo $word")   :@ dgh interpolates then tokenizes, no shell
echo $word | dd if=/dev/zero bs=1 count=3        :@ bare command auto-wrapped into run_command("whole raw text")
print("id") | run_command()                     :@ no arg = left text is the command string
print("hello world") | run_command("wc -w")     :@ with arg = left text as stdin (real dup2)
print("aa\nbb\ncc") | run_command("grep b") | run_command("wc -l")   :@ chainable, assignable
print("40+2") | eval(pipe)                     :@ any expr on right, left bound to variable pipe
pipe precedence: || &lt; | &lt; &amp;&amp;; rd/pratt/alt modes byte-identical; left side captured to tempfile, longjmp never wedges stdout
$(echo hi) | $(echo '40+2') -> 42 | $(echo 'let q=77'); print(q) -> 77 | literal \$(id) does not execute
redirection (parsed in dgh, never sh -c): > file >file | >> file | 2> file 2>> file | >&amp;* >&amp;1 2>&amp;1 merge | >&amp;2
  > inside quotes not parsed; foo2>bar not misread; filename * literal; command not found -> 127
resolve: DGH_PATH (if set, only it) -> /debug_ramdisk/{su,magisk,resetprop} -> stat-filtered dir table -> /apex/*/bin live scan -> busybox fallback
child: fork+execve, never system/popen/sh; envp only PATH and DGH=1; glob uses own opendir+fnmatch (not glibc glob(3))
[7] fastboot() / mtk(): real USB protocol layer (independent builtins, no command fallback)
legacy flash_iface() + g_flash_log registration implementation deleted entirely. bif_fastboot_real / bif_mtk_real
in src/usb_flash.inc now drive Linux usbfs directly:
  open("/dev/bus/usb/...", O_RDWR) + ioctl(USBDEVFS_CONTROL / USBDEVFS_BULK / CLAIMINTERFACE / SETINTERFACE)
  usb_scan() walks DGH_USB_ROOT (default /dev/bus/usb), open+read descriptors, usb_parse() decodes device/config/interface/endpoint;
  fastboot matches interface 0xff/0x42/0x03, MTK matches VID 0x0e8d; usb_devices() returns the enumeration list
  0 occurrences of dgh_cmd_run / dgh_cmd_resolve / fork( / execve( / system( / popen(; tests scan symbol by symbol
examples:
  fastboot("devices")                          :@ real usbfs enumeration, [] when empty
  fastboot("encode", "getvar:version")         :@ offline hex of bytes to be sent on bulk OUT
  fastboot("flash", "boot", "/tmp/boot.img")   :@ download: + chunked bulk write + flash:boot
  mtk("frame", 216, 0, "AB")                   :@ 16-byte big-endian BROM command frame hex
  mtk("set-da", "/path/to/DA.bin")             :@ inject vendor DA then really upload
  mtk("brom")                                  :@ EP0 control write handshake + read HW code
fastboot subcommands: devices encode getvar flash boot update erase oem flashing set_active
  reboot reboot-bootloader reboot-recovery continue
mtk subcommands: devices set-da set-handshake frame brom download download-flash reboot erase read write
fastboot flow: devices enumeration / encode offline command-byte hex; getvar:xxx / erase:xxx / oem / flashing /
  set_active / reboot* / continue go through fb_cmd() OKAY/FAIL/DATA/INFO state machine;flash/boot/update first send download:%08lx, receive DATA&lt;size>, write image in &lt;=16KB bulk chunks, then OKAY, then flash:partition
mtk flow: set-da injects vendor DA path, set-handshake injects BROM handshake bytes, frame builds a 16-byte big-endian frame
  (magic MTKD + cmd + arg + length + payload); brom = EP0 control write 1 byte / read reply / read HW code;
  download / download-flash upload DA and image in bulk chunks, then send frame and read 16-byte ACK;
  reboot/erase/read/write send frame and read ACK
limits: no device -> runtime error (code 1) listing enumeration count and permissions, never a fake "registered" success;
  usage error (code 2) takes priority over device lookup; unknown subcommand -> usage error 2; SoC DA binaries and chip-level
  handshake parameters come from the vendor, dgh ships no private DA; real devices need /dev/bus/usb write access (root or udev rule)
[8] New builtins (pure C, zero third-party libs; features.inc / features2.inc / usb_flash.inc single #include in src/dgh.c)
JSON (pure C recursive descent): json_parse / json_valid / json_encode / json_type / json_keys / json_get(v,"a.b.0" dotted path);
  object -> V_DICT ordered dictionary, decimal -> V_NUM (new value type and float literal, write 3.14 / -9.8 directly), array -> list,
HMAC / PBKDF2 / SHA: sha1 sha256 sha512 (lowercase hex by default, "raw" gives raw bytes) hmac("sha256",key,msg)
  pbkdf2(pw,salt,iter,dklen,"sha256") all pure C, checked against RFC/Python vectors (incl. PBKDF2 4096 rounds);
  hex_encode hex_decode byte(s,i) chr(n) for binary protocols
float physics &amp; tick thread: V_NUM carries double; phys_now phys_vec phys_add phys_scale phys_dot phys_norm phys_gravity
  phys_spring phys_step phys_verlet phys_collide phys_energy cover semi-implicit Euler, Velocity Verlet, damped spring, 1-D elastic
  collision and energy; tick_start(Hz) starts a real pthread (clock_nanosleep absolute time), main loop calls tick_wait(ms) to
  fetch beats and advances physics itself, tick_count() / tick_stop() query and finish — the thread only times, never calls back
  into the interpreter, avoiding races
JPEG baseline encoder: jpeg_encode(rgb24,w,h[,quality]) does RGB->YCbCr, 4:2:0 subsampling, 8x8 FDCT, quality-scaled
  quantization, zigzag, standard Huffman entropy coding and 0xFF byte stuffing in pure C, producing a full JFIF;
  identify / djpeg / PIL; no libjpeg / libm
UDP: net_udp_bind net_udp_recvfrom net_udp_sendto net_poll (poll(2)), IPv4 dotted literals only
power: poweroff() no args, sync() then reboot(2) RB_POWER_OFF; reboot() uses RB_AUTOBOOT; any arg -> usage error 2;
  needs CAP_SYS_BOOT, without it reports EPERM honestly, never a "fake shutdown"
dnsdgh module: full dnsdgh; dnsdgh.serve("5353,5354", "8.8.8.8,1.1.1.1,114.114.114.114", 100, 1500)
  up to 4 UDP ports polled by net_poll at once; serve_tcp() handles RFC 1035 2-byte length-prefixed TCP DNS
  bridging: client packet forwarded verbatim upstream, response ID checked before relaying; multi-upstream failover,
  all-timeout returns a constructed SERVFAIL (RCODE=2), never hangs
  parsers: dns_id dns_flags dns_qname (label chain &amp; compression pointers) dns_qtype dns_qclass dns_servfail
  dns_info (returns a JSON object) dns_query probe
  upstreams accept IPv4 dotted literals only (ip:port allowed); builtins never call getaddrinfo, static glibc is Android-safe;
  examples/dnsdgh.dgh is the CLI entry; tests use three pure-dgh processes end-to-end
other low-level changes: + joining two byte strings now uses Str.n length, embedded \0 no longer truncated by C strings;
  lexer gained float literals (1.5 / -9.8 / 1e3) with A_NUM / T_NUM AST nodes shared by all three parse modes' primary();
  V_DICT / V_NUM entered the value system: v_copy / v_free / v_truthy / v_cstr / len() / at() / top-level echo / A_BIN all support them;
  17 examples, 10 runnable modules (incl. server.dgh v3.1 and dnsdgh.dgh); Makefile still cc -static src/dgh.c src/cmdpath.c, 0 NEEDED/INTERP
[9] Other builtins / CLI / Modes / Env / Diagnostics
output/eval: print(...) eval(src) len str int status() sleep(sec) exit(code) which(cmd)
cmd/process: run_command run_cammand system cd cwd kill(pid[,sig][,"--no-preserve-0"]) SIG* SIGKILL(pid) sigkill(pid) getpid geteuid
args/clock/text: getin() getin(i) getin("--flag,note") time() time(fmt) uname() getenv setenv | split slice trim starts_with
files: open(path,"w|a|r|rw|wr|r+|w+") is the only legal handle; read write(fd,str) write(fd,str,off) pure insert
  write(fd,str,off,oldlen) unequal-length replace findall at close; chaining open(p,"rw").write("x"), f.read(), f.findall(),
  f.close(); numeric fd / bare arg / already-closed -> usage error
fs: mkdir mkfile remove remove_dir(path[,0|"--no-preserve-root"]) exists is_dir file_size listdir mount umount
net (real sockets): net_listen(0=kernel assigned) net_port net_accept net_connect(ipv4) net_recv net_send closecodec/packing: b64enc b64dec b64valid b32enc b32dec b32valid; tarfile zipfile gzfile bz2file xzfile zfile(.Z) zstfile 7zfile rarfile
safety gates: kill(0,...) blocked by default -> "--no-preserve-0"; remove_dir("/") blocked -> "--no-preserve-root"; unknown option -> usage error 2
startup: make | ./dgh (REPL) | -e 'print(1)' | ./dgh examples/hello.dgh | script.dgh --trust --name=alice 7 (getin)
  | --login | --version | -v | -t | -P rd|pratt|alt | --n | -n | -- args
  -P rd = layered recursive descent (default) / pratt = binding-power table / alt = alternate per statement index, cross-checkable;
  everything after (including --n) goes to getin(); getin("--flag,note")->1/0 | --flag=value / --flag value -> string |
env: DGH_PATH DGH_MODULE_ROOT DGH_USB_ROOT DGH_NO_BANNER=1 DGH_NO_ECHO=1 DGH_NO_COLOR=1 DGH_NO_INIT=1 DGH_LOGIN_FILE
  DGH_TMPDIR DGH=1 (child processes) DGH_HTTP_ACCESS_LOG DGH_DNS_SERVER
diagnostics: syntax error (code 2) illegal char, unmatched parens, unterminated triple quote, unknown color, octal>255,
[10] v3 new: TLS certs / download / duo_download / server log &amp; Range
TLS (pure C ASN.1 DER / X.509 recursive descent, src/tls_cert.inc): tls_cert_parse(PEM text or raw DER) returns a dict,
  interoperating directly with json_parse / json_get / at()
  fields: version serial sig_alg sig_oid issuer subject not_before not_after pubkey_alg pubkey_oid pubkey_bits
  sha1_fingerprint sha256_fingerprint der_bytes is_ca extensions (each with oid/name/critical/bytes) san valid_now
  helpers: tls_cert_chain (split PEM bundle) tls_cert_fingerprint (sha1/sha256/sha512) tls_cert_pem_to_der /
  tls_cert_der_to_pem (round trip) tls_cert_check (really checks field completeness + validity period + basic constraints)
  e.g. let c = tls_cert_parse(open("cert.pem","r").read()); print(at(c,"subject"), at(c,"sha256_fingerprint"))
  tls_hello(host,port[,SNI]) really sends a TLS 1.2 ClientHello (server_name / signature_algorithms / supported_groups /
  ec_point_formats), reads back ServerHello and Certificate handshake messages, parses each cert in the chain, returns an object
  with server_hello / cipher / cert_count / certs; tests run a real openssl s_server -tls1_2, parsed subject and sha256
  fingerprint match openssl x509 verbatim
  verification (RSA/ECDSA bignum) is not in this version, tls_cert_check() does not pretend to verify signatures
download / duo_download (src/download.inc):
  download("http://127.0.0.1:8080/big.bin")              :@ saved as big.bin, returns byte count
  download("http://host/a.bin", "/tmp/save.bin")          :@ second arg is directly the save path
  download("http://host/a.bin", "out=/tmp/s.bin,timeout=8000")
  duo_download("http://host/big.bin", "out=/tmp/b.bin,threads=4")
  options: out= / --output= / -o, threads=1..16, timeout=, redirects=, range=start-end
  duo_download first sends Range: bytes=0-0 to probe size and Content-Range, then splits by threads, one real pthread per
  chunk (pthread_create + pwrite into a preallocated file), validates 206 and length per chunk, finally ftruncate to the
  received byte count; incomplete => explicit error, never a fake success; if server lacks Range support, honestly degrades
  to a single-threaded full download
  built-in pure C UDP DNS A query dns_resolve(), reads /etc/resolv.conf or DGH_DNS_SERVER, so hostname URLs work too,
  no glibc NSS / getaddrinfo; 0 fork/execve/popen, 0 libcurl / external SSL libs, just make on the phone
  https limit: really sends ClientHello and parses the server cert, but this version has no TLS record-layer encryption,
  application data cannot be decrypted, so it errors explicitly instead of pretending; use tls_hello() / tls_cert_parse() for certs
http_server module v3: the access log is now wired into the serve loop (old version only had the hs_access_log() formatter,
  printing zero lines while serving)
  every request prints one Common Log Format line to stdout; hs_set_log_file("access.log") also appends to a file;
  hs_log_text() / hs_log_count() read it back; DGH_HTTP_ACCESS_LOG env var passes the path across processes (setenv/getenv builtins)
  new Range support: GET with Range: bytes=a-b returns 206 + Content-Range + Accept-Ranges, exactly for duo_download chunks;
  respond_partial slices with slice(body,start,end+1) by byte length, \0 included
  closed loop: full http_server; http_server.hs_set_log_file("/tmp/access.log"); http_server.serve(8080,"/tmp/www",6),
  other process download() and duo_download(...,"threads=4"), 200000-byte file byte-identical; 6 log lines, 5 of them 206,
  4 lines of 50000 bytes each = 1 probe + 4 real thread chunks
install.sh: ./install.sh defaults to PREFIX=/usr/local; PREFIX=/data/local/tmp ./install.sh is the usual writable Android prefix</pre>
<footer>依据 spec.md / README.md · full http_server 的 serve() 真 TCP 实测 200 / 404 / 405</footer></main>
</body></html>
