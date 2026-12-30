# wang-jsonpath

[English](README.md) | 简体中文

基于精确共享 WangJson 的有界只读 JSONPath 子集。Query/QueryLimited 支持 $、.裸键（ASCII 字母数字_/-）、单双引号括号键（JSON 转义及单引号转义，保留点、]、空键、Unicode）、非负规范 int32 索引、[*]、.*、..key、..*。非法语法/引号/索引（负号、加号、前导零、溢出）在遍历前拒绝；不支持 filter/slice/union，不宣称完整规范。路径 UTF-8≤4096字节，调用方 1..4096 每阶段匹配上限、1..65536 总节点访问、递归深度0..64（根0）、0..64步骤。QueryResult.Ok/Error/Values/Visited，失败无部分匹配；共享根及容器成员身份保留、真实 null 区分 missing，循环遍历有界（不是循环回收）。First 无匹配/拒绝返回 null，Count 返回0，需区分用 Query。递归通配前序遍历，数组顺序与 WangJson 对象键顺序保持。

消费者依赖/导入名 JsonPathCodec；发行包名及 Git 来源保留，WangJson 精确锁 773cb30ac82968053c8108b3193bffce6f522b84。main 0.2.0，旧标签不变。CWANG=0 19f26890 严格 root/test 与 5/5 VM 通过，无新增原生证明。
