# 农产品管理与菜谱推荐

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