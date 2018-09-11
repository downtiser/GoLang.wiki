#### 字符串操作
* 字符串拼接:
```go
//Downtiser
package main
import "fmt"
func main()  {
	s1 := "I'm a"
	s2 := "Noob"
	s3 := s1 + " " + s2 //直接用+拼接
	s4 := fmt.Sprintf("%s %s",s1, s2) //利用sprintf返回格式化字符串进行拼接
	fmt.Println(s3)
	fmt.Println(s4)
}
```
* 获取字符串长度:`len(str)`
* 获取字符串中指定索引的字符:`str[2]`,注意返回的是byte类型，要进行类型转换为string或格式化转换后才能进行字符串拼接
* 字符串切片:`str[1:3]`获取str字符串的第二个到第三字符的子串，`str[1:]`获取第二个至最后一个字符
* 自定制字符串反转:
```go
func reverse(str string) string {
	length := len(str)
	r_str := ""
	for i:=length-1;i>=0;i--  {
		r_str += string(str[i])
	}
	return r_str
}
```

