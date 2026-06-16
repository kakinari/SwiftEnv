# swift-executable

Swift Package Managerで作成した実行可能ターゲットです。

## 必要環境

- Swift 6.3 以上

## 使い方

プロジェクトルート（このREADMEと同じ階層）で実行します。

### 1. 実行（デバッグビルド）

```bash
swift run
```

### 2. 実行（リリースビルド）

```bash
swift run -c release
```

### 3. テスト実行

```bash
swift test
```

## トラブルシュート

- 実行時に想定外の挙動が出る場合は、クリーンして再実行してください。

```bash
swift package clean
swift run
```
