#### strings包主要方法
* `func HasPrefix(s, prefix string) bool`, 判断一个字符串是否以指定字符串开头
* `func HasSuffix(s, suffix string) bool`, 判断一个字符串是否以指定字符串结尾
* `func Index(s, sep string) int`, 返回子串在字符串中第一次出现的位置，没找到返回-1
* `func Index(s, sep string) int`,返回字符在字符串中最后出现的位置，没找到返回-1
* `func Replace(s, old, new string, n int) string`, 返回将s中前n个不重叠old子串都替换为new的新字符串，如果n<0会替换所有old子串。
* `func Count(s, sep string) int`, 返回字符串s中有几个不重复的sep子串。
* `func Repeat(s string, count int) string`, 返回count个s串联的字符串。
* `func ToLower(s string) string`, 返回将原字符串全部转为小写的字符串
* `func ToUpper(s string) string`, 替换为大写
* `func Trim(s string, cutset string) string`, 返回将s前后端所有cutset包含的utf-8码值都去掉的字符串, `strings.Trim("nonoob is a noon", "no")`>>>`b is a`
* `func TrimSpace(s string) string`, 返回将s前后端所有空白（unicode.IsSpace指定）都去掉的字符串（包括\n, \r）
* `func TrimLeft(s string, cutset string) string`, 返回将s前端所有cutset包含的utf-8码值都去掉的字符串
* `func TrimRight(s string, cutset string) string`, 返回将s后端所有cutset包含的utf-8码值都去掉的字符串
* `func Fields(s string) []string`,返回将字符串按照空白（unicode.IsSpace确定，可以是一到多个连续的空白字符）分割的多个字符串。如果字符串全部是空白或者是空字符串的话，会返回空切片
* `func Split(s, sep string) []string`, 用去掉s中出现的sep的方式进行分割，会分割到结尾，并返回生成的所有片段组成的切片（每一个sep都会进行一次切割，即使两个sep相邻，也会进行两次切割）。如果sep为空字符，Split会将s切分成每一个unicode码值一个字符串。
* `func Join(a []string, sep string) string`,将slice中的每个字符以指定分隔符拼接成一个字符串

#### strconv包主要用法:
* `func Itoa(i int) string`, 将整数转为字符串
* `func Atoi(s string) (i int, err error)`, 将字符串转为整数，如果无法转换，会返回error错误,接受时要用两个变量接受


