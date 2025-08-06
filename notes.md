admin 1EwsT2G5DGnpJxiU 改为123
1. 自选文件共享功能增强
批量分享：支持多文件/文件夹批量分享
分享模板：预设分享配置模板
分享统计：访问统计、下载统计
分享权限：更细粒度的分享权限控制
2. 技术亮点扩展
微服务改造：将单体应用拆分为微服务
缓存优化：添加 Redis 缓存层
消息队列：文件处理异步化
监控告警：添加 Prometheus 监控
3. 现代化改进
容器化：Docker + Kubernetes 部署
CI/CD：自动化构建和部署
API文档：Swagger 文档生成
单元测试：提高测试覆盖率

├── main.go                 # 程序入口
├── cmd/                    # 命令行接口层
│   ├── root.go            # 主命令和服务器启动
│   └── ...                # 各种子命令
├── http/                   # HTTP 处理层
│   ├── http.go            # 路由配置
│   ├── auth.go            # 认证处理
│   ├── resource.go        # 文件资源操作
│   ├── share.go           # 文件分享功能
│   └── ...
├── storage/                # 存储抽象层
├── auth/                   # 认证模块
├── users/                  # 用户管理
├── files/                  # 文件操作
├── settings/               # 配置管理
├── share/                  # 分享功能
├── frontend/               # 前端资源
├── errors/                 # 错误管理
Web框架：Gorilla Mux (路由)
数据库：Bolt DB (嵌入式)
认证：JWT + 多种认证方式
文件系统：Afero (文件系统抽象)
命令行：Cobra (CLI框架)

框架：Vue 3 + TypeScript
状态管理：Pinia
路由：Vue Router
构建工具：Vite
UI组件：自定义组件 + Material Icons

用户认证系统
支持多种认证方式：JSON Auth、Proxy Auth、No Auth
JWT Token 管理
用户权限控制

干了什么：
修改ip地址，0.0.0.0
修改密码限制