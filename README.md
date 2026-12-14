# VK PDF Viewer

PDF.jsをComposerとnpmで管理し、WordPressテーマやプラグインで利用するためのライブラリです。

## 使い方

Composer の require に登録
```
composer require vektor-inc/vk-pdf-viewer
```

autoload.php を読み込み
```
require_once dirname( __FILE__ ) . '/vendor/autoload.php';
```

本体を読み込んで実行
```
use VektorInc\VK_Swiper\vkPdfViewer;
new vkPdfViewer();
vkPdfViewer::enqueue_swiper();
```

---

## Change log

* [ 開発環境 ] 開発用 PC で使う Node.js を 2026年12月のセキュリティ修正版 24.24.0 に更新
* [ 開発環境 ] Node.js のバージョン指定を package.json の volta から .node-version へ移行
