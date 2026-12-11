<html lang="zh-CN"><head>
<meta charset="utf-8">
<title>dgh官方网站</title>
<style>body{margin:0;color:#2b1c3d;font:14px/1.7 sans-serif;background:radial-gradient(circle at 15% 5%,#ffd9ec,transparent 40%),radial-gradient(circle at 85% 20%,#e5daff,transparent 42%),linear-gradient(160deg,#fff8fc,#faf7ff,#fff9fc)}
body:before{content:"";position:fixed;inset:0;z-index:-1;background:radial-gradient(#ff8ec433 1px,transparent 1px) 0 0/24px 24px}
header{text-align:center;padding:10px;background:#fff9}
h1{text-align:center;font-size:clamp(32px,7vw,58px);margin:16px 0 8px;background:linear-gradient(100deg,#2b1c3d,#ff4f9a,#8b6cf0);background-clip:text;color:transparent}
.hero{text-align:center;padding:30px 0 22px}main{max-width:880px;margin:auto;padding:0 14px 40px}
.btn{position:relative;display:inline-block;margin:16px 0 0;padding:16px 42px;border-radius:99px;color:#fff;font-size:17px;text-decoration:none;background:linear-gradient(135deg,#ff4f9a,#ff7ab6,#ffa8cf);box-shadow:0 14px 32px #ff5fa255;overflow:hidden}
.btn:after{content:"";position:absolute;top:-60%;left:-40%;width:36%;height:220%;background:linear-gradient(90deg,transparent,#fff7,transparent);transform:rotate(22deg);animation:sh 3.6s infinite}@keyframes sh{0%,60%{left:-40%}100%{left:140%}}
h2{border-bottom:1px solid #f0d8e8;padding-bottom:6px}
pre{padding:14px;white-space:pre-wrap;word-break:break-word;background:#20162f;color:#efe6f7;border-radius:12px;font:12px/1.7 monospace}
footer{text-align:center;color:#9b8aa8;font-size:12px;padding:24px 0}</style>
</head><body>
<header><b>dgh官方网站</b><small>DGH LANGUAGE · OFFICIAL SITE · dgh-GNU 10.0</small></header>
<main><div class=hero><span class=k>✦ THE OFFICIAL HOME OF DGH ✦</span><h1>dgh官方网站</h1>
<p>纯 C99 静态链接脚本语言：真 socket、真 syscall、真 usbfs 刷机协议，自带模块与交替解析器，不依赖 shell、不 dlopen。</p>
<a class=btn id=dl href="https://hunyuan-prod-1258344703.cos.ap-guangzhou.myqcloud.com/artifacts/1080/ce302cdc57504462a8661aa1147b32a7/0RfHTAOHgrA/task-c7923c6b12f9cea9b28bdf906cca59d1/dgh-language.tar.xz?q-sign-algorithm=sha1&q-ak=AKIDwrkwugEXbQ0MTLxTwBCzYu1tYzDE2tWu&q-sign-time=1796979600%3B2660979600&q-key-time=1796979600%3B2660979600&q-header-list=host&q-url-param-list=&q-signature=a13d9a2975c4875010ff653b09979a701c771992">↓ 下载源码</a>
<p class=hint>点击跳转到新版 dgh-language.tar.xz 源码直链</p></div>
<h2>语法总览 · 全部形态与变体（spec.md v1）</h2>
<pre>【1】词法 / 注释 / 记号 / glob
ident := [A-Za-z_][A-Za-z0-9_/-]*  (= 不是续字符,x=1 切成赋值)
整数 digit+ | 浮点 1.5 / -9.8 / 1e3 (T_NUM / A_NUM) | 布尔 true false | 自身pid $$ | 变量 $name ${name}
字符串 4 种: "…" '…' """…""" '''…'''
关键字: let fn def for in do done if then else fi while return true false full iull import from
符号: ( ) { } , ; . : = == != &lt; > &lt;= >= + - * / % &amp;&amp; || ! |
【2】字符串 / 转义 / 颜色 / NULL
print("""跨行 "引号" '和' 换行都原样;只有连续三个同类引号收尾""")   print('''三单引号同理''')
转义: \n \t \r \a \b \f \v \e \E \\ \" \' \$ \xHH(1~2位) \NNN(≤255) \0 \uXXXX(代理对)
颜色: \c[31m \c[0m \c[1;32m \c[red] \c[reset] \c[bold] \c[#ff0000] \c[bg:blue];\C/\color/\colour同义;裸\c=reset;\e[31m/\x1b[31m 等价;DGH_NO_COLOR=1 剥离
独立词 NULL→一个 0x00 字节(仅字面量含三引号);\$(id) 不执行;未闭合三引号报「三引号字符串未闭合」
【3】变量 / 插值 / 表达式 / 值体系
插值: $name ${name}→值, $$→pid, \$→字面$, 孤立$→字面$, $(命令)→stdout(输出是合法 dgh 源码则执行);括号嵌套≤8;\$(id) 不执行
优先级(低→高): || < | < && < == != < > <= >= < + - < * / % < ! 一元- ( )
glob /* /etc/* *.txt ? [abc] [a-z] ** 仅句首/(/,/|后,字符串/注释/乘除不展开
值: null int·bool num(double) dict(有序键值) str(含\0) file module fn list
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
postfix := primary { "." ident | "(" [ arglist ] ")" }     arglist := expr { "," expr }
primary := integer | num | self_pid | varref | string | "true" | "false" | ident | "(" expr ")" | "-" unary | "!" unary
expr := or_expr     or_expr := pipe_expr { "||" pipe_expr }
pipe_expr := and_expr { "|" and_expr }        (* shell 管道,左结合 *)
and_expr := cmp_expr { "&amp;&amp;" cmp_expr }
cmp_expr := add_expr { ("=="|"!="|"&lt;"|">"|"&lt;="|">=") add_expr }
add_expr := mul_expr { ("+"|"-") mul_expr }    mul_expr := unary { ("*"|"/"|"%") unary }【5】if / for / fn / def / return / exit 全部变体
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
print("40+2") | eval(pipe)                     :@ 无参=左侧文本本身是命令串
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
【9】其余内建 / 启动参数 / 环境 / 诊断
-P rd|pratt|alt|--n|-n;环境 DGH_PATH DGH_MODULE_ROOT DGH_USB_ROOT DGH_NO_ECHO=1
输出/求值: print(...) eval(源码) len str int status() sleep(sec) exit(码) which(cmd)
命令/进程: run_command run_cammand system cd cwd kill(pid[,sig][,"--no-preserve-0"]) SIG* SIGKILL(pid) sigkill(pid) getpid geteuid
文件: open(path,"w|a|r|rw|wr|r+|w+") 唯一合法句柄;read write(fd,str) write(fd,str,off)纯插入 write(fd,str,off,oldlen)不等长替换 findall at close;接龙 open(p,"rw").write("x")、f.read()、f.findall()、f.close();数字fd/裸参数/已close 一律用法错</pre>
<footer>依据 spec.md / README.md · full http_server 的 serve() 真 TCP 实测 200 / 404 / 405</footer></main>
</body></html>
unary := ("!"|"-") unary | primary             block := { stmt_sep | stmt }
歧义消解: = → assign_stmt;( 或 . → postfix;;/NL/EOF/)/,/then/else/fi/done/} → expr_stmt;其它 → bare_cmd
