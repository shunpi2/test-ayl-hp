# AYL CLINIC - サイト構成

## フォルダ構造

```
site/
├── index.html              ← トップページ
├── menu.html               ← 施術一覧
├── price.html              ← 料金案内
├── doctor.html             ← 院長紹介
├── clinic.html             ← クリニック案内
│
├── images/                 ← 共通画像（1階層目で使用）
│   ├── hero-portrait.png   - トップヒーロー画像
│   ├── doctor.jpg          - 院長写真
│   ├── self-treatment.jpg  - 院長自己施術写真
│   └── clinic-interior.jpg - 院内インテリア写真
│
└── treatments/             ← 施術詳細（2階層目）
    ├── thread-lift.html    - 糸リフト・ショッピングリフト
    ├── philtrum.html       - 人中短縮・唇整形
    ├── fat-suction.html    - お顔の脂肪吸引
    ├── incision-lift.html  - 切開リフト
    ├── eye.html            - 目元整形
    ├── fat-injection.html  - お顔の脂肪注入
    ├── nose.html           - 鼻整形
    ├── gynecology.html     - 婦人科形成
    ├── injection.html      - 注入・美肌・肌育治療
    │
    ├── css/                ← 施術詳細ページ専用CSS
    │   └── treatment-style.css
    │
    └── images/             ← 各施術専用の画像（後から追加）
        ├── thread-lift/
        ├── philtrum/
        ├── fat-suction/
        ├── incision-lift/
        ├── eye/
        ├── fat-injection/
        ├── nose/
        ├── gynecology/
        └── injection/
```

## リンクパスのルール

### 1階層目のページから各リンクへ

| リンク先 | パス例 |
|---|---|
| 同階層のページ | `menu.html` `price.html` |
| 施術詳細ページ | `treatments/thread-lift.html` |
| 共通画像 | `images/hero-portrait.png` |

### 2階層目（treatments/）のページから各リンクへ

| リンク先 | パス例 |
|---|---|
| 1階層目のページ | `../index.html` `../menu.html` |
| 同フォルダ内の他施術 | `thread-lift.html` `philtrum.html` |
| 共通CSS | `css/treatment-style.css` |
| 共通画像（共有） | `../images/doctor.jpg` |
| 各施術専用の画像 | `images/thread-lift/main.jpg` |

## 画像の追加方法

### 共通画像を追加
`site/images/` に画像を配置し、HTMLから `images/<filename>` で参照。

### 各施術専用の画像を追加
`site/treatments/images/<施術名>/` に画像を配置し、施術ページHTMLから `images/<施術名>/<filename>` で参照。

例：糸リフトの説明画像を追加する場合
```
site/treatments/images/thread-lift/main-image.jpg
```
↓ HTML内で
```html
<img src="images/thread-lift/main-image.jpg" alt="...">
```
