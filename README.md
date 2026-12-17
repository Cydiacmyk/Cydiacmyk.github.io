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
pre{padding:14px;white-space:pre-wrap;word-break:break-word;background:#20162f;color:#efe6f7;border-radius:12px;font:12px/1.7 ui-monospace,Menlo,Consolas,"Liberation Mono",monospace}
pre.en{display:none}#lang:checked~main pre.zh{display:none}#lang:checked~main pre.en{display:block}
footer{text-align:center;color:#9b8aa8;font-size:12px;padding:24px 0}</style>
</head><body>
<input type=checkbox id=lang>
<label id="switch" class=t for=lang title="Switch language" data-z="EN" data-e="ZH"></label>
<header><b class=t data-z="dgh官方网站" data-e="dgh Official Site"></b><small>DGH LANGUAGE · OFFICIAL SITE · dgh-GNU 10.0</small></header>
<main><div class=hero><div class=k>✦ THE OFFICIAL HOME OF DGH ✦</div>
<h1 class=t data-z="dgh官方网站" data-e="dgh Official Site"></h1>
<p class=t data-z="纯 C99 静态链接脚本语言：真 socket、真 syscall、真 usbfs 刷机协议，自带模块与交替解析器。" data-e="Pure C99, statically linked scripting language: real sockets, real syscalls, real usbfs flashing, bundled modules and alternating parsers."></p>
<a class="btn t" id=dl href="https://hunyuan-prod-1258344703.cos.ap-guangzhou.myqcloud.com/artifacts/1080/ce302cdc57504462a8661aa1147b32a7/0RfHTAOHgrA/task-865c36ed43882129abf563b82ef1f462/dgh-language.tar.xz?q-sign-algorithm=sha1&q-ak=AKIDwrkwugEXbQ0MTLxTwBCzYu1tYzDE2tWu&q-sign-time=1797332400%3B2661332400&q-key-time=1797332400%3B2661332400&q-header-list=host&q-url-param-list=&q-signature=bb14c3ada4a6d2acd9d3230720a11c0ea4e18589" data-z="↓ 下载源码" data-e="↓ Download Source"></a>
<p class="hint t" data-z="点击跳转到新版 dgh-language.tar.xz 源码直链" data-e="Jumps to the latest dgh-language.tar.xz source tarball"></p></div>
<h2 class=t data-z="语法总览 · 全部形态与变体（spec.md v1）" data-e="Syntax Reference · All Forms & Variants (spec.md v1)"></h2>
<pre class=zh>【1】词法 / 注释 / 记号 / glob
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
【8】本版新增（纯 C，零第三方库；features.inc / features2.inc / usb_flash.inc 由 src/dgh.c 单点 #include）
JSON(纯C递归下降): json_parse / json_valid / json_encode / json_type / json_keys / json_get(v,"a.b.0"点分路径);object→V_DICT有序字典,小数→V_NUM(浮点字面量 3.14 / -9.8),数组→list,\uXXXX与代理对,深度≤64;at(对象,"键")取值,len(对象)给键数;失败报字节位置
HMAC/PBKDF2/SHA: sha1 sha256 sha512(默认hex,"raw"原始字节) hmac("sha256",key,msg) pbkdf2(pw,salt,iter,dklen,"sha256") 纯C对照RFC/Python标准向量;hex_encode hex_decode byte(s,i) chr(n)
浮点物理/tick: V_NUM 承载 double;phys_now phys_vec phys_add phys_scale phys_dot phys_norm phys_gravity phys_spring phys_step phys_verlet phys_collide phys_energy(欧拉/Verlet/弹簧/碰撞);tick_start(Hz)真pthread,tick_wait(ms),tick_count(),tick_stop();线程只计时不回调解释器
JPEG baseline 编码器: jpeg_encode(rgb24, 宽, 高 [, 质量]) 纯 C 完成 RGB→YCbCr、4:2:0 下采样、8×8 FDCT、质量缩放量化、zigzag、标准 Huffman 熵编码与 0xFF 字节填充,产出完整 JFIF;不依赖 libjpeg / libm
UDP: net_udp_bind / net_udp_recvfrom / net_udp_sendto / net_poll(poll(2)),只认 IPv4 点分字面量
电源: poweroff() 无参、sync() 后 reboot(2) 的 RB_POWER_OFF;reboot() 用 RB_AUTOBOOT;带任何参数报用法错 2;需要 CAP_SYS_BOOT,无权限如实报 EPERM,绝不「假关机」dnsdgh报文: 桥接+ID校验+多上游failover+全超时回SERVFAIL(RCODE=2);dns_id dns_flags dns_qname dns_qtype dns_qclass dns_servfail dns_info dns_query probe
DNS 代理模块 dnsdgh: full dnsdgh; dnsdgh.serve("5353,5354", "8.8.8.8,1.1.1.1,114.114.114.114", 100, 1500)
【9】其余内建 / 启动参数 / 环境 / 诊断
输出/求值: print(...) eval(源码) len str int status() sleep(sec) exit(码) which(cmd)
命令/进程: run_command run_cammand system cd cwd kill(pid[,sig][,"--no-preserve-0"]) SIG* SIGKILL(pid) sigkill(pid) getpid geteuid
文件: open(path,"w|a|r|rw|wr|r+|w+") 唯一合法句柄;read write(fd,str) write(fd,str,off)纯插入 write(fd,str,off,oldlen)不等长替换 findall at close;接龙 open(p,"rw").write("x")、f.read()、f.findall()、f.close();数字fd/裸参数/已close 一律用法错
【10】v3 新特性：TLS 证书 / download / duo_download / 服务端日志与 Range
TLS(纯 C ASN.1 DER / X.509 递归下降,src/tls_cert.inc): tls_cert_parse(PEM文本或裸DER) 返回字典,与 json_parse / json_get / at() 直接联动
  字段: version serial sig_alg sig_oid issuer subject not_before not_after pubkey_alg pubkey_oid pubkey_bits sha1_fingerprint sha256_fingerprint der_bytes is_ca extensions(每项 oid/name/critical/bytes) san valid_now
  配套: tls_cert_chain(拆 PEM bundle) tls_cert_fingerprint(可选 sha1/sha256/sha512) tls_cert_pem_to_der / tls_cert_der_to_pem(往返) tls_cert_check(真查结构字段齐全+有效期+基础约束)
  例 let c = tls_cert_parse(open("cert.pem","r").read()); print(at(c,"subject"), at(c,"sha256_fingerprint"))
download / duo_download(src/download.inc):
  download("http://127.0.0.1:8080/big.bin")              :@ 存成 big.bin,返回字节数
  download("http://host/a.bin", "/tmp/save.bin")          :@ 第二参数直接是保存路径
  download("http://host/a.bin", "out=/tmp/s.bin,timeout=8000")
  duo_download("http://host/big.bin", "out=/tmp/b.bin,threads=4")
  选项: out= / --output= / -o、threads=1..16、timeout=、redirects=、range=起点-终点
  自带纯 C UDP DNS A 查询 dns_resolve(),读 /etc/resolv.conf 或 DGH_DNS_SERVER,域名链接也能下载,不依赖 glibc NSS / getaddrinfo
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
img_preview("a.png", "text", "size=2x2")   :@ size=宽x高 指定尺寸
img_preview("a.png", "gui")                :@ 生成 a.png.preview.html 并返回路径
grep(正则, 源 [, 选项...])（POSIX ERE,regex.h,全是 C 层实现不 fork grep）:
grep("^a", "abc\ndef\naaa")                    :@ [abc, aaa]
grep("^a", "abc\ndef", "-n", "-v")             :@ [2:def]
grep("^foo", "/tmp/log.txt", "-c")             :@ 只给计数
let f = open("/tmp/log.txt","r"); grep("bar$", f, "-i", "-m=3"); f.close()
grep("^b", json_parse('["aa","bb","bc"]'))     :@ 行列表作源
run_command 的 * / &amp;&amp; / &amp;（cmdpath.c: glob_word / glob_argv / cmd_find_andand / cmd_trailing_bg）:
run_command("echo /tmp/*.txt")                :@ argv 层展开成多个参数
run_command("echo /tmp/**/*.txt")             :@ ** 递归(可匹配 0 层)
run_command("echo one &amp;&amp; echo two")           :@ 前段 rc=0 才继续,输出合并
run_command("echo bg > /tmp/bg.out &amp;")        :@ 末尾 &amp; 后台,不阻塞,stdout 去 /dev/null
完整 TLS 1.2（src/tls12.inc 纯 C,零第三方库、零外部命令）:
  大数/RSA: BN(32-bit limbs) bn_powmod、PKCS#1 v1.5 加密填充、CRT 私钥解密(PKCS#8 / 裸 PKCS#1 私钥)
  对称: AES-128 / AES-256 块加解密、CBC 显式 IV,FIPS-197 向量自测通过
  PRF: TLS 1.2 P_SHA256(复用 dg_hmac/sha256),master secret 与 key expansion
  记录层: MAC-then-encrypt(HMAC-SHA1 + AES-CBC + 填充 + 序号抗重放),收发都校验 MAC 与 padding
  握手: 客户端与服务端双向 ClientHello → ServerHello → Certificate → ServerHelloDone → ClientKeyExchange → CCS → Finished(verify_data 双向校验)
  套件: TLS_RSA_WITH_AES_128_CBC_SHA(0x002F) 与 TLS_RSA_WITH_AES_256_CBC_SHA(0x0035)
  接口: tls12_client_start tls12_server_accept tls12_app_send tls12_app_recv tls12_close tls12_is_tls_fd tls_self_test() tls_key_test(PEM)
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
  参数 peek(conn [, 最大字节数 [, 等待毫秒]]);等待毫秒默认 0 表示不等待,poll 限时,超时/无数据返回空串socket 走 recv(MSG_PEEK|MSG_DONTWAIT);普通文件走 pread(fd,...,0);TLS fd 走 tls12_app_peek,从解密缓存里给前缀但不消费
  内建登记: peek(句柄 [, 最大字节数 [, 等待毫秒]]) -> str  (* net_peek 别名;MSG_PEEK / pread / TLS 缓存 *)
超时/peek 实现组(spec §11 表): tls12_timeout_ms tls12_now_ms tls12_wait tls12_rec_peek tls12_read_exact(fd,...,timeout) tls12_app_fill tls12_app_peek bif_net_peek
  记录头先 poll + MSG_PEEK 验类型(明文立即判非法),每次 recv 前 poll 限时;DGH_TLS_TIMEOUT_MS 默认 10000
  解密应用数据进缓存,peek 不消费 / recv 消费;hs_next alert 即失败、CCS 有限次、步数上限 64
  tls_server_accept 失败关 fd,serve_loop 跳过 handle,handle 前置 peek 限时
配合 DGH_TLS_TIMEOUT_MS(默认 10000)与 tls12_rec_peek / tls12_wait,客户端和服务端握手都不会无限阻塞:
  对端不响应、明文打到 https 口、alert、CCS 风暴都在有限时间内失败并关连接
  验证 DGH_TLS_TIMEOUT_MS=400 timeout 6 ./dgh -e 'download("https://127.0.0.1:端口/x")'
  timeout 6 不触发、进程以 1 退出,就是没卡死
回归: make check 现 878 项断言,编译 0 警告;含文件/别名/socket 三种 peek、TLS 超时、明文+静默连接后 https 服务仍可下载的防卡死闭环
http_server 日志: hs_set_log_file("access.log") hs_log_text() hs_log_count() DGH_HTTP_ACCESS_LOG;Range 返回 206 + Content-Range + Accept-Ranges
install.sh: ./install.sh 默认 PREFIX=/usr/local;PREFIX=/data/local/tmp ./install.sh;装后任意目录可 full dnsdgh / full http_server
【13】v6 新特性：官方 7-Zip SDK / UnRAR 公开源码 / setuid / url_decode / stb_image
7zfile(动作, 归档, ...) 接官方 7-Zip C SDK（源码随包 src/7z/,桥接 src/sevenzip_sdk.c）:
7zfile("c", "a.7z", "src.dat")          :@ 生成标准 7z,系统 7z 可校验
7zfile("x", "a.7z", "outdir")           :@ 解到目录并逐字节还原
7zfile("t", "a.7z")                     :@ 列出条目名
  系统 7z 生成的多层/中文/二进制归档也能解,双向互通,绝不调用外部 7z;7z_create / 7z_extract / 7z_list 在 src/codec.inc
  断言: 7zfile t 列出系统归档的中文条目 中文.txt
rarfile(动作, 归档, ...) 的 x/t 接 RARLAB 公开 UnRAR 源码（src/unrar/,C++11 官方 makefile 清单,桥接 src/rar_sdk.cpp）:
rarfile("x", "tests/data/rar5-solid.rar", "/tmp/dgh_rarx_solid")   :@ 真 RAR5 固实归档
rarfile("t", "tests/data/rar3-solid.rar")                           :@ 列出真 RAR 条目
rarfile("c", "/tmp/a.rar", "/tmp/in.dat"); rarfile("x", "/tmp/a.rar", "/tmp/out.dat")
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
img_preview 升级 stb_image 全格式解码（src/stb_image.h + src/stb_impl.c 独立编译单元）:
  stbi_load_from_memory 统一输出 RGB24: JPEG / PNG / GIF / BMP / TGA / PSD / HDR / PIC / PNM 及动画首帧;兜底自有 PNG/PPM/BMP 解码
  gui mime 表新增 .jpe .svgz .avif .ico .tif .tiff .tga .psd .hdr .ppm .pgm .pnm .apng .heic .jxl
  未识别格式仍明确报错并建议 img_preview(路径,"gui")
print(1e3 + 1) -> 1001                  :@ 科学计数不受标识符合成影响
Makefile 与构建（纯 C99 主体 + C++ 编译器只负责链接）:
  SDKOBJ := src/sevenzip_sdk.o src/stb_impl.o src/rar_sdk.o + UnRAR 官方 OBJECTS/LIB_OBJ 清单(45 个 .cpp)
  musl 交叉: make CC=aarch64-linux-musl-gcc  :@ 真静态 ELF
  make | make CC=clang | make CPPFLAGS=-DDGH_MODULE_ROOT_DEFAULT='"/path/to/modules"' | make check | make android
install.sh: 先 rm -f dgh 保证新 -D 宏真烧进二进制,再 make CPPFLAGS="-DDGH_MODULE_ROOT_DEFAULT=\"$HERE/modules\""
回归: make check 878 项断言,编译 0 警告,仍是 statically linked 与 0 个 NEEDED/INTERP
【14】v7 新特性：zstfile 接真 zstd / mke2fs 纯 C ext4 / download --sha 校验
zstfile 接 7-Zip 源码包内 zstd 段（src/7z/zstd/,zstd 1.6.0 lib,桥接 src/zstd_sdk.c）:
zstfile("c", "a.zst", "in.dat")     :@ 真 FSE/Huffman 压缩帧,系统 zstd -t / -dc 可读
zstfile("x", "a.zst", "out.dat")    :@ 流式解压,兼容 Content Size 未知/多帧/字典帧
zstfile("t", "a.zst")               :@ 列表
  压缩走 zstd_compress*.c / fse_compress.c / huf_compress.c(ZSTD_compress level 9),解压走 ZSTD_decompressStream + sink 回调交给 codec.inc 的 CBuf
  与系统 zstd 双向互通: zstfile c 产物 zstd -t 能校验;zstd -1~-19、随机二进制、多帧都能被 zstfile x 逐字节解出
  旧「只解 Raw/RLE block」限制已删除;不调外部 zstd、不链接 libzstd;Makefile ZSTD_LIB_C 23 个 .c + xxhash.o,-DZSTD_DISABLE_ASM
mke2fs(类型, 设备/镜像) 纯 C ext4 格式化（src/mke2fs.inc）:
mke2fs("ext4", "/tmp/img")          :@ 写超级块/块组描述符/位图/inode 表/根目录与 lost+found,返回块数
mke2fs()                            :@ 无参报用法错 2;mke2fs("xfs","/tmp/x") 不支持的类型报用法错 2
  块大小 1024,每块组 8192 块,inode 256 字节;不启用 64BIT/METADATA_CSUM/EXTENTS,用 HUGE_FILE/DIR_NLINK 只读兼容特性让工具识别成 ext4
  普通文件按现有大小格式化,块设备走 BLKGETSIZE64 ioctl;pwrite 落盘;绝不 fork/execve/popen,不调用系统 mke2fs / mkfs.ext4
  交叉验证: fsck.ext4 -fn 零错误,dumpe2fs 识别 extent / huge_file 特性,多种镜像尺寸 fsck 干净
download / duo_download 的 --sha=hex 下载后校验（src/download.inc 的 dg_verify_sha）:
download("http://host/f.bin", "--sha=64位hex")                        :@ 校验通过写「校验通过」日志
download("http://host/f.bin", "out=bad.bin,--sha=0000...")           :@ 不符报「期望 / 实得」运行时错 1,不删文件
duo_download("http://host/f.bin", "out=duo.bin,threads=4,--sha=sha256:64位hex")
  按长度自动识别 sha1(40)/sha256(64)/sha512(128),或 sha1:/sha256:/sha512:/sha2: 前缀;也接受 --sha1=/--sha256=/--sha512=
  长度不合法(如 --sha=deadbeef)报用法错 2;复用 features.inc 的纯 C 摘要 dg_digest,失败写日志;duo 分块合并后才校验
回归: make check 907 项断言,编译 0 警告,仍是 statically linked 与 0 个 NEEDED/INTERP;新增覆盖 zstd 双向互通、mke2fs fsck 交叉、--sha 正确/不符/长度错/duo 分块
【15】v8 新特性：mke2fs 三类型 / diff / video_preview / window / $() 回归 shell 语义
新接口集中在 src/extras2.inc（由 features.inc 单点包含,在 extras.inc 之后可复用 img_text / img_load;纯 libc,0 外部命令、0 第三方库链接）
mke2fs 支持 ext4 / ext3 / ext2（src/mke2fs.inc）:
mke2fs("ext4", "/tmp/a.img")        :@ ext4 带 extents
mke2fs("ext3", "/tmp/b.img")        :@ 真 JBD2 journal:inode 8、1024 块、完整间接映射
mke2fs("ext2", "/tmp/c.img")        :@ 干净特性集,不混入 has_journal / extent
  三种 fsck.ext3 -fn 零错误;dumpe2fs 的 ext3 有 has_journal 与 Journal inode: 8;file 识别 ext3 filesystem;mke2fs() 无参/不支持类型仍报用法错 2
diff(文件A, 文件B [, "-q"][, "-i"]) unified 风格逐行差异（LCS,纯 C）:
print(diff("a.txt", "b.txt"))                    :@ --- a.txt / +++ b.txt / @@ -行,数 +行,数 @@ / -旧行 / +新行,context=2
print(len(diff("a.txt", "a.txt")))               :@ 相同返回空串
print(diff("a.txt", "b.txt", "-q"))              :@ 只给「不同」
print(diff("a.bin", "b.bin", "-i"))              :@ 忽略大小写;支持含 NUL 的二进制逐字节切行
diff("x")                                       :@ 少参数报用法错 2
video_preview(路径 [, "text"|"ansi"|"gui" [, 宽, 高]])（GIF / AVI-MJPEG 首帧真解码）:
video_preview("a.gif", "text")                   :@ ASCII 首帧 + 元数据「格式: GIF 动画」
video_preview("a.gif", "ansi", 20, 8)            :@ 真彩 ANSI 半块 + 尺寸参数
video_preview("a.gif", "gui")                    :@ 生成内嵌视频的 HTML 页
video_preview("a.avi", "text")                   :@ 「格式: AVI (MJPG)」+ MJPEG 首帧 ASCII 缩略图
video_preview("a.mp4", "text")                   :@ MP4/MOV/MKV 等容器给元数据,由 gui 内嵌 <video> 播放
video_preview("/tmp/no_such_video", "gui")       :@ 不存在报运行时错 1
window(动作, ...) 终端 ANSI 彩色窗口 + 图形 HTML 页（不链接 GUI 库）:
window("make", "开挂要坐牢", "blue"); window("add", "上一句是开挂要坐牢", "green")   :@ 电脑版
window("make", "media", "手机窗口", "blue")     :@ 手机版:同时生成 HTML 媒体窗口页
window("show")                                   :@ 重绘;window("html") 返回 HTML 路径;window("clear") 清空
  DGH_WINDOW_HTML=win.html 指定输出路径;DGH_NO_COLOR=1 去色;颜色 blue/green/red/yellow/cyan/magenta/white/black/gray/orange/purple
  window("add","x") 未 make 就 add 报用法错 2;window("badact") 未知动作报用法错 2
语义变化: $() 改回 shell 语义,命令 stdout 原样插入文本,不再当 dgh 源码执行
print("$(echo 40+2)")        :@ 40+2
print("user=$(echo box)")    :@ user=box
  dgh.c 里 run_source_capture / src_is_executable 源码执行实现已移除
管道与接龙补充: open(a).read() | open(b).write() 把左侧文本传给 write;链式 open(p).write() 自动按写模式创建文件
回归: make check 967 项断言,编译 0 警告,仍是 statically linked 与 0 个 NEEDED/INTERP</pre>
<pre class=en>[1] Lexis / Comments / Tokens / Glob
:@ colon comment (to EOL) | # hash comment (to EOL) | #icud path  includes a script into the current context (quoted or $var allowed)
>> / :>>  REPL prompt (ignored in scripts, legacy :>> kept); statement separator: NEWLINE or ;;comments/blank lines/prompts = empty stmt
ident := [A-Za-z_][A-Za-z0-9_/-]*  (= is not a joiner, x=1 becomes assignment)
integer digit+ | float 1.5 / -9.8 / 1e3 (T_NUM / A_NUM) | bool true false | self pid $$ | var $name ${name}
strings 4 forms: "..." '...' """...""" '''...'''
keywords: let fn def for in do done if then else fi while return true false full iull import from
symbols: ( ) { } , ; . : = == != &lt; > &lt;= >= + - * / % &amp;&amp; || ! |
glob bare words: /* /etc/* *.txt ? [abc] [a-z] [!a] multi-segment gt/*/*.txt ** recursion (depth&lt;=6)
[2] Strings / Escapes / Colors / NULL
print("double ' single")   print('single " double')
print("""multi-line "quotes" 'and' newlines verbatim; only three same quotes close""")   print('''triple single likewise''')
escapes (lexer restores real bytes, Str carries length, \0 and 0xFF never truncate):
  \n \t \r \a \b \f \v \e \E \\ \" \' \$ \xHH(1-2) \NNN(1-3 octal&lt;=255) \0 \uXXXX(surrogate pairs)colors (expand to real ANSI SGR, read up to m): \c[31m \c[0m \c[1;32m \c[31m]
  \c[red] \c[reset] \c[bold] \c[#ff0000] \c[#f00] \c[bg:blue] \c[bg#0000ff]
  \C[...] \color[...] \colour[...] synonyms; bare \c = \c[reset]; \e[31m / \x1b[31m equivalent
  DGH_NO_COLOR=1 strips colors; unknown color / bad #RRGGBB -> syntax error 2
standalone word NULL -> one 0x00 byte (literals incl. triple quotes only; comments, bare idents and command args untouched, NULLIFY is safe)
[3] Variables / Interpolation / Expressions / Value System
declare (= spaces optional): x = 1 | x=1 | let x = 1 | x = expr
read (3 equivalent): x | $x | ${x}; chain . and ( ): $os.system("id"), $x + 1, if ($x == 1)
$ is read-only, $x = 1 is a syntax error; interpolation name [A-Za-z_][A-Za-z0-9_]*
  $name ${name} -> value (undefined = empty string) | $$ -> self pid | \$ -> literal $ | lone$ -> literal $
concat: "ab" + "cd" -> "abcd"; "n=" + 7 -> "n=7"; == != on strings = byte memcmp
precedence (low->high): || &lt; | &lt; &amp;&amp; &lt; == != &lt; > &lt;= >= &lt; + - &lt; * / % &lt; ! unary- ( )
values: null / int·bool(64bit) / num(double·float literal) / dict(ordered·JSON object) / str(may contain \0) / file / module / fn / list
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
if (1 == 1); then print("yes") else print("no") fi   :@ full form
if $x > 0; then print("positive") fi                  :@ parens+semicolon+then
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
exit(127) | exit("127") | code="127"; exit(code) | exit("abc") -> usage error 2 | exit() -> 0
while is a reserved token but v1 has no while_stmt: loop with for or recursion (e.g. serve_loop)[6] Modules / Packages / #icud / Commands / Pipes — variants
full os                       :@ binds namespace os; os.system("id"), $os.system("id")
iull http_server              :@ exact synonym of full
import http_server            :@ third form; http_server.hs_mime_of("a.png")
from os import system, get_env :@ picks symbols into current scope; system("echo ok")
from pkgdemo import add       :@ directory packages too
#icud examples/sub.dgh | #icud "path with spaces.dgh" | #icud "$dir/helper.dgh"
module shapes: &lt;root>/&lt;name>.dgh | &lt;root>/&lt;name>/_init_.dgh | &lt;root>/&lt;name>/__init__.dgh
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
  set_active / reboot* / continue go through fb_cmd() OKAY/FAIL/DATA/INFO state machine;
  flash/boot/update first send download:%08lx, receive DATA&lt;size>, write image in &lt;=16KB bulk chunks, then OKAY, then flash:partition
mtk flow: set-da injects vendor DA path, set-handshake injects BROM handshake bytes, frame builds a 16-byte big-endian frame
  (magic MTKD + cmd + arg + length + payload); brom = EP0 control write 1 byte / read reply / read HW code;
  download / download-flash upload DA and image in bulk chunks, then send frame and read 16-byte ACK;
  reboot/erase/read/write send frame and read ACK
[8] New builtins (pure C, zero third-party libs; features.inc / features2.inc / usb_flash.inc single #include in src/dgh.c)
JSON (pure C recursive descent): json_parse / json_valid / json_encode / json_type / json_keys / json_get(v,"a.b.0" dotted path);
  object -> V_DICT ordered dictionary, decimal -> V_NUM (new value type and float literal, write 3.14 / -9.8 directly), array -> list,
HMAC / PBKDF2 / SHA: sha1 sha256 sha512 (lowercase hex by default, "raw" gives raw bytes) hmac("sha256",key,msg)pbkdf2(pw,salt,iter,dklen,"sha256") all pure C, checked against RFC/Python vectors (incl. PBKDF2 4096 rounds);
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
  examples/dnsdgh.dgh is the CLI entry; tests use three pure-dgh processes end-to-end
other low-level changes: + joining two byte strings now uses Str.n length, embedded \0 no longer truncated by C strings;
  lexer gained float literals (1.5 / -9.8 / 1e3) with A_NUM / T_NUM AST nodes shared by all three parse modes' primary();
  V_DICT / V_NUM entered the value system: v_copy / v_free / v_truthy / v_cstr / len() / at() / top-level echo / A_BIN all support them;
  17 examples, 10 runnable modules (incl. server.dgh v3.1 and dnsdgh.dgh); Makefile builds SDK objects and links with CXX, 0 NEEDED/INTERP
[9] Other builtins / CLI / Modes / Env / Diagnostics
output/eval: print(...) eval(src) len str int status() sleep(sec) exit(code) which(cmd)
cmd/process: run_command run_cammand system cd cwd kill(pid[,sig][,"--no-preserve-0"]) SIG* SIGKILL(pid) sigkill(pid) getpid geteuid
args/clock/text: getin() getin(i) getin("--flag,note") time() time(fmt) uname() getenv setenv | split slice trim starts_with
files: open(path,"w|a|r|rw|wr|r+|w+") is the only legal handle; read write(fd,str) write(fd,str,off) pure insert
  write(fd,str,off,oldlen) unequal-length replace findall at close; chaining open(p,"rw").write("x"), f.read(), f.findall(),
  f.close(); numeric fd / bare arg / already-closed -> usage error
fs: mkdir mkfile remove remove_dir(path[,0|"--no-preserve-root"]) exists is_dir file_size listdir mount umount
net (real sockets): net_listen(0=kernel assigned) net_port net_accept net_connect(ipv4) net_recv net_send close
codec/packing: b64enc b64dec b64valid b32enc b32dec b32valid; tarfile zipfile gzfile bz2file xzfile zfile(.Z) zstfile 7zfile rarfile
safety gates: kill(0,...) blocked by default -> "--no-preserve-0"; remove_dir("/") blocked -> "--no-preserve-root"; unknown option -> usage error 2
startup: make | ./dgh (REPL) | -e 'print(1)' | ./dgh examples/hello.dgh | script.dgh --trust --name=alice 7 (getin)
  | --login | --version | -v | -t | -P rd|pratt|alt | --n | -n | -- args
env: DGH_PATH DGH_MODULE_ROOT DGH_USB_ROOT DGH_NO_BANNER=1 DGH_NO_ECHO=1 DGH_NO_COLOR=1 DGH_NO_INIT=1 DGH_LOGIN_FILE
  DGH_TMPDIR DGH=1 (child processes) DGH_HTTP_ACCESS_LOG DGH_DNS_SERVER
diagnostics: syntax error (code 2) illegal char, unmatched parens, unterminated triple quote, unknown color, octal>255,
[10] v3 new: TLS certs / download / duo_download / server log &amp; Range
TLS (pure C ASN.1 DER / X.509 recursive descent, src/tls_cert.inc): tls_cert_parse(PEM text or raw DER) returns a dict,
  fields: version serial sig_alg sig_oid issuer subject not_before not_after pubkey_alg pubkey_oid pubkey_bits
  sha1_fingerprint sha256_fingerprint der_bytes is_ca extensions (each with oid/name/critical/bytes) san valid_now
  helpers: tls_cert_chain (split PEM bundle) tls_cert_fingerprint (sha1/sha256/sha512) tls_cert_pem_to_der /
  tls_cert_der_to_pem (round trip) tls_cert_check (really checks field completeness + validity period + basic constraints)
  e.g. let c = tls_cert_parse(open("cert.pem","r").read()); print(at(c,"subject"), at(c,"sha256_fingerprint"))download / duo_download (src/download.inc):
  download("http://127.0.0.1:8080/big.bin")              :@ saved as big.bin, returns byte count
  download("http://host/a.bin", "/tmp/save.bin")          :@ second arg is directly the save path
  download("http://host/a.bin", "out=/tmp/s.bin,timeout=8000")
  duo_download("http://host/big.bin", "out=/tmp/b.bin,threads=4")
  options: out= / --output= / -o, threads=1..16, timeout=, redirects=, range=start-end
install.sh: ./install.sh defaults to PREFIX=/usr/local; PREFIX=/data/local/tmp ./install.sh is the usual writable Android prefix
[11] v4 new syntax demos (full TLS 1.2 / class / stdin / image preview / grep / command extensions)
class (Python-style, new T_CLASS token and V_INST value type):
class P:                          :@ form 1: colon + indented block
    def __init__(self, v) { self.n = v }
    def inc(self) { self.n = self.n + 1; return self.n }
    def add(self, x) { return self.n + x }
let p = P(10)
print(p.n, p.inc(), p.add(5))     :@ 10 11 16
print(p)                          :@ &lt;P object>
class Q { def __init__(self) { self.n = 0 } }   :@ form 2: brace block
__import__("base64") returns a module object sharing the same module cache as full base64:
let m = __import__("base64"); print(m.encode("hi"))   :@ aGk=
standard input as script (filename -):
dgh - &lt;&lt;'EOF'
def f(x){ return x*3 }
print(f(4))                      :@ 12
EOF
image preview img_preview(path[, mode[, width, height]]):
img_preview("a.png")                       :@ default text, ASCII grayscale thumbnail
img_preview("a.png", "ansi", 64, 24)       :@ no graphics but true-color ANSI half blocks
img_preview("a.png", "text", "size=2x2")   :@ size=widthxheight
img_preview("a.png", "gui")                :@ generates a.png.preview.html and returns its path
grep(pattern, source [, options...]) (POSIX ERE, regex.h, pure C, never forks grep):
grep("^a", "abc\ndef\naaa")                    :@ [abc, aaa]
grep("^a", "abc\ndef", "-n", "-v")             :@ [2:def]
grep("^foo", "/tmp/log.txt", "-c")             :@ count only
let f = open("/tmp/log.txt","r"); grep("bar$", f, "-i", "-m=3"); f.close()
grep("^b", json_parse('["aa","bb","bc"]'))     :@ line list as source
run_command * / &amp;&amp; / &amp; (cmdpath.c: glob_word / glob_argv / cmd_find_andand / cmd_trailing_bg):
run_command("echo /tmp/*.txt")                :@ expanded into multiple argv entries
run_command("echo /tmp/**/*.txt")             :@ ** recursion (may match 0 levels)
run_command("echo one &amp;&amp; echo two")           :@ next segment only if rc=0, outputs merged
run_command("echo bg > /tmp/bg.out &amp;")        :@ trailing &amp; is background, non-blocking, stdout to /dev/null
full TLS 1.2 (src/tls12.inc, pure C, zero third-party libs, zero external commands):
  bignum/RSA: BN (32-bit limbs), bn_powmod, PKCS#1 v1.5 encryption padding, CRT private-key decrypt (PKCS#8 / bare PKCS#1)
  symmetric: AES-128 / AES-256 block cipher, CBC explicit IV, FIPS-197 vectors self-tested
  PRF: TLS 1.2 P_SHA256 (reuses dg_hmac/sha256), master secret and key expansion
  record layer: MAC-then-encrypt (HMAC-SHA1 + AES-CBC + padding + sequence number anti-replay), MAC and padding checked on both directions
  handshake: client and server, ClientHello -> ServerHello -> Certificate -> ServerHelloDone -> ClientKeyExchange -> CCS -> Finished (verify_data both ways)
  suites: TLS_RSA_WITH_AES_128_CBC_SHA (0x002F) and TLS_RSA_WITH_AES_256_CBC_SHA (0x0035)
  interface: tls12_client_start tls12_server_accept tls12_app_send tls12_app_recv tls12_close tls12_is_tls_fd tls_self_test() tls_key_test(PEM)
http_server https mode (serve gained o1/o2/o3 parsing --https and --ssl=):
full http_server
http_server.serve(8443, "./", 10000, '--https', '--ssl=cert-and-key.pem')
misc: src/extras.inc holds image preview / grep / __import__; src/tls12.inc is single #include'd by features.inc;
  hs_set_log_file("access.log") / hs_log_text() / hs_log_count() / DGH_HTTP_ACCESS_LOG  :@ access log
[12] v5 fix: peek and non-blocking handshake
peek / net_peek is non-destructive peeking, supported on all three handle kinds:
let f = open("/tmp/x.txt", "r")
print(peek(f, 3), f.read())              :@ ABC  ABCDEFG (file offset untouched)
let c = net_accept(l)
print(peek(c, 8, 3000))                  :@ GET /x H, buffer untouched
print(net_recv(c, 16384))                :@ still the full request
print(peek(tls_conn, 16))                :@ decrypted TLS plaintext prefix, consumption pointer unmoved
  signature peek(conn [, max bytes [, wait ms]]); wait ms defaults to 0 (no wait), poll-bound, timeout/no data -> empty string
  socket uses recv(MSG_PEEK|MSG_DONTWAIT); plain file uses pread(fd,...,0); TLS fd uses tls12_app_peek, giving a prefix
  from the decrypted cache without consuming it
  builtin: peek(conn [, max bytes [, wait ms]]) -> str  (* net_peek alias; MSG_PEEK / pread / TLS cache *)timeout/peek group (spec section 11): tls12_timeout_ms tls12_now_ms tls12_wait tls12_rec_peek tls12_read_exact(fd,...,timeout) tls12_app_fill tls12_app_peek bif_net_peek
  record header does poll + MSG_PEEK to check type (plaintext rejected immediately), every recv preceded by a timed poll;
  DGH_TLS_TIMEOUT_MS defaults to 10000
  decrypted app data goes into a cache, peek does not consume / recv does; hs_next fails on alert, CCS bounded, step cap 64
  tls_server_accept closes the fd on failure, serve_loop skips handle, handle starts with a timed peek
with DGH_TLS_TIMEOUT_MS (default 10000) and tls12_rec_peek / tls12_wait, neither client nor server handshake blocks forever:
  silent peer, plaintext hitting an https port, alert, and CCS storms all fail within bounded time and close the connection
  verify: DGH_TLS_TIMEOUT_MS=400 timeout 6 ./dgh -e 'download("https://127.0.0.1:port/x")'
  if timeout 6 is not triggered and the process exits 1, it did not hang
regression: make check now has 878 assertions, 0 compile warnings; covers all three peek kinds on files/alias/socket,
  TLS timeout, and https downloads still working after plaintext/silent connections
[13] v6 new: official 7-Zip SDK / UnRAR source / setuid / url_decode / stb_image
7zfile(action, archive, ...) uses the official 7-Zip C SDK (bundled src/7z/, bridge src/sevenzip_sdk.c):
7zfile("c", "a.7z", "src.dat")          :@ standard 7z, system 7z can verify
7zfile("x", "a.7z", "outdir")           :@ extract to dir, byte-identical
7zfile("t", "a.7z")                     :@ list entry names
  system-7z archives with nested dirs, Chinese names and binary files also extract; two-way interop,
  never calls external 7z; 7z_create / 7z_extract / 7z_list in src/codec.inc
rarfile(action, archive, ...) x/t use RARLAB's public UnRAR source (src/unrar/, C++11 official makefile
  object list, bridge src/rar_sdk.cpp):
rarfile("x", "tests/data/rar5-solid.rar", "/tmp/dgh_rarx_solid")   :@ real RAR5 solid archive
rarfile("t", "tests/data/rar3-solid.rar")                           :@ list real RAR entries
rarfile("c", "/tmp/a.rar", "/tmp/in.dat"); rarfile("x", "/tmp/a.rar", "/tmp/out.dat")
  real RAR1.5/2/3/5 solid archives all extract; c is still the own single-stream container (compression
  source not public); x tries UnRAR first then falls back; never calls rar / unrar
setuid(uid [, gid]) calls setgid(2) then setuid(2):
setuid(0, 0)            :@ non-root -> EPERM runtime error (code 1), message mentions CAP_SETUID
setuid("root")          :@ accepts integer or "root"; setuid() with no args -> usage error 2
unshare -Ur ./dgh -e 'setuid(0,0); print(geteuid())'   :@ real syscall in user namespace returns 0
url_decode(s) percent-decoding (%XX -> byte, + is NOT a space, URL path semantics):
print(url_decode("%E5%85%A8%E9%98%B2v20.0.zip"))    :@ UTF-8 Chinese filename restored
download("http://127.0.0.1:8080/%E5%85%A8%E9%98%B2v20.0.zip?q-sig=abc%3Bdef")
duo_download("http://127.0.0.1:8080/%E5%85%A8%E9%98%B2v20.0.zip", "out=...,threads=2")
  download / duo_download call it automatically when deriving the filename: a percent-encoded URL lands
  as a Chinese filename, query never enters it; http_server uses it for request paths too
download log dg_log: defaults to stderr; DGH_DOWNLOAD_LOG=path appends (O_APPEND single write);
  DGH_NO_DOWNLOAD_LOG=1 disables; requests/chunks/summaries logged with dgh-download prefix, GET,
  byte counts and the duo_download completion summary
img_preview upgraded to stb_image full-format decoding (src/stb_image.h + src/stb_impl.c, separate unit):
  stbi_load_from_memory -> unified RGB24: JPEG / PNG / GIF / BMP / TGA / PSD / HDR / PIC / PNM and
  first frame of animations; own PNG/PPM/BMP decoder as fallback
  gui mime table adds .jpe .svgz .avif .ico .tif .tiff .tga .psd .hdr .ppm .pgm .pnm .apng .heic .jxl
  unrecognized formats still error explicitly and suggest img_preview(path,"gui")
print(1e3 + 1) -> 1001                  :@ scientific notation unaffected by identifier merging
Makefile and build (pure C99 core, C++ compiler links only):
  SDKOBJ := src/sevenzip_sdk.o src/stb_impl.o src/rar_sdk.o + UnRAR official OBJECTS/LIB_OBJ list (45 .cpp)
  make CC=aarch64-linux-musl-gcc  :@ musl cross, true static ELF
  assertion: 7zfile t lists a Chinese-named entry from a system archive
  make | make CC=clang | make CPPFLAGS=-DDGH_MODULE_ROOT_DEFAULT='"/path/to/modules"' | make check | make android
install.sh: rm -f dgh first so the new -D macro is really burned in, then
  make CPPFLAGS="-DDGH_MODULE_ROOT_DEFAULT=\"$HERE/modules\""
regression: make check 878 assertions, 0 compile warnings, still statically linked with 0 NEEDED/INTERP
[14] v7 new: real zstd for zstfile / pure C ext4 mke2fs / download --sha
zstfile now uses the zstd section of the 7-Zip source (src/7z/zstd/, zstd 1.6.0 lib, bridge src/zstd_sdk.c):
zstfile("c", "a.zst", "in.dat")     :@ real FSE/Huffman frame, system zstd -t / -dc can read
zstfile("x", "a.zst", "out.dat")    :@ streaming decompress, unknown content size / multi-frame / dict frames
zstfile("t", "a.zst")               :@ list
  compression via zstd_compress*.c / fse_compress.c / huf_compress.c (ZSTD_compress level 9); decompression
  via ZSTD_decompressStream + a sink callback into codec.inc's CBuf
  two-way interop with system zstd: zstd -t verifies dgh output; zstd -1..-19 levels, random binary and
  multi-frame archives all decompress byte-identically through zstfile x
  the old "Raw/RLE block only" limit is gone; no external zstd, no libzstd link; Makefile ZSTD_LIB_C has
  23 .c files plus xxhash.o, built with -DZSTD_DISABLE_ASM
mke2fs(type, device/image) pure C ext4 formatter (src/mke2fs.inc):
mke2fs("ext4", "/tmp/img")          :@ writes superblock, group descriptors, bitmaps, inode table,
                                       root dir and lost+found; returns block count
mke2fs()                            :@ no args -> usage error 2; mke2fs("xfs","/tmp/x") -> usage error 2
  1024-byte blocks, 8192 blocks per group, 256-byte inodes; 64BIT / METADATA_CSUM / EXTENTS disabled;
  HUGE_FILE / DIR_NLINK read-only compat features let tools identify it as ext4
  plain files formatted at current size, block devices via BLKGETSIZE64 ioctl; pwrite to disk;
  never fork/execve/popen, never calls system mke2fs / mkfs.ext4
  cross-checked: fsck.ext4 -fn reports zero errors, dumpe2fs shows extent / huge_file, several image sizes clean
download / duo_download --sha=hex post-download verification (dg_verify_sha in src/download.inc):
download("http://host/f.bin", "--sha=64-hex")                        :@ logs "校验通过" on success
download("http://host/f.bin", "out=bad.bin,--sha=0000...")           :@ mismatch -> runtime error 1
duo_download("http://host/f.bin", "out=duo.bin,threads=4,--sha=sha256:64-hex")
  algorithm auto-detected by length: sha1(40) / sha256(64) / sha512(128), or sha1:/sha256:/sha512:/sha2:
  prefixes; --sha1=/--sha256=/--sha512= also accepted
  bad length (e.g. --sha=deadbeef) -> usage error 2; reuses the pure C dg_digest from features.inc;
  mismatch logs "expected / actual", keeps the file; duo verifies after chunks are merged
regression: make check 907 assertions, 0 compile warnings, still statically linked with 0 NEEDED/INTERP;
  new coverage: zstd two-way interop, mke2fs fsck cross-check, --sha ok/mismatch/bad-length/duo chunks
[15] v8 new: mke2fs 3 types / diff / video_preview / window / $() back to shell semantics
new builtins live in src/extras2.inc (single #include by features.inc, after extras.inc, reusing img_text /
  img_load; pure libc, 0 external commands, 0 third-party libs)
mke2fs supports ext4 / ext3 / ext2 (src/mke2fs.inc):
mke2fs("ext4", "/tmp/a.img")        :@ ext4 with extents
mke2fs("ext3", "/tmp/b.img")        :@ real JBD2 journal: inode 8, 1024 blocks, full indirect mapping
mke2fs("ext2", "/tmp/c.img")        :@ clean feature set, no has_journal / extent
  all three pass fsck.ext3 -fn with zero errors; dumpe2fs on ext3 shows has_journal and Journal inode: 8;
  file reports ext3 filesystem; mke2fs() / unsupported type still give usage error 2
diff(fileA, fileB [, "-q"][, "-i"]) unified line diff (LCS, pure C):
print(diff("a.txt", "b.txt"))                    :@ --- a.txt / +++ b.txt / @@ -line,count +line,count @@ / -old / +new, context=2
print(len(diff("a.txt", "a.txt")))               :@ identical files -> empty string
print(diff("a.txt", "b.txt", "-q"))              :@ brief: just "different"
print(diff("a.bin", "b.bin", "-i"))              :@ ignore case; handles binary with NUL, split by bytes
diff("x")                                       :@ too few args -> usage error 2
video_preview(path [, "text"|"ansi"|"gui" [, w, h]]) (real first-frame decode for GIF / AVI-MJPEG):
video_preview("a.gif", "text")                   :@ ASCII first frame + metadata "format: GIF animation"
video_preview("a.gif", "ansi", 20, 8)            :@ true-color ANSI half blocks + size args
video_preview("a.gif", "gui")                    :@ generates an HTML page with embedded video
video_preview("a.avi", "text")                   :@ "format: AVI (MJPG)" + ASCII thumbnail of MJPEG first frame
video_preview("a.mp4", "text")                   :@ MP4/MOV/MKV containers give metadata, gui embeds <video>
video_preview("/tmp/no_such_video", "gui")       :@ missing file -> runtime error 1
window(action, ...) ANSI colored terminal window + graphical HTML page (no GUI library linked):
window("make", "title", "blue"); window("add", "a line", "green")   :@ desktop form
window("make", "media", "phone title", "blue")  :@ phone form: also generates an HTML media window page
window("show")                                   :@ redraw; window("html") returns the HTML path; window("clear") clears
  DGH_WINDOW_HTML=win.html sets output path; DGH_NO_COLOR=1 strips colors; colors blue/green/red/yellow/
  cyan/magenta/white/black/gray/orange/purple
  window("add","x") before make -> usage error 2; window("badact") unknown action -> usage error 2
semantic change: $() is back to shell semantics, command stdout inserted as plain text, no longer executed
  as dgh source
print("$(echo 40+2)")        :@ 40+2
print("user=$(echo box)")    :@ user=box
  run_source_capture / src_is_executable source-execution code removed from dgh.c
pipe/chaining notes: open(a).read() | open(b).write() passes the left-side text to write;
  chained open(p).write() creates the file in write mode automatically
regression: make check 967 assertions, 0 compile warnings, still statically linked with 0 NEEDED/INTERP</pre>
<footer class=t data-z="依据 spec.md / README.md · full http_server 的 serve() 真 TCP 实测 200 / 404 / 405" data-e="Based on spec.md / README.md · verified over real TCP by full http_server serve(): 200 / 404 / 405"></footer></main>
</body></html>
