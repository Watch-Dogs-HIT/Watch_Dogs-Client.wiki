![watch_dogs.jpg](https://upload-images.jianshu.io/upload_images/5617720-75d58e629464e301.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## Watch_Dogs-Client
Watch_Dogs-Client 是一个基于Linux /proc文件系统基于Python实现的远程Linux主机及进程的监控客户端, 可以通过API方便的获取远程主机及进程的资源占用情况及管理进程. Web层面基于Flask进行开发, 具有简单的请求来源验证及异步能力. 并通过Tornado构建flask容器来进行长期服务.

### 源码地址
项目地址 - [Watch_Dogs-Client](https://github.com/Watch-Dogs-HIT/Watch_Dogs-Client)    
系统地址 - [Watch_Dogs](https://github.com/Watch-Dogs-HIT)    

### 文件结构说明
```
├── LICENSE                                 
├── logger.conf                             // 日志相关配置
├── README.md                               // README
├── requirements.txt                        // 依赖环境
├── RunClient.sh                            // 监控&自动重启脚本
├── setting.json                            // 配置文件
├── setting.py                              // 静态配置
├── Core                                    // 核心功能实现
│   ├── __init__.py                         
│   ├── prcess_exception.py                 // 进程异常
│   ├── process_manage.py                   // 进程管理
│   ├── process_monitor.py                  // 进程监控
│   ├── sys_monitor.py                      // 系统监控
├── Test                                    // 部分单元测试和测试代码
│   ├── flask_async_demo
│   │   ├── flask_monkey_patch.py
│   │   ├── flask_threadpoolexecute.py
│   │   ├── flask_thread.py
│   │   └── __init__.py
│   ├── __init__.py
│   ├── just4test.py
│   ├── test_data.dat
│   ├── test_process_manage.py
│   ├── test_process_monitor.py
│   ├── test_sys_monitor.py
│   └── xmlrpc_demo
│       ├── __init__.py
│       ├── xmlrpc_client.py
│       └── xmlrpc_server.py
└── Watch_Dogs-Client.py                    // 系统入口
```

### 快速入门

1. [环境配置](https://github.com/Watch-Dogs-HIT/Watch_Dogs-Client/wiki/%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE)
1. [启动](https://github.com/Watch-Dogs-HIT/Watch_Dogs-Client/wiki/%E5%90%AF%E5%8A%A8)
1. [快速部署脚本](https://github.com/Watch-Dogs-HIT/Watch_Dogs-Client/wiki/%E5%BF%AB%E9%80%9F%E9%83%A8%E7%BD%B2%E8%84%9A%E6%9C%AC)
1. [异常处理](https://github.com/Watch-Dogs-HIT/Watch_Dogs-Client/wiki/%E5%BC%82%E5%B8%B8%E5%A4%84%E7%90%86)

### 核心功能实现
1. [系统监测](https://github.com/Watch-Dogs-HIT/Watch_Dogs-Client/wiki/%E7%B3%BB%E7%BB%9F%E7%9B%91%E6%B5%8B)
1. [进程监测](https://github.com/Watch-Dogs-HIT/Watch_Dogs-Client/wiki/%E8%BF%9B%E7%A8%8B%E7%9B%91%E6%B5%8B)
1. [进程管理](https://github.com/Watch-Dogs-HIT/Watch_Dogs-Client/wiki/%E8%BF%9B%E7%A8%8B%E7%AE%A1%E7%90%86)
1. [来源验证, Web服务](https://github.com/Watch-Dogs-HIT/Watch_Dogs-Client/wiki/%E6%9D%A5%E6%BA%90%E9%AA%8C%E8%AF%81,-Web%E6%9C%8D%E5%8A%A1)

### API接口文档
1. [API接口文档](https://github.com/Watch-Dogs-HIT/Watch_Dogs-Client/wiki/API%E6%8E%A5%E5%8F%A3%E6%96%87%E6%A1%A3)

### 不足/改进
1. [当前存在的问题](https://github.com/Watch-Dogs-HIT/Watch_Dogs-Client/wiki/%E5%BD%93%E5%89%8D%E5%AD%98%E5%9C%A8%E7%9A%84%E9%97%AE%E9%A2%98)

### 项目名称
项目名称及LOGO来自于Ubisoft与2014年发布的动作冒险游戏 [Watch Dogs](https://www.ubisoft.com/en-us/game/watch-dogs/)

### License
WTFPL License
