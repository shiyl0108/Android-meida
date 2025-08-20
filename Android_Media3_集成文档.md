# Android Media3 详细集成文档

## 目录
1. [概述](#概述)
2. [主要组件](#主要组件)
3. [项目配置](#项目配置)
4. [基础集成](#基础集成)
5. [高级功能](#高级功能)
6. [最佳实践](#最佳实践)
7. [常见问题](#常见问题)
8. [示例代码](#示例代码)

## 概述

Android Media3 是 Google 官方推出的新一代媒体库，用于替代传统的 MediaPlayer 和 ExoPlayer。它提供了统一的 API 来处理音频和视频播放、媒体会话管理、媒体编辑等功能。

### 主要优势
- **统一的 API**：简化了媒体应用开发
- **模块化设计**：可按需添加功能模块
- **高性能**：基于 ExoPlayer 的优化播放引擎
- **现代化架构**：支持最新的 Android 特性
- **丰富的格式支持**：支持多种音视频格式和流媒体协议

## 主要组件

### 1. ExoPlayer
- **功能**：高性能音视频播放器
- **特点**：支持自适应流、DRM、字幕等
- **适用场景**：视频播放、音频播放、直播流

### 2. MediaSession
- **功能**：媒体会话管理
- **特点**：支持系统级媒体控制、通知栏控制
- **适用场景**：后台播放、跨应用控制

### 3. Transformer
- **功能**：媒体编辑和转换
- **特点**：支持格式转换、剪辑、滤镜
- **适用场景**：视频编辑、格式转换

### 4. UI 组件
- **功能**：预构建的播放器界面
- **特点**：可自定义的播放控制器
- **适用场景**：快速构建播放界面

## 项目配置

### 1. Gradle 配置

在项目级别的 `build.gradle` 文件中：

```gradle
buildscript {
    ext {
        media3_version = '1.5.0'
    }
}
```

在应用级别的 `build.gradle` 文件中：

```gradle
android {
    compileSdk 34
    
    defaultConfig {
        minSdk 21
        targetSdk 34
    }
    
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}

dependencies {
    // 核心 ExoPlayer 模块
    implementation "androidx.media3:media3-exoplayer:$media3_version"
    
    // UI 组件
    implementation "androidx.media3:media3-ui:$media3_version"
    
    // MediaSession 支持
    implementation "androidx.media3:media3-session:$media3_version"
    
    // 网络支持
    implementation "androidx.media3:media3-exoplayer-okhttp:$media3_version"
    
    // HLS 支持
    implementation "androidx.media3:media3-exoplayer-hls:$media3_version"
    
    // DASH 支持
    implementation "androidx.media3:media3-exoplayer-dash:$media3_version"
    
    // Transformer 模块（可选）
    implementation "androidx.media3:media3-transformer:$media3_version"
    
    // 其他格式支持（可选）
    implementation "androidx.media3:media3-decoder-flac:$media3_version"
    implementation "androidx.media3:media3-decoder-ffmpeg:$media3_version"
}
```

### 2. 权限配置

在 `AndroidManifest.xml` 中添加必要权限：

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    
    <!-- 网络权限 -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    
    <!-- 存储权限（如需本地文件播放） -->
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    
    <!-- 前台服务权限（如需后台播放） -->
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />
    
    <!-- 唤醒锁权限 -->
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    
    <application
        android:name=".MyApplication"
        android:allowBackup="true"
        android:theme="@style/AppTheme">
        
        <!-- 媒体服务声明（如使用 MediaSession） -->
        <service
            android:name=".MediaPlaybackService"
            android:exported="false">
            <intent-filter>
                <action android:name="androidx.media3.session.MediaSessionService" />
            </intent-filter>
        </service>
        
    </application>
</manifest>
```

## 基础集成

### 1. 简单的视频播放器

#### 布局文件 (activity_main.xml)

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <androidx.media3.ui.PlayerView
        android:id="@+id/player_view"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:background="#000000" />

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:padding="16dp">

        <Button
            android:id="@+id/btn_play"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="播放" />

        <Button
            android:id="@+id/btn_pause"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="8dp"
            android:text="暂停" />

        <Button
            android:id="@+id/btn_stop"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="8dp"
            android:text="停止" />

    </LinearLayout>

</LinearLayout>
```

#### 主活动 (MainActivity.java)

```java
package com.example.media3demo;

import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import androidx.appcompat.app.AppCompatActivity;
import androidx.media3.common.MediaItem;
import androidx.media3.common.Player;
import androidx.media3.exoplayer.ExoPlayer;
import androidx.media3.ui.PlayerView;

public class MainActivity extends AppCompatActivity {
    
    private ExoPlayer player;
    private PlayerView playerView;
    private Button btnPlay, btnPause, btnStop;
    
    // 示例视频 URL
    private static final String VIDEO_URL = "https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4";
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        
        initViews();
        initPlayer();
        setupClickListeners();
    }
    
    private void initViews() {
        playerView = findViewById(R.id.player_view);
        btnPlay = findViewById(R.id.btn_play);
        btnPause = findViewById(R.id.btn_pause);
        btnStop = findViewById(R.id.btn_stop);
    }
    
    private void initPlayer() {
        // 创建 ExoPlayer 实例
        player = new ExoPlayer.Builder(this)
                .build();
        
        // 将播放器绑定到 PlayerView
        playerView.setPlayer(player);
        
        // 创建媒体项
        MediaItem mediaItem = MediaItem.fromUri(VIDEO_URL);
        
        // 设置媒体项到播放器
        player.setMediaItem(mediaItem);
        
        // 准备播放器
        player.prepare();
        
        // 添加播放器监听器
        player.addListener(new Player.Listener() {
            @Override
            public void onPlaybackStateChanged(int playbackState) {
                switch (playbackState) {
                    case Player.STATE_IDLE:
                        // 播放器空闲
                        break;
                    case Player.STATE_BUFFERING:
                        // 缓冲中
                        break;
                    case Player.STATE_READY:
                        // 准备完成
                        break;
                    case Player.STATE_ENDED:
                        // 播放结束
                        break;
                }
            }
            
            @Override
            public void onIsPlayingChanged(boolean isPlaying) {
                // 播放状态改变
                updateButtonStates(isPlaying);
            }
        });
    }
    
    private void setupClickListeners() {
        btnPlay.setOnClickListener(v -> {
            if (player != null) {
                player.play();
            }
        });
        
        btnPause.setOnClickListener(v -> {
            if (player != null) {
                player.pause();
            }
        });
        
        btnStop.setOnClickListener(v -> {
            if (player != null) {
                player.stop();
            }
        });
    }
    
    private void updateButtonStates(boolean isPlaying) {
        btnPlay.setEnabled(!isPlaying);
        btnPause.setEnabled(isPlaying);
    }
    
    @Override
    protected void onStart() {
        super.onStart();
        if (player != null) {
            player.setPlayWhenReady(true);
        }
    }
    
    @Override
    protected void onStop() {
        super.onStop();
        if (player != null) {
            player.setPlayWhenReady(false);
        }
    }
    
    @Override
    protected void onDestroy() {
        super.onDestroy();
        releasePlayer();
    }
    
    private void releasePlayer() {
        if (player != null) {
            player.release();
            player = null;
        }
    }
}
```

### 2. 音频播放器实现

#### 音频播放器类 (AudioPlayerManager.java)

```java
package com.example.media3demo;

import android.content.Context;
import androidx.media3.common.MediaItem;
import androidx.media3.common.Player;
import androidx.media3.exoplayer.ExoPlayer;
import java.util.List;
import java.util.ArrayList;

public class AudioPlayerManager {
    
    private ExoPlayer player;
    private Context context;
    private List<MediaItem> playlist;
    private PlayerListener listener;
    
    public interface PlayerListener {
        void onPlaybackStateChanged(int state);
        void onIsPlayingChanged(boolean isPlaying);
        void onMediaItemTransition(MediaItem mediaItem, int reason);
    }
    
    public AudioPlayerManager(Context context) {
        this.context = context;
        this.playlist = new ArrayList<>();
        initPlayer();
    }
    
    private void initPlayer() {
        player = new ExoPlayer.Builder(context)
                .build();
        
        player.addListener(new Player.Listener() {
            @Override
            public void onPlaybackStateChanged(int playbackState) {
                if (listener != null) {
                    listener.onPlaybackStateChanged(playbackState);
                }
            }
            
            @Override
            public void onIsPlayingChanged(boolean isPlaying) {
                if (listener != null) {
                    listener.onIsPlayingChanged(isPlaying);
                }
            }
            
            @Override
            public void onMediaItemTransition(MediaItem mediaItem, int reason) {
                if (listener != null) {
                    listener.onMediaItemTransition(mediaItem, reason);
                }
            }
        });
    }
    
    public void setPlayerListener(PlayerListener listener) {
        this.listener = listener;
    }
    
    public void addToPlaylist(String uri, String title) {
        MediaItem mediaItem = new MediaItem.Builder()
                .setUri(uri)
                .setMediaMetadata(
                    new androidx.media3.common.MediaMetadata.Builder()
                        .setTitle(title)
                        .build()
                )
                .build();
        playlist.add(mediaItem);
    }
    
    public void setPlaylist(List<String> uris, List<String> titles) {
        playlist.clear();
        for (int i = 0; i < uris.size(); i++) {
            String title = (titles != null && i < titles.size()) ? titles.get(i) : "未知标题";
            addToPlaylist(uris.get(i), title);
        }
        player.setMediaItems(playlist);
        player.prepare();
    }
    
    public void play() {
        player.play();
    }
    
    public void pause() {
        player.pause();
    }
    
    public void stop() {
        player.stop();
    }
    
    public void seekToNext() {
        if (player.hasNextMediaItem()) {
            player.seekToNext();
        }
    }
    
    public void seekToPrevious() {
        if (player.hasPreviousMediaItem()) {
            player.seekToPrevious();
        }
    }
    
    public void seekTo(long positionMs) {
        player.seekTo(positionMs);
    }
    
    public boolean isPlaying() {
        return player.isPlaying();
    }
    
    public long getCurrentPosition() {
        return player.getCurrentPosition();
    }
    
    public long getDuration() {
        return player.getDuration();
    }
    
    public MediaItem getCurrentMediaItem() {
        return player.getCurrentMediaItem();
    }
    
    public void setRepeatMode(int repeatMode) {
        player.setRepeatMode(repeatMode);
    }
    
    public void setShuffleModeEnabled(boolean shuffleModeEnabled) {
        player.setShuffleModeEnabled(shuffleModeEnabled);
    }
    
    public void release() {
        if (player != null) {
            player.release();
            player = null;
        }
    }
}
```

## 高级功能

### 1. MediaSession 集成

#### MediaSession 服务 (MediaPlaybackService.java)

```java
package com.example.media3demo;

import android.app.PendingIntent;
import android.content.Intent;
import androidx.media3.common.AudioAttributes;
import androidx.media3.common.C;
import androidx.media3.exoplayer.ExoPlayer;
import androidx.media3.session.MediaSession;
import androidx.media3.session.MediaSessionService;

public class MediaPlaybackService extends MediaSessionService {
    
    private MediaSession mediaSession;
    private ExoPlayer player;
    
    @Override
    public void onCreate() {
        super.onCreate();
        initializeSessionAndPlayer();
    }
    
    private void initializeSessionAndPlayer() {
        // 创建播放器
        player = new ExoPlayer.Builder(this)
                .setAudioAttributes(
                    new AudioAttributes.Builder()
                        .setContentType(C.AUDIO_CONTENT_TYPE_MUSIC)
                        .setUsage(C.USAGE_MEDIA)
                        .build(),
                    true
                )
                .setHandleAudioBecomingNoisy(true)
                .build();
        
        // 创建 PendingIntent 用于启动应用
        Intent intent = new Intent(this, MainActivity.class);
        PendingIntent pendingIntent = PendingIntent.getActivity(
            this, 0, intent, 
            PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE
        );
        
        // 创建 MediaSession
        mediaSession = new MediaSession.Builder(this, player)
                .setSessionActivity(pendingIntent)
                .build();
    }
    
    @Override
    public MediaSession onGetSession(MediaSession.ControllerInfo controllerInfo) {
        return mediaSession;
    }
    
    @Override
    public void onDestroy() {
        if (mediaSession != null) {
            mediaSession.release();
            mediaSession = null;
        }
        if (player != null) {
            player.release();
            player = null;
        }
        super.onDestroy();
    }
}
```

#### 在 Activity 中连接 MediaSession

```java
// 在 MainActivity 中添加
import androidx.media3.session.MediaController;
import androidx.media3.session.SessionToken;
import com.google.common.util.concurrent.ListenableFuture;

public class MainActivity extends AppCompatActivity {
    
    private ListenableFuture<MediaController> controllerFuture;
    private MediaController mediaController;
    
    @Override
    protected void onStart() {
        super.onStart();
        initializeController();
    }
    
    private void initializeController() {
        SessionToken sessionToken = new SessionToken(this, 
            new ComponentName(this, MediaPlaybackService.class));
        
        controllerFuture = new MediaController.Builder(this, sessionToken)
                .buildAsync();
        
        controllerFuture.addListener(() -> {
            try {
                mediaController = controllerFuture.get();
                // MediaController 准备就绪
                setupMediaController();
            } catch (Exception e) {
                e.printStackTrace();
            }
        }, MoreExecutors.directExecutor());
    }
    
    private void setupMediaController() {
        if (mediaController != null) {
            // 将 PlayerView 连接到 MediaController
            playerView.setPlayer(mediaController);
        }
    }
    
    @Override
    protected void onStop() {
        super.onStop();
        if (controllerFuture != null) {
            MediaController.releaseFuture(controllerFuture);
        }
    }
}
```

### 2. 自定义播放器控制器

#### 自定义控制器布局 (custom_player_control.xml)

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:background="@drawable/control_background"
    android:padding="16dp">

    <!-- 进度条 -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:gravity="center_vertical">

        <TextView
            android:id="@id/exo_position"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textColor="#FFFFFF"
            android:textSize="12sp" />

        <androidx.media3.ui.DefaultTimeBar
            android:id="@id/exo_progress"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:layout_marginHorizontal="16dp" />

        <TextView
            android:id="@id/exo_duration"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textColor="#FFFFFF"
            android:textSize="12sp" />

    </LinearLayout>

    <!-- 播放控制按钮 -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:gravity="center"
        android:layout_marginTop="16dp">

        <ImageButton
            android:id="@id/exo_rew"
            android:layout_width="48dp"
            android:layout_height="48dp"
            android:src="@drawable/exo_controls_rewind"
            android:background="?android:attr/selectableItemBackgroundBorderless"
            android:contentDescription="快退" />

        <ImageButton
            android:id="@id/exo_play"
            android:layout_width="64dp"
            android:layout_height="64dp"
            android:layout_marginHorizontal="24dp"
            android:src="@drawable/exo_controls_play"
            android:background="?android:attr/selectableItemBackgroundBorderless"
            android:contentDescription="播放" />

        <ImageButton
            android:id="@id/exo_pause"
            android:layout_width="64dp"
            android:layout_height="64dp"
            android:layout_marginHorizontal="24dp"
            android:src="@drawable/exo_controls_pause"
            android:background="?android:attr/selectableItemBackgroundBorderless"
            android:contentDescription="暂停" />

        <ImageButton
            android:id="@id/exo_ffwd"
            android:layout_width="48dp"
            android:layout_height="48dp"
            android:src="@drawable/exo_controls_fastforward"
            android:background="?android:attr/selectableItemBackgroundBorderless"
            android:contentDescription="快进" />

    </LinearLayout>

    <!-- 额外控制按钮 -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:gravity="center"
        android:layout_marginTop="16dp">

        <ImageButton
            android:id="@+id/btn_repeat"
            android:layout_width="40dp"
            android:layout_height="40dp"
            android:src="@drawable/ic_repeat"
            android:background="?android:attr/selectableItemBackgroundBorderless"
            android:contentDescription="重复播放" />

        <ImageButton
            android:id="@+id/btn_shuffle"
            android:layout_width="40dp"
            android:layout_height="40dp"
            android:layout_marginStart="16dp"
            android:src="@drawable/ic_shuffle"
            android:background="?android:attr/selectableItemBackgroundBorderless"
            android:contentDescription="随机播放" />

        <ImageButton
            android:id="@+id/btn_fullscreen"
            android:layout_width="40dp"
            android:layout_height="40dp"
            android:layout_marginStart="16dp"
            android:src="@drawable/ic_fullscreen"
            android:background="?android:attr/selectableItemBackgroundBorderless"
            android:contentDescription="全屏" />

    </LinearLayout>

</LinearLayout>
```

#### 应用自定义控制器

```java
// 在 MainActivity 中
private void setupCustomController() {
    playerView.setUseController(true);
    playerView.setControllerLayoutId(R.layout.custom_player_control);
    
    // 设置控制器显示超时时间
    playerView.setControllerShowTimeoutMs(5000);
    
    // 设置控制器隐藏模式
    playerView.setControllerHideOnTouch(true);
    
    // 获取自定义按钮并设置监听器
    View controllerView = playerView.getVideoSurfaceView();
    if (controllerView != null) {
        ImageButton btnRepeat = controllerView.findViewById(R.id.btn_repeat);
        ImageButton btnShuffle = controllerView.findViewById(R.id.btn_shuffle);
        ImageButton btnFullscreen = controllerView.findViewById(R.id.btn_fullscreen);
        
        btnRepeat.setOnClickListener(v -> toggleRepeatMode());
        btnShuffle.setOnClickListener(v -> toggleShuffleMode());
        btnFullscreen.setOnClickListener(v -> toggleFullscreen());
    }
}

private void toggleRepeatMode() {
    if (player != null) {
        int currentMode = player.getRepeatMode();
        int newMode = (currentMode == Player.REPEAT_MODE_OFF) ? 
            Player.REPEAT_MODE_ALL : Player.REPEAT_MODE_OFF;
        player.setRepeatMode(newMode);
    }
}

private void toggleShuffleMode() {
    if (player != null) {
        player.setShuffleModeEnabled(!player.getShuffleModeEnabled());
    }
}

private void toggleFullscreen() {
    // 实现全屏切换逻辑
    if (getRequestedOrientation() == ActivityInfo.SCREEN_ORIENTATION_LANDSCAPE) {
        setRequestedOrientation(ActivityInfo.SCREEN_ORIENTATION_PORTRAIT);
        getSupportActionBar().show();
    } else {
        setRequestedOrientation(ActivityInfo.SCREEN_ORIENTATION_LANDSCAPE);
        getSupportActionBar().hide();
    }
}
```

### 3. 媒体编辑功能 (Transformer)

#### 基础视频转换

```java
package com.example.media3demo;

import android.content.Context;
import android.net.Uri;
import androidx.media3.common.MediaItem;
import androidx.media3.common.MimeTypes;
import androidx.media3.transformer.EditedMediaItem;
import androidx.media3.transformer.Effects;
import androidx.media3.transformer.Transformer;
import androidx.media3.transformer.VideoProcessor;
import java.io.File;

public class VideoTransformer {
    
    private Context context;
    private Transformer transformer;
    
    public interface TransformListener {
        void onTransformStarted();
        void onTransformProgress(int progress);
        void onTransformCompleted(String outputPath);
        void onTransformError(Exception error);
    }
    
    public VideoTransformer(Context context) {
        this.context = context;
        initTransformer();
    }
    
    private void initTransformer() {
        transformer = new Transformer.Builder(context)
                .addListener(new Transformer.Listener() {
                    @Override
                    public void onTransformationCompleted(MediaItem inputMediaItem, TransformationResult result) {
                        // 转换完成
                        if (listener != null) {
                            listener.onTransformCompleted(outputPath);
                        }
                    }
                    
                    @Override
                    public void onTransformationError(MediaItem inputMediaItem, TransformationException exception) {
                        // 转换出错
                        if (listener != null) {
                            listener.onTransformError(exception);
                        }
                    }
                })
                .build();
    }
    
    private TransformListener listener;
    private String outputPath;
    
    public void setTransformListener(TransformListener listener) {
        this.listener = listener;
    }
    
    public void transformVideo(String inputPath, String outputPath, TransformOptions options) {
        this.outputPath = outputPath;
        
        MediaItem mediaItem = MediaItem.fromUri(inputPath);
        
        // 创建编辑项
        EditedMediaItem.Builder editBuilder = new EditedMediaItem.Builder(mediaItem);
        
        // 应用效果
        if (options != null) {
            Effects.Builder effectsBuilder = new Effects.Builder();
            
            // 添加视频效果
            if (options.videoEffects != null) {
                effectsBuilder.addVideoProcessor(options.videoEffects);
            }
            
            // 添加音频效果
            if (options.audioEffects != null) {
                effectsBuilder.addAudioProcessor(options.audioEffects);
            }
            
            editBuilder.setEffects(effectsBuilder.build());
            
            // 设置裁剪时间
            if (options.startTimeUs > 0 || options.endTimeUs > 0) {
                editBuilder.setClippingConfiguration(
                    new MediaItem.ClippingConfiguration.Builder()
                        .setStartPositionUs(options.startTimeUs)
                        .setEndPositionUs(options.endTimeUs)
                        .build()
                );
            }
        }
        
        EditedMediaItem editedMediaItem = editBuilder.build();
        
        // 开始转换
        transformer.start(editedMediaItem, outputPath);
        
        if (listener != null) {
            listener.onTransformStarted();
        }
    }
    
    public void cancel() {
        if (transformer != null) {
            transformer.cancel();
        }
    }
    
    public void release() {
        if (transformer != null) {
            transformer.release();
        }
    }
    
    public static class TransformOptions {
        public VideoProcessor videoEffects;
        public AudioProcessor audioEffects;
        public long startTimeUs;
        public long endTimeUs;
        public String outputFormat = MimeTypes.VIDEO_MP4;
        
        public TransformOptions() {}
    }
}
```

## 最佳实践

### 1. 生命周期管理

```java
public class MediaPlayerActivity extends AppCompatActivity {
    
    private ExoPlayer player;
    private boolean playWhenReady = true;
    private int currentWindow = 0;
    private long playbackPosition = 0;
    
    @Override
    protected void onStart() {
        super.onStart();
        if (Util.SDK_INT >= 24) {
            initializePlayer();
        }
    }
    
    @Override
    protected void onResume() {
        super.onResume();
        hideSystemUi();
        if ((Util.SDK_INT < 24 || player == null)) {
            initializePlayer();
        }
    }
    
    @Override
    protected void onPause() {
        super.onPause();
        if (Util.SDK_INT < 24) {
            releasePlayer();
        }
    }
    
    @Override
    protected void onStop() {
        super.onStop();
        if (Util.SDK_INT >= 24) {
            releasePlayer();
        }
    }
    
    private void initializePlayer() {
        if (player == null) {
            player = new ExoPlayer.Builder(this)
                    .build();
            
            playerView.setPlayer(player);
            
            MediaItem mediaItem = MediaItem.fromUri(getString(R.string.media_url_mp4));
            player.setMediaItem(mediaItem);
            
            player.setPlayWhenReady(playWhenReady);
            player.seekTo(currentWindow, playbackPosition);
            player.prepare();
        }
    }
    
    private void releasePlayer() {
        if (player != null) {
            playWhenReady = player.getPlayWhenReady();
            playbackPosition = player.getCurrentPosition();
            currentWindow = player.getCurrentMediaItemIndex();
            player.release();
            player = null;
        }
    }
    
    @SuppressLint("InlinedApi")
    private void hideSystemUi() {
        playerView.setSystemUiVisibility(View.SYSTEM_UI_FLAG_LOW_PROFILE
                | View.SYSTEM_UI_FLAG_FULLSCREEN
                | View.SYSTEM_UI_FLAG_LAYOUT_STABLE
                | View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY
                | View.SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION
                | View.SYSTEM_UI_FLAG_HIDE_NAVIGATION);
    }
}
```

### 2. 错误处理

```java
public class ErrorHandlingPlayer {
    
    private ExoPlayer player;
    private Context context;
    
    public void initPlayerWithErrorHandling() {
        player = new ExoPlayer.Builder(context)
                .build();
        
        player.addListener(new Player.Listener() {
            @Override
            public void onPlayerError(PlaybackException error) {
                handlePlaybackError(error);
            }
            
            @Override
            public void onPlaybackStateChanged(int playbackState) {
                if (playbackState == Player.STATE_ENDED) {
                    // 播放结束，可以重置或播放下一个
                    handlePlaybackEnded();
                }
            }
        });
    }
    
    private void handlePlaybackError(PlaybackException error) {
        String errorMessage;
        
        switch (error.errorCode) {
            case PlaybackException.ERROR_CODE_IO_NETWORK_CONNECTION_FAILED:
                errorMessage = "网络连接失败";
                // 尝试重连
                retryConnection();
                break;
                
            case PlaybackException.ERROR_CODE_IO_NETWORK_CONNECTION_TIMEOUT:
                errorMessage = "网络连接超时";
                break;
                
            case PlaybackException.ERROR_CODE_PARSING_CONTAINER_MALFORMED:
                errorMessage = "媒体文件格式错误";
                break;
                
            case PlaybackException.ERROR_CODE_DECODING_FAILED:
                errorMessage = "解码失败";
                break;
                
            default:
                errorMessage = "播放出现未知错误: " + error.getMessage();
                break;
        }
        
        // 显示错误信息给用户
        showErrorDialog(errorMessage);
        
        // 记录错误日志
        Log.e("MediaPlayer", "Playback error: " + error.getMessage(), error);
    }
    
    private void retryConnection() {
        // 延迟重试
        new Handler(Looper.getMainLooper()).postDelayed(() -> {
            if (player != null) {
                player.prepare();
            }
        }, 3000);
    }
    
    private void showErrorDialog(String message) {
        new AlertDialog.Builder(context)
                .setTitle("播放错误")
                .setMessage(message)
                .setPositiveButton("重试", (dialog, which) -> {
                    if (player != null) {
                        player.prepare();
                    }
                })
                .setNegativeButton("取消", null)
                .show();
    }
    
    private void handlePlaybackEnded() {
        // 播放结束后的处理逻辑
        // 例如：显示重播按钮，播放下一个视频等
    }
}
```

### 3. 性能优化

```java
public class OptimizedPlayerSetup {
    
    public static ExoPlayer createOptimizedPlayer(Context context) {
        // 创建自定义的 LoadControl
        LoadControl loadControl = new DefaultLoadControl.Builder()
                .setBufferDurationsMs(
                    DefaultLoadControl.DEFAULT_MIN_BUFFER_MS,
                    DefaultLoadControl.DEFAULT_MAX_BUFFER_MS,
                    DefaultLoadControl.DEFAULT_BUFFER_FOR_PLAYBACK_MS,
                    DefaultLoadControl.DEFAULT_BUFFER_FOR_PLAYBACK_AFTER_REBUFFER_MS
                )
                .build();
        
        // 创建自定义的 RenderersFactory
        RenderersFactory renderersFactory = new DefaultRenderersFactory(context)
                .setExtensionRendererMode(DefaultRenderersFactory.EXTENSION_RENDERER_MODE_PREFER);
        
        // 创建优化的 ExoPlayer
        return new ExoPlayer.Builder(context, renderersFactory)
                .setLoadControl(loadControl)
                .setSeekBackIncrementMs(10000)
                .setSeekForwardIncrementMs(10000)
                .build();
    }
    
    // 内存优化
    public static void optimizeForLowMemory(ExoPlayer player) {
        // 设置较小的缓冲区
        LoadControl lowMemoryLoadControl = new DefaultLoadControl.Builder()
                .setBufferDurationsMs(
                    15000,  // minBufferMs
                    30000,  // maxBufferMs
                    2500,   // bufferForPlaybackMs
                    5000    // bufferForPlaybackAfterRebufferMs
                )
                .build();
        
        // 注意：LoadControl 需要在创建 Player 时设置，不能动态更改
        // 这里只是示例，实际使用时需要重新创建 Player
    }
    
    // 网络优化
    public static DataSource.Factory createOptimizedDataSourceFactory(Context context) {
        return new DefaultHttpDataSource.Factory()
                .setUserAgent("MyApp/1.0")
                .setConnectTimeoutMs(DefaultHttpDataSource.DEFAULT_CONNECT_TIMEOUT_MILLIS)
                .setReadTimeoutMs(DefaultHttpDataSource.DEFAULT_READ_TIMEOUT_MILLIS)
                .setAllowCrossProtocolRedirects(true);
    }
}
```

## 常见问题

### 1. 播放 HTTPS 视频时出现网络错误

**问题**：在 Android 9+ 设备上播放 HTTPS 视频时出现网络连接错误。

**解决方案**：
```xml
<!-- 在 AndroidManifest.xml 的 application 标签中添加 -->
<application
    android:networkSecurityConfig="@xml/network_security_config"
    android:usesCleartextTraffic="true">
    ...
</application>
```

创建 `res/xml/network_security_config.xml`：
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">your-domain.com</domain>
    </domain-config>
</network-security-config>
```

### 2. 播放器在后台被系统杀死

**问题**：应用切换到后台时播放器被系统回收。

**解决方案**：
```java
// 使用前台服务
public class MediaPlaybackService extends MediaSessionService {
    
    private static final int NOTIFICATION_ID = 1;
    
    @Override
    public void onCreate() {
        super.onCreate();
        startForegroundService();
    }
    
    private void startForegroundService() {
        NotificationChannel channel = new NotificationChannel(
            "MEDIA_PLAYBACK_CHANNEL",
            "媒体播放",
            NotificationManager.IMPORTANCE_LOW
        );
        
        NotificationManager manager = getSystemService(NotificationManager.class);
        manager.createNotificationChannel(channel);
        
        Notification notification = new NotificationCompat.Builder(this, "MEDIA_PLAYBACK_CHANNEL")
                .setContentTitle("正在播放")
                .setContentText("媒体播放中...")
                .setSmallIcon(R.drawable.ic_play)
                .build();
        
        startForeground(NOTIFICATION_ID, notification);
    }
}
```

### 3. 视频播放卡顿或缓冲问题

**问题**：视频播放时出现频繁缓冲或卡顿。

**解决方案**：
```java
// 调整缓冲参数
LoadControl loadControl = new DefaultLoadControl.Builder()
        .setBufferDurationsMs(
            20000,  // 最小缓冲时长 (20秒)
            50000,  // 最大缓冲时长 (50秒)
            1500,   // 开始播放所需缓冲时长 (1.5秒)
            5000    // 重新缓冲后开始播放所需时长 (5秒)
        )
        .setTargetBufferBytes(-1)  // 使用默认目标缓冲字节数
        .setPrioritizeTimeOverSizeThresholds(true)  // 优先考虑时间而非大小
        .build();

ExoPlayer player = new ExoPlayer.Builder(context)
        .setLoadControl(loadControl)
        .build();
```

### 4. 音频焦点管理

**问题**：播放音频时没有正确处理音频焦点，导致与其他应用冲突。

**解决方案**：
```java
public class AudioFocusManager {
    
    private AudioManager audioManager;
    private AudioFocusRequest focusRequest;
    private ExoPlayer player;
    
    public AudioFocusManager(Context context, ExoPlayer player) {
        this.audioManager = (AudioManager) context.getSystemService(Context.AUDIO_SERVICE);
        this.player = player;
        
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            AudioAttributes audioAttributes = new AudioAttributes.Builder()
                    .setUsage(AudioAttributes.USAGE_MEDIA)
                    .setContentType(AudioAttributes.CONTENT_TYPE_MUSIC)
                    .build();
            
            focusRequest = new AudioFocusRequest.Builder(AudioManager.AUDIOFOCUS_GAIN)
                    .setAudioAttributes(audioAttributes)
                    .setAcceptsDelayedFocusGain(true)
                    .setOnAudioFocusChangeListener(focusChangeListener)
                    .build();
        }
    }
    
    private AudioManager.OnAudioFocusChangeListener focusChangeListener = 
        new AudioManager.OnAudioFocusChangeListener() {
            @Override
            public void onAudioFocusChange(int focusChange) {
                switch (focusChange) {
                    case AudioManager.AUDIOFOCUS_GAIN:
                        // 重新获得焦点，恢复播放
                        if (player != null) {
                            player.setVolume(1.0f);
                            player.play();
                        }
                        break;
                        
                    case AudioManager.AUDIOFOCUS_LOSS:
                        // 永久失去焦点，停止播放
                        if (player != null) {
                            player.pause();
                        }
                        break;
                        
                    case AudioManager.AUDIOFOCUS_LOSS_TRANSIENT:
                        // 暂时失去焦点，暂停播放
                        if (player != null) {
                            player.pause();
                        }
                        break;
                        
                    case AudioManager.AUDIOFOCUS_LOSS_TRANSIENT_CAN_DUCK:
                        // 短暂失去焦点，降低音量
                        if (player != null) {
                            player.setVolume(0.3f);
                        }
                        break;
                }
            }
        };
    
    public boolean requestAudioFocus() {
        int result;
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            result = audioManager.requestAudioFocus(focusRequest);
        } else {
            result = audioManager.requestAudioFocus(focusChangeListener,
                    AudioManager.STREAM_MUSIC, AudioManager.AUDIOFOCUS_GAIN);
        }
        return result == AudioManager.AUDIOFOCUS_REQUEST_GRANTED;
    }
    
    public void abandonAudioFocus() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            audioManager.abandonAudioFocusRequest(focusRequest);
        } else {
            audioManager.abandonAudioFocus(focusChangeListener);
        }
    }
}
```

## 示例代码

### 完整的视频播放应用示例

这里提供一个完整的示例，展示如何创建一个功能完整的视频播放应用：

#### 主要功能
- 播放本地和网络视频
- 自定义播放控制器
- 播放列表支持
- 全屏播放
- 后台播放支持

#### 项目结构
```
app/
├── src/main/java/com/example/media3demo/
│   ├── MainActivity.java
│   ├── VideoPlayerActivity.java
│   ├── MediaPlaybackService.java
│   ├── models/
│   │   └── VideoItem.java
│   ├── adapters/
│   │   └── VideoListAdapter.java
│   └── utils/
│       ├── AudioFocusManager.java
│       └── PlayerUtils.java
├── src/main/res/
│   ├── layout/
│   │   ├── activity_main.xml
│   │   ├── activity_video_player.xml
│   │   ├── item_video.xml
│   │   └── custom_player_control.xml
│   ├── values/
│   │   ├── strings.xml
│   │   ├── colors.xml
│   │   └── styles.xml
│   └── xml/
│       └── network_security_config.xml
└── AndroidManifest.xml
```

这个文档提供了 Android Media3 的详细集成指南，包括基础集成、高级功能、最佳实践和常见问题解决方案。您可以根据具体需求选择相应的功能进行集成。

## 总结

Android Media3 是一个功能强大且灵活的媒体库，适合构建各种类型的媒体应用。通过本文档的指导，您应该能够：

1. 成功集成 Media3 到您的项目中
2. 实现基础的视频和音频播放功能
3. 使用高级功能如 MediaSession 和 Transformer
4. 优化播放器性能和用户体验
5. 解决常见的集成问题

建议在实际开发中根据具体需求选择合适的组件和功能，并始终关注最新的 Media3 更新和最佳实践。