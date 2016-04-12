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

# 3. no ad on ios 9 device
ios 9 allow https only default,so you need http.

**Solution:** enable http
![](https://github.com/keymobdev/Keymob-Ad-Lib-for-IOS/blob/master/httprequest.jpg)

# 4. add keymob sdk folder to project but no ad shown
log show not support Admob or not support Inmobi ,but I have add Admob foler to project.
**Solution:** add force_load flag for platform you used.
![](https://github.com/keymobdev/Keymob-Ad-Lib-for-IOS/blob/master/otherlinker.jpg)

# 5. All works well on simulator iphone 5s  ,but fail on simulator iphone 4s
when run on simulator iphone 4s ,show log not support Admob and Inmobi that you have add to project.

**Solution:** upgrade ios sdk and adapter,old version not contains i386 code.

# 6. app crash when show banner in cocos2dx app and show error 
![](https://github.com/keymobdev/keymobdev.github.io/blob/master/error/autolayerror.jpg)

**Solution:**  
add [super layoutSubviews] in method layoutSubviews or file CCEAGLView-ios.mm

# 7. Dumplicate symbol xxxx libInmobiAdapter.a
![](https://github.com/keymobdev/keymobdev.github.io/blob/master/error/dumplicatecode.jpg)

**Solution:**
remove libInmobiAdapter.a from other linker flag force_load

# 8. undefine symbol xxxx

**Solution:** make sure you have add all frameworkds 

![](https://github.com/keymobdev/Keymob-Ad-Lib-for-IOS/blob/master/framework.jpg)
