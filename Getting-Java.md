Oracle recently locked down their downloads because they are a **[REDACTED]** company.

Fortunately you don't have to use an account:

https://gist.github.com/wavezhang/ba8425f24a968ec9b2a8619d7c2d86a6

Here are several premade links for commonly used Java versions:

[1.8.0_181 - Linux x64](https://javadl.oracle.com/webapps/download/GetFile/1.8.0_181-b13/96a7b8442fe848ef90c96a2fad6ed6d1/linux-i586/jdk-8u181-linux-x64.tar.gz)

[1.8.0_181 - Windows x64](https://javadl.oracle.com/webapps/download/GetFile/1.8.0_181-b13/96a7b8442fe848ef90c96a2fad6ed6d1/windows-i586/jdk-8u181-windows-x64.exe)

[1.8.0.201 - Linux x64](https://javadl.oracle.com/webapps/download/GetFile/1.8.0_201-b09/42970487e3af4f5aa5bca3f542482c60/linux-i586/jdk-8u201-linux-x64.tar.gz)

[1.8.0.201 - Windows x64](https://javadl.oracle.com/webapps/download/GetFile/1.8.0_201-b09/42970487e3af4f5aa5bca3f542482c60/windows-i586/jdk-8u201-windows-x64.exe)

[1.8.0_291 - Linux x64](https://javadl.oracle.com/webapps/download/GetFile/1.8.0_291-b10/d7fc238d0cbf4b0dac67be84580cfb4b/linux-i586/jdk-8u291-linux-x64.tar.gz)

[1.8.0_291 - Windows x64](https://javadl.oracle.com/webapps/download/GetFile/1.8.0_291-b10/d7fc238d0cbf4b0dac67be84580cfb4b/windows-i586/jdk-8u291-windows-x64.exe)

[11.0.10_9 - Linux x64](https://download.oracle.com/otn-pub/java/jdk/11.0.11%2B9/ab2da78f32ed489abb3ff52fd0a02b1c/jdk-11.0.11_linux-x64_bin.tar.gz)

[11.0.10_9 - Windows x64](https://download.oracle.com/otn-pub/java/jdk/11.0.11%2B9/ab2da78f32ed489abb3ff52fd0a02b1c/jdk-11.0.11_windows-x64_bin.exe)

(for the Java 11 links, you may have to use **wget**. Example:

```
wget -c --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie" https://download.oracle.com/otn-pub/java/jdk/11.0.11%2B9/ab2da78f32ed489abb3ff52fd0a02b1c/jdk-11.0.11_windows-x64_bin.exe 
```

To create your own links, you can follow [this link](https://www.oracle.com/java/technologies/oracle-java-archive-downloads.html) and use inspect element to find the parts of the url.

If you are comfortable with IDEs and debugging, you may appreciate a DCE patched JDK. This will allow you to reload java files during game runtime. The version of DCE you will want for NFM patches an existing Java 8u181 install, so make sure you have that already. Preferably a second install, to keep things clean, but that's not required.

Find it here: http://dcevm.github.io/

Download the Java 8 update 181 binary and follow the instructions under **Usage**