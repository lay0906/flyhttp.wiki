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
extendsion-method = token　　#自定义方法
```
异常处理：
* 如果Method存在当没有权限访问对应的资源，则返回405(Method Not Allowed)--SHOULD
* 如果Method存在但未实现，则返回501(Not Implemented)--SHOULD
* GET HEADER 方法必须实现--MUST
* Method不存在，如何处理？？？？

Request-URI
```
Request-URI = "*" | absoluteURI | abs_path | authority
###
1. * 表示不需要对应资源，通常用于OPTIONS
2. absoluteURI 绝对路径，常见于Proxy Server
3. abs_path 相对路径，跟Host首部组成绝对路径。为空时表示/
4. authority 仅用于CONNECT
```
异常处理：
* 如果请求中的Host在服务器上不合法，则返回400 (Bad Request)

###DFS
BNF可以用有限自动机（DFS）解析