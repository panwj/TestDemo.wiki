Class Overview
　　　　　　　　提供的多媒体数据包括内部和扩展的所有多媒体元数据。

Summary
　　　　　　   Nested Classes

　　　　　　　　MediaStore.Audio：此类包含了所有音频相关信息。

　　　　　　　　MediaStore.Files：提供的是多媒体信息的一个列表，包含非媒体文件，如txt，PDF,HTML,etc。

　　　　　　　　MediaStore.Images：提供所有图片的相关信息。

　　　　　　　　MediaStore.MediaColumns：多媒体的字段索引。（不是很清楚）

　　　　　　　　MediaStore.Video：提供所有视频的相关信息。

　　　　　　Constants

　　　　　　　 ACTION_IMAGE_CAPTURE:标准的调用摄像头，来获取抓拍图片。

　　　　　　　　ACTION_IMAGE_CAPTURE_SECURE：用于获得面部解锁时调用。

　　　　　　　　ACTION_VIDEO_CAPTURE：标准的调用摄像头，来获取视频。

　　　　　　　　AUTHORITY：获得官方的标准名称。

　　　　　　　　EXTRA_DURATION_LIMIT：视频录制时，用来指定最大录制时间，以秒为单位。

　　　　　　　　EXTRA_FINISH_ON_COMPLETION：对应了一个boolean值，用来表示当视频播放完成后，是否退出视频播放界面。

　　　　　　　　EXTRA_FULL_SCREEN：对应了一个boolean值，用来表示图片查看器是否全屏显示。

　　　　　　　　EXTRA_MEDIA_ALBUM：用于定义专辑的名字。

　　　　　　　　EXTRA_MEDIA_ARTIST：用于定义艺术家的名字。

　　　　　　　　EXTRA_MEDIA_FOCUS：设置搜索的关键字，指示搜索是否应该涉及到艺术家，专辑或歌曲所识别的其他额外的东西。

　　　　　　　　EXTRA_MEDIA_TITLE：定义歌曲的名名字。

　　　　　　　　EXTRA_OUTPUT：用来定义一个指定的路径，用来保存image或是video。

　　　　　　　　EXTRA_SCREEN_ORIENTATION：用于设置观看图片和视频屏幕的方向。

　　　　　　　　EXTRA_SHOW_ACTION_ICONS：对应了一个boolean值，用来控制imageview是否显示icon。

　　　　　　　　EXTRA_SIZE_LIMIT：设置最大大小。

　　　　　　　　EXTRA_VIDEO_QUALITY：改变录制视频的品质，0为低品质，1为高品质。

　　　　　　　　INTENT_ACTION_MEDIA_PLAY_FROM_SEARCH：通过给定的搜索关键字，来进行搜索，并自动播放。可用语音识别搜索。

　　　　　　　　INTENT_ACTION_MEDIA_SEARCH：多媒体搜索，通过query，或是多媒体的其他关键字。

　　　　　　　　INTENT_ACTION_MUSIC_PLAYER：启动音乐播放器。

　　　　　　　　INTENT_ACTION_STILL_IMAGE_CAMERA：

             INTENT_ACTION_STILL_IMAGE_CAMERA_SECURE：

　　　　　　　　INTENT_ACTION_TEXT_OPEN_FROM_SEARCH：

　　　　　　　　INTENT_ACTION_VIDEO_CAMERA：以摄像机的方式启动camera。

　　　　　　　　INTENT_ACTION_VIDEO_PLAY_FROM_SEARCH：通过搜索获得视频并自动播放。

　　　　　　　　MEDIA_IGNORE_FILENAME：忽略当前目录及其子目录。

　　　　　　　　MEDIA_SCANNER_VOLUME：扫描媒体库的地址。

　　　　　　Public Methods

　　　　　　　 getMediaScannerUri()：返回正在扫描的uri地址。

　　　　　　　　getVersion(Context context)：获得media提供者的当前版本。