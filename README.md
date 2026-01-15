# AWS Black Belt MCP 服务器 aws-blackbelt-mcp-server

一个提供 AWS Black Belt 在线研讨会搜索功能的模型上下文协议（MCP）服务器，支持通过关键词搜索研讨会内容并获取研讨会视频的文字记录。
null## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| search_seminars | Search AWS Black Belt seminars by keyword.  Args:     ctx: Context to access MCP features     query: Search keyword (e.g., "machine learning", "lambda", "s3")     sort_order: Sort order by published date - "desc" (newest first) or "asc" (oldest first)     limit: Maximum number of results to return (default: 10, max: 50)  Returns:     List of seminar information including title, date, PDF and YouTube links |
| get_seminar_transcript | Get transcript from seminar video. Note: Supported only in Japanese.  Args:     ctx: Context to access MCP features     youtube_url: YouTube video URL     language: Language code for transcript (default: "ja" for Japanese)  Returns:     Seminar transcript |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777419068962819](https://mcp.xiaobenyang.com/inspector/1777419068962819)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777419068962819](https://mcp.xiaobenyang.com/inspector/1777419068962819)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "AWS Black Belt MCP 服务器": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777419068962819/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "AWS Black Belt MCP 服务器": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777419068962819/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "AWS Black Belt MCP 服务器": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777419068962819",
          },
          "transport": "stdio"
        }
      }
}

```
