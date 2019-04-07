Lottie使用方式

github开源地址： https://github.com/airbnb/lottie-android

lottie官网地址： http://airbnb.io/lottie/#/

### 集成方式以及常用方法

````java
1. 添加依赖
dependencies {  
  compile 'com.airbnb.android:lottie:1.5.3'
}

2. 使用：Lottie支持Jellybean（API 16）及以上。

在布局中直接使用LottieAnimationView
< com .airbnb.lottie.LottieAnimationView
         android ：id = “ @ + id / animation_view ”
         android ：layout_width = “ wrap_content ”
         android ：layout_height = “ wrap_content ”
         app ：lottie_fileName = “ hello-world.json ”//设置动画资源
         app ：lottie_loop = “ true “
         app ：lottie_autoPlay = ” true “ />
}

在代码中使用：
LottieAnimationView animationView = (LottieAnimationView) findViewById(R.id.animation_view);
animationView.setAnimation("hello-world.json");
animationView.loop(true);
````

api属性：
````java
1. app:lottie_fileName="fake.json" 设置相应的json文件（app/src/main/assets目录下的动画json文件名)
2. app:lottie_imageAssetsFolder="images/" 设置带有外部资源的json所用资源的地址（app/src/main/assets／images）
3. app:lottie_loop   设置动画是否循环，默认是不循环的
4. app:lottie_colorFilter   设置动画的着色颜色
5. app:lottie_autoPlay  设置动画是否自动播放
6. app:lottie_repeatCount  重复次数
7. app:lottie_scale  设置动画的比例
8. app:lottie_repeatMode  设置动画的重复模式RESTART：重复、REVERSE：反向
9. app:lottie_rawRes="fake.json"  设置相应的json文件（app/src/main/res/raw目录下的动画json文件名)
10. app:lottie_cacheStrategy  缓存模式， none:不缓存 strong:强缓存 weak:弱缓存

这些属性带代码中也有相应的set方法
````