# 农产品管理与菜谱推荐
## 想法由来
就想着自己和家里人搞个网页或者app，天天买菜的时候分享一下

## 技术

 - cordova
 - react
 - react router v4
 - ant.design

## 使用cordova插件

 - `cordova-plugin-splashscreen` 启动页插件

## 使用命令
1.开发页面
```
$ cd src
$ yarn install
$ yarn start
```
2.生产页面
```
$ cd src
$ yarn build
$ cd ..
$ cordova platform add android
$ cordova run android
```