二, 控制和回传信息方式

控制

①短信控制：

优点：实时且方便快捷。

缺点：高版本无法通过abortBroadcast()拦截短信。用户能感知到收到的控制短信。

无法同时控制被感染的用户手机（每台手机都需要逐一发送控制短信）。

②远程服务器控制:

优点：实时控制大量被感染的用户手机

缺点：需要联网

③解析twitter/weibo等互联网公开网址作为控制指令：

优点：能同时控制大量被感染的用户手机

缺点：无法单一控制，需要联网



信息回传

①邮件回传信息：

优点：回传大量信息

缺点：需要预留发送邮箱和密码

②上传信息到服务器：

优点：用户无感知,且能实时回传信息

缺点:   需要联网

③短信回传：

优点：方便迅速，且能做蠕虫传播手段。

缺点：回传信息少，切会暴露回传的手机号，未删除发送短信可能会被用户感知。





三,



四,N-Gram随机数判断引擎



五,excel

 =VLOOKUP(G4,B3:E12,4)



六, 用前后端





七,了解GFW的网络请求过滤原理，分析列出各种不同绕过方法的优劣点。

- 2.1域名解析服务缓存污染
- 2.2针对境外的IP地址封锁
- 2.3IP地址特定端口封锁
- 2.4无状态TCP协议连接重置
- 2.5对加密连接的干扰
- 2.6TCP协议关键字阻断
- 2.7对破网软件的反制
- 2.8间歇性完全封锁
  - 2.8.1间歇性封锁国际出口
  - 2.8.2境内骨干路由器间歇性阻断
- [2.9深度包检测]
- 2.10针对IPv6协议的审查
- 2.11对电子邮件通讯的拦截
- 2.12网络攻击





八,爬取@360.cn





二十二,解密勒索软件

    生成密码的函数
            //creates random password for encryption
            public string CreatePassword(int length)
            {
                const string valid = 		"abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890*!=&?&/";
                StringBuilder res = new StringBuilder();
                Random rnd = new Random();
                while (0 < length--){
                    res.Append(valid[rnd.Next(valid.Length)]);
                }
                return res.ToString();
            }
    



          String password=CreatePassword(15);
          String file="C:\\Users\\tangsilian\\Desktop\\排位赛\\locked";
          加密关键函数
            //Encrypts single file
            public void EncryptFile(string file, string password)
            {
    
                byte[] bytesToBeEncrypted = File.ReadAllBytes(file);
                byte[] passwordBytes = Encoding.UTF8.GetBytes(password);
    
                // Hash the password with SHA256
                passwordBytes = SHA256.Create().ComputeHash(passwordBytes);//输出为64位
    0098C6FE78B5E2A05B0D7546BEC54E691668E13909685F0B4DA5797429B5A699 sha256 32
    8891589825f1cec761c98c9f8cb18b57 md5 32
                byte[] bytesEncrypted = AES_Encrypt(bytesToBeEncrypted, passwordBytes);
    
                File.WriteAllBytes(file, bytesEncrypted);
                System.IO.File.Move(file, file+".locked");
            }
            解密函数
            先把password用一个hash散列函数
            
            
            

docx文件的格式

pptx文件的格式

xlsx文件的格式

xlsx: 80,75

    public static void main(String[] args) throws IOException {
    
        String filepath = null;
            //读取解密后的文件头
        readfilehead(filepath);
    }
    
    //读取解密后的文件头
    protected static void readfilehead(String filepath) {
    
    }






























