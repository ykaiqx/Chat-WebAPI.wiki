## /chatgpt/ask
### 请求
1. 网址: /chatgpt/ask
2. 方式: GET/POST
3. 参数:

名称|类型|必填|说明
---|---|---|---
question|String|是|
token|String|否|填则为连续对话,不填则为新对话,值可在响应中获取
### 响应
1. 格式: JSON.
2. 参数:

名称|类型|说明
---|---|---
code|Integer|
message|String|
data|Any|
answer|String|
spend|Integer|
token|String|用于连续对话
3. 示例:
```json
{
    "code": 200,
    "message": "success",
    "data": {
        "answer": "你好！很高兴能和你聊天。有什么我可以帮你的吗？",
        "spend": 71,
        "token": "d65b5b6a-bae3-4cfd-a8b1-07d15bb891c9"
    }
}
```