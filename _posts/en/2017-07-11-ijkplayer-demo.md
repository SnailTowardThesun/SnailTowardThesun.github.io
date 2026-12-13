---
lang: en
author: SnailTowardThesun
title: ijkplayer Demo
categories: Streaming
permalink: /%E6%B5%81%E5%AA%92%E4%BD%93%E7%9B%B8%E5%85%B3/2017/07/11/ijkplayer-demo.html
tags: [Streaming, Media Player]
---

> ijkplayer is an open-source Android media player by Bilibili built on FFmpeg, making mobile video development easier.

# Using ijkplayer on Android

[ijkplayer GitHub Repository](https://github.com/Bilibili/ijkplayer)

## Building ijkplayer

For full build instructions, refer to the [official README](https://github.com/Bilibili/ijkplayer/blob/master/README.md).

Summary of build steps:
1. Clone the repository locally:
```
git clone https://github.com/Bilibili/ijkplayer
```

2. Configure the Android NDK environment:
    1. Download the NDK package for your platform from the [official site](https://developer.android.com/ndk/downloads/index.html).
    2. Set up the NDK environment variable (on macOS):
        ```
        export ANDROID_NDK=/ndk-path
        ```

3. Initialize ijkplayer for the Android build environment:
    ```
    ./init-android.sh
    ```

4. Prepare dependencies before building FFmpeg:
    Because ijkplayer depends on FFmpeg, you must first satisfy FFmpeg's build prerequisites—most importantly installing `yasm`. On macOS:
    ```
    brew install yasm
    ```

5. Build FFmpeg:
    ```
    cd android/contrib
    ./compile-ffmpeg.sh clean
    ./compile-ffmpeg.sh all
    ```

6. Build ijkplayer:
    ```
    ./compile-ijk.sh all
    ```

## Using ijkplayer

### Overview of Build Output

After completing the build steps above, you will find an Android project inside `ijkplayer` with the following directory layout:

```
+---/path-to-ijkplayer/android/ijkplayer
    |
    +---ijkplayer-arm64
    |
    +---ijkplayer-armv5
    |
    +---ijkplayer-armv7a
    |
    +---ijkplayer-x86
    |
    +---ijkplayer-x86-64
    |
    +---ijkplayer-java
    |
    +---ijkplayer-exo
    |
    +---tools
```

These directories contain the libraries needed by ijkplayer on Android. As their names suggest, the modules fall into three groups:
1. `ijkplayer-arm*` and `ijkplayer-x86*`: native `.so` libraries for each CPU architecture.
2. `ijkplayer-java` and `ijkplayer-exo`: Java-layer API wrappers for ijkplayer.
3. `tools`: scripts used during the build process.

### Integration Steps

1. Create a new Android project named `ijkplayer-demo`.

2. Copy all the directories listed above into the root directory of your new Android project.

3. Update `settings.gradle` in the new project:
    ```
    include ':ijkplayer-armv5', ':ijkplayer-x86_64'
    include ':ijkplayer-armv7a'
    include ':ijkplayer-arm64'
    include ':ijkplayer-x86'

    include ':ijkplayer-java'
    include ':ijkplayer-exo'

    include ':app'
    ```

4. Update `/path-to-ijkplayer-demp/build.gradle`:
    ```
    // Top-level build file where you can add configuration options common to all sub-projects/modules.

    buildscript {
        repositories {
            jcenter()
        }
        dependencies {
            classpath 'com.android.tools.build:gradle:2.3.3'

            // NOTE: Do not place your application dependencies here; they belong
            // in the individual module build.gradle files

        }
    }

    allprojects {
        repositories {
            jcenter()
        }
    }

    ext {
        compileSdkVersion = 23
        buildToolsVersion = "23.0.3"

        targetSdkVersion = 23

        versionCode = 800000
        versionName = "0.8.0"
    }

    task clean(type: Delete) {
        delete rootProject.buildDir
    }
    ```

5. Update `/path-to-ijkplayer-demp/app/build.gradle`:
    ```
    apply plugin: 'com.android.application'

    android {
        compileSdkVersion 25
        buildToolsVersion "25.0.1"
        defaultConfig {
            applicationId "com.test.ijkplayer.hankun.ijkplayer_test"
            minSdkVersion 21
            targetSdkVersion 25
            versionCode 1
            versionName "1.0"
            testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
        }
        buildTypes {
            release {
                minifyEnabled false
                proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
            }
        }
    }

    dependencies {
        compile fileTree(include: ['*.jar'], dir: 'libs')
        androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2', {
            exclude group: 'com.android.support', module: 'support-annotations'
        })
        compile 'com.android.support:appcompat-v7:25.1.1'
        compile 'com.android.support.constraint:constraint-layout:1.0.2'
        testCompile 'junit:junit:4.12'

        compile project(':ijkplayer-java')

        compile project(':ijkplayer-arm64')
        compile project(':ijkplayer-armv5')
        compile project(':ijkplayer-armv7a')
        compile project(':ijkplayer-x86')
        compile project(':ijkplayer-x86_64')
    }

    ```

6. Add permissions in `AndroidManifest.xml`:
    ```
    AndroidManifest.xml


    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    ```

7. Create the app layout XML:
    ```
    <?xml version="1.0" encoding="utf-8"?>
    <android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        xmlns:tools="http://schemas.android.com/tools"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        tools:context="com.test.ijkplayer.hankun.ijkplayer_test.MainActivity">
        <RelativeLayout
            android:layout_width="368dp"
            android:layout_height="495dp"
            tools:layout_editor_absoluteY="8dp"
            tools:layout_editor_absoluteX="8dp">

            <Button
                android:id="@+id/button_prepare"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="start"
                android:layout_alignParentTop="true"
                android:layout_alignParentStart="true" />

            <TextureView
                android:id="@+id/show_screen"
                android:layout_width="400dp"
                android:layout_height="200dp"
                android:layout_below="@+id/button_prepare"
                />
        </RelativeLayout>

    </android.support.constraint.ConstraintLayout>

    ```

8. Implement `MainActivity`:
    ```
    package com.test.ijkplayer.hankun.ijkplayer_test;

    import android.content.Context;
    import android.graphics.SurfaceTexture;
    import android.net.Uri;
    import android.support.v7.app.AppCompatActivity;
    import android.os.Bundle;
    import android.view.Surface;
    import android.view.TextureView;
    import android.view.View;
    import android.widget.Button;

    import tv.danmaku.ijk.media.player.IMediaPlayer;
    import tv.danmaku.ijk.media.player.IjkMediaPlayer;

    public class MainActivity extends AppCompatActivity {

        private String source_url = "rtsp://192.168.1.106:8554/test.mkv";
        private Context _ctx = this;
        public IjkMediaPlayer player = null;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);

            player = new IjkMediaPlayer();

            TextureView tv = (TextureView)findViewById(R.id.show_screen);
            tv.setSurfaceTextureListener(new TextureView.SurfaceTextureListener() {
                @Override
                public void onSurfaceTextureAvailable(SurfaceTexture surface, int width, int height) {
                    try {
                        player.setSurface(new Surface(surface));
                    } catch (Exception e) {
                        e.printStackTrace();
                    }
                }

                @Override
                public void onSurfaceTextureSizeChanged(SurfaceTexture surface, int width, int height) {

                }

                @Override
                public boolean onSurfaceTextureDestroyed(SurfaceTexture surface) {
                    return false;
                }

                @Override
                public void onSurfaceTextureUpdated(SurfaceTexture surface) {

                }
            });

            Button btn_prepare = (Button) findViewById(R.id.button_prepare);
            btn_prepare.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View v) {
                    // init player
                    IjkMediaPlayer.loadLibrariesOnce(null);
                    IjkMediaPlayer.native_profileBegin("libijkplayer.so");

                    player.setOnPreparedListener(mPreparedListener);
                    try {
                        player.setDataSource(_ctx, Uri.parse(source_url));
                        player.prepareAsync();
                    } catch (Exception e) {
                        e.printStackTrace();
                    }
                }
            });

        }

        IMediaPlayer.OnPreparedListener mPreparedListener = new IMediaPlayer.OnPreparedListener() {
            @Override
            public void onPrepared(IMediaPlayer mp) {
                player.start();
            }
        };

    }
    ```

With that, we have a minimal working ijkplayer demo. Next up is diving deep into ijkplayer's internal implementation.
