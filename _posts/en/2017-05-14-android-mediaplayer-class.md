---
lang: en
author: SnailTowardThesun
title: Android MediaPlayer
categories: Streaming
permalink: /%E6%B5%81%E5%AA%92%E4%BD%93%E7%9B%B8%E5%85%B3/2017/05/14/android-mediaplayer-class.html
tags: [Android, Streaming]
---

# Android MediaPlayer

Earlier in my Android media player development work, when I was still new to the field and only knew about FFmpeg, I went through the trouble of compiling FFmpeg with the NDK and wrapping it in my own native library. You can check out [this article](https://www.roman10.net/2013/08/18/how-to-build-ffmpeg-with-ndk-r9/) for that process, and I also uploaded a prebuilt [library](https://download.csdn.net/detail/peter_hugh/8295383) if you want to use it directly.

Enough about history—let's dive into today's topic: the `MediaPlayer` class.

## What Is MediaPlayer?

### Brief Overview of MediaPlayer
* `MediaPlayer` is the default library provided by Android for playing audio and video.
* Beyond basic play and stop controls, `MediaPlayer` also supports `pause` and `seek`.
* `MediaPlayer` can play both local files and certain network streams.
    > However, its support for network streaming protocols is relatively limited—far behind what FFmpeg supports.

### Supported Network Protocols
* RTSP (RTP, SDP)
* HTTP/HTTPS progressive streaming
* HTTP/HTTPS live streaming ([draft protocol](https://tools.ietf.org/html/draft-pantos-http-live-streaming-22)):
    * MPEG-2 TS media files only
    * Protocol version 3 (Android 4.0 and above)
    * Protocol version 2 (Android 3.x)
    * Not supported before Android 3.0
> Note: HTTPS is not supported before Android 3.1.

### Supported Codecs
See the official [Supported Media Formats appendix](https://developer.android.com/guide/topics/media/media-formats.html#core).

## Basic Usage of MediaPlayer

1. Configure permissions:
    ```
    <uses-permission android:name="android.permission.INTERNET" /> Internet permission
    ```

2. Layout file:
    ```
    <?xml version="1.0" encoding="utf-8"?>
    <android.support.constraint.ConstraintLayout
        xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        tools:context="com.example.hankun.myapplication.MainActivity">
        <SurfaceView
            android:id="@+id/big_screen"
            android:layout_width="200dp"
            android:layout_height="200dp"
            android:layout_marginTop="8dp"
            app:layout_constraintTop_toBottomOf="@+id/btn_play"
            android:layout_marginLeft="8dp"
            app:layout_constraintLeft_toLeftOf="@+id/btn_play" />
    </android.support.constraint.ConstraintLayout>

    ```

3. Java code:
    ```
    public class MainActivity extends AppCompatActivity {

        private String stream_url = "http://127.0.0.1:8080/live/livestream.m3u8";
        private SurfaceHolder sh;
        private SurfaceView sfv;
        private MediaPlayer player;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);

            sfv = (SurfaceView)findViewById(R.id.big_screen);
            player = new MediaPlayer();
            try {
                player.setDataSource(this, Uri.parse(stream_url));
                sh =sfv.getHolder();
                sh.addCallback(new MyCallBack());
                player.prepare();
                player.setOnPreparedListener(new MediaPlayer.OnPreparedListener() {
                    @Override
                    public void onPrepared(MediaPlayer mp) {
                        player.start();
                        player.setLooping(true);
                    }
                });
            } catch (Exception e) {
                e.printStackTrace();
            }
        }

        private class MyCallBack implements SurfaceHolder.Callback {
            @Override
            public void surfaceCreated(SurfaceHolder holder) {
                player.setDisplay(holder);
            }

            @Override
            public void surfaceChanged(SurfaceHolder holder, int format, int width, int height) {

            }

            @Override
            public void surfaceDestroyed(SurfaceHolder holder) {

            }
        }
    }
    ```

    Code walkthrough:
    * Basic `MediaPlayer` playback

        The basic flow for playing a network stream is:
        ```
        String url = "http://........"; // your URL here
        MediaPlayer mediaPlayer = new MediaPlayer();
        mediaPlayer.setAudioStreamType(AudioManager.STREAM_MUSIC);
        mediaPlayer.setDataSource(url);
        mediaPlayer.prepare(); // might take long! (for buffering, etc)
        mediaPlayer.start();
        ```
        However, this setup only plays audio because no view is bound to `MediaPlayer` to render video frames.

    * Adding video playback, mainly via `MediaPlayer.setDisplay(SurfaceHolder sh)`:
        1. Create a `SurfaceView` for rendering.
        2. Implement `SurfaceHolder.Callback` (i.e., `MyCallBack`). Note that `setDisplay` is called inside `surfaceCreated` to ensure the surface is ready before binding.
        3. `MediaPlayer.setOnPreparedListener` starts playback automatically once prepared; you can also trigger `start()` from a button instead.

> Tips:
> 1. To generate an HLS stream for testing, you can use the open-source media server [SRS](https://github.com/ossrs/srs).
> 2. Video playback does not render on the Android emulator here, so you need a physical device—which is a bit frustrating.

## Using MediaPlayer with TextureView

With the minimal `MediaPlayer` + `SurfaceView` approach above, everything is tightly encapsulated and opaque—especially if you want to capture a single video frame. That is where `TextureView` comes in. Without further ado, here is the code:

1. Layout file:
    ```
    <?xml version="1.0" encoding="utf-8"?>
    <android.support.constraint.ConstraintLayout
        xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        tools:context="com.example.hankun.myapplication.MainActivity">

        <TextureView
            android:id="@+id/text_screen"
            android:layout_width="380dp"
            android:layout_height="204dp"
            android:layout_weight="1"
            tools:layout_editor_absoluteY="0dp"
            tools:layout_editor_absoluteX="0dp" />
        <Button
            android:layout_width="200dp"
            android:layout_height="50dp"
            tools:layout_editor_absoluteX="0dp"
            android:id="@+id/button"
            android:layout_marginTop="8dp"
            app:layout_constraintTop_toBottomOf="@+id/text_screen" />
        <ImageView
            android:id="@+id/image_screen"
            android:layout_width="380dp"
            android:layout_height="250dp"
            app:layout_constraintRight_toRightOf="parent"
            android:layout_marginTop="8dp"
            app:layout_constraintTop_toBottomOf="@+id/button"
            android:layout_marginRight="0dp" />
    </android.support.constraint.ConstraintLayout>
    ```
    * A `TextureView` to display video and capture frames.
    * A `Button` that grabs a frame each time it is clicked.
    * An `ImageView` to display the captured bitmap.

2. Java code:
    ```
    public class MainActivity extends AppCompatActivity {

        private MediaPlayer player;
        private TextureView ttv;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);

            player = new MediaPlayer();
            player.setVolume(0, 0);

            ttv = (TextureView) findViewById(R.id.text_screen);
            ttv.setVisibility(0);
            ttv.setSurfaceTextureListener(new TextureListen());
            try {
                String stream_url = "http://192.168.199.245:8080/live/livestream.m3u8";
                player.setDataSource(this, Uri.parse(stream_url));
                player.prepare();
                player.setOnPreparedListener(new MediaPlayer.OnPreparedListener() {
                    @Override
                    public void onPrepared(MediaPlayer mp) {
                        player.start();
                        player.setLooping(true);
                    }
                });
            } catch (Exception e) {
                e.printStackTrace();
            }

            Button btn_image = (Button)findViewById(R.id.button);
            btn_image.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                    ImageView img = (ImageView) findViewById(R.id.image_screen);
                    img.setImageBitmap(ttv.getBitmap());
                }
            });

        }
        private class TextureListen implements TextureView.SurfaceTextureListener {

            @Override
            public void onSurfaceTextureAvailable(SurfaceTexture surfaceTexture, int i, int i1) {
                try {
                    player.setSurface(new Surface(surfaceTexture));
                } catch (Exception e) {
                    e.printStackTrace();;
                }
            }

            @Override
            public void onSurfaceTextureSizeChanged(SurfaceTexture surfaceTexture, int i, int i1) {

            }

            @Override
            public boolean onSurfaceTextureDestroyed(SurfaceTexture surfaceTexture) {
                return false;
            }

            @Override
            public void onSurfaceTextureUpdated(SurfaceTexture surfaceTexture) {
            }
        }
    }
    ```

    > When using `TextureView`, instead of calling `MediaPlayer.setDisplay`, you call `setSurface`. Because `SurfaceTexture` involves quite a bit of OpenGL ES internals that I haven't had time to study yet, I'll skip the details here.

> Tips: If you don't want to deal with OpenGL ES directly yet still need to grab frames from a video, you can place the `TextureView` at the bottom layer covered by another view, and periodically grab frames via `getBitmap()` (just like the button click in the code above) from a separate thread. It costs some extra performance, but at least it works out of the box.

## Using MediaPlayer with SurfaceTexture

## Advanced MediaPlayer Usage
> I haven't explored this part yet—to be continued.

## References
[MediaPlayer API Reference](https://developer.android.com/reference/android/media/MediaPlayer.html)

[Official MediaPlayer Guide](https://developer.android.com/guide/topics/media/mediaplayer.html)
