# Doc Guard · 工程资料保卫战引擎

[中文](README.md) | English

> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准
面向工程资料与文档的智能审查引擎：对上传文档做合规检查与风险探测，输出可核验的自测证据。曾用于「创青春」参赛作品「工程资料保卫战」。

## 目录结构

```
doc_guard/
├── agent_docs.py        # 审查智能体
├── policy_docs.py       # 审查策略
├── run_selftest_docs.py # 自测入口
└── results/             # 自测与闸门探测证据（JSON）
```

## 快速开始

```bash
python run_selftest_docs.py
```

依赖：Python 3.10+。


## Agent 一键接入

给智能体/Agent 用的最短路径：

```bash
# 1. 安装
git clone https://github.com/tanbopiao/doc-guard.git && cd doc-guard

# 2. 验证（从源码克隆本仓后）
# 见 README 快速开始
```

完整自装手册（环境确认 → 安装 → 接入方式 → 验证 → 常见问题）见 **[docs/agent-setup.md](docs/agent-setup.md)**；何时用哪个组件见根目录 `SKILL.md`。
## 设计要点

- 策略与智能体分离，审查规则可配置；
- 每次自测与探测结果落 `results/` 留证，可复核、可重放。

## 协议

代码以 MIT 协议开源。

## Skill 封装

仓库根目录带 `SKILL.md`（Agent Skills 格式）：name/description 前言＋用法与输出说明，可直接挂入支持技能的智能体。

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->


## Contact / 联系

- Email: [195162494@qq.com](mailto:195162494@qq.com)
- Website / 官网: [huodouai.com](https://www.huodouai.com)


## FAQ

**What is doc-guard?**
Doc Guard · 工程资料保卫战引擎 (doc-guard) — 面向工程资料与文档的智能审查引擎：对上传文档做合规检查与风险探测，输出可核验的自测证据。曾用于「创青春」参赛作品「工程资料保卫战」。. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.
