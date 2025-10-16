# 三行代码解决学习通无法倍速播放的问题
三行代码解决学习通无法倍速播放的问题

1.
F12打开开发者模式

2.
<img width="962" height="976" alt="image" src="https://github.com/user-attachments/assets/3e5c2c2a-6b92-4b7d-a044-df2e075cb37a" />

3.
选择视频
<img width="1818" height="817" alt="image" src="https://github.com/user-attachments/assets/b6467e00-66e9-4f07-94b0-567e4b793277" />

4.
复制这个id
<img width="1547" height="685" alt="image" src="https://github.com/user-attachments/assets/d0b3c6dd-21b4-44a9-83a0-bf53fed4da20" />

5.
点击控制台

<img width="721" height="329" alt="image" src="https://github.com/user-attachments/assets/eb40b7d9-cde2-40b4-b772-246513298f47" />

6.
输入  
const v = document.getElementById('video_html5_api');
//填上面复制的id  
v.playbackRate = 16;
//倍速(*16倍)  
v.pause = false;

<img width="591" height="659" alt="image" src="https://github.com/user-attachments/assets/ff9178af-1792-441d-87c1-7d9e3528dfc5" />

