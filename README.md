# jar 檔執行報錯
```
Error: A JNI error has occurred, please check your installation and try again
Exception in thread "main" java.lang.UnsupportedClassVersionError: org/springframework/boot/loader/launch/JarLauncher has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 52.0
```
原因： SpringBoot 與 JDK 版本衝突；SpringBoot 版本 > 3.0 暫不支援 JDK1.8


# 啟動 jar/SpringBoot 時報錯
```
No active profile set, falling back to default profiles: default
```


# Java Security 錯誤
$JAVA_HOME/jre/lib/security.SecurityPermission 添加
```
grant {
    permission java.security.SecurityPermission "putProviderProperty.BC";
    permission java.security.SecurityPermission "insertProvider.BC";
};
```
