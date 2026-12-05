---
title: "TinyAES - AI 輔助的硬體實作"
date: 2026-12-08
categories:
- verilog
tags:
- verilog
- AES
forkme: tiny-aes
---

故事是這樣子的，今年在 COSCUP 又聽了一年的硬體議程軌，但自己卻從來沒在開源硬體上幹過事，
於是就決定今年來跑個 tiny tapeout，這應該是近期開源硬體最簡單的平台了。

<!--more-->

Tiny tapeout 是這樣子的，他們預先把晶片切割成非常多的小 tile，面積是 160x100 
μm，大概是塞得下大概 1000 個 gate 左右的面積，一個 tapeout 就只能佔整數 
tile，例如 1x1, 2x1, 2x2 …，原則上來說是不能太大。  
IO 也有限制，只能用
* 8 bits input
* 8 bits output
* 8 bits selective inout  

整批送去下線之後，送回來的大晶片可以用外部控制器去選擇現在要跑哪個 tile 
裡面的電路，讀寫 input/output 的值；調整要送的頻率，最高 66.5 MHz，最低到 
combinational circuit 0 Hz，也可以控制每次只打一個 pulse
出來，方便觀察每個 cycle 造成的效果，對新手來說真的是相當方便。

本來下線想用 Nand2Tetris，但 Nand2Tetris 本質上是 16 bits 
的處理器，要放在上面那樣 8 bits 的 input/output 實在是太肥了，不是做不到，但就比較費工。  
於是決定改做一個簡單的 AES，起身動念，剛好 60 天後有一組 Tiny Tapeout SKY 26d 
/ 26e，在 2026 Nov. 30 截止，於是從 9 月中開始了兩個月半的衝刺行程。

# Six shades of AES

AES 是美國標準與技術研究院在 2000 年選出的標準加密演算法，研究它的論文汗牛充棟，連 
AI 都會[嚇到雙手一攤不敢打](https://www.anthropic.com/research/discovering-cryptographic-weaknesses)
，這裡我們就不介紹 AES 是什麼了~~去去去，去問 AI~~

我的實作完全參照這篇 [Six-shades-of-AES](https://dl.acm.org/doi/10.1007/978-3-030-23696-0_16)
的設計，把 16 bytes 為單位的 AES 拆解成 byte 
為單位處理，面積是真的能壓得很小；同作者還有一篇更小的 
[Six shades lighter: a bit-serial implementation of the AES family](https://link.springer.com/article/10.1007/s13389-021-00265-8)
，使用 VHDL 的實作[有放在 Github 上](https://github.com/ballifatih/6aes.git)
，但這個設計一次只處理一個 bits ，我覺得那跑一次拖太久了不實用。

## SBOX

AES 中一個核心元件是 Sbox module，實作使用 
D. Canright 的 [A Very Compact S-Box for AES](https://www.iacr.org/archive/ches2005/032.pdf)
，後續升級為 Arash Reyhani-Masoleh 的
[New Area Record for the AES Combined S-Box/Inverse S-Box](https://www.acsel-lab.com/arithmetic/arith25/pdf/36.pdf)。  
這部分真的用了超級多的 Galois Theory 的內容，以致 paper 
在算什麼我都看不懂，感謝同事們的時相討論以及 AI 的幫忙解釋。  
看懂 paper 之後先用 AI 實作 Python 對兩種設計進行建模，再透過人工智慧轉成實際的電路，合成結果如下：
* Lookup table: 797 gates
* Canright: 171 gates
* Arash: 159 gates

用上 Galois Theory 分解之後的實作面積真的小超多。  
最終選用 Arash 的實作。

## MixColumn

MixColumn 模組使用 Jérémy Jean 的 
[88-XOR Implementation of the AES MixColumns Matrix](https://eprint.iacr.org/2026/1481.pdf)

雖然說這篇論文實在沒什麼用，用 AI 直接甩一個結果在你臉上，啊這樣我是能學到什麼？  
89 XOR 的論文好歹花了超大篇幅在討論一個邏輯最佳化的方式。

## 整體設計

我的設計跟原 paper 有些許的不同：

1. 原設計是假設能在同一個 cycle 輸入 key 跟 data，但這在 tiny-tapeout 
要做就要增加 128 bits register 用來存先進來的 data，會增加整體的面積。
因此改成先輸入 data，再輸入 key，之後才開始整個 AES 運算。
2. 原本的設計在 decrypt 的時候，要輸入最後一輪的 AES key，不過我決定新增一個 
mode 是 decrypt with original key，只是這會大幅增加 decryption 的時間，因為它要先把
key 一路推到最後一輪，再做一次 decryption。

剩下的就是照論文把它實作出來，在過程中挑出好幾個 paper 中的錯誤，例如文中某處的 13 
其實是 13, 23。但也不能怪審稿人，這些要是沒有真的下去實作，在審稿絕對想不透而被忽略掉。

# 工具鏈

實作的部分當然是可以給 AI 幫忙，我用的是 VSCode + Codex，還有 VSCode + 
Copilot，自覺省了很多時間，例如接線現在都是叫 AI 做：

> 幫我 instance sbox 到現在這個模組然後把線接一接

> 我要把 RcLut 模組移到 KeyExpansion 裡面，然後把控制線接到 ControlFsm 去

自己的體感是 Codex 的表現還是比較好一點，Copilot 
有時候想得太多會改到一堆不必要改的地方，例如接線改完之後它想了想就開始動我的測試，
沒事就開始寫 python script 想一口氣改一團東西。  
不過在接線的表現上兩者都一樣好，之前寫的這篇
[接線工具的簡介](https://yodalee.me/2024/12/verilog_connect/)
在這個年代可以說是完全不用（用了反而更糟），甚至用 AI 做都是殺雞用牛刀了。

測試用 [cocotb](https://www.cocotb.org/) 搭配 
[verilator backend](https://www.veripool.org/verilator/)
，測試是這次最輕鬆的，python 對 AI 來說根本毫無壓力，一個口令整個 
AES 的全套測試，以及可以倒出所有中間值的 model 就做完了。

合成沒得選就是 [Yosys](https://yosyshq.net/yosys/)，但不很不說 
Yosys 實在很不穩，如果針對 systemverilog 的 code 去合成 Number of cells 是 
943；先用 sv2v 把 systemverilog 轉成 verilog 再送 yosys 合成，Number of cells 
2925。  
差三倍到底是怎麼樣？  
把合成結果拿去送 iverilog simulation，測試有時壞有時又會 pass，現在是怎麼樣，這種東西你敢用嗎QQ？  
總之我是不敢用 systemverilog 的超小面積的結果，根本 TGTBT。

# ControlFsm 的難關

來到本次 AES 最大的大魔王了，下面的三張截圖來自原論文，分別是 AES128, 192, 256
encryption / decryption 的控制訊號，可以看到三個各有些許的不同，
這次實作最難的一關就是，要怎麼在小面積上實作這個東西。

**AES128**
![AES128](/images/verilog/Aes128.png)
**AES192**
![AES192](/images/verilog/Aes192.png)
**AES256**
![AES256](/images/verilog/Aes256.png)

## Lookup Table
我首先是先用 Lookup Table 的方式，先把每個 cycle 要輸入的值都寫出來，
這樣實作面積當然很大，但目的是檢驗我實作的 AES 
核心模組沒有問題，修好之後就不用再管 AES 核心，管好控制就好。  

本來有一部分實作這個 project 就是想測測 AI 寫硬體的實力到哪？結果 ChatGPT 5.6 直接撞牆。  
我試著請他分析一下我現有的 Lookup Table，請他看看有什麼 pattern 
可以抽取（聰明如各位看倌想必都看得出來），並利用這些 pattern 最小化控制模組。

**它做不到**，結果看起來像是無法理解 Lookup Table ，以及完全不知道我說的 pattern 
是什麼東西；最後還是我自己跳下去，慢慢的去引導它從 Lookup Table
改成我稱為 Chained Submodule 的做法。  

## Chained Submodule

Chained Submodule 是這樣的，首先觀察上面的信號，注意到一些模式：
1. MixColumn 在加密一定是連續 4 cycles，解密一定是連續 12 cycles
2. ShiftRow 加密一定是 srow0, srow1, srow2；解密一定是 srow0, isrow0, isrow1
3. KeyExpand 不是 ke0|ke1|ke1|ke1 就是 ke2|ke2|ke2|ke2

等等，因此我們先實作了四個 Submodules，分別是：
1.	ControlShiftRow
2.	ControlMixcol
3.	ControlKeyExpand
4.	ControlAdd

每個 module 配有一個 start 跟一個 done signal，同時 state machine 也各自有一個
state start 與 state done，State machine 負責連接 state start 到
module start；連接 module done 到不同的 module start；以及 module done 到 state_done。  
Chained Submodule 確實能大幅壓低控制的面積，但缺點也是很明顯的，就是每個 
state 裡面都會有個氣泡，不管是在 start 或是在 done，相比 Lookup Table都會拖長一個 cycle。

而這個設計我就花了 10 天左右在引導 ChatGPT 5.6 才做出來。  
但是，在之後發生了一個轉機，我在朋友的建議下升級使用了 
ChatGPT 6，並在 ChatGPT 6 的輔助下完成第三版，就叫 FSM Submodule 吧。

## FSM Submodule

FSM Submodule 保留上述的 Submodule 與它們的 start，state 
machine 重回第一版每個 state 固定 cycles 就換下一個 state，並用 
cycles 控制各 Submodule 的 start signal，因為有
Submodule 負責各信號，state machine 要控制的 start 就少得多，所以面積能壓更小。  

ChatGPT 6 展現了超乎期待的理解力，照我朋友的建議有兩種選擇：
1.	使用 GPT6 Sol 配 Medium Thinking，模型夠強想一下就能通，適合作 Planning
2.	使用 GPT6 Luna 配 Max Thinking，模型弱但想久一點也是能通，而且 Luna 太便宜了，想 Max 也不心疼

上述幾個更動都是請 Luna 做的，在 Plan Mode 
描述完我的需求之後，確認它理解正確就請他開始實作，單次修正大約 30 分鐘
，30 分鐘是有點久足夠看一集動畫了，但相比人類實作已經快得多，
重點是試了幾次都是一次到位測試全過，超級厲害。

三種實作的比較如下：
| Factor| Lookup Table | Chained Submodule | FSM Submodule |
|------:|-------------:|------------------:|--------------:|
| ABC Cell Count      | 2,886  | 1,741  | 1,646  |
| Sky130 Total Area   | 29,400 | 23,596 | 22,531 |
| Sky130 Control Area | 9,465  | 4,184  | 3,248  |

這已經是個人想到能達成的最小面積了。

# 結語

經過這次的實作，特別是後期發現 ChatGPT Luna 6 Max 
的強大實力之後，我決定更改我之前的預測，鄭重宣告：

> 硬體實作只剩半年到一年壽命

現下的一流模型已經能清楚理解 Verilog 
的構造，並能依照你對硬體設計的描述來生成足以通過測試的實作（而且超級快），我相信半年後市面上主流 
AI 都會能照你的描述，甚至是從高階的規格中抽取出模組的切分，再交由 
agent 實作行為正確的 verilog 實作以及對應的驗證測試。  

那麼人類要做什麼？  
~~吃飯睡覺打東東~~ 至少在硬體層面，人類的工作會往上層的架構與需求走，像是 
AES 究竟要做最高速 16 bytes 處理、1 bytes 處理，還是超小面積 
1 bit 處理的版本，還是取決於人類；
實作硬體的目的是為了服務人類而不是浪費算力，識別市場需求並訂出硬體實作的 spec，終歸是人類要做的工作。  

至於有人說 AI 寫的可讀性差到爆炸，這真的不要笑死 AI 了好嗎？難道人類寫的 verilog 可讀性就會好嗎？