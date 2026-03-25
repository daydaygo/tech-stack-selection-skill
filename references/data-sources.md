# 数据源说明

## 权威数据源

### ThoughtWorks 技术雷达
- 地址：https://www.thoughtworks.com/radar
- 用途：技术成熟度评估
- 分级：Adopt / Trial / Assess / Hold
- 更新：每年两次

### StackShare
- 地址：https://stackshare.io
- 用途：行业采用率、技术栈对比
- 数据：技术采用公司、评分、替代方案

### GitHub
- 用途：社区活跃度评估
- 关键指标：
  - Stars 数量
  - Contributors 数量
  - 最近更新时间
  - Open/Closed Issues 比例
  - Release 频率

### CVE Details
- 地址：https://www.cvedetails.com
- 用途：安全漏洞查询
- 数据：历史 CVE、严重程度、修复版本

### 官方文档
- 各技术官网文档
- 官方博客
- Release Notes

## 数据获取方式

### context7
搜索技术官方文档，获取最新特性、配置、最佳实践。

### gh_grep
搜索 GitHub 代码示例，了解：
- 实际使用模式
- 常见问题解决方案
- 社区实践

### WebFetch
访问特定页面获取：
- 技术雷达评级
- StackShare 数据
- 安全公告

## 数据时效性要求

| 数据类型 | 更新频率要求 |
|----------|--------------|
| 社区活跃度 | 最近 1 个月 |
| 安全漏洞 | 最近 1 年 |
| 版本信息 | 最新稳定版 |
| 行业案例 | 最近 2 年 |