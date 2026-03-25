# Go 微服务框架选型报告: go-zero vs Kratos

## 问题澄清

用户提到的 "krill" 在 Go 生态中不存在主流的微服务框架。根据搜索结果，推测用户实际想比较的是 **go-kratos/kratos** (B站开源的微服务框架)。

以下分析基于 **go-zero** 与 **kratos** 的对比。

---

## 框架概览

| 维度 | go-zero | kratos |
|------|---------|--------|
| GitHub Stars | 32.8k | 25.6k |
| 开发者 | 七牛云 | Bilibili |
| 首次发布 | 2020年 | 2019年 |
| 协议 | MIT | MIT |
| CNCF Landscape | 已收录 | 未收录 |

---

## 核心特性对比

### 1. 架构理念

**go-zero**
- 强调"约定优于配置"
- 内置工程实践，开箱即用
- Handler → Logic → Model 三层架构强制约束
- 代码生成工具 goctl 覆盖全流程

**kratos**
- 强调"简洁设计，灵活扩展"
- 提供基础能力，开发者自行组装
- 项目结构灵活，无强制约束
- 代码生成工具 kratos CLI

### 2. 内置能力

| 能力 | go-zero | kratos |
|------|---------|--------|
| 服务发现 | 内置(Etcd/Consul等) | 接口设计,需插件 |
| 熔断器 | 内置自适应熔断 | 需手动集成 |
| 限流 | 内置自适应限流 | 需手动集成 |
| 降载 | 内置自适应降载 | 需手动集成 |
| 链路追踪 | 内置支持 | 内置支持(OpenTelemetry) |
| 配置中心 | 内置支持 | 内置支持 |

### 3. 开发体验

**go-zero**
```bash
# 定义 API
goctl api -o greet.api

# 生成代码
goctl api go -api greet.api -dir .
```

**kratos**
```bash
# 创建项目
kratos new helloworld

# 生成 proto
kratos proto add api/helloworld/v1/helloworld.proto
kratos proto server api/helloworld/v1/helloworld.proto
```

### 4. 学习曲线

**go-zero**
- 学习曲线: 中等
- 需要学习 .api 文件语法
- goctl 生成的代码结构固定
- 文档完善,中文社区活跃

**kratos**
- 学习曲线: 较陡
- 需要熟悉 Protobuf/gRPC
- 架构灵活意味着选择更多
- 文档完善,但示例相对较少

---

## 团队适配分析

### 用户背景
- 团队规模: 3人
- 微服务经验: 无

### go-zero 优势
1. **开箱即用的工程实践** - 内置熔断、限流、降载等能力,无需从零搭建
2. **强制约束** - 三层架构固定,新手不容易犯错
3. **丰富的中文文档和社区** - 国产框架,中文资源丰富
4. **goctl 代码生成** - 大幅减少样板代码

### go-zero 劣势
1. **灵活性受限** - 架构约束强,定制成本高
2. **学习 .api 语法** - 额外学习成本

### kratos 优势
1. **架构灵活** - 可根据需求自由组装
2. **云原生标准** - 遵循标准 Protobuf/gRPC
3. **插件化设计** - 可替换各层组件

### kratos 劣势
1. **需要决策的地方多** - 对新手不友好
2. **内置能力少** - 需要手动集成熔断、限流等
3. **学习成本高** - 需要深入理解微服务概念

---

## 建议

### 推荐: go-zero

**理由:**

1. **降低入门门槛**
   - 3人小团队,无微服务经验,go-zero 的强制约束反而降低了决策成本
   - 内置的工程实践避免了从零搭建的复杂性

2. **快速产出**
   - goctl 代码生成工具让团队快速上手
   - 一条命令生成完整项目骨架

3. **中文生态完善**
   - 官方中文文档完善
   - 社区活跃,问题容易找到解决方案

4. **生产验证**
   - 七牛云内部大规模使用
   - CNCF Landscape 收录,生态成熟

### 学习路径建议

1. 第一周: 学习 go-zero 基础概念和 .api 语法
2. 第二周: 使用 goctl 生成项目,理解三层架构
3. 第三周: 实现一个简单的 CRUD 服务
4. 第四周: 学习服务发现、熔断、限流等内置能力

### 后续考虑

如果团队未来:
- 需要更高的架构灵活性
- 深入理解了微服务模式
- 有定制化需求

可以考虑迁移到 kratos,但其学习成本需要评估。

---

## 参考

- go-zero: https://go-zero.dev
- kratos: https://go-kratos.dev
- go-zero GitHub: https://github.com/zeromicro/go-zero
- kratos GitHub: https://github.com/go-kratos/kratos