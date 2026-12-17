# Tomcat 10.1とTomcat 11の変更点

## 1. 変更の概要

Tomcat 11では、Jakarta EE 11に対応するため、Servlet APIをはじめとする各種仕様が更新されています。

基本的なWebアプリケーションの動作は継続しますが、Cookie、HTTPヘッダー、リクエストパラメータ、内部APIなど  
一部の動作や仕様に変更があります。

今回の比較は以下を前提とします。

- 配布形式：WAR
- 比較元のバージョン：Tomcat 10.1
- 比較先のバージョン：Tomcat 11
- 稼働環境：ECS

## 2. Java・Jakarta EE仕様の変更

| 項目 | Tomcat 10.1 | Tomcat 11 |
|---|---|---|
| Java | 11以上 | 17以上 |
| Servlet | 6.0 | 6.1 |
| JSP / Pages | 3.1 | 4.0 |
| EL | 5.0 | 6.0 |
| WebSocket | 2.1 | 2.2 |
| Authentication | 3.0 | 3.1 |
| Annotations | 2.1 | 3.0 |

### 注意点

- Tomcat 11ではJava 17以上が必須（DGCPのBaseImageはTomcat10.1、11いずれもJava17で構成）
- Servlet APIが6.0から6.1に変更
- JSP、ELなどで非推奨になっていたAPIが削除
- Spring Boot 3.5とTomcat11の組み合わせ

## 3. リクエストパラメータ関連の変更

### 3.1 パラメータ解析エラー時の例外処理

Tomcat 11では、Jakarta Servlet 6.1への変更に伴い、リクエストパラメータの解析時にエラーが発生した場合の例外処理が明確化されています。

Servlet 6.1では、パラメータ取得メソッドの呼び出しによってパラメータ解析が実行され、その解析中にエラーが発生した場合、実行時例外（IllegalStateException）をスローすることが規定されています。

例えば下記のようなリクエストを送っている場合Tomcat10ではパラーメタ取得時にnullが返却されていましたが  
Tomcat11ではIllegalStateExceptionスローされます。

```request1
<リクエスト>
https://test.dentsu.co.jp/request1?rate=10%OFF
```


```java1
<Javaのコード例>
String rate= request.getParameter("rate");
ここで例外(InvalidParameterException)が発生します。
```
### 3.2 maxParameterCountのデフォルト値

`maxParameterCount`は、GETとPOSTのリクエストパラメータの解析数を制限するConnector属性です。

| 項目 | Tomcat10.1 | Tomcat 11 |
|---|---:|---:|
| 内部実装のデフォルト値 | 10,000 |  1,000 |
| 標準server.xml |1,000| 明示設定なし |

Tomcat 11ではデフォルト値が11.0.0-M5以降に1,000へ変更されています。

DGCP提供のBaseImageはserver.xmlに次の設定を適用しています。

```xml
maxParameterCount="-1"
```

`-1`はパラメータ数の上限なしを意味します。

そのため、Tomcat 10.1から11へ移行しても、DGCPのBaseImageを使用していれば、このデフォルト値の変更による影響はありません。


### 4 HTTPリクエストヘッダー名の大文字・小文字

Tomcat 11.0.12から、HTTPリクエストヘッダー名を内部で元の大文字・小文字のまま保持するように変更されています。

以下の処理はTomcat10.1とTomcat11.0.12以降では動作が異なります。

```request2
<リクエスト>
$headers = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
$headers.Add("Authorization", "Bearer eyJhbGciOiJSUzI1NEGLv_h6J_idqw9OyBsRIb7zMrGYgRxIISweoFdY8YMj3S6TZEiXV-Q")

$response = Invoke-RestMethod 'test.dentsu.co.jp/request21' -Method 'GET' -Headers $headers
```


```java2
<Javaのコード例>
Enumeration<String> names = request.getHeaderNames();

while (names.hasMoreElements()) {
  String name = names.nextElement();
  if("authorization".equals(name) ) {
    System.out.println("The word \"authorization\" is present ");
  }
}
```
Tomcat10.1ではヘッダー名を小文字で保持していたため、IF文はtrueとなりThe word "authorization" is presentは出力  
されるが、Tomcat11.0.12以降ではIF文がfalseとなり出力されません。


## 5 Cookie関連の変更

### 5.1 Cookie属性の空文字指定

Tomcat 11では、値を持たないCookie属性（HttpOnly、Secure、Partitionedなど）の扱いが明確化されています。

検証コード：

```java3
<Javaのコード例>
Cookie cookie = new Cookie("test", "123");
cookie.setAttribute("HttpOnly", "");
response.addCookie(cookie);
```

確認された動作：

| 項目 | Tomcat 10.1 | Tomcat 11 |
|---|---|---|
| cookie.getAttribute("HttpOnly") | 空文字 | 空文字 |
| cookie.isHttpOnly() | false | true |
| Set-CookieへのHttpOnly出力 | なし | あり |

Tomcat 11では、空文字を指定したフラグ属性が有効になります。

既存アプリケーションで`setAttribute()`を使用している場合は確認が必要です。

### 5.2 引用符付きCookie値

Tomcat 11では、引用符で囲まれたCookie値について、引用符も値の一部として扱うように変更されています。

例：

```request3
<HTTPヘッダー>
Cookie: test="abc123"
```
```java4
<Javaのコード例>
String value = cookie.getValue();
```
このときCookieの値を取得すると、Tomcat10.1ではabc123となるが  
Tomcat11では"abc123"と取得したCookie値にダブルクォーテーションが含まれます。

## 6. Spring Boot 3.5系WARとの互換性

Spring Boot 3.5の公式な組み込みTomcat対応はTomcat 10.1.25以降です。  
Spring Boot 4.2では、組み込みTomcatとしてTomcat 11が明示されています。  

一方、外部TomcatへのWAR配置については、公式文書の「Servlet 5.0以上のコンテナ」という条件に該当します。  
今回、Spring Boot 3.5で作成したWARをTomcat 11にデプロイして実機検証を行い、目立ったエラーが発生しないことを確認しました。  

ただし、Spring Boot 3.5と外部Tomcat 11の組み合わせが個別に明示されているわけではなく、公式に動作保証された組み合わせとは  
区別する必要があります。

Tomcat 11との公式な組み合わせを重視する場合は、Spring Boot 4系への移行を検討してください。  

## 7. 公式参考資料


### Tomcat公式

- [Tomcat 11 Migration Guide](https://tomcat.apache.org/migration-11.0.html)
- [Tomcat 10.1 Migration Guide](https://tomcat.apache.org/migration-10.1.html)
- [Tomcat 11 HTTP Connector Configuration](https://tomcat.apache.org/tomcat-11.0-doc/config/http.html)
- [Tomcat 11 Changelog](https://tomcat.apache.org/tomcat-11.0-doc/changelog.html)

### Spring Boot公式

- [Spring Boot 3.5 - SystemRequirements](https://docs.spring.io/spring-boot/3.5/system-requirements.html?utm_source=openai)
- [Spring Boot 4.2 - SystemRequirements](https://docs.spring.io/spring-boot/system-requirements.html?utm_source=openai)

---

## 8. 総括

Tomcat 10.1と11変更で、特に注意すべきなのは次の項目です。

1. Servlet 6.1への変更に伴うCookie・HTTPヘッダーの動作差
2. リクエストパラメータ解析エラー時の例外処理
3. Spring Boot 3.5系WARとの実環境での一定の動作確認

