Welcome to the acfun-helper wiki!

插件基础结构：   
插件结构比较简单，使用的复杂的技术也并不多。
类似于我们日常见到的结构，插件的结构分为前台和后台以及支持库；前台部分包括了content scripts和inject scripts，他们负责插件在主站的页面部分，后台部分包括了信息、选项页面以及后台的常驻守护模块，包括了background scripts。