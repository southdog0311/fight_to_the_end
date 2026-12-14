# fight_to_the_end

以 C# Windows Forms 製作的雙人對戰遊戲，結合移動、射擊、道具與限時奪寶。

## 專案導覽與使用方式

以 Windows 上的 Visual Studio 開啟 `Fight_till_the_End-main/Fight_til_the_End.sln`，安裝 .NET Framework 4.7.2 開發工具後建置執行。

| 玩家 | 移動 | 射擊 |
| --- | --- | --- |
| 蜘蛛人 | W、A、S、D | 空白鍵 |
| 綠惡魔 | 方向鍵 | Enter |

Esc 可離開遊戲。原有文件保留遊戲規則、道具、畫面及開發成員，詳細玩法見下方。

## 既有專案說明

[![hackmd-github-sync-badge](https://hackmd.io/AvjW12S1ROaGXk7c91VoVA/badge)](https://hackmd.io/AvjW12S1ROaGXk7c91VoVA)

# C#視窗專題 - Fight_till_the_End


## 如何遊玩本遊戲
* 首先[下載壓縮檔](https://github.com/allenlin316/Fight_till_the_End/archive/refs/heads/main.zip)
* 進到 bin/Debug/
* 點選 `Fight_til_the_End.exe` 開始遊玩

## 開發成員
呂智翔、徐文献、林品安

## 主題
* 蜘蛛人與綠惡魔

## 遊戲類型
* ~~爆爆王~~
* 坦克大戰

## 初始設定
* 蜘蛛人會在地圖上方出現，綠惡魔則在另一邊，而寶箱會在正中間，兩樣道具會藏在木桶裡並且平均放置在地圖的上下兩邊。時間限制為3分鐘，當時間到，最後擁有寶箱者獲勝

## 系統介紹
* 人數 : 此遊戲為一個雙人遊戲(當然你也可以左手和右手一起玩)
* 地圖 : 就地圖
* 計時 : 會有一計時器倒數遊戲時間 
* 道具 : 地圖中會產生道具，有一種撿到會提升子彈數量，有一種撿到會加時間 
* 寶物 : 一開始會在場地中央，碰到即撿起，角色被子彈打中即回到中央位置 
* 獲勝條件 : 計時結束，持有寶物者獲勝


## 遊戲 Menu
![遊戲 Menu](https://i.imgur.com/WcfRXAf.png)

## 遊戲畫面
![遊戲畫面](https://i.imgur.com/WvC378r.png)

## Reference
* 炸彈超人
* 爆爆王


###### tags: C#

## 文件依據

本文件依公開主分支的目錄、既有文件與可讀取原始碼整理。上述指令與操作流程尚待實際環境驗證。

[GitHub 專案](https://github.com/southdog0311/fight_to_the_end)
