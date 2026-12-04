# jim-agent-skill collection

1. frontend-design
https://github.com/anthropics/skills/tree/main/skills/frontend-design

1.1.0 ai-research-skills
https://github.com/Orchestra-Research/AI-Research-SKILLs

1.1.1 be-delusional (Give it any task or improvement idea and it cranks the target up by an order of magnitude—turning tame, incremental requests into bold, concrete, verifiable prompts.)
https://github.com/DannyMac180/skills/tree/main/be-delusional

1.1.1 pstack 
https://github.com/cursor/plugins/tree/main/pstack

1.1.2 matt pocock skills  （/grill-me /gril-with-doc 非常棒）
https://github.com/mattpocock/skills

1.1.2 oci-atlas OCI Atlas helps cloud engineers, architects, and application teams understand OCI, choose services, and diagnose problems
https://github.com/subhanchaudry/oci-atlas/tree/main
https://blogs.oracle.com/ai-and-datascience/ai-to-manage-oci-with-atlas

1.1.2 agent reach  Agent Reach 让你的 Agent 真正连上互联网，用上它自己够不着的平台和能力。
帮我安装 Agent Reach：https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md

1.1.2 codebase-to-course 
A Claude Code skill that turns any codebase into a beautiful, interactive single-page HTML course.
prompt: /codebase-to-course  Turn this codebase into an interactive course
https://github.com/zarazhangrui/codebase-to-course

1.1.3 software-factory
https://github.com/dynamous-community/archon-software-factory

1.1.3 teardown A Claude Code skill that turns any machine into a 3D simulator you can take apart.
prompt “Use Teardown to build an interactive simulator of a four-stroke motorcycle engine.”
https://github.com/elvarofficial/teardown

1.1.3 eli5+  Explain a topic like I'm a 5 year old
https://github.com/qqyumidi/eli5-plus
https://github.com/anthropics/claude-plugins-community/tree/main/eli5

1.1.3 answer-me-with-html
https://github.com/QingYunA/answer-me-with-html

1.1.3 Archify Turn a codebase or system description into a polished, interactive system map
https://github.com/tt-a1i/archify

1.1.3 show-me  Help the user understand the current topic visually with concise diagrams, code-shape sketches, and focused HTML artifacts.
https://github.com/humanlayer/skills/tree/main/plugins/show-me/skills/show-me

1.1.3. karpathy LLM wiki
		a.初次建立
		根据 https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f 搭建 wiki 架构
		
		b. 更新wiki
		按照 _prompts/ingest.md 的流程，摄取刚加入 raw/ 的新内容。
		要求：
		1. 先阅读 AGENTS.md、MEMORY.md 和 wiki/index.md。
		2. 为新内容创建 source page。
		3. 更新已有的相关概念、实体和架构页面，避免创建重复页面。
		4. 新增必要的 concept、entity、architecture、comparison、runbook 或 synthesis 页面。
		5. 区分事实、推断、建议和待验证内容。
		6. 更新 wiki/index.md。
		7. 向 wiki/log.md 追加 ingest 记录。
		8. 最后执行 _prompts/lint.md 的完整检查。


1.1.4 加速应用的方法， 闪电.skill · huashu-flash
https://github.com/alchaincyf/huashu-flash
https://claude.dev/blog/how-we-made-claude-ai-faster/


1.2 codebase-memory-mcp-pro
https://github.com/win4r/codebase-memory-mcp-pro

			常用步骤：
			
			1. 重启 Claude Code
			  - MCP server 是刚加入的，最好重启当前 Claude Code 会话，让工具列表刷新。
			2. 索引当前项目
			在 Claude Code 里直接说：
			Index this project with codebase-memory
			2. 或者命令行手动索引：
			codebase-memory-mcp cli index_repository '{"repo_path":"/home/opc/hiclaw/HiClaw"}'
			3. 确认已有项目
			codebase-memory-mcp cli list_projects
			4. 之后可以这样问我
			用 codebase-memory 找一下 Manager 创建 Worker 的调用链
			用 codebase-memory explore hiclaw-controller 里 Worker reconciler 周围的代码
			查一下修改 hiclaw-controller/internal/controller 会影响哪些符号
			用 query_graph 找所有 HTTP route 到 handler 的关系
			5. 可用 MCP 工具大概包括
			  - index_repository：索引仓库
			  - explore：围绕某个符号/文件做上下文探索
			  - query_graph：用 Cypher-like 查询图谱
			  - trace_path：追踪调用路径
			  - get_code_snippet：取代码片段
			  - detect_changes：分析当前改动影响范围

1.3 drawio skill
https://github.com/Agents365-ai/drawio-skill			  

1.3 PPT master 
https://github.com/hugohe3/ppt-master

1.3 An AI agent-led search engine
https://github.com/mvanhorn/last30days-skill



1.4 teach  (Teach the user a new skill or concept over multiple sessions, using the current directory as a stateful teaching workspace.)
https://github.com/mattpocock/skills/tree/main/skills/productivity

1.5 book-to-skill
https://github.com/virgiliojr94/book-to-skill

5. workflow script
~/.claude/workflows/
workflow 调用/Users/lingxkon/.claude/workflows/deep-research.workflow.mjs 研究harness engineering
