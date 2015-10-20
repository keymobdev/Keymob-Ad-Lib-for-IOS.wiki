# 1.Undefined symbols for architecture arm64 SFSafariViewController 
Error occurred while packaging the application:
SafariServices
Undefined symbols for architecture arm64:
  "_OBJC_METACLASS_$_SFSafariViewController", referenced from:
      _OBJC_METACLASS_$_IMSafariViewController in libInmobiAdapter.a(IMSafariViewController.o)
  "_OBJC_CLASS_$_SFSafariViewController", referenced from:
      _OBJC_CLASS_$_IMSafariViewController in libInmobiAdapter.a(IMSafariViewController.o)
ld: symbol(s) not found for architecture arm64
**Solution:**delete inmobi folder.inmobi reqired ios 9,so,if you are compile with old version ios sdk,you will get this error.

# 2.does not contain bitcode
ld: '/Users/shuzhenguo/Downloads/Keymob-Ad-Lib-for-IOS-master/keymobsdk/plugins/Baidu/libBaiduAdapter.a(BaiduMobAdAjaxAgent.o)' does not contain bitcode. You must rebuild it with bitcode enabled (Xcode setting ENABLE_BITCODE), obtain an updated library from the vendor, or disable bitcode for this target. for architecture armv7
clang: error: linker command failed with exit code 1 (use -v to see invocation)

**Solution:** disable bitcode,caused by baidu platform not contains bitcode
![](https://github.com/keymobdev/Keymob-Ad-Lib-for-IOS/blob/master/bitcode.jpg)