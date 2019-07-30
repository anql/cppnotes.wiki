# dumpReferenceTables
```C++
static jclass vm_class = NULL;
static jmethodID dump_mid = NULL;

static void dumpReferenceTables() {
	ScopedJNIEnv spEnv;
	if (NULL == vm_class) {
		ScopedLocalRef<jclass> cls(spEnv.get(), spEnv.get()->FindClass("dalvik/system/VMDebug"));
		vm_class = (jclass)spEnv.get()->NewGlobalRef(cls.get());
		dump_mid = spEnv.get()->GetStaticMethodID( vm_class, "dumpReferenceTables", "()V" );
	}
	spEnv.get()->CallStaticVoidMethod( vm_class, dump_mid );
}

```
# addr2line
Android NDK so crash，定位目标代码使用 arm-linux-androideabi-addr2line
命令行位于：
```
$NDK_HOME/toolchains/arm-Linux-androideabi-4.9/prebuilt/darwin-x86_64/bin/arm-linux-androideabi-addr2line
```

用法示意：

```
arm-linux-androideabi-addr2line -e 有符号的so crash内存地址
```

另外IDA也是一个强大的工具。

What is IDA all about?

IDA is a Windows, Linux or Mac OS X hosted multi-processor disassembler and debugger that offers so many features it is hard to describe them all. Just grab an evaluation version if you want a test drive.
An executive summary is provided for the non-technical user.

***
更多参考：
- [如何使用arm-linux-androideabi-addr2line 查看函数名](http://blog.sina.com.cn/s/blog_5674d1880101gvmj.html)
- [How to use addr2line in Android](http://stackoverflow.com/questions/5314036/how-to-use-addr2line-in-android)