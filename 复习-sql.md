sql注入，将不安全的用户输入直接和sql语句拼接执行
mysql里的information_schema库里.tables有table_name和table_schema,.columns有table_name,column_name,schema_name
mysql库里有一个user表存着用户名和密码


字符型和数字形

基于错误回显的

布尔型
if xx?xx:ss

基于时间的
benchmark sleep waitif
substr(ascii(select xx from xx where xx limit 0,1),1,1)=

union联合查询
要和前一个查询参数一样多且类型一致，利用order by判断参数个数,然后用null来替换不显示数据的位置，语句放在显示数据的位置上

绕过
limit m,n  offeset
substr(form m for n )

大小写转换，复写 seselectlect

<> 变为 between，and
= 变为 !(a<>b),like，in，大于小于

空格用``反引号,/**/

