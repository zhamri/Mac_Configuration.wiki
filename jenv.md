### Install jenv
```
% brew install jenv
```

### List all the installed JDK
```
% ls /Library/Java/JavaVirtualMachines/
adoptopenjdk-8.jdk	openjdk-11.jdk		openjdk.jdk
adoptopenjdk-8.jre	openjdk-17.jdk
jdk-11.0.8.jdk		openjdk-8.jdk
```

### Add JDK into jenv
```
% jenv add /Library/Java/JavaVirtualMachines/openjdk-8.jdk/Contents/Home/
% jenv add /Library/Java/JavaVirtualMachines/openjdk-11.jdk/Contents/Home/
% jenv add /Library/Java/JavaVirtualMachines/openjdk-17.jdk/Contents/Home/
```

### List all the registered JDK on jenv
```
% jenv versions 
  system
  1.8
  1.8.0.312
* 11 (set by /Users/zhamri/.java-version)
  11.0
  11.0.12
  17
  17.0
  17.0.1
  openjdk64-1.8.0.312
  openjdk64-11.0.12
  openjdk64-17.0.1
```

### Update .zshrc
```
% source .zshrc
```