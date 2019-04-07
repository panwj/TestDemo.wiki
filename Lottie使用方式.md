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
11. playAnimation() //开始播放动画
12. pauseAnimation()//暂停动画
13. resumeAnimation()//又暂停状态开始动画
14. cancelAnimation()//取消动画， 调用该方法后在调用resumeAnimation()方法，也是使动画从停止的地方开始而不是重头开始

这些属性带代码中也有相应的set方法
````

### 遇到的问题

1. 如何使用带有外部资源的json
app:lottie_imageAssetsFolder="images/" 设置带有外部资源的json所用资源的地址（app/src/main/assets／images）

2. 在一个界面中有json动画，也有例如checkbox控件可以操作，将会导致动画执行出现问题
a. 如果动画是循环动画，在动画执行过程中操作按钮，将会导致该次动画立即结束，重头开始播放
b. 如果动画只播放一次，在动画执行过程中操作按钮，将会导致动画暂停

针对b种情况的解决方式：
````java
布局中的使用方式： 注意要为false //app:lottie_autoPlay="false"  app:lottie_loop="false"
<com.airbnb.lottie.LottieAnimationView
            android:id="@+id/lottie_animation_view"
            android:layout_width="match_parent"
            android:layout_height="300dp"
            android:layout_below="@id/common_title"
            android:layout_centerHorizontal="true"
            android:layout_centerInParent="true"
            app:lottie_fileName="fake.json"
            app:lottie_imageAssetsFolder="images/"
            app:lottie_autoPlay="false"
            app:lottie_loop="false"/>

代码中开始播放动画：
mLottieAnimationView.playAnimation();

设置动画监听：
mLottieAnimationView.addAnimatorListener(new Animator.AnimatorListener() {
            @Override
            public void onAnimationStart(Animator animator) {
            }

            @Override
            public void onAnimationCancel(Animator animator) {
                if (mLottieAnimationView != null) {
                    mLottieAnimationView.postDelayed(new Runnable() {
                        @Override
                        public void run() {
                            //必须post主线程，否则该方法无效果
                            mLottieAnimationView.resumeAnimation();
                        }
                    }, 1);
                }
            }

            @Override
            public void onAnimationEnd(Animator animator) {
            }

            @Override
            public void onAnimationRepeat(Animator animator) {
            }
        });
````
因为在操作按钮的过程中将会导致动画被取消，回调public void onAnimationCancel(Animator animator)方法