# ディレクトリ構成
- ビジネスロジックと状態管理やUI実装を切り分けることで**テストや保守の容易化**
- 似たようなアプリ構成を作る際に**ビジネスロジックを変えただけで動くような**構成

## 全体構成
- lib
  - core
  - data
    -  datasources
    - models
    - repositories
  - domain
    -  entities
    - repositories
    - usecases
  - presentaion
    - controller
    - pages
    - widgets
## それぞれの役割
- lib
  - core(定義)
  - data(データ層: API,DBから取得したものの管理)
    - datasources(DB,APIから受け取ったもの)
    - models(モデルの定義)
    - repositories(でメイン層への受け渡し)
  - domain(ドメイン層: ビジネスロジックを管理)
    - entities(コアな機能)
    - repositories(data層から受け取ったものの管理)
    - usecases(ユースケース)
  - presentaion(プレゼンテーション層: UIを管理)
    - controller(UIのコントローラー)
    - pages(各ページ)
    - widgets(細かいパーツ)
## 詳細
- データ層

DBまたはAPIから取ってきたデータを管理する層
- ドメイン層

ビジネスロジック層
- プレゼンテーション層

UIを表示する層
