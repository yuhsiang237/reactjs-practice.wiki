# reactjs-practice介紹
這個專案目的在於建立一個好維護、可用性高的React js模板。  
一方面用來增進自己在前端React上的技能。  
此專案將 [react-redux-realworld-example-app](https://github.com/gothinkster/react-redux-realworld-example-app) 的精隨抽出，並替代複雜功能，使其成為一個平易近人、入門redux與react就能掌握的模板。  
線上查看此專案運行狀態：http://react-demo.never-nop.com
## 最新版本功能 (版本號:[2a7295a](https://github.com/unromanticman/reactjs-practice/tree/2a7295a02f56a963258fd1af29b02fee549ac581))
* 整合SASS、SCSS
* 無巢狀異步數據流處理（照順序載入異步資料）
* 重複利用的component撰寫範例
* 可共用的action寫法，可區別不同reducer。ps.[會有個reducer名稱錯誤請看此修正](https://github.com/unromanticman/reactjs-practice/commit/899181ffc2616d231ead65903071d31517813832)
* 表單防呆機制
* 利用recompose 拆分邏輯、JSX的SFC寫法
* 登入
* 登出
* 撈取API


### [2a7295a](https://github.com/unromanticman/reactjs-practice/commit/2a7295a02f56a963258fd1af29b02fee549ac581?diff=split)
在此commit中可以知道如何在React專案中整合SCSS、SASS檔案，利用了React官方文件建議之node-sass-chokidar。
```
git clone https://github.com/unromanticman/reactjs-practice
cd reactjs-practice/project
git checkout 2a7295a02f56a963258fd1af29b02fee549ac581
npm install
npm start
```    
### demo  
描述：此範例第一列樣式使用SASS、SCSS組合而成
<img width="600" src="https://i.imgur.com/ftBElSs.gif" />

### [dc230ae](https://github.com/unromanticman/reactjs-practice/commit/dc230ae3bc1fbe400c9ba0513789a2272e75e758?diff=split)
在此commit中可以知道如何處理異步數據流，並可順序性的控制資料載入，即使再多資料也能無巢狀處理。
```
git clone https://github.com/unromanticman/reactjs-practice
cd reactjs-practice/project
git checkout dc230ae3bc1fbe400c9ba0513789a2272e75e758
npm install
npm start
```    
### demo  
描述：點擊照順序載入資料，異步數據會依照順序觸發Async；點擊不照順序載入資料，則會無順序性載完所有資料。
<img width="600" src="https://i.imgur.com/2go18uq.gif" />

### [e9f2db6](https://github.com/unromanticman/reactjs-practice/commit/e9f2db612046776be9a16416dc304be2bb273651?diff=split)
在此commit中可以知道如何撰寫重複利用的component元件。
```
git clone https://github.com/unromanticman/reactjs-practice
cd reactjs-practice/project
git checkout e9f2db612046776be9a16416dc304be2bb273651
npm install
npm start
```    

### demo  
描述：從父元件pass state到子元件刷新refresh子元件內的state。 在輸入預設值表單輸入數字，會更新到子元件上。 
<img width="600" src="https://camo.githubusercontent.com/e522f920374de2847451a9e49e7fc1577628bc64/68747470733a2f2f692e696d6775722e636f6d2f394d7750684c372e676966" />



### [2694841](https://github.com/unromanticman/reactjs-practice/commit/269484146bbfc4a58e2e18f2d1b5488b3dcc74e0?diff=split)
在此commit中可以知道如何重複利用action去控制其他reducer。
ps.[會有個reducer名稱錯誤請看此修正](https://github.com/unromanticman/reactjs-practice/commit/899181ffc2616d231ead65903071d31517813832)
```
git clone https://github.com/unromanticman/reactjs-practice
cd reactjs-practice/project
git checkout 269484146bbfc4a58e2e18f2d1b5488b3dcc74e0
npm install
npm start
```    
### demo  
無，只有程式碼修改。

## commit對應的功能
### [b44e02d](https://github.com/unromanticman/reactjs-practice/commit/b44e02d149c46790e4db20f28a38dfe5ad991785?diff=split)
在此commit中可以知道如何簡易的實作react的表單防呆機制。
```
git clone https://github.com/unromanticman/reactjs-practice
cd reactjs-practice/project
git checkout b44e02d149c46790e4db20f28a38dfe5ad991785
npm install
npm start
```    
### demo  
描述:
這是一個表單防呆的範例，讓使用者必須填完欄位後才可送出。
<img width="600" src="https://i.imgur.com/y3qNaTb.gif" />

### [8a2865e](https://github.com/unromanticman/reactjs-practice/commit/8a2865e4cda4374fba986c900ebf54780bc5f2c8?diff=split)
在此commit中可以知道如何利用recompose拆分邏輯與JSX，並自由添加LifeCycle  
```
git clone https://github.com/unromanticman/reactjs-practice
cd reactjs-practice/project
git checkout 8a2865e4cda4374fba986c900ebf54780bc5f2c8
npm install
npm start
```    
### demo  
描述:
一個是將邏輯與JSX寫在一起的recompose；一個是拆分邏輯與JSX分開寫的recompose，兩種寫法在程式上不一樣，但功能皆相同。
功能：輸入文字點擊送出會顯示出輸入的『文字』，再來點擊『清除資料』按鈕會刪除資料，『載入資料』則會呼叫API撈取資料。
<img width="550" src="https://i.imgur.com/DiMYV4J.gif" />

### [db66e50](https://github.com/unromanticman/reactjs-practice/commit/db66e50cfcb27f39001766c70cf0a833aef93382?diff=split)
在此commit中可以知道如何在react中撰寫登入、登出功能。  
```
git clone https://github.com/unromanticman/reactjs-practice
cd reactjs-practice/project
git checkout db66e50cfcb27f39001766c70cf0a833aef93382
npm install
npm start
```    
### demo  
描述:點擊「登入」按鈕會帶入預設token 12345 登入，在不同頁面切換、使用者關閉瀏覽器重啟都會持續保持登入狀態，點擊「登出」按鈕會將token 12345 清空，完成登出。  
<img width="550" src="https://i.imgur.com/5K0BugK.gif" />

### [bfac426](https://github.com/unromanticman/reactjs-practice/commit/bfac4263a8a342ccccd674924236968bdd9c0b5b?diff=split)  
在此commit中可以知道如何手動建立一個頁面，並且加入reducer管理state，且從API中抓取資料呈現到畫面上。  
```
git clone https://github.com/unromanticman/reactjs-practice
cd reactjs-practice/project
git checkout bfac4263a8a342ccccd674924236968bdd9c0b5b
npm install
npm start
```
### demo  
描述:進入頁面時會自動呼叫API，並且可透過「重新資料」按鈕來重新呼叫API取得資料，並渲染到畫面；「清除資料按鈕」則可以清除已撈取的資料。  
<img width="550" src="https://i.imgur.com/vaviceJ.gif" />

### [94759b4](https://github.com/unromanticman/reactjs-practice/commit/94759b4bd02a15604b51ebb2f6081b233c14b2aa?diff=split)  
在此commit中可以知道整個模板的主架構，即是從React官方建立的空app(npx create-react-app my-app)，並且結合 [react-redux-realworld-example-app](https://github.com/gothinkster/react-redux-realworld-example-app) 的必要部分(redux)部屬成的環境。  
```
git clone https://github.com/unromanticman/reactjs-practice
cd reactjs-practice/project
git checkout 94759b4bd02a15604b51ebb2f6081b233c14b2aa
npm install
npm start
```    
### demo  
描述:將空react專案切成左右兩欄，並且有一個nav bar導引欄  
<img width="550" src="https://i.imgur.com/GvtvGzB.gif" />

## 學習 React

[codecademy 免費線上課程](https://www.codecademy.com/learn/react-101)  
裡面的 Learn ReactJS: Part I 可以理解JSX語法基礎  
裡面的 Learn ReactJS: Part II 如何寫可重複使用的component、SFC寫法、邏輯、視圖區分  

[React - 2017 iT 邦幫忙鐵人賽 30天 DOM界的彼方 系列](https://ithelp.ithome.com.tw/users/20103131/ironman/1012)  
這系列從ES6語法不熟到建置React環境(Day14)、JSX(Day15)、State與props應用(15-24Day)，至結合Redux撰寫reducer(25-30day)
基本上從14天開始看到30天就有基本的撰寫能力了

[如何寫出漂亮的React組件](https://segmentfault.com/a/1190000007553885)    
利用React SFC (Stateless Functional Component) ，SFC寫法可以優化無生命週期的component。  

[React RealWorld](https://github.com/gothinkster/react-redux-realworld-example-app)    
一個可以在現實中運用的React+Redux範例，含登入登出、CRUD、API管理等等。  
 
[React Core UI](https://coreui.io/react/)   
一個react sass/scss 免費版型  
 
[Redux教學文件](http://cn.redux.js.org/)   
了解為何要有redux。  
應用中所有的state都以一個對象樹的形式儲存在一個單一的store中。唯一改變state的辦法是觸發action，一個描述發生什麼的對象。  
為了描述action如何改變state tree，你需要編寫reducer。 

