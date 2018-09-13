#### time包主要方法
* `func Now() Time`, 返回当前本地时间
* `time.Now().Day()`, `time.Now().Month()`, `time.Now().Year()`, `time.Now().Second()`,`time.Now().Minute()`, `time.Now().Hour()`, 分别对应当前时间的日、月、年，秒、分、时
* `func (t Time) Format(layout string) string`, 格式化输出时间,Format根据layout指定的格式返回t代表的时间点的格式化文本表示。layout定义了参考时间:`Mon Jan 2 15:04:05 -0700 MST 2006`, 只能用这个时间的每个值代表具体的时间，比如用2006代表年,15代表时，04代表分,jan可以用1代替, 即1月. `fmt.Println(now.Format("2006/1/02 15:04:05"))`>>>`2018/9/13 12:04:05`,可以将15改成3以采用12小时制


#### time包主要时间常量:
* 时间间隔:
```go
const (
    Nanosecond  Duration = 1 // 1纳秒
    Microsecond          = 1000 * Nanosecond  //1微秒
    Millisecond          = 1000 * Microsecond //1毫秒
    Second               = 1000 * Millisecond //1秒, time.Second表示1秒， time.Secomd * 60表示60秒
    Minute               = 60 * Second
    Hour                 = 60 * Minute
)
```
* 获取一段程序运行的耗时:
```go
//Downtiser
package main

import (
	"fmt"
	"time"
)

func test()  {
	time.Sleep(time.Millisecond*150)
}

func main()  {
	now := time.Now()
	fmt.Println(now.Format("2006/1/02 15:04:05"))
	start_time := time.Now().UnixNano()
	test()
	end_time := time.Now().UnixNano()
	fmt.Printf("cost>>> %d us", (end_time - start_time)/1000)
}
```