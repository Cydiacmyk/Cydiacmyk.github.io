<!doctype html>
<html lang="zh-CN"><head>
<meta charset="utf-8">
<title>dgh官方网站</title>
<style>body{margin:0;color:#2b1c3d;font:14px/1.7 sans-serif;background:radial-gradient(circle at 15% 5%,#ffd9ec,transparent 40%),radial-gradient(circle at 85% 20%,#e5daff,transparent 42%),linear-gradient(160deg,#fff8fc,#faf7ff,#fff9fc)}
header{padding:10px;text-align:center;background:#ffffffbb}b{background:linear-gradient(90deg,#ff4f9a,#8b6cf0);background-clip:text;color:transparent}
main{max-width:860px;margin:auto;padding:0 14px 50px}.hero{text-align:center;padding:58px 0 28px}h1{margin:18px 0 8px;font-size:clamp(34px,7vw,60px);background:linear-gradient(100deg,#2b1c3d,#ff4f9a,#8b6cf0);background-clip:text;color:transparent}
.btn{display:inline-block;margin:22px 0 0;padding:16px 42px;border-radius:99px;color:#fff;font-size:17px;text-decoration:none;background:linear-gradient(135deg,#ff4f9a,#ff7ab6,#ffa8cf)}
pre{padding:14px;overflow:auto;background:#20162f;color:#efe6f7;border-radius:12px;font:12px/1.7 monospace}footer{text-align:center;color:#9b8aa8;font-size:12px;padding:26px 0 44px}</style>
</head><body>
<header><b>dgh官方网站</b><small>DGH LANGUAGE · OFFICIAL SITE · dgh-GNU 10.0</small></header>
<main><div class=hero><span class=k>✦ THE OFFICIAL HOME OF DGH ✦</span><h1>dgh官方网站</h1>
<p>纯 C99 静态链接脚本语言：真 socket、真 syscall、自带模块与交替解析器，不依赖 shell、不 dlopen。</p>
<a class=btn id=dl href="https://hunyuan-prod-1258344703.cos.ap-guangzhou.myqcloud.com/artifacts/1080/ce302cdc57504462a8661aa1147b32a7/0RfHTAOHgrA/task-96347ffb98486dc9545121acfed401a3/dgh-language.tar.xz?q-sign-algorithm=sha1&q-ak=AKIDwrkwugEXbQ0MTLxTwBCzYu1tYzDE2tWu&q-sign-time=1796896800%3B2660896800&q-key-time=1796896800%3B2660896800&q-header-list=host&q-url-param-list=&q-signature=4b6d17d4d69ce6d825f82bb24793698ccd999ae1">↓ 下载源码</a>
<p class=hint>点击自动跳转到 dgh-language.tar.xz 源码直链（含 Makefile、spec.md、examples、全部模块）</p></div>
<h2>语法总览 · 全部形态与变体（spec.md v1）</h2><div id=syntax></div>
<footer>依据 spec.md / README.md · 本页已由 full http_server 的 serve() 真 TCP 服务实测 200 / 404 / 405</footer></main>
<script id=s type=text/plain>
【1】词法/值/转义
:@ #注释 #icud路径 >> :>>提示符; 分隔 换行|;
id=[A-Za-z_][A-Za-z0-9_/-]*;int=digit+;true/false;$$=pid;$n=${n}=n
串"…" '…' """…""" '''…''';转义\n \t \r \a \b \f \v \e \E \\ \" \' \$ \xHH \NNN \0
色\c[31m \c[0m \c[1;32m \c[red] \c[reset] \c[bold] \c[#ff0000] \c[bg:blue];\C/\color/\colour同义;裸\c=reset;\e[31m/\x1b[31m同;DGH_NO_COLOR=1
关键字 let fn def for in do done if then else fi while return true false full iull import from
符号( ) { } , ; . : = == != < > <= >= + - * / % && || ! |
插值$n ${n} $$ \$ 孤立$ $(cmd≤8层);字符串/run_command/for in/#icud
值 null int/bool str(含\0) file module fn list;null假非0/非空真;+遇str拼接;==/!=字节比
优先级||<| <&&< == != < > <= >= < + - < * / % < ! - ( )
glob /* *.txt ? [abc] ** 仅句首/(/,/|后
NULL→0x00(仅字面量);\$(id)不执行;三引号未闭合错2
【2】EBNF全量
program:=stmt*;stmt:=let|fn|for|if|import|from|icud|return|assign|call|bare|expr
let:="let"i"="e;assign:=i"="e;fn:="fn"i"("[i{,i}]")"("{"b"}"|b);return:="return"[e]
for:="for"i"in"<c>[";"]"do"b"done";if:="if"["("]e[")"]";"]["then"]b["else"b]["fi"]
import:=("full"|"iull"|"import")i;from:="from"i"import"i{,i};icud:="#icud"<p>
call:=postfix;bare:=i WS+<到;|NL原文>;expr_stmt:=e
postfix:=primary{"."i|"("[a]")"};a:=e{,e}
primary:=int|$$|varref|str|true|false|i|"("e")"|"-"u|"!"u
e:=or;or:=pipe{"||"pipe};pipe:=and{"|"and};and:=cmp{"&&"cmp}
cmp:=add{("=="|"!="|"<"|">"|"<="|">=")add};add:=mul{("+"|"-")mul};mul:=u{("*"|"/"|"%")u}
u:=("!"|"-")u|primary;b:={";"|NL|stmt}
歧义 =→assign;(/.→postfix;;/NL/EOF/)/,/then/else/fi/done/}→expr;其它→bare
【3】语句/模块/命令变体
if(1==1);then A else B fi|if $x then A fi|if(a>=b);then A else B[fi省]
for v in echo hi;do A done|for dd in dd if=/dev/zero bs=1 count=3;do A done[;省,按\n切行]
fn add(a,b){return a+b}|fn g(n)print("hi",$n)|def f(a):return $a*2|def add(a,b):缩进块|def g(x){return $x+1}
return|return 127|exit(127)|exit("127")|exit(code)|exit("abc")→错2|exit()→0;while仅保留字
full os|iull http_server|import os|from os import system,get_env|#icud "路径"|#icud "$d/h.dgh"
模块<name>.dgh|目录/_init_.dgh|__init__.dgh;根DGH_MODULE_ROOT→编译默认→二进制旁modules→脚本目录/modules→脚本目录→./modules→.
run_command("echo ok")|run_cammand(别名)|system()|os.system()|裸命令echo $w(自动包)
print("id")|run_command()|print("x")|run_command("wc -w")|a|b|c链式|print("40+2")|eval(pipe)
$(echo '40+2')→42|$(echo 'let q=77');print(q)→77|字面\$(id)|重定向> >> 2> 2>> >&* >&1 2>&1 >&2
【4】接口/CLI/诊断
print eval len str int status sleep exit which|run_command run_cammand system cd cwd kill SIG* SIGKILL() sigkill() getpid geteuid
getin() getin(i) getin("--flag,说明") time time(fmt) uname getenv setenv|split slice trim starts_with
open("w|a|r|rw|wr|r+|w+")唯一句柄:read write(fd,s) write(fd,s,off)插 write(fd,s,off,oldlen)换 findall at close
</script>
<script>const x=document.getElementById('s').textContent.trim(),p=document.createElement('pre');p.textContent=x;document.getElementById('syntax').appendChild(p)</script>
</body></html>
