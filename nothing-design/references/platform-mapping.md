# Nothing デザインシステム — プラットフォームマッピング

## 1. HTML / CSS / Web

Google Fonts の `<link>` または `@import` でフォントを読み込む。CSS カスタムプロパティを使用し、タイプには `rem`、スペーシング/ボーダーには `px` を使用。ダーク/ライトの切り替えは `prefers-color-scheme` またはクラス切り替えで。

```css
:root {
  --black: #000000;
  --surface: #111111;
  --surface-raised: #1A1A1A;
  --border: #222222;
  --border-visible: #333333;
  --text-disabled: #666666;
  --text-secondary: #999999;
  --text-primary: #E8E8E8;
  --text-display: #FFFFFF;
  --accent: #D71921;
  --accent-subtle: rgba(215,25,33,0.15);
  --success: #4A9E5C;
  --warning: #D4A843;
  --interactive: #5B9BF6;
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  --space-2xl: 48px;
  --space-3xl: 64px;
  --space-4xl: 96px;
}
```

---

## 2. SwiftUI / iOS

Info.plist にフォントを登録し、`.ttf` ファイルをバンドルする。モード切り替えには `@Environment(\.colorScheme)` を使用。

```swift
extension Color {
    static let ndBlack = Color(hex: "000000")
    static let ndSurface = Color(hex: "111111")
    static let ndSurfaceRaised = Color(hex: "1A1A1A")
    static let ndBorder = Color(hex: "222222")
    static let ndBorderVisible = Color(hex: "333333")
    static let ndTextDisabled = Color(hex: "666666")
    static let ndTextSecondary = Color(hex: "999999")
    static let ndTextPrimary = Color(hex: "E8E8E8")
    static let ndTextDisplay = Color.white
    static let ndAccent = Color(hex: "D71921")
    static let ndSuccess = Color(hex: "4A9E5C")
    static let ndWarning = Color(hex: "D4A843")
    static let ndInteractive = Color(hex: "5B9BF6")
}
```

ライトモードの値は tokens.md のダーク/ライトテーブルを参照。フォントスタックテーブルから Font extension を導出する（簡単：`.custom("Doto"/"SpaceGrotesk-Regular"/"SpaceMono-Regular", size:)`）。

---

## 3. Paper（デザインツール）

スタイルを書く前に `get_font_family_info` でフォントを確認する。直接 hex 値を使用（CSS 変数なし）。デフォルトキャンバスはダークモード、ライトモードは別アートボードとして。
