

# 介绍
`NginxGUI` 是基于 `electron` + `nuomi` + `antd` 开发的 `nginx` 图形化工具，以可视化方式操作和管理 `nginx`
，比如可以实时查看日志，监听配置文件自动重启等，主要面向前后端web开发人员，可以有效降低对 `nginx` 的使用成本，提升生产效率。

## 预览
![](https://github.com/yinjiazeng/NginxGUI/blob/master/assets/preview.gif)

## 下载
[下载地址](https://github.com/yinjiazeng/NginxGUI/releases)

## 开发
```sh
yarn install   # 安装依赖包
yarn start     # 启动页面
yarn dev       # 启动客户端（需先执行 yarn start）
```

## 构建
```sh
yarn build     # 打包页面，生成dist目录
yarn mac       # 构建dmg安装程序，生成build目录（必须在macos环境）
yarn win       # 构建exe安装程序，生成build目录 (必须在windows7及以上环境)
```

## 许可证
MIT

## 捐赠
如果觉得 `NginxGUI` 对您有帮助，或者想请作者喝一杯咖啡的话，欢迎给我 [捐赠](https://github.com/yinjiazeng/donate)。
