只有一个setCallback方法，示例如下：
```java
player.setCallback(new PlayerCallBack() {
            @Override
            public int onPlay(String host, int port, int previewPort) {
                Log.i(TAG,"开始播放："+host+":"+port+" 小窗端口:"+previewPort);
                return 0;
            }

            @Override
            public int onStop() {
                Log.i(TAG,"停止播放");
                return 0;
            }
        });
```