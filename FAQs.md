### Q: 歌词有误

A: 我们不生产歌词，我们只是歌词的搬运工。如果你发现歌词有误，可以从菜单中重新搜索歌词。如果找不到正确的歌词，你可以点击“错误的歌词”，使程序不再为这首歌自动搜索歌词。如果你认为歌词解析有误，请提交 issue。

### Q: GitHub 版本出现无法打开“LyricsX.app”，因为无法确认开发者的身份。

A: 右键打开即可，详见 https://support.apple.com/kb/PH25088 。

### Q: 我希望增加新的歌词源。

A: LyricsX 只接受带有时轴的歌词，且要求歌词源提供 API。如果你认为某个歌词源满足要求，请提交 issue。

以下列举了部分不符合要求的歌词源：

- Genius （不带时轴）
- Musixmatch （收费）
- mojim.com （没有公共API，少有时轴）

### Q: 我希望支持别的播放器。

A: LyricsX 已支持从通知中心的"播放中"读取歌曲信息，请前往"偏好设置" -> "实验室"，勾选"Use system wide now playing application"，并将首选音乐播放器设为"自动选择"。

除此之外，LyricsX 还可以通过 AppleScript 获取播放器信息，这需要播放器本身提供支持。你可以通过以下指令确认播放器是否支持 AppleScript：

```
$ sdef path/to/Application.app
```

如果播放器不支持，会输出以下信息

```
sdef: couldn't get sdef for Application.app (error -192)
```

如果你希望增加新的播放器，或不确定某个播放器能否支持，请提交 issue。

以下列举了部分不支持 AppleScript 的播放器：

- 网易云音乐
- QQ音乐
- 酷狗音乐
- 酷我音乐
- 千千音乐
- Deezer 4.3.4
- Pine Player 1.13.40
- foobar 2000 2.1.37
- TIDAL 2.17.0
- Amazon Music