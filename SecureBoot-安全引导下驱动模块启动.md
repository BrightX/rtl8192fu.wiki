# SecureBoot 安全引导下驱动模块启动

参考：[How to sign things for Secure Boot](https://ubuntu.com/blog/how-to-sign-things-for-secure-boot) 

前言：在 `SecureBoot` 安全引导启用的情况下，操作系统为了安全起见，无法启动未经过签名和不信任的内核驱动。所以，为了能够在 `SecureBoot` 启用的情况下正常启动内核驱动，一是要生成一个证书并让操作系统信任，二是要用该证书对驱动程序文件进行签名。

### 生成证书

创建一个命名为`openssl.cnf`的配置文件，你可以自定义`req_distinguished_name`下的内容：

```ini
# This definition stops the following lines choking if HOME isn't
# defined.
HOME                    = .
RANDFILE                = $ENV::HOME/.rnd 
[ req ]
distinguished_name      = req_distinguished_name
x509_extensions         = v3
string_mask             = utf8only
prompt                  = no

[ req_distinguished_name ]
countryName             = CN
stateOrProvinceName     = Beijing
localityName            = Beijing
0.organizationName      = BrightXu
commonName              = Secure Boot Signing For RTL8192fu
emailAddress            = BrightX@github.com

[ v3 ]
subjectKeyIdentifier    = hash
authorityKeyIdentifier  = keyid:always,issuer
basicConstraints        = critical,CA:FALSE
extendedKeyUsage        = codeSigning,1.3.6.1.4.1.311.10.3.6,1.3.6.1.4.1.2312.16.1.2
nsComment               = "OpenSSL Generated Certificate"

```

创建证书的密钥对

```bash
openssl req -config ./openssl.cnf -new -x509 -newkey rsa:2048 -nodes -days 36500 -outform DER -keyout "MOK.priv" -out "MOK.der"
```

执行之后会生成一个证书的密钥对，`MOK.priv`为证书的私钥，`MOK.der`为`DER`格式的公钥。

### 注册证书

注册证书，只需要用`mokutil`导入上面生成的证书公钥`MOK.der`

```bash
sudo mokutil --import MOK.der
```

![image](https://user-images.githubusercontent.com/47632184/190849319-6e629778-159e-4e9b-93ae-c9bb3dcc63de.png)

执行命令后会要求输入一个密码，该密码会在系统重启时注册证书时用到。

然后需要以超级用户的权限重启系统：

```bash
sudo reboot
```

加载`GRUB`前，会出现Shim的`MokManager`蓝屏界面，按下任意一个按键继续。

![press any key](https://user-images.githubusercontent.com/47632184/190849367-c64eccc5-9f01-47dc-a842-b2b570df66bb.png)

使用该屏幕选择`Enroll MOK`并按照菜单完成注册过程。

![select Enroll MOK](https://user-images.githubusercontent.com/47632184/190849394-697155dd-fd95-476c-afe9-834787a4a583.png)

![select continue](https://user-images.githubusercontent.com/47632184/190849425-75731def-eaef-4818-916e-bf79e6950e07.png)

![select yes](https://user-images.githubusercontent.com/47632184/190849438-b6c73f30-d13a-4d70-8e40-9f521f7b8068.png)

输入上面设置的密码，然后选择`reboot`。

![input password](https://user-images.githubusercontent.com/47632184/190849445-a8ebd74c-5542-48da-8858-ac09048cdb5a.png)

![select reboot](https://user-images.githubusercontent.com/47632184/190849455-ce315792-a371-4fd6-ae28-bbf521f74146.png)

### 签名驱动模块

对驱动模块进行签名需要上面生成的证书的私钥和公钥，这里以 **[BrightX/rtl8192fu](https://github.com/BrightX/rtl8192fu)** 为例：

```bash
kmodsign sha512 MOK.priv MOK.der 8192fu.ko
```

可以通过检查模块是否包含字符串 `~Module signature appended~` 来验证模块是否已签名：

```bash
hexdump -Cv 8192fu.ko | tail -n 5
```

```
0023bb50  25 87 06 34 0b 3e cd e1  a9 94 4e 07 a7 d7 b4 93  |%..4.>....N.....|
0023bb60  80 00 00 02 00 00 00 00  00 00 00 02 11 7e 4d 6f  |.............~Mo|
0023bb70  64 75 6c 65 20 73 69 67  6e 61 74 75 72 65 20 61  |dule signature a|
0023bb80  70 70 65 6e 64 65 64 7e  0a                       |ppended~.|
0023bb89
```

然后将这个驱动模块插入内核即可正常使用。

### 关于`dkms`的驱动

我注意到，`dkms`会在`/var/lib/shim-signed/mok`下默认生成一个证书的密钥对，并会用该证书在系统内核升级时对驱动进行签名。因此，对于`dkms`管理的驱动，可以直接注册这个证书，而不再对驱动模块进行手动签名。

```bash
sudo mokutil --import /var/lib/shim-signed/mok/MOK.der
```

会让你设置一个密码用于注册证书，然后以超级用户的权限执行重启命令，并在系统启动时输入这个密码。

```bash
sudo reboot
```

### 删除证书

```bash
sudo mokutil --delete MOK.der
```

会让你设置一个密码用于删除证书，然后以超级用户的权限执行重启命令，并在系统启动时输入这个密码。

```bash
sudo reboot
```

