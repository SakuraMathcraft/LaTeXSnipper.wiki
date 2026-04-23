<mark>对于网络环境不佳（最新版已经去除超时逻辑）/第一次预热失败的用户，可打开设置——打开缓存目录——返回pix2text目录（上一级），下载v2.0发布页面下的<mark>

https://github.com/SakuraMathcraft/LaTeXSnipper/releases/tag/v2.0
<mark>pix2text.rar文件解压到原位置（C:\Users\用户名\AppData\Roaming\pix2text）并替换，OCR.rar压缩文件里面的两个文件（cnocr和cnstd）也放到C:\Users\用户名\AppData\Roaming下，重启程序即可使用。<mark>

# 如果上述方法均不能解决问题，没关系，我们有GLM-OCR作为兜底！下面是教程。

# 1.首先去ollama官网 https://ollama.com/download 下载ollama客户端：
<img width="1256" height="613" alt="image" src="https://github.com/user-attachments/assets/d5a92e56-8ea3-4e94-ba1b-b2d4c1d7889a" />
 
## 安装完成后打开powershell，输入ollama -v，出现版本号即安装成功：
<img width="1483" height="762" alt="image" src="https://github.com/user-attachments/assets/d6720cd7-1b5b-4688-b8b3-e9ea9e64290f" />

# 2.拉取模型

## 终端输入：ollama pull glm-ocr:latest
<img width="1483" height="762" alt="image" src="https://github.com/user-attachments/assets/b98c4d9c-ddcb-40a9-bf17-6b066811a75a" />

# 3.启动通信服务

## 终端输入：ollama serve
<img width="1483" height="762" alt="image" src="https://github.com/user-attachments/assets/13542dc5-6e29-40b7-834f-b0f5a55ac26b" />

# 4.在LaTeXSnipper设置页面配置GLM-OCR模型
## 下拉框选择GLM-OCR，应用预设后，把glm-ocr改为glm-ocr:latest，点击测试链接：
<img width="752" height="914" alt="image" src="https://github.com/user-attachments/assets/6010b77d-7e4d-412b-beac-0964b9665daa" />

## 测试链接成功后即可正常使用软件的所有功能。以后每次使用前打开终端输入 ollama serve 就行了

