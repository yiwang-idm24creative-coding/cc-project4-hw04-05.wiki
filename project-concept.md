audio
reference :

1.[keys major key of music](https://www.musicca.com/keys#:~:text=A%20key%20is%20a%20group,change%20key%20along%20the%20way.)

2.[music note to frequency](https://mixbutton.com/mixing-articles/music-note-to-frequency-chart/)


the growth of a rice plant/ define the transformation regulation based on the keys of the audio

## 1. 获取当前时间：使用 hour() 函数来获取当前的小时。
## 2. 播放音调：根据当前时间，播放 C 调中的对应音符。
* notes 数组包含 C 调音符，从 C4 到 G5，分别对应 1 点到 12 点。
* 每当时间变化时，playNoteForCurrentHour() 函数会根据当前时间播放对应的音符。例如 7 点时播放 B4(SI)。
## 3. 生成圆圈：根据当前时间的小时数生成相应数量的圆圈从顶部掉落。
* 函数根据当前时间生成相应数量的圆圈，圆圈会从画布上方掉落。
* 圆圈将从随机位置下落，期间会有随机横向移动，最后固定在画布底部中间，并排成一竖列。
* 圆圈的下落速度和随机横向移动速度由当前分钟的值控制
* 圆圈透明度由当前秒数的值控制
## 4. 时间变化检测：每当时间变化时，生成新的圆圈并播放新的音符。
* 程序会实时检测当前小时是否变化，如果发生变化，就会生成新的圆圈并播放新的音符。