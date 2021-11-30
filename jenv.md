## Install openjdk
```
% brew install openjdk@8
% brew install openjdk@11
% brew install openjdk@17
```

### Java wrappers to find the JDKs
```
% sudo ln -sfn /usr/local/opt/openjdk@8/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-8.jdk
% sudo ln -sfn /usr/local/opt/openjdk@11/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-11.jdk
% sudo ln -sfn /usr/local/opt/openjdk@17/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-17.jdk

% echo 'export PATH="/usr/local/opt/openjdk@8/bin:$PATH"' >> ~/.zshrc
% echo 'export PATH="/usr/local/opt/openjdk@11/bin:$PATH"' >> ~/.zshrc
% echo 'export PATH="/usr/local/opt/openjdk@17/bin:$PATH"' >> ~/.zshrc

% source ~/.zshrc
```

### For compilers to find openjdk
```
% export CPPFLAGS="-I/usr/local/opt/openjdk@8/include"
% export CPPFLAGS="-I/usr/local/opt/openjdk@11/include"
% export CPPFLAGS="-I/usr/local/opt/openjdk@17/include"
```

## Install jenv
```
% brew install jenv
```

### Initialize jenv
```
% echo eval "$(jenv init -)" >> /Users/zhamri/.zshrc
% source .zshrc
```

### Automated code inserted in .zshrc
```
eval export PATH="/Users/zhamri/.jenv/shims:${PATH}"
export JENV_SHELL=zsh
export JENV_LOADED=1
unset JAVA_HOME
source '/usr/local/Cellar/jenv/0.5.4/libexec/libexec/../completions/jenv.zsh'
jenv rehash 2>/dev/null
jenv refresh-plugins
jenv() {
  typeset command
  command="$1"
  if [ "$#" -gt 0 ]; then
    shift
  fi

  case "$command" in
  enable-plugin|rehash|shell|shell-options)
    eval `jenv "sh-$command" "$@"`;;
  *)
    command jenv "$command" "$@";;
  esac
}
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

### Switch JDK versions
```
% jenv local 11
% jenv local 17

% jenv local 1.8
% java -version 
openjdk version "1.8.0_312"
OpenJDK Runtime Environment (build 1.8.0_312-bre_2021_10_20_23_15-b00)
OpenJDK 64-Bit Server VM (build 25.312-b00, mixed mode)
```

### Reference
1. https://eliflores.dev/blog/post/working-with-different-java-versions/
1. https://mkyong.com/java/how-to-install-java-on-mac-osx/