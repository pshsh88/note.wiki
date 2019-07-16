## Webpack 이란?
  - Javascript Static Module Bundler
  - 의존성이 있는 모듈들을 하나의 파일로 패키징해주는 역할
    - 여러 파일을 다운로드 하는 것은 네트워크 비용 측면에서 불리할 수 있다.<br>
      (브라우저별 동시 다운로드 가능한 커넥션 갯수 제한되어 있음)
  - 여러 파일로 관리하게 되는 경우 각 파일간의 변수 충돌 등의 스코프 이슈가 발생할 수 있음.

## Webpack의 역할
  - 모든 의존 모듈을 올바른 순서로 불러오도록 함.
  - 모든 의존 모듈을 한 번씩만 불러오도록 함
  - 자바스크립트 파일이 가능한 한 적은 파일로 묶여지도록 함 (정적 자원)
  - Loader를 이용한 전처리 작업도 수행 가능
    - JSX, Jade, CoffeScript 파일을 자바스크립트로 변환
    - ES6 미지원 브라우저를 대응하기 위해 ES6+ 코드를 ES6 코드로 변환
    - Sass나 Compass로 작성된 스타일을 CSS로 변환
    - 스프라이트 이미지를 하나의 PNG 파일이나 JPG 파일 또는 인라인 데이터 URI 이미지로 최적화

## Webpack 적용
  - Webpack 설치
    ```
    npm install -g webpack
    ```
  - [Webpack 설정 ( webpack.config.js )](https://webpack.js.org/configuration/)
    - [Entry and Context](https://webpack.js.org/configuration/entry-context/)
      - entry
        - build를 시작할 파일에 대한 정의 (번들링 시작 포인트)
        - 동적으로 로드되는 파일들은 entry가 아니다.
        - HTML 페이지 하나당 하나의 entry를 가진다고 보면 됨.
        - function으로 동적으로 설정도 가능
      - context
        - entry point와 loader에서의 기본 경로 (절대 경로)
        - default 값은 현재 작업중인 디렉터리
    - [Output](https://webpack.js.org/configuration/output/)
      - 경로 및 이름 등 번들링 결과물와 관련된 다양한 설정 가능
    - [Module](https://webpack.js.org/configuration/module/)
      - 자바스크립트가 아닌 다른 타입의 모듈들을 프로젝트 내에서 어떻게 처리할지에 대한 설정
      - Module에는 다양한 옵션들이 제공되는데, 이 중 use (또는 loader) 옵션을 통해 <br>
        css, babel loader등 자바스크립트가 아닌 다른 타입의 파일들에 대한 처리를 할 수 있도록 해줌.
        ```javascript
        module.exports = {
        //...
        module: {
            rules: [
            {
                //...
                use: [
                'style-loader',
                {
                    loader: 'css-loader',
                    options: {
                    importLoaders: 1
                    }
                },
                {
                    loader: 'less-loader',
                    options: {
                    noIeCompat: true
                    }
                }
                ]
            }
            ]
        }
        };
        ```
    - [Plugins](https://webpack.js.org/configuration/plugins/)
      - build 과정에서 필요한 추가적인 설정들을 플러그인을 통해 할 수 있다.
      - loader 와는 다르게 빌드된 결과물에 대한 최적화를 위한 설정을 추가로 할 수 있음.
        ```javascript
        var webpack = require('webpack');
        // importing plugins that do not come by default in webpack
        var ExtractTextPlugin = require('extract-text-webpack-plugin');
        var DashboardPlugin = require('webpack-dashboard/plugin');

        // adding plugins to your configuration
        module.exports = {
        //...
        plugins: [
            new ExtractTextPlugin({
            filename: 'build.min.css',
            allChunks: true,
            }),
            new webpack.IgnorePlugin(/^\.\/locale$/, /moment$/),
            // compile time plugins
            new webpack.DefinePlugin({
            'process.env.NODE_ENV': '"production"',
            }),
            // webpack-dev-server enhancement plugins
            new DashboardPlugin(),
            new webpack.HotModuleReplacementPlugin(),
        ]
        };
        ```
    - [Devtool](https://webpack.js.org/configuration/devtool/)
      - 컴파일된 소스 코드에서 원본 JSX 소스 코드로 적절하게 연결되도록 함 .
      - source-map 등 어떤 형태로 소스를 매핑할지에 대한 다양한 옵션이 있음.
        ```javascript
        module.exports = {
            ...
            devtool: 'inline-source-map',
            ...
        };
        ```
    - [Mode](https://webpack.js.org/configuration/mode/)
      - mode에 따른 최적화 옵션을 수행한다 (none, development, production)
      - default - production
    - [Watch](https://webpack.js.org/configuration/watch/)
      - 파일 변경 사항을 감지하여 rebuild 해주는 설정
    - [DevServer](https://webpack.js.org/configuration/dev-server/)
      - 별도의 Tomcat 등의 Web Application 을 띄우지 않고 node.js로 뜨는 개발 서버 <br>
        webpack-dev-server를 사용하기 위한 설정 (CLI로 옵션을 전달할 수도 있음)
        ```javascript
        var path = require('path');

        module.exports = {
        //...
        devServer: {
            contentBase: path.join(__dirname, 'dist'),
            compress: true,
            port: 9000
        }
        };
        ```
      - [HMR (Hot Module Replacement)](https://webpack.js.org/concepts/hot-module-replacement/)
        - 어플리케이션의 변경 사항을 현재 상태를 유지하며 반영해주는 기능
        ```javascript
        module.exports = {
          entry: './src/index.js',
          output: {
            ...
            publicPath: '/'
          },
          ...
          plugins: [
            new webpack.HotModuleReplacementPlugin(),
            ...
          ],
          devServer: {
            ...
            hot: true
          }
        };
        ```
    - 기타 참고 링크
      [webpack 관련 혼란스러운 사항들](http://webframeworks.kr/tutorials/translate/webpack-the-confusing-parts/)