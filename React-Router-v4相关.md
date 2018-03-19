# 安装
```
$ npm install --save react-router-dom
```

# 基本配置
```javascript
import React from 'react'
import {BrowserRouter, Route, Switch} from 'react-router-dom'
import App from './App'
import Tips from './component/home/tips'
const Router = () => (
  <main>
    <BrowserRouter>
      <Switch>
        <Route  exact path='/' component={App}/>
        <Route  exact path='/ttt/:id' component={Tips}/>
        <Route render={() => '404'}/>
      </Switch>
    </BrowserRouter>
  </main>
)

```

# 结合Antd Mobile的 TabBar
主要想法就是TabBar调的页面不用上路由，直接就组件的切换，固定为`/`路由
![image.png](https://upload-images.jianshu.io/upload_images/2245742-707cc56e0e09ee38.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

各个分页面的里面页面分别搞路由
然后在里面的页面中加入个返回按钮即可，返回到`/`路由
![image.png](https://upload-images.jianshu.io/upload_images/2245742-ad4465185a57df7d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 路由传参
网上介绍的赶紧都有问题，
还是看[官方文档](https://reacttraining.com/react-router/web/example/url-params)
![image.png](https://upload-images.jianshu.io/upload_images/2245742-4c0b44bdbd79f674.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
以下是我把`this.props`打印出来的信息
![image.png](https://upload-images.jianshu.io/upload_images/2245742-4aef70b6275bd36e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
可以看到，路由传来的参数在 `match.params`里

