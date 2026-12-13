---
title: "Tiny Tapeout 下線 TinyAES"
date: 2026-12-14
categories:
- verilog
tags:
- verilog
- TinyTapeout
images:
- /images/verilog/tinytapeoutgds.png
forkme: ttsky-tiny-aes
---

上一篇講完了 AES 的 design，這篇就來跑後續的下線流程。
先來複習一下 Tiny Tapeout，Tiny Tapeout 就是把一塊大晶片切成固定大小的 tile
，想做電路的人就可以佔一個區塊，從外部可以選擇現在要跑的 block
，並且控制時脈等信號，使用上相當的彈性。

<!--more-->

[TinyTapeout 官網](https://tinytapeout.com/)
在此，在首頁都會放上下次下線的資訊，面積還剩下多少可用，例如寫文的當下，
另外還有不少關於做晶片的資訊可以參考，像是怎麼寫 HDL，怎麼把 HDL 做成晶片等等基礎知識？

電路會以面積 160x100 μm tile 為單位進行設計，每個 tile 售價 70 EUR，另外會有一片測試用的 
PCB 版 300 EUR。  
70 EUR 這個價格真的算滿精的，換算過來 3,000 台幣，差不多就是大學生或是研究生 
LP 捏一下能捏出的價格(等等)；叫 AI 調查一下 Tiny Tapeout 
下過最大的晶片是這顆 [Asteroid RiscV](https://tinytapeout.com/chips/ttsky25a/tt_um_tt_tinyQV)
處理器，用了 8x4 個 tile，換算過來就是 80,000 - 90,000 台幣左右。

另外，電路板的部分如果不想花 300 EUR 訂購的話，其實他們有[公佈整個電路板的設計](https://github.com/TinyTapeout/pcb-files)
，BOM表、Gerber檔都有，所以也可以自己下一片把收到的晶片焊上去，可能會需要熱風槍之類的工具就是。

# IO
Tiny Tapeout 提供 8 bits input, 8 bits output 跟 8 bits selective inout，在 Verilog 介面如下：
```systemverilog
module tt_um_example (
    input  wire       clk,      // clock
    input  wire       rst_n     // reset_n - low to reset
    input  wire [7:0] ui_in,    // Dedicated inputs
    output wire [7:0] uo_out,   // Dedicated outputs
    input  wire [7:0] uio_in,   // IOs: Input path
    output wire [7:0] uio_out,  // IOs: Output path
    output wire [7:0] uio_oe,   // IOs: Enable path (active high: 0=input, 1=output)
    input  wire       ena,      // always 1 when the design is powered, so you can ignore it
);
```
其中，uio_oe 信號可由硬體內部控制，告知外部電路現在哪些 
bit 走 uio_in 哪些是 uio_out。

我的硬體接腳分配如下：

|      | Input                                        | Output       | Inout             |
| ----:| --------------------------------------------:| ------------:| -----------------:|
|    0 | input valid                                  | input ready  | data input output |
|    1 | output ready                                 | output valid | data input output |
|    2 | No use                                       | No use       | data input output |
|    3 | No use                                       | status[0]    | data input output |
|    4 | security level[0]                            | status[1]    | data input output |
|    5 | security level[1]                            | status[2]    | data input output |
|    6 | Select: 0/1 = decrypt first / last round key | status[3]    | data input output |
|    7 | Select: 0/1 = encryption / decryption        | status[4]    | data input output |

# 下線流程

Tiny Tapeout 設想非常周到，普通的下線流程，在我們完成 
RTL 設計後，再來是合成、Place and Route 成為 gds，Tapeout 就是把 
gds 送給晶圓廠製作，從之前的系列文中，可以知道這個過程中有多少需要注意的，像 
timing、port、電源、clock tree 等等，光是操作 INNOVUS 的文都能寫滿三大篇。

這些在 Tiny Tapeout 都不用擔心，因為 port 都是固定的，所以 timing 
規則寫死，port 則是一律往上接，最後併板的再看位置把 Layout 反轉就好。  
Tiny Tapeout 預先準備好了一個 Github Template，內含把上述問題都設定好的 
Github Action，簡單來說，下線 Tiny Tapeout 只需要：
1. 完成 RTL 設計。
2. 用想要的製程 Tiny Tapeout Template 複製出一個新的 Github 專案。
3. 把 RTL 設計複製進去，修改 project.v 連接 TinyTapeout 的 IO。
4. 更改設定 config.json、info.yaml 與 doc/info.md，讓 
5. Github Action 完成所有後端流程生成下線檔案。
5. 在 Tiny Tapeout 官網上申請並完成付款，連結 
Github Repository 就會自動從 Github Action 之中取得 gds 檔並完成下線。

整個流程可以說是絲滑無比（當然如果 Github Action 
報了錯誤你也還是要修），硬體的開發彷彿變成軟體 CI/CD 一般，完全沒有需要手動操作的部分。

# 編輯專案

在新創建的 Github Repository 中，要修改的只有三個檔案：

1. src/project.v
2. info.yaml
3. doc/Info.md

**src/project.v**

Project.v 是整個模組的頂層，介面的部分絕對不要修改，在裡面完成你的設計或是實例化你的設計。  
為了避免 Top module 命名衝突，建議把 github username 
加到檔名中，例如我的修改為 tt_um_yodalee_tinyaes.v

**info.yaml**

info.yaml 內含專案資訊，像是工作頻率，使用的 tiles 
layout，頂層模組的名字、所有原始碼檔的列表，根據你的專案狀況修改內容。

**doc/info.md**

Info.md 就純粹是生網頁用的，在下線後會變成[介紹網頁的內容](https://tinytapeout.com/chips/ttsky26e/tt_um_yodalee_tinyaes)

另外還有一個 src/config.json，內含的是給 EDA 工具的設定，整體來說不建議修改，我自己也是沒動。  

以上的設定都有搞定的話，Github Action 就會完成所有後端流程生成下線檔案了。  
背後的 Github Action 使用的是[tt-support-tools](https://github.com/TinyTapeout/tt-support-tools)，
再往下用的是發源於 OpenLane 的 [LibreLane](https://github.com/librelane/librelane)，
可以用 python script 簡單控制硬體的生成，有機會再來深究。

# 自行合成
如果想要在本地自行用 skywater 130 製程合成的話，首先要先取得製程檔。

因為官方的 [skywater-pdk](https://github.com/fossi-foundation/skywater-pdk)
中，找不到所需要的檔案，我的建議是使用 [volare](https://github.com/chipfoundry/volare)
這個官方提供的 PDK version control。

裝好之後可以用 ls-remote 印出可用版本，並用 enable 啟動對應版本，我這個是非 Pre-release 的最新版。

```bash
volare ls-remote --pdk sky130
volare enable --pdk sky130 0fe599b2afb6708d281543108caf8310912f54af
```

volare 會把檔案載到 $PDK_ROOT 或是 ~/.volare 之中，SKY130A 與 SKY130B 差別在於有沒有支援電阻式的記憶體。  
libs.ref 中會看到載下來的檔案們：

| Liberty | Content |
| --- | --- |
| sky130_fd_io       | 輸入／輸出 Pad 元件 |
| sky130_fd_pr       | 基本元件，包括電晶體、電容、BJT 等等 |
| sky130_fd_sc_hd    | 高密度標準元件共 437 。數位電路合成的目標元件庫 |
| sky130_fd_sc_hvl   | 1.8V 到 3.3V/5V 的電壓位準轉換元件 |
| sky130_ml_xx_hd    | 針對機器學習最佳化的標準元件變體（實驗性） |
| sky130_sram_macros | 常見尺寸的預先佈局 SRAM 記憶體區塊 |

最後在 yosys 的合成中，使用 `sky130_fd_sc_hd__tt_025C_1v80.lib` 作為 liberty file，加入以下選項即可：
```bash
LIBERTY = sky130_fd_sc_hd__tt_025C_1v80.lib
dfflibmap -liberty ${LIBERTY}
abc -liberty ${LIBERTY}
```

反正你不知道怎麼做就叫 AI 做就是了，我這裡寫的也是它做出來的內容~~然後這些文字又會被 AI 反芻回去~~

# 下線結果

由於我的硬體面積比較大，使用 2x2 tile 的結果報告：

| Utilisation (%) | Wire length (um) |
| --------------- | ---------------- |
|  43.264 %       | 78,760           |

Layout 2D 圖如下(其實還有 3D 圖但我不知道 Layout 要 3D 圖幹什麼？)：

![tiny tapeout gds](/images/verilog/tinytapeoutgds.png)

看看 Layout 圖跟那精美的 43.264% 的 utilisation，根本令人髮指的浪費沙子(悲。  

只要有 1x3 可以選，我的 utilisation 可以升到 0.577，顯然是比較健康的數字，縮到 
1x2 utilisation 升到 0.865 就沒救了，連 Cadence Innovus 看到都會放棄的數字。  
只能說運氣很不好，做整顆 AES 要的面積就是剛好踩在這個線上，配上 Tiny Tapeout 的規則就是得捏一下多付 70 EUR。

完成設計之後，在首頁點選想要使用的 Shuttle，就能進到申請頁面，連結自己的 Github 
帳號，並動用魔法小卡購買自己想要的 tiles 數。
因為看來不能事後更改想要的 tiles 數，所以請等設計完成之後再進行申請與購買。


## 出口管制簽核

在我完成下線申請之後，接到了 Tiny Tapeout 的來信，因為我做了一整個 
AES，加密相關的技術屬於美國管制的範圍內，以致於我必須先簽過文件，
保證我不會把這個技術送到一些管制出口的國家：

> Thank you for your recent submissions to TTSKY26e.  
> Since it appears that your design includes or makes use of either cryptography, encryption or cipher techniques, you will need to complete the attached declaration form.  
> Note that we require completion of this form before we can merge your pull requests and include your submitted designs in the shuttle.  
> Please complete and return the attached form as soon as possible. We will then review your response and confirm if we need any further information or if your submission can be included in the shuttle.  
> If you have any questions or concerns please let me know.

但老實說啦，這個 design 廢成這樣最好是真的有人要用啦，直接幹一顆高效能的 AES 引擎不好嗎？

## 其他下線

AES 本身可以說是 Tiny Tapeout 的熱門題目，我用 AI 
掃了一下就有下面這些，但仔細檢視之後有一些還挺無語的：

|   | Design | Tiny Tapeout Shuttle |
| - | ------ | -------------------- |
| 1 | [dinis_aes256](https://tinytapeout.com/chips/ttsky26e/tt_um_dinis_aes256) | TTSKY26E |
| 2 | [AES S-Box Accelerator](https://tinytapeout.com/chips/ttgf26b/tt_um_santosh_aes_sbox) | TTGF26B |
| 3 | [AES S-Box / PRESENT](https://tinytapeout.com/chips/ttsky26b/tt_um_xeniarose_sbox) | TTSKY26B |
| 4 | [UWASIC Crypto](https://tinytapeout.com/chips/ttsky26a/tt_um_uwasic_crypto) | TTSKY26A |
| 5 | [AES Inverse S-box](https://tinytapeout.com/chips/ttihp25a/tt_um_daosvik_aesinvsbox) | TTIHP25A |
| 6 | [AES Inverse S-box](https://tinytapeout.com/runs/tt08/tt_um_daosvik_aesinvsbox) | TT08 |

像是 2 的 AES S-Box Accelerator，點開[原始碼的 project.v](https://github.com/Cambridge-CIT-ASIC-Tapeouts/sanpush_aes)
發現它只完成了 16 個資料點的 S-Box，天哪老哥填個 256 的 lookup table 
也只是面積會噴掉，但也沒這麼難吧。

值得比較的當然是 dinis_aes256
[dinis_aes256](https://tinytapeout.com/chips/ttsky26e/tt_um_dinis_aes256)
，但看了一下它只支援 AES256 encryption，面積用了 3x2 看來是高效能的設計，
14 cycles 就能做完整套 encryption。

# 結論

這次使用 Tiny Tapeout 下線了 *Six Shades of AES* 裡的實作，實際的晶片是不是有動，要到 
Chip Out 之後才能見分曉，目前表定的時間是 2027 年 5 月中，結果就到時再跟大家報告啦。

對於這次下線 TinyTapeout 的經驗，我有兩點小心得：

第一是來自於[人月神話]({{< relref "AImonth" >}})
中的章節：*專制、民主與系統設計*內所述的：
> 外部的架構與規範限制，非但不會扼殺創造力，反而是激發創造力的核心關鍵，保持專案的結構性和可管理性。

從 TinyTapeout 來看，它明訂了 IO 的限制與面積的限制，
反而可以讓大家專注如何用這樣小的面積，搭建出足夠創意的硬體設計，
讓許多人成功完成一次下線的練習，可以說是完美體現了專制系統設計與民主實作的對比。

另外一個則是跟 AI 比較有關：在這個 AI 時代，你有簡單的想法跟足夠的 token 
可以燒，重造一套輪子甚至十套輪子根本不是什麼難事，問題是，
造的輪子究竟有沒有解決現實重要的問題，或是解決人們遇到的痛點？

我也認識整天重造輪子的人，沒幾天就用 Rust 重寫整套硬體
 EDA、實作形式化的語言，除了學習之外，後續的相容性、使用者體驗、實際部署完全都脫離了現實的需求。  
例如，請試問 lean mathlib 有什麼問題？需要重造一套形式化驗證的工具？
或者，請問這套新實作的 EDA 有觀察過現行開源 EDA 開發中的痛點了嗎？

Tiny Tapeout 瞄準了硬體下線最痛又最黑手的部分：  
從 Synthesis 與 PnR 的角度來看，硬體高度自由的特性讓設計可以千變萬化，要理解 EDA 
的繁瑣設定就會嚇退一堆人。  
從 Tapeout 的角度來看，幾千 gate 的設計根本無法自行下線，
而足夠大的設計又會導致過高的成本和失敗的代價，一般開發者難以負擔也沒有誘因去嘗試，
以致開源硬體下線一直推廣不起來。

Tiny Tapeout 透過集合大量開發者的 tile，限制面積與 IO 來解決簡化 PnR 
規則和併板難度，設計了測試電路板與驅動程式，在小眾硬體開發者與晶圓廠之間搭起一座橋樑。  
所有的工具都不是新的，LibreLane、Yosys、Skywater130 PDK 
都不是，但它完全打在硬體實作時的痛點，這幾年陸續完成好幾輪的下線，首頁上也列出了成為他們客戶的 
17 間歐美的大學，合作的晶圓廠也拓展到 Global Foundry 180 nm 和 
IHP (Leibniz Institute for High Performance Microelectronics in Germany) 的 
SiGe BiCMOS，也陸續出跨足到類比與射頻的下線。

觀察社會與觀察流程、觀察資源為什麼無法有效動用，識別專案應該進行的方向，我想這就是 
AI 時代人類的價值所在，因為 AI 能把虛擬的資訊處理得又快又好，但現實中流程停下來、
或是有事物動不起來的原因卻是非常現實的人、錢與各種組織。  

如果 AI 製作的東西缺乏了以上的思考，燃燒巨量的 token 
重造出形形色色的輪子，如同之前看到值得引用的一句話

> 好像是用 AI 創造了什麼，但實際上也是消費者，消費著名叫"創造"的慾望

論影響力與價值，我看到用 AI 重寫十幾個專案加起來都還沒有一個 Tiny Tapeout 來得高。  

Tiny Tapeout 用既有的輪子，鋪出了一條原本不存在的路，而有人造了一整間倉庫的輪子，卻連門都沒有開出去。
希望大家都能以此共勉，從消費者轉變為創造者。