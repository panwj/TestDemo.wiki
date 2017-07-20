MEDIA_IGNORE_FILENAME = ".nomedia" : 忽略当前目录及其子目录,
即，应用中的图片不被系统图库扫描 “.nomedia”文件放在任何一个文件夹下都会把该文件夹下所有媒体文件隐藏。

生成.nomedia 文件夹
原理是SD卡中, 图库会自动跳过有.nomedia文件 ,将扫描到的图片、铃声 等多媒体文件media_type设置为0
备注: 
media_type 的值 0 : 普通文件 , 1 : 图片文件 , 2: 音频文件 , 3: 视频文件)). 
而图库显示的文件是(media_type = 1 or media_type = 3

避免图片被系统图库收录的发现有2个方法
第一种针对图片
将 .png为后缀的图片全部改名为 .ing 后缀
例如  ic_launcher.png   改为  ic_launcher.ing

第二种
在项目存放图片的文件夹写入
/.nomedia

