## 参考
[official](http://cordova.apache.org/docs/en/4.0.0//guide_cli_index.md.html#The%20Command-Line%20Interface)  

## install

#### install node.js
[公式ページ](https://nodejs.org/)で最新版をダウンロード。1クリックインストーラーだから簡単。

### install git client
入ってたから省略

### install cordova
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

