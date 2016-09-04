##词法
RFC2616用BNF定义协议规范，果然是清晰规范。传送门：[RFC2616](https://www.ietf.org/rfc/rfc2616.txt)

具体可以参考上诉文档，挑几个重要的：
* rule1 | rule2 : or语言
*   *rule:  全写为 \<n\> *\<m\>element, 表示至少出现n次，至多m次。 *rule=0 *any element
* [rule]: [foo] = *1(foo)
* N rule:  \<n\> ele = \<n\> * \<n\> ele
* CRLF = CR LF
* HT：tab
* SP: 空格
* LWS = [CRLF] 1 * (SP | HT) = *1(CR LF) 1*(SP | HT)

##请求
根据词法规则请求头可表示为：<br />
```
Request = Request-Line
　　　　　*((general-header | request-header | entity-header) CRLF)
　　　　　CRLF
　　　　　[message body]
```
###请求行
```
Rquest-Line = Method SP Request-URI SP HTTP-Version CRLF 
```
Method(大小写敏感):
```
Method = "GET" | "POST" | "DELETE" | .. | extendsion-method
extendsion-method = token　　#其实就是自定义方法
```