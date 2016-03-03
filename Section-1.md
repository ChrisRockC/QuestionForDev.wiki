1. 动态库限制在8.0及以上，如果要上传AppStore的话app只能限制在8.0以上

2. framework也分动态库和静态库 官方都是动态库 第三方都是静态的  bundle 一般放一些图片资源 dylib才是动态库

3. 崩溃的发生分两种情况：SIGABRT（也称为EXC_CRASH），EXC_BAD_ACCESS（也可以显示在SIGBUS或SIGSEGV的名字下）。

   SIGABRT是很好解决的，因为它是可控的。终止该app的原因是系统发现这个app做了一些未经允许的事。相反，EXC_BAD_ACCESS难解决很多，因为它只发生在应用损坏的状态下，通常是由内存管理问题引起的。

4. 微信支付 开放平台先申请,然后返回商户号，然后再去申请

