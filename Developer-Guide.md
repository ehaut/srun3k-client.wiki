为了方便同学们自己定制校园网客户端，现特推出开发者指南一篇。

整个校园网认证客户端系统分为两个主要部分
+ 账户登录登出
+ UDP Keep-alive (Optional)

其中，账户登录登出使用HTTP协议的POST方法进行操作，是客户端系统的核心。

UDP Keep-alive使用了udp协议，每隔一段时间与认证服务器进行交互，确保用户在线。（这一部分不是必须的）

除了这两个主要部分以外，还有两个次要的部分
+ 当前状态检查
+ 校园网广播系统

## 账户登录登出
如上文所言，这一部分是客户端系统的核心，一个功能最精简的客户端系统也应该包含这一部分内容（或者说，至少包括登录功能）。

账户登录登出使用了HTTP协议的POST方法来进行操作，使用的URL是 `http://172.16.154.130:69/cgi-bin/srun_portal`

> **注意：**
> 加密后的用户名密码中可能存在特殊字符和符号，由于HTTP协议的缘故，这些特殊字符以及部分符号字符无法被直接发送，
> 所以在发送POST请求前需要对POST方法的消息主体进行一次 `URLEncode` 编码。如果没有进行 `URLEncode` 编码，
> 很可能即便你输入了正确的密码，但仍提示 `login_error#E2553: Password is error.` 错误。

### 登录
进行登录认证时，需要向认证服务器提交以下几个POST参数：

| 参数名         | 值            |
| ------------- |:-------------:|
| `action`      | `login`       |
| `username`    | (账号)        |
| `password`    | (密码)        |
| `drop`        | `0`           |
| `pop`         | `1`           |
| `type`        | `2`           |
| `n`           | `117`         |
| `mbytes`      | `0`           |
| `minutes`     | `0`           |
| `ac_id`       | `1`/`2`       |
| `mac`         | (登录设备的mac地址) |

其中， `action` 为 `login` 表示这个操作是登录操作； `username` 是加密过后的用户名， `password` 是加密过后的密码； `ac_id` 是一个不确定的值，目前发现有 `1` 和 `2` 这两种取值，但是曾经有一段时间我测试的 `ac_id` 是 `6` ，所以这个值随时有可能被修改。

#### 加密
考虑到文章篇幅的原因，我也不详细解释到底是怎么加密的了，直接上代码好了，这里的示例代码使用了简单易学的 `Python` 语言。

**用户名加密**：
```python
def username_encrypt(username):
    result = '{SRUN3}\r\n'
    return result + ''.join([chr(ord(x) + 4) for x in username])
```

**密码加密**：
```python
def password_encrypt(password, key='1234567890'):
    result = ''
    for i in range(len(password)):
        ki = ord(password[i]) ^ ord(key[len(key) - i % len(key) - 1])
        _l = chr((ki & 0x0F) + 0x36)
        _h = chr((ki >> 4 & 0x0F) + 0x63)

        if i % 2 == 0: result += _l + _h
        else: result += _h + _l
    return result
```

### 登出
*TODO*