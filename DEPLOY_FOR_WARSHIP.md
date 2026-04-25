# 行为观察助手 V6.4.1 阿里云部署指南

**版本：** V6.4.1  
**创建时间：** 2026-04-25  
**Git 仓库：** git@github.com:asd-behavior-helper.git

---

## 📦 上传内容清单

### ✅ 必须上传（仅以下文件）

| 路径 | 说明 | 版本 |
|------|------|------|
| `app/agents/clinical_reasoning_engine.py` | 核心推理引擎（V4.6.0 修复版） | V4.6.0 |
| `app/knowledge/intent_keywords.json` | 意图关键词（含 H_VISUAL_DISCRIMINATION） | V4.7.3 |
| `app/knowledge/hypothesis_network.json` | 假设网络配置 | - |
| `app/config.py` | 配置文件 | - |
| `app/llm/openai_client.py` | LLM 客户端 | - |
| `app/llm/base.py` | LLM 基类 | - |
| `chainlit_v62/app.py` | Chainlit 应用（V6.4.1） | V6.4.1 |
| `chainlit_v62/start_chainlit.sh` | 启动脚本 | - |
| `chainlit_v62/abc_prompts.py` | ABC 引导提示词 | - |
| `chainlit_v62/.chainlit/config.toml` | Chainlit 配置 | - |
| `chainlit_v62/public/custom.js` | 自定义 JS | - |
| `requirements.txt` | Python 依赖 | - |
| `.env.example` | 环境变量示例 | - |
| `.gitignore` | Git 忽略规则 | - |

**总计：14 个文件，干净部署。**

---

## ❌ 绝对不要上传

| 类型 | 说明 |
|------|------|
| `.env` | **含真实 API Key，绝对不要上传！** |
| `__pycache__/` | Python 缓存 |
| `*.log` | 日志文件 |
| `*.bak` / `*.broken` | 备份/损坏文件 |
| `tests/` | 测试文件和测试数据 |
| `scripts/` | 部署脚本 |
| `tools/` | 工具文件 |
| `skills/` | Skills 技能 |
| `frontend/` | Vue 前端（本次不使用） |
| `behavior_recorder_service_BROKEN_*/` | 损坏的历史版本 |
| `backups/` | 备份数据 |
| 所有 `test_*.py` / `test_*.sh` | 测试脚本 |
| `daemon*.sh` / `deploy.sh` / `rollback.sh` | 部署/回滚脚本 |
| `workflow_orchestrator.py` | 工作流编排器 |

---

## 🚀 部署步骤

### Step 0: 安全组检查

- [ ] 阿里云安全组已开放 **3000 端口**
- [ ] 如未开放，添加规则：端口 3000/TCP，授权 0.0.0.0/0

### Step 1: 上传到 Git

```bash
cd /path/to/your/git/repo

# 检查文件
cat app/knowledge/intent_keywords.json | grep "H_VISUAL_DISCRIMINATION"
# 应该输出该类别

cat app/knowledge/intent_keywords.json | grep "total_keywords"
# 应该输出：283

# 提交
git add .
git commit -m "V6.4.1: 修复推理引擎 + 新增视觉辨别关键词

- 恢复 clinical_reasoning_engine.py（V4.6.0 修复版）
- 新增 H_VISUAL_DISCRIMINATION 类别（20 个关键词）
- 关键词总数：263 → 283
- 修复 app.py 方法调用兼容性问题"

git push origin master
```

### Step 2: 阿里云部署

```bash
# 1. SSH 登录
ssh root@<你的阿里云 IP>

# 2. 进入项目目录
cd /opt/behavior-recorder/behavior_recorder_service

# 3. 强制拉取最新代码（覆盖本地）
git reset --hard origin/master

# 4. 安装依赖
pip3 install -r requirements.txt

# 5. 验证关键词
grep "H_VISUAL_DISCRIMINATION" app/knowledge/intent_keywords.json
grep "total_keywords" app/knowledge/intent_keywords.json
# 应该输出 283

# 6. ⚠️ 创建 .env 文件（必须！）
cat > .env << 'EOF'
LLM_API_KEY=sk-你的真实API-Key
LLM_BASE_URL=https://api.deepseek.com
LLM_MODEL=deepseek-chat
EOF

# 6. 停止旧服务
fuser -k 3000/tcp 2>/dev/null || true

# 7. 启动服务
cd chainlit_v62
nohup chainlit run app.py --port 3000 --headless --host 0.0.0.0 > /tmp/chainlit.log 2>&1 &

# 8. 等待 10 秒
sleep 10

# 9. 检查日志
tail -50 /tmp/chainlit.log
# 应该看到：
# - HypothesisNetwork 加载完成
# - 意图映射表加载成功：283 个关键词
# - ClinicalReasoningEngine V4.6.0 初始化完成

# 10. 检查端口
ss -tlnp | grep 3000
```

### Step 3: 验证部署

**访问：** `http://<你的阿里云 IP>:3000`

**测试案例：**
```
玥玥有时候会把方向搞反，比如 6 和 9 会看错
```

**预期结果：**
- ✅ 首页显示 greeting 消息
- ✅ 发送消息后有响应
- ✅ 识别为视觉辨别问题（非"需要进一步评估"）

---

## ⚠️ 重要提醒

1. **`.env` 文件必须在服务器上手动创建**，不要上传到 Git
2. 如果部署后首页只显示 logo 没有 greeting，99% 是 `.env` 缺失
3. 如果发送消息无响应，检查日志：`tail -100 /tmp/chainlit.log`

---

**部署完成时间：** _______________  
**部署人签字：** _______________  
**验证人签字：** _______________
