## [Webpack Concepts](https://webpack.js.org/concepts)

## **Concepts of Webpack**
* webpack is a static module bundler for modern JavaScript applications
* 즉, ES6로 작성된 여러 스크립트 파일을 하나의 파일로 압축해준다.(minimize)
* config 파일을 만들어서 거기에 설정 값을 세팅할 수 있다.(이 파일이 없으면 default setting으로 동작한다.)
* webpack을 시작하기 위해서는 딱 4가지 Core Concepts만 기억하면 된다.
→ Entry, Output, Loaders, Plugins


### **1. Entry**
* entry point는 webpack의 빌드 시작지점이다. 즉, Java나 C언어의 main 함수라고 보면 된다.
* default setting은 ./src/index.js 파일이다. 다른 설정이 없으면 이 경로의 파일을 찾아서, 여기서 빌드를 시작한다.
* 커스텀 설정을 하고 싶다면, webpack.config.js 파일에 아래와 같은 방식으로 하면 된다.

<pre><code>module.exports = {
  entry: './path/to/my/entry/file.js'
};
</code></pre>

### **2. Output**
* webpack의 빌드 결과물을 떨어뜨리는 경로와 파일명에 대한 세팅이다.
* default setting은 ./dist/main.js 이고, 생성된 다른 파일들도 모두 ./dist 폴더에•  들어가게 된다.
* 커스텀 설정을 하고 싶다면, webpack.config.js 파일에 아래와 같은 방식으로 하면 된다.

<pre><code>const path = require('path');

module.exports = {
  entry: './path/to/my/entry/file.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'my-first-webpack.bundle.js'
  }
};
</code></pre>
* output.filename 에 파일명을, output.path 에 파일을 떨어뜨릴 경로를 지정해주면 된다.

### **3. Loaders**
* Loaders allow webpack to process other types of files and converting them into valid [modules](https://webpack.js.org/concepts/modules/) that can be consumed by your application and added to the dependency graph.
* 즉, 로더는 웹팩이 css 등 자바스크립트가 아닌 다른 파일들도 처리할 수 있도록 컨슈머를 설정하는 것이다.
*loaders have two purposes in your webpack configuration:
 → 1. The test property identifies which file or files should be transformed.
 → 2. The use property indicates which loader should be used to do the transforming.
* 즉, rule.test 에는 정규식으로 파일 형태를 쓰고, rule.use 에는 그 파일들에 대한 컨슈머(로더)를 설정하라는 얘기다.  
* webpack.config.js 파일에 마찬가지로 속성을 추가하면 되는데, module 밑에 rules 들을 추가하면 된다. _**(※주의: rules 가 아니라, module.rules 다!)**_
<pre><code>const path = require('path');

module.exports = {
  output: {
    filename: 'my-first-webpack.bundle.js'
  },
  module: {
    rules: [
      { test: /\.txt$/, use: 'raw-loader' }
    ]
  }
};
</code></pre>

The configuration above has defined a rules property for a single module with two required properties: test and use. This tells webpack's compiler the following:
> Hey webpack compiler, when you come across a path that resolves to a '.txt' file inside of a require()/import statement, use the raw-loader to transform it before you add it to the bundle.

### **4. Plugins**
* plugins can be leveraged to perform a wider range of tasks like bundle optimization, assets management and injection of environment variables.
* 즉, 플러그인이 bundle optimization, assets management, injection of environment variables 하는데 사용된다는 얘기다.
* In order to use a plugin, you need to require() it and add it to the plugins array. Most plugins are customizable through options. Since you can use a plugin multiple times in a config for different purposes, you need to create an instance of it by calling it with the new operator.
* require() 함수를 이용해서 사용할 플러그인을 불러와서 설정에 넣어주면 된다.
<pre><code>const HtmlWebpackPlugin = require('html-webpack-plugin'); //installed via npm
const webpack = require('webpack'); //to access built-in plugins

module.exports = {
  module: {
    rules: [
      { test: /\.txt$/, use: 'raw-loader' }
    ]
  },
  plugins: [
    new HtmlWebpackPlugin({template: './src/index.html'})
  ]
};
</code></pre>

* In the example above, the html-webpack-plugin generates an html file for your application injecting automatically all your generated bundles.
*  Using plugins in your webpack config is straightforward - however, there are many use cases that are worth further exploration, [learn more about them here.](https://webpack.js.org/concepts/plugins/)

### **5. Mode**
* By setting the mode parameter to either development, production or none, you can enable webpack's built-in optimizations that correspond to each environment.
* The default value is production.
* 즉, 개발(dev)모드인지 상용(prod)모드인지 설정할 수 있다는 얘기다.
<pre><code>module.exports = {
  mode: 'production'
};
</code></pre>

### **6. Browser Compatibility**
* webpack supports all browsers that are [ES5-compliant](https://blog.naver.com/woong17/221303289879) (IE8 and below are not supported). webpack needs Promise for import() and require.ensure(). If you want to support older browsers, you will need to load a [polyfill](https://blog.naver.com/woong17/221303289879) before using these expressions.
* 구버전 브라우저에 대한 호환성을 해결하는 방법도 제공한다고 한다.

[Link](https://blog.naver.com/woong17/221303289879)
