# 基于意图识别的智能客服工单演示

一个在本机运行的中文客服小演示。顾客可以问物流、咨询退款规则、提交退款申请或转人工；客服在待接单队列里处理申请；管理员查看同一张工单的进度和统计。

演示里的订单和对话均为本地虚构数据。[完整操作说明与复验命令](docs/DEMO_GUIDE.md)

## 界面预览

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/refund-form-help.png" alt="顾客咨询退款表单说明" width="100%" />
      <br />
      <sub>顾客围绕订单提问规则与发起退款申请</sub>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/refund-flow.png" alt="退款工单流转界面" width="100%" />
      <br />
      <sub>客服接单审核与工单状态流转</sub>
    </td>
  </tr>
</table>

## 本机启动

需要 Python 3.12、uv、Node.js 24、npm 10+ 和桌面 Google Chrome。[下载源码 ZIP](https://github.com/tian415/intent-customer-service-demo/archive/refs/heads/main.zip)，解压后在项目目录打开终端运行（已在 macOS Apple Silicon 验证）：

```sh
(cd backend && uv sync --frozen --group ml)
(cd frontend && npm ci)
backend/.venv/bin/python scripts/try_roles.py --open
```

## 演示一笔退款

启动后会自动打开**顾客、客服、管理员**三个已登录窗口：

1. **顾客**：在「订单与售后 → 我的订单」选保温杯，点「咨询这笔订单」。可以先问“原因写完就算提交了吗？”，再说“请帮我办理退款”。填写原因并点「确认提交申请」后，页面会显示售后单号。
2. **客服**：从待接单队列打开同一张单，接单、填写审核意见并发送处理结果。
3. **管理员**：顾客在详情页确认结束服务后，管理员刷新「运行统计」可以看到已关闭工单数更新。

## 目录结构

- `backend/`：后端接口与工单流转逻辑
- `frontend/`：顾客、客服、管理员三个演示界面
- `ml/`：意图识别模型与推理代码
- `data/review/self_built_zh/`：自建中文意图评测数据
- `scripts/try_roles.py`：一键拉起三角色窗口的演示脚本
- `docs/`：[操作指南](docs/DEMO_GUIDE.md)与界面截图
