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

