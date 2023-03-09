
TG交流群组[https://t.me/ChatGPT_Telegram_Workers](https://t.me/ChatGPT_Telegram_Workers)
***

## 常见问题

### 群里机器人不回复怎么办

1. 设置`GROUP_CHAT_BOT_ENABLE`值为`true`
2. 在BotFather设置机器人的privacy状态为DISABLED

![image](https://user-images.githubusercontent.com/19513276/223615123-db7fd2bb-3700-450f-b6d8-29c4d49aea07.png)

3. 公共群和超过2000人的supergroup必须把机器人添加为管理员才能相应@机器人的消息

4. 确保你设置了`TELEGRAM_BOT_NAME`，且顺序与`TELEGRAM_AVAILABLE_TOKENS`一致
  - 假设`机器人A`名称为`A_bot`,机器人Token为`1000:aaaaaaa`
  - 假设`机器人B`名称为`B_bot`,机器人Token为`2000:bbbbbbb`
  - 则`TELEGRAM_AVAILABLE_TOKENS`应填`1000:aaaaaaa,2000:bbbbbbb`，而`TELEGRAM_BOT_NAME`填`A_bot,B_bot`

### 为什么机器人回复很慢

- 有可能ChatGPT的API太火爆，响应效率降低。
- 可能免费账号被限流。
- 可能Telegram到CloudFlare的回调慢了一点。

### 4096问题 | This model's maximum context length is 4096 tokens.

1. 开启自动裁剪功能，设置`AUTO_TRIM_HISTORY`值为`true`
2. `MAX_HISTORY_LENGTH`值默认为`20`，可以根据实际使用情况调整，此处不建议低于4。

## OpenAI API 错误

### You exceeded your current quota, please check your plan and billing details.

绑定信用卡的OpenAI账号，有`Usage limit`限制，可能调用频率达到限制了，请前往OpenAI的账号管路处调整。

### 内部服务器错误

这可能是OpenAI的接口太火爆死掉了。

### Rate limit reached for default-gpt-3.5-turbo ....

OpenAI API调用频率太高，被暂时限流。

### That model is currently overloaded with other requests.

OpenAI API服务器不稳定，未知错误。

### Too many requests. Please slow down.

免费的真的不香，服务器爆了