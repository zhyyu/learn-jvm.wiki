![test111](https://note.youdao.com/yws/res/7269/WEBRESOURCEd895109def63d52d7484ad08a12632eb)



<h1 id="1-">1 基础</h1>
<h3 id="1-1-jvm-">1.1 jvm 内存区域</h3>
<ul>
<li><img alt="image" src="![test](https://note.youdao.com/yws/res/7269/WEBRESOURCEd895109def63d52d7484ad08a12632eb)"></li>
<li><p><img alt="image" src="https://i.stack.imgur.com/ldFRR.png"></p>
</li>
<li><p>oom</p>
<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7278/WEBRESOURCE880fd7cc9c21b3f0d77dfc3d938912c6"></li>
</ul>
</li>
<li><p>sof</p>
<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7306/WEBRESOURCEab5cf472b6df416fa51bd540a19b7573"></li>
</ul>
</li>
</ul>
<h3 id="1-2-">1.2 垃圾收集器</h3>
<h5 id="1-2-1-">1.2.1 判断对象是否可回收</h5>
<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7292/WEBRESOURCE8a0c061c3141da5e3840bef8be2c3ef3"></li>
<li>可做gc roots 对象<ul>
<li>栈中引用对对象</li>
<li>方法区静态类属性引用对象</li>
<li>方法区常量引用对象</li>
</ul>
</li>
</ul>
<h5 id="1-2-2-">1.2.2 垃圾收集算法</h5>
<ul>
<li>mark-sweep<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7316/WEBRESOURCEd1857881e5a2ca9e38b333472c9c361b"></li>
</ul>
</li>
<li>mark-compact<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7321/WEBRESOURCE69fec2c93c77d2b36813f030bb02e4c2"></li>
</ul>
</li>
<li>copying<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7324/WEBRESOURCEf8349bcd80aae4bd747aaa7fc176703c"></li>
</ul>
</li>
</ul>
<h5 id="1-2-3-">1.2.3 垃圾收集器</h5>
<ul>
<li>垃圾收集器组合<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7330/WEBRESOURCE8bb7faa5f5154b97ab472ecb756852a7"></li>
</ul>
</li>
<li>serial/serial old<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7335/WEBRESOURCEe306b4041e36c647262b40223eebec32"></li>
</ul>
</li>
<li>parnew/serial old<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7340/WEBRESOURCE18e139e9985e95580a9950c5513442dc"></li>
</ul>
</li>
<li>cms<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7344/WEBRESOURCE117c23faebb1e4b0a8a0df4fc243f329"></li>
<li>-XX:CMSInitiatingOccupancyFraction=85</li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7544/WEBRESOURCEd91c9d68128ac11feeb62f6d420fafc7"></li>
</ul>
</li>
</ul>
<h3 id="1-3-">1.3 监控工具</h3>
<h5 id="1-3-1-">1.3.1 命令行工具</h5>
<ul>
<li>jps</li>
<li>jinfo</li>
<li>jmap</li>
<li>jstat</li>
<li>jstack</li>
</ul>
<h5 id="1-3-2-">1.3.2 图形化工具</h5>
<ul>
<li>jvisualvm</li>
<li>MemoryAnalyzer</li>
</ul>
<h3 id="1-4-">1.4 类加载机制</h3>
<h5 id="1-4-1-">1.4.1 类加载过程</h5>
<ul>
<li>加载<ul>
<li>通过一个全限定类名获取类的二进制流(applet/ProxyGenerator)</li>
<li>内存中生成代表该类 java.lang.Class</li>
</ul>
</li>
<li>验证</li>
<li>准备</li>
<li>解析</li>
<li>初始化(线程安全)<ul>
<li>javap</li>
<li>staic block<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7421/WEBRESOURCE452cea746ec7cf7563a44f394c3bef7c"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7419/WEBRESOURCEb3db3b6bfc1ce96637982bbfa36b4917"></li>
</ul>
</li>
</ul>
</li>
</ul>
<h5 id="1-4-2-">1.4.2 类加载时机(初始化必要条件)</h5>
<ul>
<li>new/getstatic/putstatic/invokestatic</li>
<li>反射</li>
<li>初始化给定类, 父类未初始化, 初始化父类</li>
<li>main 类</li>
</ul>
<h5 id="1-4-3-demo">1.4.3 理解类加载过程/时机demo</h5>
<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7434/WEBRESOURCE846125e842f5666a04e18188a4765c54"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7438/WEBRESOURCE98403e490f1524850edd880198d60a02"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7442/WEBRESOURCE925403370900878ec058c9fe2c370dd3"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7447/WEBRESOURCE52a8f3140b5832c38d404ede5d5034ca"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7451/WEBRESOURCEe4b1863febdc01ac60a8648aeb2df0ef"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7455/WEBRESOURCEca2aaa94ccbccb43145e902fa213fd74"></li>
</ul>
<h5 id="1-4-4-">1.4.4 类加载器</h5>
<ul>
<li>加载类的类加载器与该类本身确定类在jvm 中的唯一性</li>
<li>双亲委派模型<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7392/WEBRESOURCE41e93750d033da3046418ea570a85875"></li>
</ul>
<hr>
<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7396/WEBRESOURCE637f80f2a10a7b7c2cf688bd218e793e"></li>
</ul>
</li>
</ul>
<h3 id="1-5-">1.5 运行时栈结构</h3>
<ul>
<li>运行时栈帧结构<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7463/WEBRESOURCE3da2f32b35126e20f750e95e139f33e5"></li>
</ul>
</li>
<li>add demo<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7471/WEBRESOURCEcc015c67446fc446b731c9b7ab5c4a7c"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7469/WEBRESOURCEf1088f684750d54c34b1097f3ba4200a"></li>
</ul>
</li>
</ul>
<h3 id="1-6-">1.6 前端编译器</h3>
<h5 id="1-6-1-">1.6.1 语法糖</h5>
<ul>
<li>泛型<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7487/WEBRESOURCE602076fe75b17368d53f10c3a9351e4c"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7491/WEBRESOURCE4f8d0bd717a98d1c24562bf1b2f682f4"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7496/WEBRESOURCEcd02226fa81e1889a152081bf86f7df2"></li>
</ul>
</li>
<li>stirng concatenate<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7500/WEBRESOURCEb798686216f3a81d07d9fcf82cbb0c5d"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7504/WEBRESOURCE98ff6eaecc729624cf33af77a7279c38"></li>
</ul>
</li>
</ul>
<h5 id="1-6-2-lombok">1.6.2 lombok</h5>
<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7508/WEBRESOURCE18d8c09ab7d82847c98048f9b7a6abf6"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7511/WEBRESOURCEd003f9c0d5a493992aaa06c861d613a5"></li>
</ul>
<h3 id="1-7-">1.7 多线程</h3>
<ul>
<li>java 线程内存模型<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7517/WEBRESOURCEcc9bbf88f13d5bc82be4195e13880481"></li>
</ul>
</li>
<li>volatile<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7524/WEBRESOURCEd0ace813726b1f3df3467fe504f3532d"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7527/WEBRESOURCE5e4b0738f9f46e1841bb4c0fb28c7ad3"></li>
</ul>
</li>
</ul>
<hr>
<h1 id="2-">2 实践</h1>
<h3 id="2-1-eclipse-xmind-">2.1 eclipse/xmind 调优</h3>
<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7553/WEBRESOURCEb6d6642804a16644688d902abe56ebbf"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7551/WEBRESOURCE307a30268bed1005c0daf63afa291fd9"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7560/WEBRESOURCE1c6916f3212d7978290a071982a05d60"></li>
</ul>
<h3 id="2-2-">2.2 死锁分析</h3>
<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7566/WEBRESOURCE1282ca75c4532727a9177bb28263e8a3"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7563/WEBRESOURCE59b16dd4f3a860d3f57111f59525b60d"></li>
<li>jstack -l 2676 &gt; ./jstack-l_2676.tdump<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/7574/WEBRESOURCE42e8b135eb3f9626411015772bf2f40d"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/7578/WEBRESOURCE46e5f4de953ffe3edd21361b1acbd15a"></li>
</ul>
</li>
</ul>
<h3 id="2-3-survivor-eden-">2.3 survivor/eden 分析</h3>
<h5 id="2-3-1-jmap-heap">2.3.1 jmap -heap</h5>
<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/10638/WEBRESOURCEccb28b4b80991659b5345770f87f3822"></li>
</ul>
<h5 id="2-3-2-jinfo-flags">2.3.2 jinfo -flags</h5>
<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/10649/WEBRESOURCE6bc7130ae419697b5319e010024b9fd7"></li>
<li>how to find default jvm options<ul>
<li><a href="http://www.oracle.com/technetwork/articles/java/vmoptions-jsp-140102.html">http://www.oracle.com/technetwork/articles/java/vmoptions-jsp-140102.html</a></li>
</ul>
</li>
</ul>
<h5 id="2-3-3-stackoverflow">2.3.3 stackoverflow</h5>
<ul>
<li><a href="https://stackoverflow.com/questions/27293826/java-why-is-the-default-for-xxsurvivorratio-not-used">https://stackoverflow.com/questions/27293826/java-why-is-the-default-for-xxsurvivorratio-not-used</a></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/10659/WEBRESOURCE4ce5576ff1ea40a448dd29ef28ad8108"></li>
</ul>
<h5 id="2-3-4-add-jvm-options">2.3.4 add jvm options</h5>
<ul>
<li>-XX:SurvivorRatio=8</li>
<li>-XX:-UseAdaptiveSizePolicy</li>
</ul>
<h5 id="2-3-5-result">2.3.5 result</h5>
<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/10672/WEBRESOURCEc74962552b04ea4e9ca17b101d706cfc"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/10669/WEBRESOURCEf86701395f997f35ab74eb48870999df"></li>
</ul>
<h5 id="2-3-5-jstat-gcutil-500ms-20">2.3.5 jstat -gcutil 500ms 20</h5>
<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/10808/WEBRESOURCE2ce5196855a1af91a2545dcd1fd990d5"></li>
</ul>
<h3 id="2-4-oom-">2.4 一次oom 事故分析</h3>
<h5 id="2-4-1-wiki">2.4.1 wiki</h5>
<ul>
<li><a href="https://confluence.sui.work/pages/viewpage.action?pageId=10420233">https://confluence.sui.work/pages/viewpage.action?pageId=10420233</a><ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/10681/WEBRESOURCE6fd8b510095179c76d0225893e76b596"></li>
</ul>
</li>
<li><a href="https://confluence.sui.work/pages/viewpage.action?pageId=5416131">https://confluence.sui.work/pages/viewpage.action?pageId=5416131</a></li>
<li><a href="https://confluence.sui.work/pages/viewpage.action?pageId=5426287">https://confluence.sui.work/pages/viewpage.action?pageId=5426287</a></li>
</ul>
<h5 id="2-4-2-operation-cs">2.4.2 operation-cs</h5>
<ul>
<li>log<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/10685/WEBRESOURCE60b6ed93bd164da8f7b807fae89a0df2"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/10690/WEBRESOURCE719e02d7d7a6c0c0df8878eda6318b91"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/10695/WEBRESOURCEf1a7763cf2fb5b832ede87fab83d0352"></li>
</ul>
</li>
<li>memoryAnalyzer<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/10701/WEBRESOURCE6dcf9b333c00f94de9e248d84939e9c1"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/10716/WEBRESOURCEf74fe456e02f32556b9e329165abc4dd"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/10722/WEBRESOURCEb75f7d5ce07933042b72de3a92f6e279"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/10729/WEBRESOURCE4be8533abf46dcabf06938a3e4891b16"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/10733/WEBRESOURCEc0dfa9fc3a9812bc97e2499c50fccce9"></li>
<li>jmap_dum_Leak_Suspects.zip<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/10740/WEBRESOURCE22a99eed521fed86292705f1d6c02061"></li>
</ul>
</li>
</ul>
</li>
<li>program analyze<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/10746/WEBRESOURCE96d09f3e8d77c90d0f7ba0efbfa5744d"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/10743/WEBRESOURCE2f0481ae02b6ed121f7f700b2f075c82"></li>
</ul>
</li>
<li>jvisualvm<ul>
<li><img alt="image" src="https://note.youdao.com/yws/res/10705/WEBRESOURCE991a95b04e06e4aa9a32ec65be7ab08d"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/10708/WEBRESOURCE3bc0aedb175680c01f4f6bf88b01d328"></li>
<li><img alt="image" src="https://note.youdao.com/yws/res/10712/WEBRESOURCE369e358538ee674411756390a5783661"></li>
</ul>
</li>
</ul>