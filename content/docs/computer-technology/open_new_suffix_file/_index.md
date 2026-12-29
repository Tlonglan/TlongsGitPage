---
title: "为新的后缀文件指定双击打开方式"
draft: false
# 内容属性
tags: [5-方案教程, 4-案例]
series: []
categories: [计算机, 文件]
type: docs
# 时间属性
date: 2026-12-29
lastmod: 2026-12-29
# 其他配置字段
description: ""
layout: single
---


以为一台新的电脑重新配置.aiproj 的打开方式（即双击可打开.aiproj）为例，展示怎样通过注册表为新的后缀文件指定双击打开方式。
> 注：.aiproj 实际是一个数据库文件，使用python脚本 app.py打开访问。


### 步骤
1. 按下`win + R`，唤起命令输入框，输入`regedit`，打开注册表
2. 在注册表里导航到路径：`计算机\HKEY_CLASSES_ROOT`，在这个项下创建 `AIProject.File`
3. 在 `计算机\HKEY_CLASSES_ROOT\AIProject.File` 这个项下创建 `shell\open\command`，
4. 把 `计算机\HKEY_CLASSES_ROOT\AIProject.File\shell\open\command` 中的默认值修改为下面的值：
```
"E:\CondaEnv\ScriptDev\pythonw.exe" "E:\GitCode\AI提示词管理-v2\app.py" "%1"
```

其中 `E:\CondaEnv\ScriptDev\pythonw.exe` 是需要运行的python环境解释器
`E:\GitCode\AI提示词管理-v2\app.py` 是需要调用的 python 脚本 

5. 导航到 `计算机\HKEY_CLASSES_ROOT`，在在这个项下创建 `.aiproj`
把这个项的默认值修改为第一步创建的项目名字，在这个例子中则修改为 `AIProject.File`

修改好之后，即可双击打开.aiproj这个新的后缀格式


### 注意事项

如果没有生效，就尝试导航到路径：
`计算机\HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts.aiproj\UserChoice`

如果存在这个 UserChoice 项，直接右键删除它。然后，打开任务管理器，找到“Windows 资源管理器”，右键选择“重新启动”。这一步会强制系统重新加载关联，不需要关机重启