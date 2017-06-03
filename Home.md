### vue-music
希望它会成为用vue实现网易云音乐最全的webapp，我们的目标是更像，更快，更优雅

#### 网易云音乐（移动版）
- [api来源](https://github.com/Binaryify/NeteaseCloudMusicApi)(感谢Binaryify不断更新的网易云音乐接口，这也将是这个项目不断拓展下去的坚实依托)
- [源码地址](https://github.com/ddqre12345/vue-music)
- [项目预览](http://118.89.226.181:8080)（web端在chrome调试模式下效果更佳）
- 针对segmenfault类app暂时无法有效预览的问题，建议粘贴http://118.89.226.181:8080到手机其他浏览器体验
- 项目所提供请求地址希望仅供预览使用，项目后台已加入pm守护之光，如果需要可以直接调用，当然，因为接口不断变化，开发使用[api来源](https://github.com/Binaryify/NeteaseCloudMusicApi)最新代码，配置本地服务器代理。

#### 使用技术
- Vue2：采用最新Vue2的语法
- Vuex：主要实现非父子组件通讯
- vue-router：管理单页面应用路由
- axios：发起http请求
- stylus：css预处理语言
- Express：vue-cli使用Express做服务器。
- Webpack：自动化构建工具，主要配置由vue-cli脚手架提供。
- ES6：采用ES6语法。
- CSS3：CSS3动画及样式。

