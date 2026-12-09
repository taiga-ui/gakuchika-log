# 📝 gakuchika-log

大学生活の経験を記録・整理し、振り返りを通じて、自分の言葉でガクチカやESにまとめるためのアプリです。

**記録する → 整理する → 振り返る → 自分の言葉で表現する**

AIによる文章の自動生成ではなく、経験を残し、後から見つけて振り返ることを支援します。

---

## 📋 Project Information

| 項目 | 内容 |
| --- | --- |
| 開発形態 | 個人開発 |
| 開発期間 | 約3ヶ月 |
| 担当 | 要件定義・UI/UX設計・アプリ設計・フロントエンド実装 |
| 技術 | React Native、Expo、TypeScript、Expo Router、Zustand、AsyncStorage、Jest |

---

## 🎯 Background

大学生活では、授業、研究、サークル、アルバイトなど、ガクチカにつながる経験が日々生まれます。就職活動で文章を書く段階になってから、取り組みや苦労、工夫を思い出して整理するのは簡単ではありません。

経験をその都度記録し、プロジェクトやカテゴリで整理することで、後から振り返り、ガクチカやESに向けて自分の言葉でまとめられるようにすることを目指しています。

---

## 🧭 Concept & Design Philosophy

経験を単なる文章の断片として保管するのではなく、「カテゴリ → プロジェクト → 活動記録」の形で整理します。活動記録をガクチカの材料として選び、課題・困難・行動・結果・学びを振り返ります。

- 経験の記録と振り返りを支援し、文章の自動生成を主目的としない
- 活動記録と、プロフィールに登録する「主な活動」を別の概念として扱う
- 1つの活動記録を複数のガクチカで再利用できるようにする
- 画面、状態管理、データ操作、ローカル永続化の責務を分ける
- クライアント側の所有者チェックを、サーバー認証・認可と混同しない

---

## ✨ Main Features

- **活動記録**：タイトル、内容、日付、場所、プロジェクト、タグを記録・編集
- **プロジェクト管理**：カテゴリ別にプロジェクトを整理し、関連する活動記録を表示
- **カテゴリ・タグ管理**：カテゴリの追加・編集・削除、タグの編集・削除
- **ガクチカの整理**：活動記録を選び、活動・課題・困難・工夫・役割・結果・学びを振り返る
- **ESの下書き**：ガクチカに関連付けて企業名、質問、本文を記録し、文字数上限を設定・確認
- **キーワード検索**：活動記録、プロジェクト、ガクチカ、ESを横断して検索
- **プロフィール設定**：学年、志望業界、志望職種、主な活動を管理
- **ローカル保存**：AsyncStorageにデータを保存し、起動時に復元

---

## 🛠️ Technology Stack

| 技術 | 用途 |
| --- | --- |
| React Native | iOS・Android向けアプリの画面実装 |
| Expo | React Nativeアプリの開発・実行環境 |
| TypeScript（strict） | ドメインデータとアプリケーションの型安全性 |
| Expo Router | ファイルベースの画面ルーティング |
| Zustand | アプリケーション状態とアクションの管理 |
| AsyncStorage | 端末内のデータ永続化 |
| Jest / jest-expo | ロジックと状態管理のテスト |

---

## 🏗️ Architecture & Design

### Application Architecture

画面はZustandのストアを通じてRepositoryのデータ操作を利用し、状態はAsyncStorageに永続化されます。

```text
Expo Routerの画面
      ↓
useAppStore（Zustand）
      ↓
createAppRepository（データ操作）
      ↓
Zustand persist middleware
      ↓
AsyncStorage
```

### Directory Structure

| ディレクトリ | 役割 |
| --- | --- |
| `src/app/` | Expo Routerの画面 |
| `src/components/` | 共通UIコンポーネント |
| `src/store/` | Zustandの状態とアクション |
| `src/data/` | Repositoryとローカルストレージ |
| `src/services/` | AI検索サービスのインターフェース |
| `src/utils/` | 検索、日付、活動記録、AI検索結果の処理 |
| `src/types/` | ドメイン型・AI検索型 |
| `tests/` | Jestテスト |
| `docs/` | ドメイン、アーキテクチャ、セキュリティの設計資料 |

### Data Model

```text
Category 1 ── * Project 1 ── * ActivityRecord
                               * ── * GakuchikaRecord

ProfileSummary（独立したプロフィール情報）
GakuchikaRecord.es（ガクチカに含まれるESデータ）
```

`ActivityRecord`は`projectId`を持ち、活動記録とガクチカは複数対複数で関連します。ESデータは独立したレコードではなく、`GakuchikaRecord.es`に含まれます。

### State Management

画面コンポーネントにデータ操作を持たせず、状態とアクションをZustandのストアに集約します。データ操作はRepositoryを通じて行い、ストアの状態をAsyncStorageへ永続化します。

---

## 🔍 Technical Highlights

### データ整合性

活動記録の作成時には、参照先プロジェクトの存在と所有者を確認し、プロジェクトのカテゴリを記録に反映します。プロジェクトのカテゴリ変更時には、関連する活動記録のカテゴリも同期します。

カテゴリ削除時は、関連するプロジェクトと活動記録を未分類へ移行します。タグ削除時は活動記録を削除せず、タグとの関連だけを解除します。

### データモデリング

活動記録をガクチカに複製せず、複数のガクチカから再利用できる関係として管理します。既存レコードの編集ではIDを維持します。

### 永続化とデータ互換性

AsyncStorageへの保存を順序付け、保存・復元の状態やエラーを画面へ反映します。保存データの正規化に加え、旧形式のプロフィール・ESデータの読み込みにも対応しています。

### 検索処理

キーワード検索では活動記録、プロジェクト、ガクチカ、ESを横断します。AI検索の検索元IDはそのまま信用せず、ローカルデータ上の存在と所有者を確認して解決します。

現在の所有者チェックはクライアント側の整合性チェックです。サーバー側の認証・認可や、改ざんされたローカルデータへの保護を提供するものではありません。

---

## 🎨 UI/UX Design

- ホームから活動記録を作成し、最近の記録を確認できる
- ホーム、活動、ガクチカ、検索のタブから主要機能へ移動できる
- カテゴリ別の絞り込みやカード表示で活動・プロジェクトを探せる
- 活動記録を選び、振り返り項目に沿ってガクチカを整理できる
- ES本文の文字数と上限を確認できる
- 保存や復元に失敗した場合、エラー表示と再試行操作を提供する

---

## 🧪 Testing & Quality

`npm run verify` でTypeScriptの型チェック、ESLint、Jestテストを実行できます。

個別のコマンド：

```bash
npm run typecheck
npm run lint
npm test
```

---

## 🚀 Future Development

以下は今後の構想であり、現在は実装されていません。

- Supabase Auth、PostgreSQL、RLSによるバックエンドとデータ所有者の分離
- Repositoryを通じたバックエンド連携と、キーワード検索のサーバー対応
- ローカルデータの移行や `restoreData` の検証方針の決定
- 実際のAI検索サービスとの接続
- Embedding、ベクトル検索、RAGの検討

---

## ⚙️ Setup & Run

```bash
npm ci
npm run start
```

起動後、Expo CLIから実行先を選択してください。個別の起動コマンドも利用できます。

```bash
npm run ios
npm run android
npm run web
```

---

## 🔗 Repository & Documentation

- Repository: [taiga-ui/gakuchika-log](https://github.com/taiga-ui/gakuchika-log)
- ドメイン、アーキテクチャ、セキュリティの設計資料：`docs/`
