# Quick Start

## 如果你是 Release 用户

你需要：
- 下载本项目 Release
- 安装 [Ollama](https://ollama.com/download)
- 拉一个本地模型，例如：

```powershell
ollama pull qwen2.5:7b-instruct-q4_K_M
```

你不需要：
- Python
- pip
- 源码依赖

## 如果你是源码用户

```powershell
python -m pip install -r .\requirements.txt
python .\gui_converter.py
```

如需打包：

```powershell
python -m pip install -r .\requirements-build.txt
```
