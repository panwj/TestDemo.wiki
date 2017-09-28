_**android 5.0录屏步骤如下：**_
###  1 申请权限
在 AndroidManifest 中添加权限
````java
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
````

Android 6.0 加入的动态权限申请，如果应用的 targetSdkVersion 是 23，申请敏感权限还需要动态申请
````java
if (ContextCompat.checkSelfPermission(MainActivity.this, Manifest.permission.WRITE_EXTERNAL_STORAGE)
    != PackageManager.PERMISSION_GRANTED) {  
  ActivityCompat.requestPermissions(this, new String[] {Manifest.permission.WRITE_EXTERNAL_STORAGE}, STORAGE_REQUEST_CODE);
}
if (ContextCompat.checkSelfPermission(MainActivity.this, Manifest.permission.RECORD_AUDIO)
    != PackageManager.PERMISSION_GRANTED) {  
  ActivityCompat.requestPermissions(this, new String[] {Manifest.permission.RECORD_AUDIO}, AUDIO_REQUEST_CODE);
}
````

### 2 获取 MediaProjectionManager 实例
MediaProjectionManager 也是系统服务的一种，通过 getSystemService 来获取实例

````java
MediaProjectionManager projectionManager = (MediaProjectionManager) getSystemService(MEDIA_PROJECTION_SERVICE);
````

### 3 发起屏幕捕捉请求
````java
Intent captureIntent= projectionManager.createScreenCaptureIntent(); 
startActivityForResult(captureIntent, REQUEST_CODE);
````

### 4 获取 MediaProjection
通过 onActivityResult 返回结果获取 MediaProjection
````java
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
  if (requestCode == RECORD_REQUEST_CODE && resultCode == RESULT_OK) {
    mediaProjection = projectionManager.getMediaProjection(resultCode, data);
  }
}
````

### 5 创建虚拟屏幕
这一步就是通过 MediaProject 录制屏幕的关键所在，VIRTUAL_DISPLAY_FLAG_AUTO_MIRROR 参数是指创建屏幕镜像，所以我们实际录制内容的是屏幕镜像，但内容和实际屏幕是一样的，并且这里我们把 VirtualDisplay 的渲染目标 Surface 设置为 MediaRecorder 的 getSurface，后面我就可以通过 MediaRecorder 将屏幕内容录制下来，并且存成 video 文件

````java
private void createVirtualDisplay() {
  virtualDisplay = mediaProjection.createVirtualDisplay(
        "MainScreen",
        width,
        height,
        dpi,
        DisplayManager.VIRTUAL_DISPLAY_FLAG_AUTO_MIRROR,
        mediaRecorder.getSurface(),
        null, null);
}

````

### 6 录制屏幕数据
这里利用 MediaRecord 将屏幕内容保存下来，当然也可以利用其它方式保存屏幕内容，例如：ImageReader

````java
private void initRecorder() {
  File file = new File(Environment.getExternalStorageDirectory(), System.currentTimeMillis() + ".mp4");
  mediaRecorder.setAudioSource(MediaRecorder.AudioSource.MIC);
  mediaRecorder.setVideoSource(MediaRecorder.VideoSource.SURFACE);
  mediaRecorder.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP);
  mediaRecorder.setOutputFile(file.getAbsolutePath());
  mediaRecorder.setVideoSize(width, height);
  mediaRecorder.setVideoEncoder(MediaRecorder.VideoEncoder.H264);
  mediaRecorder.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB);
  mediaRecorder.setVideoEncodingBitRate(5 * 1024 * 1024);
  mediaRecorder.setVideoFrameRate(30);
  try {
    mediaRecorder.prepare();
  } catch (IOException e) {
    e.printStackTrace();
  }
}

public boolean startRecord() {
  if (mediaProjection == null || running) {
    return false;
  }
  initRecorder();
  createVirtualDisplay();
  mediaRecorder.start();
  running = true;
  return true;
}

````

事例源码 ： https://github.com/GLGJing/ScreenRecorder.git

### MediaRecorder  api 一些方法详解
````java
setPreviewDisplay(Surface sv)//设置使用哪个SurfaceView来显示视频预览。
````

````java
setOrientationHint(int degrees)//设置输出的视频播放的方向提示。
````

````java
setVideoEncoder(int video_encoder)//设置所录制视频的编码格式。
````
采用AudioEncoder.AAC，该设置主要是考虑其通用性、兼容性。

````java
setVideoEncodingBitRate(int bitRate)//设置所录制视频的编码位率。
````
与视频的清晰度有关，设置此参数需要权衡清晰度与文件大小的关系。太高，文件大不易传输；太低，文件清晰度低，识别率低。需要根据实际业务场景灵活调整。

````java
setVideoFrameRate(int rate)//设置录制视频的捕获帧速率。
````

````java
setVideoSize(int width, int height)//设置要拍摄的宽度和视频的高度。该高度不能随意设置，一定要与分辨率对应，例720*1280，不能设置为715*1280， 且videosize的宽高设置要与创建虚拟屏幕的宽高一致createVirtualDisplay
````
e需要权衡的因素较多，主要包括三方面：MediaRecorder支持的录制尺寸、视频文件的大小以及兼容不同Android机型。这里采用640 * 480（微信小视频的尺寸是320*240），文件大小在500-1000kb之间，并且市面上99%以上机型支持此录制尺寸。

````java
	
setVideoSource(int video_source)//设置用于录制的视频来源。
````

````java
prepare()
start()
pause()//android api level 24
release()
reset()
resume()//Resumes recording.   android api level 24
stop()

setProfile(CamcorderProfile profile)

setOutputFormat(int output_format)

setMaxDuration(int max_duration_ms)

setMaxFileSize(long max_filesize_bytes)

setCaptureRate(double fps)
````

### CamcorderProfile
CamcorderProfile contains two tracks: one for audio and one for video.
手机预定义的一些参数（媒体配置参数）：predefined camcorder profile settings for camcorder applications.These settings are read-only.
````java
 private void getProfileInfo() {
    CamcorderProfile camcorderProfile = CamcorderProfile.get(CamcorderProfile.QUALITY_HIGH);
    if (camcorderProfile != null) {
      int profileHeight = camcorderProfile.videoFrameHeight;
      int profileWidth = camcorderProfile.videoFrameWidth;
      int profileCodec = camcorderProfile.videoCodec;
      int profileFrameRate = camcorderProfile.videoFrameRate;
      int profileBitRate = camcorderProfile.videoBitRate;
      int profileFormat =  camcorderProfile.fileFormat;
      int profileQuality = camcorderProfile.quality;
      ...

      Log.d("zzz", "profileHeight = " + profileHeight + "\n profileWidth = " + profileWidth
              + "\n profileCodec = " + profileCodec + "\n profileFrameRate = " + profileFrameRate
              + "\n profileBitRate = " + profileBitRate + "\n profileFormat = " + profileFormat
              + "\n profileQuality = " + profileQuality );
    }
  }

MediaRecorder 源码中设置预定义Profile，在实现时可以不用设置输出格式，编码率等，具体可以查看源码

/**
     * Uses the settings from a CamcorderProfile object for recording. This method should
     * be called after the video AND audio sources are set, and before setOutputFile().
     * If a time lapse CamcorderProfile is used, audio related source or recording
     * parameters are ignored.
     *
     * @param profile the CamcorderProfile to use
     * @see android.media.CamcorderProfile
     */
即：该方法的调用一定要在设置source之后，设置输出文件路径之前，否则报错 ----> 状态错误

public void More ...setProfile(CamcorderProfile profile) {
396         setOutputFormat(profile.fileFormat);
397         setVideoFrameRate(profile.videoFrameRate);
398         setVideoSize(profile.videoFrameWidth, profile.videoFrameHeight);
399         setVideoEncodingBitRate(profile.videoBitRate);
400         setVideoEncoder(profile.videoCodec);
401         if (profile.quality >= CamcorderProfile.QUALITY_TIME_LAPSE_LOW &&
402              profile.quality <= CamcorderProfile.QUALITY_TIME_LAPSE_QVGA) {
403             // Nothing needs to be done. Call to setCaptureRate() enables
404             // time lapse video recording.
405         } else {
406             setAudioEncodingBitRate(profile.audioBitRate);
407             setAudioChannels(profile.audioChannels);
408             setAudioSamplingRate(profile.audioSampleRate);
409             setAudioEncoder(profile.audioCodec);
410         }
411     }

````