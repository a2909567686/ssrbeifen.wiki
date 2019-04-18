从2018年4月份开始，新入手搬瓦工VPS的朋友会发现登录管理面板之后，在KiwiVM Extras里没有一键安装SS的按钮了。

![](https://github.com/a2909567686/ssrbeifen/blob/master/%E6%90%AC%E7%93%A6%E5%B7%A5%E4%B8%80%E9%94%AESS%E6%8C%89%E9%92%AE%E6%B6%88%E5%A4%B1.png)

如图所示，少了一键SS按钮。其实搬瓦工是把这个按钮隐藏了，使用简单的方法就可以恢复这两个按钮。

![](https://github.com/a2909567686/ssrbeifen/blob/master/%E5%A4%8D%E5%88%B6%E5%88%B0%E6%B5%8F%E8%A7%88%E5%99%A8.png)

如图所示，在打开KivwVM Control Panel之后，复制下面的代码到浏览器然后回车：
`https://kiwivm.64clouds.com/main-exec.php?mode=extras_shadowsocks`

![](https://github.com/a2909567686/ssrbeifen/blob/master/%E8%AF%A2%E9%97%AE%E6%98%AF%E5%90%A6%E5%AE%89%E8%A3%85SS.png)

在这个页面是询问是否安装一键SS按钮，点击Install Shadowsocks Server开始安装就可以了

![](https://github.com/a2909567686/ssrbeifen/blob/master/%E4%B8%80%E9%94%AESS%E5%AE%89%E8%A3%85%E6%88%90%E5%8A%9F.png)

安装成功之后如图所示就会出现一键SS和一键SSR按钮了

需要注意的是，使用搬瓦工VPS后台默认的一键SS和一键SSR的话，被检测到的几率很大，建议手动安装，[点此查看手动一键安装SSR教程](https://github.com/sxgnwyt/kxahz/wiki/%E6%89%8B%E6%8A%8A%E6%89%8B%E6%95%99%E4%BD%A0%E6%90%AD%E5%BB%BAshadowsocksR%E7%A7%91%E5%AD%A6%E4%B8%8A%E7%BD%91-%E6%90%AD%E5%BB%BASSR%E6%95%99%E7%A8%8B-%E9%80%82%E7%94%A8%E4%BA%8E%E6%89%80%E6%9C%89linux%E4%B8%BB%E6%9C%BA)