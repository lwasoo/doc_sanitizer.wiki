# Quick Start

## 如果你是 Release 用户

你需要：
- 下载本项目 Release
- 准备一个可访问的模型 API
- 默认配置可以使用本机 [Ollama](https://ollama.com/download)，例如：

```powershell
ollama pull qwen2.5:7b-instruct-q4_K_M
```

工具通过 API 地址调用模型。模型可以在本机，也可以部署在内网服务器或其他兼容接口上；只要 GUI 里的 API 地址和模型名能访问即可。

Release 客户端启动后会进入侧边栏工作台，常用顺序是：

1. `脱敏`
2. `AI Prompt`
3. `还原`
4. `月报转 PPT`
5. `关于`

## 如果你是源码用户

```powershell
python -m pip install -r .\requirements.txt
python .\gui_converter.py
```

如需打包：

```powershell
python -m pip install -r .\requirements-build.txt
```

运行测试：

```powershell
python -m unittest discover -s tests -v
```

## 构建客户端

Windows:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build_windows.ps1
```

macOS:

```bash
bash scripts/build_macos.sh
```
