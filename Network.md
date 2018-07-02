## 常见网络问题排错
**Q**: QSSLSocket unavailable on Ubuntu 18.04，无法发送邮件   
**A**: Ubuntu新版使用了新的OpenSSL库，与Qt自带的SSLSocket不兼容，请按照以下方法安装老版本库：

```bash
sudo apt install libssl1.0-dev
```