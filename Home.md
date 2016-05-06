## **CSS的长度单位**

### 相对长度单位

* px<br/>
像素（Pixels），是相对于显示器屏幕分辨率而言的，很多其他长度单位直接映射成像素。Windows所使用的分辨率一般是96像素/英寸，而Mac所使用的分辨率一般是72像素/英寸。<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 6.0+ | 2.0+ | 4.0+ | 3.1+ | 3.5+ | 3.2+ | 2.1+ | 18.0+ |
### 绝对长度单位

* in<br/>
英寸（Inches），是一个物理度量单位，直接被映射成像素。<br/>
1in = 2.54cm = 25.4 mm = 101.6q = 72pt = 6pc = 96px<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 6.0+ | 2.0+ | 4.0+ | 3.1+ | 3.5+ | 3.2+ | 2.1+ | 18.0+ |
* cm<br/>
厘米（Centimeters），直接被映射成像素。<br/>
1cm == 37.8px<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 6.0+ | 2.0+ | 4.0+ | 3.1+ | 3.5+ | 3.2+ | 2.1+ | 18.0+ |
* mm<br/>
毫米（Millimeters）。<br/>
1mm == 0.1cm == 3.78px<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 6.0+ | 2.0+ | 4.0+ | 3.1+ | 3.5+ | 3.2+ | 2.1+ | 18.0+ |
* pt<br/>
点（Points），是一个物理度量单位，1pt=1/72 in。<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 6.0+ | 2.0+ | 4.0+ | 3.1+ | 3.5+ | 3.2+ | 2.1+ | 18.0+ |
* pc<br/>
派卡（Picas），相当于我国新四号铅字的尺寸，1pc=12pt。<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 6.0+ | 2.0+ | 4.0+ | 3.1+ | 3.5+ | 3.2+ | 2.1+ | 18.0+ |

### 相对字体的长度
* em<br/>
相对于当前对象内文本的字体尺寸，n em就是当前对象内文本的字体尺寸的n倍。<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 6.0+ | 2.0+ | 4.0+ | 3.1+ | 3.5+ | 3.2+ | 2.1+ | 18.0+ |
* rem<br/>
相对于根元素(即html元素)font-size计算值的倍数。<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 9.0+ | 3.6+ | 4.0+ | 5.0+ | 15.0+ | 4.1+ | 2.1+ | 18.0+ |
* ex<br/>
相对于字符“x”的高度，通常为字体高度的一半。如果当前行内文本的字体尺寸未被人为设置，则相对于浏览器的默认字体尺寸。<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 9.0+ | 3.6+ | 4.0+ | 5.0+ | 15.0+ | 4.1+ | 2.1+ | 18.0+ |
* ch<br/>
相对于数字“0”的宽度 。<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 9.0+ | 2.0+ | 27.0+ | 7.0+ | 15.0+ | 7.1+ | ~ | 27.0+ |
### 可视区百分比长度单位
* vw<br/>
相对于视口的宽度，视口被均分为100单位的vw，1vw等于可视区宽度的百分之一 。<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 9.0+ | 19.0+ | 26.0+ | 6.0+ | 15.0+ | 6.0+ | 4.4+ | 26.0+ |
* vh<br/>
相对于视口的高度，视口被均分为100单位的vh，1vh等于可视区高度的百分之一<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 9.0+ | 19.0+ | 26.0+ | 6.0+ | 15.0+ | 6.0+ | 4.4+ | 26.0+ |
* vmin<br/>
相对于视口的vw或vh较小的值，其中最小的值被均分为100单位 。<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 9.0+ | 19.0+ | 26.0+ | 6.0+ | 15.0+ | 6.0+ | 4.4+ | 26.0+ |
* vmax<br/>
相对于视口的vw或vh中较大的值。其中最大的值被均分为100单位。<br/>
浏览器支持情况：<br/>

| IE | Firefox  | Chrome | Safari | Opera | iOS Safari  | Android Browser | Android Chrome |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
| 9.0+ | 19.0+ | 26.0+ | 6.0+ | 15.0+ | 6.0+ | 4.4+ | 26.0+ |
### 百分比长度单位
* %<br/>
以百分比为单位的长度值是基于具有相同属性的父元素的长度值。例如，如果一个元素呈现的宽度是450px，子元素的宽度设为50%，那么子元素呈现的宽度为225px。<br/>