## 最佳实践
+ **【单接口正确性验证场景】**

场景描述：针对单个接口编写测试用例，发送请求，并判断返回结果是否符合预期

实践步骤：

1.第一步：导航栏点击[接口测试]--[用例管理]--[新建用例]。填写用例信息（名称&描述）

![](https://s1.ax1x.com/2020/09/22/wOEI5n.png)

2.第二步：编写测试脚本，逐一点击[添加步骤]按钮来添加构成脚本的数个步骤以示例为例：
![](https://s1.ax1x.com/2020/09/22/wOEz5R.png)

- step1：选择Action“协议类”——“sys_httpRequest”
该步骤发送了一个http的get请求，url是
http://www.kuaidi100.com/query?type=yunda&postid=12343434341231 如果有请求头等，请按json格式填写入下框
- step2：选择Action“解析类”——“sys_getHttpBody”
入参选择“上一步返回结果”，意味着调用该Action，获取上一步（http请求）返回结果的body。若调用sys_getHttpHeaderByName，可以解析出请求头内的内容

![](https://s1.ax1x.com/2020/09/22/wOV3qg.png)

当前步骤执行结束后，点击[立即调试]，可看到单步执行结果已获取响应body的内容。
![](https://s1.ax1x.com/2020/09/22/wOZSeg.png)

此时可应用页面右下角json解析小工具，清晰查看body内容。并可点击所需校验的字段，复制json路径。
![](https://s1.ax1x.com/2020/09/22/wOZAS0.png)

- step3：选择Action“解析类”——“sys_getFromJsonByPath”
第一个空格填写复制的json路径data[0].context，第二个空格选择“上一步返回结果”，是指从上一步返回的响应body取值。

![](https://s1.ax1x.com/2020/09/22/wOedDU.png)

![](https://s1.ax1x.com/2020/09/22/wOeauT.png)

该步执行结果如下，解析出该字段的内容为“[贵州省-铜仁市]快件由[贵州铜仁公司]发往[贵州铜仁唐家寨分部] from data.context”

- step4：选择Action“断言类”——“sys_assertContains”

该Action校验上一步返回结果，是否包含特定字符“高温”。若包含，则用例执行结果为“成功”，若不包含，则执行结果为“失败”。

![](https://s1.ax1x.com/2020/09/22/wOmuGR.png)

断言的种类很多，可以根据需要选择。

![](https://s1.ax1x.com/2020/09/22/wOnSeO.png)

立即调试，可查看最终用例执行结果是成功或失败。若失败可看到是哪一步失败，以及详细日志。

![](https://s1.ax1x.com/2020/09/22/wOnFfA.png)

![](https://s1.ax1x.com/2020/09/22/wOnuTg.png)

3.第三步：保存