# Morse Mo — promotion drafts

## Reddit r/SideProject

**Title:** Morse Mo — a pocket telegraph station: type a message, watch it flash and beep in Morse, then send your own with the brass key

**Body:**

Every Morse trainer I found was either a bare translator or a dated drill page. I wanted the *feeling* of a telegraph station — a lamp, a key, a paper tape — so I built Morse Mo.

Type a message and press play: the lamp flashes and a tone beeps in step, at true ITU timing (dit 1, dah 3, letter gap 3, word gap 7), 5–40 WPM. Or hold the big brass key yourself — short tap is a dit, long hold is a dah — and it decodes live as you send. There's a scrolling paper tape of the signal, a full Koch-method course (start with just K and M, add two letters per lesson at 80% accuracy), a listen-and-type game with streaks, a tap-to-hear reference chart, and poster PNG + WAV export.

Everything runs client-side in a single HTML file. No account, no uploads, nothing leaves the browser. Honest note up front: it sends no radio signals — it's a learning toy, not a transmitter.

Free: 15 WPM, Koch lessons 1–2, letters practice, 1024px posters. Pro: 40 WPM, all 20 lessons, groups/words practice, 2048px posters, WAV export.

Live: https://openx-mo.vercel.app/morse-mo/

Try it: can you tap out SOS on the key?

## V2EX

**标题：** Morse Mo — 口袋电报站：打一句話，看它用摩斯密碼閃爍發聲，再自己用銅掣發出去

**正文：**

市面上的摩斯工具不是纯翻译器，就是老旧的训练页。我想要一座电报站的感觉——一盏信号灯、一个铜掣、一条纸带——于是做了 Morse Mo。

打一句话按播放：信号灯跟着闪，提示音跟着响，按真正 ITU 时序（短 1、长 3、字母间隔 3、单词间隔 7），5–40 WPM。也可以自己按住大铜掣发——短按是 dit，长按是 dah，边发边即时解码。下面还有一条滚动的信号纸带、完整的 Koch 教学法（先只学 K 和 M，80% 准确率解锁下一课，共 20 课）、听打练习连战胜负、点按即听的对照表，以及海报 PNG 和 WAV 导出。

全部在浏览器本地运行，单个 HTML 文件。不用账号，不上传，什么都不离开浏览器。先讲明：它不发射任何无线电信号，是学习玩具，不是发射机。

免费：15 WPM、Koch 第 1–2 课、字母练习、1024px 海报。Pro：40 WPM、全部 20 课、字母组/单词练习、2048px 海报、WAV 导出。

在线试玩：https://openx-mo.vercel.app/morse-mo/

试试看：你能在铜掣上敲出 SOS 吗？

## Hacker News (Show HN)

**Title:** Show HN: Morse Mo — a pocket telegraph station that teaches you Morse by ear

**Body:**

Morse Mo is a single-file web app that turns your browser into a telegraph station: type a message and a lamp flashes + a tone beeps in true ITU timing; hold the brass key (or Space) to send Morse yourself with live decoding; learn it properly with a 20-lesson Koch course (the method hams use — two letters at a time, 80% to advance); practice with a listen-and-type game; export a Morse poster PNG or the audio as WAV.

Zero dependencies, no backend, no account. The timing engine schedules light and sound off the same event list so they never drift, and the WAV export is synthesised PCM straight from that list. Inspired by the LCWO.net / CW-Trainer tradition, rebuilt from scratch as one HTML file.

Live: https://openx-mo.vercel.app/morse-mo/
