## 安装

我们推荐使用cli工具来管理和使用`svrx`， 全局安装cli后你将可以在系统的任意地方使用`svrx`。

```shell
npm install -g svrx-cli
```

注意： cli 的作用是安装和加载你指定的`svrx`版本<!--（默认为['最新版']()）-->，这与 cli 本身的版本无关。

`svrx-cli`将安装的`svrx`包存储在`~/.svrx`， 你可以通过设置`SVRX_DIR`环境变量来改变这个存储路径。

## 使用

`svrx-cli`提供了以下几个常用指令：

```shell
svrx                    # 启动svrx服务
svrx serve              # 同svrx
svrx help               # 命令及参数提示
```

使用时，首先你需要进入到你的工程目录，我们假设你的工程中已经有一个`index.html`：

```shell
cd your_project
ls # index.html
```

无需经过任何配置和传参，直接运行`serve`命令即可开启一个简单的本地服务器：

```shell
svrx
```

此时访问 http://localhost:8000 ，就可以看到`index.html`中的内容了。

如果需要对`svrx`进行配置，可以通过命令行传参来实现： 

```shell
svrx --port 3000 --https --no-livereload
```

详细的参数列表可以在[这里](#参数列表)查看。

当然，你也可以在你的工程目录下建立`.svrxrc.js`或`svrx.config.js`文件，将上面的命令行参数持久化下来：

```js
// .svrxrc.js
module.exports = {
  port: 3000,
  https: true,
  livereload: false
};
```

然后直接运行`serve`命令，`svrx`会自动读取你的配置。

另外，如果你需要关心`svrx`的版本安装情况，或是想安装某个特定的`svrx`版本，那么你还可以使用下面这些指令：

```shell
svrx ls                 # 查看所有本地已安装的svrx版本
svrx ls-remote          # 查看所有已发布的svrx版本
svrx install <version>  # 安装某个<版本>的svrx
```
## 插件使用

<!--
可以通过命令行的方式去使用，例如：

```shell
svrx --markdown --webpack --portal --qrcode
```
-->
你可以通过配置`.svrxrc.js`中的`plugins`字段来启用或配置插件，如：

```js
// .svrxrc.js
module.exports = {
  plugins: [
    'markdown',
     {
         name: 'qrcode',
         options: {
             ui: false
         }
     }
  ]
}
```

然后在项目根目录执行`svrx`命令， `svrx`会自动帮你安装`markdown`和`qrcode`插件，并运行它们。

## 常见使用场景

由于`svrx`提供了丰富灵活的插件系统，我们几乎可以在所有开发场景中使用`svrx`。 

这里我们整理了一些`svrx`及常见插件的使用场景，希望这些配置能对你有帮助。

- [在静态页面启用服务器](https://github.com/x-orpheus/svrx/blob/master/examples/serve-static-page)
- [代理](https://github.com/x-orpheus/svrx/blob/master/examples/proxy)
- [webpack](https://github.com/x-orpheus/svrx/blob/master/examples/webpack)
- [在移动端开启 eruda dev tool](https://github.com/x-orpheus/svrx/tree/master/examples/eruda)
- [portal - 内网穿透](https://github.com/x-orpheus/svrx/blob/master/examples/portal)
- [利用 weinre 进行远程调试](https://github.com/x-orpheus/svrx/blob/master/examples/weinre)

## 参数列表

### root

`string`

启动svrx的路径。默认是当前工作目录。

### svrx

`string`

你想使用的svrx核心包的版本。默认会使用本地安装的最新版svrx，如果未安装过，则会安装并使用当前发布过的最新版。

### port

`number`

端口号，默认是8000。

### https

`boolean`

开启/关闭https。默认是`false`。

### livereload

`boolean`, `object`

开启/关闭页面自动刷新功能， 默认是开启的。

#### livereload.exclude

`string`, `string[]`

设置文件忽略规则，如果文件符合任意匹配的pattern，那么该文件的内容变动不会触发页面刷新。

### serve

`boolean`, `object`

本地服务器配置

#### serve.base

`string`

告诉服务器从哪里提供静态文件。 默认情况下，我们会先查找当前工作目录下的文件。

你只需要在你想伺服静态资源的时候设置这个选项。

#### serve.index

`string`

访问根路径时自动展示的index文件的文件名，默认是`index.html`。

#### serve.directory 

`boolean`

开启/关闭`serveIndex middleware`， `directory`默认是开启的。

访问根路径时，如果你的index文件不存在，`serveIndex middleware`可以提供一个目录中文件列表的视图，而不是返回404。

### historyApiFallback

`boolean`, `object`

开启/关闭`historyApiFallback middleware`，默认是关闭的。

如果你的app使用了[HTML5 History API](https://developer.mozilla.org/en-US/docs/Web/API/History)，那么你可能需要开启这个选项。
`historyApiFallback middleware`会在请求404后返回`index.html`页面。

### proxy

`boolean`, `object`, `object[]`

url转发配置。 你可以在当前域名下设置`proxy`，将不同的url转发至不同的后端地址。

```js
module.exports = {
    proxy: {
        '/api': {
            target: 'http://you.backend.server.com'  
        }
    },
}
```

经过如上配置后，一个`/api/path`请求会被转发至`http://you.backend.server.com/api/path`。

你也可以重写路径，就像这样：

```js
module.exports = {
    proxy: {
        '/api': {
            target: 'http://you.backend.server.com',
            pathRewrite: {'^/api' : ''} 
        }
    },
}
```

现在你的`/api/path`请求会被转发至`http://you.backend.server.com/path`。

如果target后端的HTTPS服务器的证书是无效的，那么请求默认不会被接收。
你可以配置`secure`来改变这个默认设置:

```js
module.exports = {
    proxy: {
        '/api': {
            target: 'https://you.https.server.com',
            secure: false 
        }
    },
}
```

如果你想同时把多个path转发到一个相同的地址，可以试试这样做：

```js
module.exports = {
    proxy: [
        {
            context: ['/api', '/wapi', '/pub'],
            target: 'http://you.backend.server.com',
        }  
    ],
}
```

如果你想改变header中的origin为目标域名，可以试试将`changeOrigin`设为`true`：

```js
module.exports = {
    proxy: {
        '/api': {
            target: 'https://you.https.server.com',
            changeOrigin: true 
        }
    },
}
```

### cors

`boolean`, `object`

开启/关闭跨域资源共享（[CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)）支持。
默认Cors是开启的。 

svrx依赖[koa2-cors](https://github.com/zadzbw/koa2-cors)做跨域资源工程支持，更多使用方法和参数请阅读[koa2-cors参数文档](https://github.com/zadzbw/koa2-cors#options)。

### registry

`string`

`npm`源地址，设置此选项后，`svrx`将从此源下载插件。 默认的`registry`值是你工作目录下的源地址值，即`npm config get registry`的结果。