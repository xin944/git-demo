# Git 实践周作业 - Python 贪吃蛇小游戏


## 一、学习资料来源及相关链接
1. Git 官方文档：https://git-scm.com/doc

---

## 二、实践流程（安装、配置、使用过程）
1. **Git 环境安装与配置**
   - 下载并安装 Git 2.54.0 版本
   - 配置全局用户名和邮箱：
     ```bash
     git config --global user.name "xin944"
     git config --global user.email "2381748689@qq.com"

遇到的问题及解决方法
问题 1：PowerShell 无法识别 git 命令
现象：执行 git 命令时提示 “无法将 git 项识别为 cmdlet”
原因：Git 安装后环境变量未实时同步，PowerShell 未加载 Git 路径
解决方法：
关闭所有 PowerShell 窗口并重新打开
改用 CMD 或 Git Bash 执行命令
手动检查并添加 Git 安装路径到系统环境变量 Path 中


问题 2：Python 3.13 运行 pygame 出现 TypeError
现象：pygame.font.SysFont(None, 30) 报错 expected str, bytes or os.PathLike object, not int
原因：Python 3.13 与 pygame 2.6.1 存在兼容性 bug，None 参数导致字体初始化失败
解决方法：
替换字体加载方式，直接指定系统字体文件路径


通过本次 Git 实践周任务，我系统学习了 Git 版本控制的核心概念与操作流程。掌握了 git init、git add、git commit、git push 等基础命令，理解了本地仓库与远程仓库的协作模式。