本笔记整理自公开课[5分钟打造一个AI出行助手，零基础也能学！最新版CherryStudio+高德MCP打造个人出行规划助理_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV137LBzJEvy/?vd_source=d13cc856fede5dd0ab3c698c050200c8)
新增了硅基流动说明，这个实战项目同样可以使用硅基流动上的免费模型，零成本学习与实战
## 第一步：先下载安装一个CherryStudio

相比OpenWebUI、AnythingLLM，CherryStudio安装部署简单、页面简洁美观、各种功能齐全，并且还是最先支持MCP的客户端，可以说是小白搭建专属智能体的不二之选了。
[CherryStudio官网](https://docs.cherry-ai.com/)
打开CherryStudio官网链接，点击左侧的"客户端下载"进入客户端下载页面，CherryStudio适用于Windows、macOS以及Linux三种操作环境，根据自己的环境选择合适的安装包，下载安装。
## 第二步：获取大模型API-Key

CherryStudio可以接入各种不同类型的大模型，包括国外的OpenAI、Gemini、Anthropic等公司的大模型，国内的智谱、深度求索（也就是DeepSeek的母公司）等公司的大模型，同时兼容硅基流动等第三方大模型社区云部署的大模型以及通过 Ollama 和 LM Studio 部署的本地大模型。功能很强大！ 
获取API-Key之后，回到CheryStudio的客户端设置页面，点击模型服务进入相应API设置页面（如硅基流动或深度求索），将刚刚获取的API-key，输入到API密钥中，然后点击“检查”，如果出现对号√，则表示可以顺利调用模型。最后记得将右上角的开关打开。
## 第三步：配置MCP服务器

**高德地图 MCP 工具**是高德地图基于 MCP 协议构建的服务器，整合了高德开放平台的地图服务与智能算法，为企业及开发者提供全场景的地图服务解决方案。 其 12 项核心功能涵盖了地图服务的方方面面，满足企业开发的多样化需求。
**主要功能：**
- **POI 智能提取**：能够从文字中精准提取 POI（兴趣点）信息，涵盖位置、详情、打卡点、价格等多维度内容。
- **路径规划**：提供驾车、步行、骑行等多种出行方式的路径规划服务，帮助用户选择最优路线。
- **实时路况查询**：实时查询特定道路或区域的拥堵状况及趋势，为出行提供及时参考。
- **天气查询**：通过经纬度信息，获取实时天气情况及未来天气预报，为用户出行计划提供支持。
通过高德地图 MCP 工具，AI 智能体可以直接调用高德地图的各项服务，实现如位置查询、路线规划、实时路况查询等功能，提升用户体验和服务效率。
高德 MCP 的配置流程是这样的：
### Step1：注册高德开放平台
进入[高德开放平台](https://console.amap.com/dev/id/select)，填入手机号注册成为开发者
如果是个人使用就选择“个人认证开发者”，如果是公司使用就选择“企业认证开发者”
这里我们以“个人认证开发者”来进行演示，选择“ **个人支付宝扫码认证”**
### Step2：获取高德地图MCP key
高德开放平台注册完成后，点击左侧“应用管理”>“我的应用”，然后点击右上角的“创建新应用”
填写应用名称，并选择合适的应用类型（这里选择“旅游”），点击“新建”
在刚刚创建的应用下，点击“添加Key”，在弹出的窗口中，填写key名称，选择“web服务”，点击“阅读并同意”高德地图的服务协议和隐私条款，最后点击“提交”。
复制并保存，刚刚生成的key
### Step3：设置CherryStudio MCP服务器
打开CherryStudio客户端，点击左下角“设置”按钮，点击“MCP设置”，进入到MCP服务器编辑页面，为了能顺利调用MCP工具，我们还需要安装uv和bun文件，直接点击后面的安装即可
点击添加服务器，选择从JSON导入，粘贴下面的代码（注意填入自己在高德上申请的key）：
```JSON
{
  "mcpServers": {
    "amap-maps": {
      "isActive": true,
      "command": "npx",
      "args": [
        "-y",
        "@amap/amap-maps-mcp-server"
      ],
      "env": {
        "AMAP_MAPS_API_KEY": "你在高德官网上申请的key"
      },
      "name": "amap-maps"
       }
      }
    }
```
>  [高德MCP Server官方文档](https://lbs.amap.com/api/mcp-server/summary#s6)

在MCP服务栏可以看到你添加的所有MCP Server，点击刚刚添加好的高德MCP，名字为“amap-maps”。点击它，即可看到右边的MCP Server详情。打开右上角的开关，如果顺利打开则表示配置成功。（保持开启状态）
## 第四步：调用高德MCP为你规划行程

MCP 配置完成后，在CherryStudio的对话栏中，选择配置的模型，打开mcp服务器，选择高德MCP（即“amap-maps”)即可启动 AI 出行助手。
## MCP服务器Server合集

实际上，除了高德 MCP ，现在市面上还有很多 MCP 工具。利用这些 MCP 工具，可以快速创建数据分析报告、自动操作浏览器、一键下单购物、甚至自动编写小红书图文，还可以自动发布！
- [MCP官方服务器合集](https://github.com/modelcontextprotocol/servers)
- [MCP Github热门导航](https://github.com/punkpeye/awesome-mcp-servers)
- [Smithery](https://smithery.ai/)
- [MCP导航](https://mcp.so/)
- [阿里云百炼](https://bailian.console.aliyun.com/?tab=mcp)
## 拿来即用的MCP代码
```json
{
  "mcpServers": {
    "filesystem": {
      "isActive": true,
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:/Users/60142/Desktop/菊安酱"
      ],
      "name": "filesystem"
    },
    "amap-maps": {
      "isActive": true,
      "command": "npx",
      "args": [
        "-y",
        "@amap/amap-maps-mcp-server"
      ],
      "env": {
        "AMAP_MAPS_API_KEY": "你在高德官网上申请的key"
      },
      "name": "amap-maps"
    },
    "fetch": {
      "isActive": true,
      "command": "uvx",
      "args": [
        "mcp-server-fetch"
      ],
      "name": "fetch"
    },
    "weather": {
      "isActive": true,
      "name": "weather",
      "type": "stdio",
      "registryUrl": "",
      "command": "uvx",
      "args": [
        "mcp-get-weather",
        "--api_key",
        "你的天气API-key"
      ]
    }
  }
}
```

