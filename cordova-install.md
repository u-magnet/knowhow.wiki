# cordova環境構築@mac

## 参考
[Apache Cordova official](http://cordova.apache.org/docs/en/4.0.0//guide_cli_index.md.html#The%20Command-Line%20Interface)  

## install

#### install node.js
~~[公式ページ](https://nodejs.org/)で最新版をダウンロード。1クリックインストーラーだから簡単。~~  
cordovaがnode.js最新版に対応してないみたいだから入れなおす。  
  
$ brew versons nodeの代わりに下のコマンドを使ってsearch=>インストール  
> 
$ sudo brew tap homebrew/versions  
$ brew search node  
leafnode  node	    node010   node04	node06	  node08    nodebrew  nodenv  
$ brew install node010  
$ brew link --overwrite node010  

※ 何故か書き込み権限を失ってたからインストールの前にsudo chown -R nakamura /usr/local/してる

#### install git client
入ってたから省略

#### install android sdk  
入ってたから省略  

#### install ios sdk  
入ってたから省略  

#### install cordova
環境によってはPROXY設定。設定の仕方は$ npm help configで見れる。  

> 
$ sudo npm install -g cordova  
npm WARN engine cordova-js@3.8.0: wanted: {"node":"~0.10.x"} (current: {"node":"0.12.2","npm":"2.7.4"})  
npm WARN engine npm@1.3.4: wanted: {"node":">=0.6","npm":"1"} (current: {"node":"0.12.2","npm":"2.7.4"})  
npm WARN engine xmlbuilder@2.2.1: wanted: {"node":"0.8.x || 0.10.x"} (current: {"node":"0.12.2","npm":"2.7.4"})
npm WARN installMany normalize-package-data was bundled with npm@1.3.4, but bundled package wasn't found in unpacked tree  
/usr/local/bin/cordova -> /usr/local/lib/node_modules/cordova/bin/cordova  
cordova@4.3.0 /usr/local/lib/node_modules/cordova  
├── underscore@1.7.0  
├── q@1.0.1  
├── nopt@3.0.1 (abbrev@1.0.5)  
└── cordova-lib@4.3.0 (valid-identifier@0.0.1, osenv@0.1.0, properties-parser@0.2.3, bplist-parser@0.0.6, mime@1.2.11, semver@2.0.11, unorm@1.3.3, shelljs@0.3.0, rc@0.5.2, dep-graph@1.1.0, through2@0.6.3, npmconf@0.1.16, xcode@0.6.7, d8@0.4.4, elementtree@0.1.5, tar@1.0.2, glob@4.0.6, init-package-json@1.4.0, request@2.47.0, plist@1.1.0, cordova-js@3.8.0, npm@1.3.4)

WARN出てるけど大丈夫なのか、、。  
→大丈夫じゃなさそうだから入れなおした。


## create project

> 
$ cordova create test com.nakaso.test TestApp
Creating a new cordova project with name "TestApp" and id "com.nakaso.test" at location "/Users/nakamura/work/cordova/test"  
Downloading cordova library for www...  
Download complete  

## platform settings
> 
$ cordova platform add ios  
npm http GET https://registry.npmjs.org/cordova-ios/3.8.0  
TypeError: Request path contains unescaped characters.  
    at new ClientRequest (_http_client.js:73:11)  
    at TunnelingAgent.exports.request (http.js:49:10)  
    at TunnelingAgent.createSocket (/usr/local/lib/node_modules/cordova/node_modules/cordova-lib/node_modules/npm/node_modules/request/node_modules/tunnel-agent/index.js:117:25)  
    at TunnelingAgent.createSecureSocket [as createSocket] (/usr/local/lib/node_modules/cordova/node_modules/cordova-lib/node_modules/npm/node_modules/request/node_modules/tunnel-agent/index.js:184:41)  
    at TunnelingAgent.addRequest (/usr/local/lib/node_modules/cordova/node_modules/cordova-lib/node_modules/npm/node_modules/request/node_modules/tunnel-agent/index.js:80:8)  
    at new ClientRequest (_http_client.js:154:16)  
    at Object.exports.request (http.js:49:10)  
    at Object.exports.request (https.js:136:15)  
    at Request.start (/usr/local/lib/node_modules/cordova/node_modules/cordova-lib/node_modules/npm/node_modules/request/index.js:594:30)  
    at Request.end (/usr/local/lib/node_modules/cordova/node_modules/cordova-lib/node_modules/npm/node_modules/request/index.js:1186:28)  

失敗。node.jsをダウングレードしたらうまく行った。

> 
$ cordova platform add ios  
npm http GET https://registry.npmjs.org/cordova-ios/3.8.0  
npm http 200 https://registry.npmjs.org/cordova-ios/3.8.0  
npm http GET https://registry.npmjs.org/cordova-ios/-/cordova-ios-3.8.0.tgz  
npm http 200 https://registry.npmjs.org/cordova-ios/-/cordova-ios-3.8.0.tgz  
Adding ios project...  
iOS project created with cordova-ios@3.8.0  
$ cordova platform add android  
npm http GET https://registry.npmjs.org/cordova-android/3.7.1  
npm http 200 https://registry.npmjs.org/cordova-android/3.7.1  
npm http GET https://registry.npmjs.org/cordova-android/-/cordova-android-3.7.1.tgz  
npm http 200 https://registry.npmjs.org/cordova-android/-/cordova-android-3.7.1.tgz  
Adding android project...  
Creating Cordova project for the Android platform:  
	Path: platforms/android  
	Package: com.nakaso.test  
	Name: TestApp  
	Android target: android-21  
Copying template files...  
Project successfully created.  
$ cordova platform ls  
Installed platforms: android 3.7.1, ios 3.8.0  

OK
ちなみに削除はこんな感じらしい
> 
$ cordova platform rm android

## build

> 
$ cordova build
Running command: /Users/nakamura/work/cordova/test/platforms/android/cordova/build 

/Users/nakamura/work/cordova/test/platforms/android/cordova/node_modules/q/q.js:126
                    throw e;
                          ^
Error: Failed to run "ant -version", make sure you have ant installed and added to your PATH.
    at /Users/nakamura/work/cordova/test/platforms/android/cordova/lib/check_reqs.js:43:27
    at ChildProcess.exithandler (child_process.js:662:7)
    at ChildProcess.emit (events.js:98:17)
    at maybeClose (child_process.js:766:16)
    at Socket.<anonymous> (child_process.js:979:11)
    at Socket.emit (events.js:95:17)
    at Pipe.close (net.js:466:12)
ERROR building one of the platforms: Error: /Users/nakamura/work/cordova/test/platforms/android/cordova/build: Command failed with exit code 8
You may not have the required environment or OS to build this project
Error: /Users/nakamura/work/cordova/test/platforms/android/cordova/build: Command failed with exit code 8
    at ChildProcess.whenDone (/usr/local/lib/node_modules/cordova/node_modules/cordova-lib/src/cordova/superspawn.js:131:23)
    at ChildProcess.emit (events.js:98:17)
    at maybeClose (child_process.js:766:16)
    at Process.ChildProcess._handle.onexit (child_process.js:833:5)

失敗。
> 
$ brew install ant  

再度buildコマンドを叩いたら成功

## emulate
> 
$ cordova emulate android  

動いた！
