作為即時消息應用程序, `Telegram` 憑藉其輕便的安全性和怪胎功能贏得了許多人的青睞,但顯然我們很難在移動設備上打開代理以及時接收信息.因此,專用代理服務器將成為更好的選擇.

## 介紹：

 - Github：https://github.com/FreedomPrevails/JSMTProxy
 - 支持的操作系統： `Linux/Windows` 並且可以正常訪問 `Telegram` 服務
 - 需要部署的環境： `NodeJS（8.0 +）,NPM,GIT和PM2`

## 部署環境

由於 `JSMTProxy` 僅支持 `8.0` 以上的 `NodeJS` 版本,因此 `Linux` 系統必須為 `Ubuntu`,`Debian`或`CentOS` . 讓我們以 `Debian` 為例.

 1. `Node.js` and `npm`

``` 
apt install curl
curl -sL https://deb.nodesource.com/setup_8.x | bash -
apt-get install -y nodejs
```

至此,已經安裝了 `Node.js` 和 `Npm` . 對於某些 `Npm` 軟件包,您可能需要安裝 `build-essential`

```
apt-get install -y build-essential
```

 2. PM2

使用 `PM2` ,我們可以輕鬆啟動和管理 `Node.js` 程序.

```
npm install -g pm2
```

>參考資料: https://github.com/nodesource/distributions

## 部署 `JSMTProxy`

在要存儲 `SMTProxy` 的目錄中,執行 `git clone` ：

```
apt install git
git clone https://github.com/FreedomPrevails/JSMTProxy.git
```

然後輸入 `SMTProxy` 目錄：

```
cd JSMTProxy
```

我們首先生成一個隨機密鑰,然後記下生成的密鑰：

```
head -c 16 /dev/urandom | xxd -ps
```

`JSMTProxy` 配置文件非常簡單,我們對其進行修改：

```
nano config.json
```

請參閱以下內容：

```
{
  "port":6969,
  "secret":"b0cbcef5a486d9636472ac27f8e11a9d"
}
```

我們可以自定義端口號.注意：修改後,相應的端口也應在防火牆中打開.將您先前記下的隨機密鑰放入替換中.

## 運行 `JSMTProxy`

我們通過 `pm2` 運行並啟動了 `SMTProxy` ：

```
pm2 start -n MTProxy mtproxy.js
pm2 save
pm2 startup
```

採用：

讓我們以iOS 12下的Telegram為例,並通過以下方式進行設置：

![cy-JSMTProxy](https://www.kie.cc/images/cy-JSMTProxy.jpg)

Enjoy
