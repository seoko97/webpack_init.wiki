# Webpack

## webpack.config.js
```
const path = require("path");
const TerserPlugin = require("terser-webpack-plugin");
const HtmlWebpackPlugin = require("html-webpack-plugin");
const MiniCssExtractPlugin = require("mini-css-extract-plugin");
const CssMinimizerPlugin = require("css-minimizer-webpack-plugin");

const isProduction = process.env.NODE_ENV === "production";

module.exports = {
  devtool: "source-map",
  mode: isProduction ? "production" : "development",
  entry: "./public/js/index.js",
  output: {
    path: path.resolve(__dirname, "dist"),
    filename: isProduction ? "[fullhash].bundle.js" : "bundle.js",
    clean: true,
    publicPath: "/",
  },
  module: {
    rules: [
      {
        test: /\.css$/i,
        use: [MiniCssExtractPlugin.loader, "css-loader"],
      },
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: ["@babel/preset-env"],
          },
        },
      },
      {
        test: /\.svg$/i,
        loader: "svg-inline-loader",
      },
      {
        test: /\.(png|jpg|gif)$/i,
        use: [
          {
            loader: "url-loader",
            options: {
              name: isProduction ? "[name].[ext]?[hash]" : "[name].[ext]",
              limit: 8192,
            },
          },
        ],
      },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({ template: "./public/index.html" }),
    new MiniCssExtractPlugin({
      filename: isProduction ? "[fullhash].css" : "[name].css",
    }),
  ],
  optimization: {
    minimize: isProduction,
    minimizer: [new CssMinimizerPlugin(), new TerserPlugin()],
  },
  devServer: {
    static: "./dist",
  },
};

```

<br />

## Plugin

`TerserWebpackPlugin`: 자바스크립트 코드를 난독화하고 debugger 구문을 제거한다. Production 모드일때 역시 기본 활성화가 되어있다.

`HtmlWebpackPlugin`: webpack 번들을 제공하는 HTML 파일 생성을 단순화한다. 매번 컴파일로 변경되는 해시로 된 파일 이름을 가진 HTML을 자동으로 생성한다.

`MiniCssExtractPlugin`: css 파일을 별도 파일로 추출한다. css 코드가 포함된 js 파일 별로 css 파일을 생성한다. js 파일안에서 호출되는 스타일 코드를 chunk에서 파일로 추출하므로 development일때는 false로 한다.

`CssMinimizerWebpackPlugin`: cssnano를 사용해 css를 최적화(압축)한다.


<br />

## Loader

`css-loader`: css 파일의 import 기능을 제공한다. HTML 파일에 css 파일을 직접 로딩하지 않고 js 파일 내에서 css를 import 할 수 있다.

`babel-loader`: 컴파일 진행시 설정한 babel option을 load하고 트랜스파일링을 진행한다. 

``: 
