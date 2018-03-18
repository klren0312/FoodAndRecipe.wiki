

# 1.安装
```
$ npm install -g create-react-app cordova yarn
```

# 2.新建`cordova`项目
```
$ cordova create testdev
```
可以看到项目结构
![image.png](http://upload-images.jianshu.io/upload_images/2245742-e9816d005d34c69d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 3.在`cordova`项目根目录创建`react`项目
```
$ create-react-app src
```
对 ，就叫`src`，舒服
然后再安装 `ant.design mobile`
```
$ yarn add antd-mobile
$ yarn add babel-plugin-import react-app-rewired --dev
```

# 4.进入`src`目录，修改`package.json`
```javascript
"scripts": {
   "start": "react-app-rewired start",
   "build": "react-app-rewired build && ((robocopy .\\build ..\\www /MIR) & exit 0)",,
   "test": "react-app-rewired test --env=jsdom",
}
```

# 5.再`src`目录下，新建`config-overrides.js`
```javascript
const { injectBabelPlugin } = require('react-app-rewired');
module.exports = function override(config, env) {
  config = injectBabelPlugin(['import', { libraryName: 'antd-mobile', style: 'css' }], config);
  return config;
};
```

# 6.开发时，使用
```
$ yarn start
```

# 7.手机调试使用
### 在`src`目录下
```
$ yarn build 
```
### 在cordova项目根目录下
>卡在gradle的话，网速问题

```
$ cordova platform add android
$ cordova run android
```