---
lang: en
author: SnailTowardThesun
title: Building a Simple HTML5 Live Streaming Player
categories: Streaming
tags: [Streaming Media, Player]
permalink: /%E6%B5%81%E5%AA%92%E4%BD%93%E7%9B%B8%E5%85%B3/2017/10/29/online-html5-player.html
---

> HTML5 video is the mainstream approach for web playback, making format compatibility essential knowledge for developers.

## Overview

The initial hype around live streaming has largely settled down, and I'm writing this post mainly to document the setup—so without further ado, let's dive right in.

First, here is a quick introduction to the tools used:
1. [Angular 4](https://angular.io/), an open-source frontend framework by [Google](https://www.google.com); Angular 4 uses TypeScript as its primary language.
1. [flv.js](https://github.com/Bilibili/flv.js), an open-source HTML5 player by [Bilibili](https://www.bilibili.com) that fetches HTTP-FLV live streams and plays them via [MSE](https://www.w3.org/TR/media-source/).
1. [SRS](https://github.com/ossrs/srs), created by [winlin](https://github.com/winlinvip), a widely adopted open-source media server in China.

## Step-by-Step Guide

1. Create the `videoPlayer` project
    `ng new videoPlayer`
1. Add `flv.js`
```
$cd videoPlayer
$npm install --save flv.js
$cd node_modules/flv.js
$npm install
$npm install -g gulp
$gulp release
```
1. Integrate `flv.js` into the `videoPlayer` project
     1. Edit `/path/videoPlayer/tsconfigure.json` and add `"allowJs": true`
     1. Edit `/path/videoPlayer/.angular-cli.json` and add ` "scripts": ["../node_modules/flv.js/dist/flv.min.js"],`
      
1. Create the player
      1. Edit `/path/videoPlayer/src/app/app.component.html`
      
      ```
        <!--The content below is only a placeholder and can be replaced.-->
        <div style="text-align:center">
          <h1>
            html5 http-flv player
            <video id="videoElement"></video>
          </h1>
        </div>
      ```
      
     2. Edit `/path/videoPlayer/app/src/app.component.ts`:
     
      ```
      import { Component, OnInit } from '@angular/core';
      import 'flv.js';
      
      @Component({
        selector: 'app-root',
        templateUrl: './app.component.html',
        styleUrls: ['./app.component.css']
      })
      export class AppComponent implements OnInit {
        title = 'app';

        ngOnInit(): void {
          if (flvjs.isSupported()) {
            const videoElement =    <HTMLAudioElement>document.getElementById('videoElement');
            const flvPlayer = flvjs.createPlayer({
              type: 'flv',
              url: 'http://127.0.0.1:8080/live/livestream.flv'
            });
            flvPlayer.attachMediaElement(videoElement);
            flvPlayer.load();
            flvPlayer.play();
          }
        }
      }
      ```
      
1. Start SRS
    ```
    $git clone https://github.com/ossrs/srs.git
    $cd srs/trunk
    $./configure
    $make
    $./objs/srs -c conf/http.flv.live.conf
    ```
    For more details on SRS, refer to its wiki, which is very comprehensive.

1. Push a stream using OBS or another streaming tool.

1. Verify that the playback URL is correct, start the Angular app, and open the page in your browser to view the stream.

Note: SRS version 3.0

videoPlayer source code: https://github.com/SnailTowardThesun/videoPlayer
