---
status: accepted
---

# 认证框架用 Spring Security，强制下线用令牌版本号自建

国内小微 SaaS 更常用 Sa-Token，因为它内置踢人下线、多账号体系和二级认证。本项目选择 Spring Security：官方维护、大版本兼容有保障、Argon2 与 OAuth2 模块完整、便于招人。代价是强制下线、租户切换与二级认证需自建——无状态 JWT 下用令牌版本号实现：版本写入 JWT claim，过滤器比对版本，版本变更即全部旧令牌失效；租户切换只换发令牌；敏感操作要求短时二次验证令牌。

## Considered Options

- Sa-Token：四项常用能力开箱即用，但核心维护者少、密码学能力薄、OAuth2 不够完整。
