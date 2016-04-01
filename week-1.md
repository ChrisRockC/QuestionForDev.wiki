1. 动态库限制在8.0及以上，如果要上传AppStore的话app只能限制在8.0以上

2. framework也分动态库和静态库 官方都是动态库 第三方都是静态的  bundle 一般放一些图片资源 dylib才是动态库

3. 崩溃的发生分两种情况：SIGABRT（也称为EXC_CRASH），EXC_BAD_ACCESS（也可以显示在SIGBUS或SIGSEGV的名字下）。

   SIGABRT是很好解决的，因为它是可控的。终止该app的原因是系统发现这个app做了一些未经允许的事。相反，EXC_BAD_ACCESS难解决很多，因为它只发生在应用损坏的状态下，通常是由内存管理问题引起的。

4. 微信支付 开放平台先申请,然后返回商户号，然后再去申请

5. App 上架之后是可以修改名称的 在打包提交更新的时候  edit 修改

6. build 只是标示你构建的版本

7. 表情 文字一起和服务器交互  一般后台做相关的转码工作

8. 关于电商应用  京东的图片都是很小的，他们对图片的处理方式，以后要学习

9. 以后在项目中的尽量用block传值 通知来刷新数据

10. 通知是一种非常常用的传递消息的机制，而且可以非常好的节省资源，不用消耗资源来不停的检查信息状态。

11. WebP格式，谷歌（google）开发的一种旨在加快图片加载速度的图片格式。图片压缩体积大约只有JPEG的2/3，并能节省大量的服务器带宽资源和数据空间。Facebook Ebay等知名网站已经开始测试并使用WebP格式。
但WebP是一种有损压缩。相较编码JPEG文件，编码同样质量的WebP文件需要占用更多的计算资源。

12. 网络中的代理http://baike.baidu.com/link?url=IFIDxKe_OkQIbMC09HrxrGxe5L0hnD3sb4anKRI5wz3SYNnjX3FWbZRxJiS0xNvizh765Wp-sslzHPiXiuUKztNsUpnP0XxPD0JfSUeseEe

13. AFN 关于Accept-Encoding: gzip // 客户端支持的数据压缩格式  已经设置好了，无须设置