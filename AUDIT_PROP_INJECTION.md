# Prop Injection 脆弱性監査レポート

> 対象: GitLab CE (gitlabhq) フロントエンド (Vue.js)
> 日付: 2026-02-14
> 手法: ソース→シンク間のデータフロー静的解析

---

## 概要

本コードベースは Vue.js + Vue Router ベースであり、Next.js 固有の `useRouter`/`useSearchParams` は存在しない。
代わりに Vue Router の `$route.query` および `window.location.search` がユーザー制御のソースとなる。
以下では **ソース（外部データ取得）→ シンク（コンポーネントへの非検証スプレッド）** の組み合わせで、
Allow-list フィルタリングや個別プロパティ分解が行われていない箇所をリストアップする。

---

## Finding 1: `$route.query` をスプレッドしてルーターナビゲーションに渡す（query パラメータ保持パターン）

### 1-A. `blob_content_viewer.vue` — `handleViewerChanged` / `setShowBlame`

- **ファイル:** `app/assets/javascripts/repository/components/blob_content_viewer.vue`
- **行番号:** 361, 405

```javascript
// 行 361
this.$router.push({ path: this.$route.path, query: { ...this.$route.query, plain } });

// 行 405
this.$router.push({ path: this.$route.path, query: { ...this.$route.query, blame } });
```

**危険性:**
`this.$route.query` は URL のクエリパラメータから直接取得されるオブジェクトであり、攻撃者は
`?plain=1&dangerouslySetInnerHTML=...&onClick=alert(1)` のような任意のキーを含むURLを作成できる。
`{ ...this.$route.query, plain }` によりフィルタリングなしに全キーが保持され、
Vue Router の query に反映される。直接的な DOM XSS ではないが、下流のコンポーネントがこの query を
`v-bind` でスプレッドした場合にプロップインジェクションが成立する。

---

### 1-B. `environments_folder_app.vue` — ページネーション

- **ファイル:** `app/assets/javascripts/environments/folder/environments_folder_app.vue`
- **行番号:** 130

```javascript
const query = { ...this.$route.query, page: newPageNumber };
this.$router.push({ query });
```

**危険性:**
`$route.query` を丸ごとスプレッドし、`page` のみ上書きする。攻撃者が `?page=1&scope=active&arbitrary_key=value`
のような URL を共有した場合、`arbitrary_key` はフィルタリングされずに次のルーターナビゲーションに保持される。

---

### 1-C. `design_version_dropdown.vue` — `routeToVersion`

- **ファイル:** `app/assets/javascripts/work_items/components/design_management/design_version_dropdown.vue`
- **行番号:** 86–93

```javascript
routeToVersion(versionId) {
  this.$router.push({
    path: this.$route.path,
    query: {
      ...queryToObject(window.location.search, { specialOperators: true }),
      version: this.findVersionId(versionId),
    },
  });
}
```

**危険性:**
`window.location.search` を `queryToObject` で全量パースし、結果をスプレッドしている。
`queryToObject` は Allow-list を持たないため、任意の URL パラメータがそのままルーター query に注入される。
さらに `specialOperators: true` オプションにより `not[]=` などの特殊キーも保持される。

---

### 1-D. `design_navigation.vue` — デザインナビゲーション

- **ファイル:** `app/assets/javascripts/work_items/components/design_management/design_preview/design_navigation.vue`
- **行番号:** 71–76

```javascript
navigateToDesign(design) {
  if (design) {
    this.$router.push({
      name: ROUTES.design,
      params: { id: design.filename },
      query: this.$route.query,
    });
  }
}
```

**危険性:**
`this.$route.query` をそのままルーターナビゲーションの `query` に渡している。
URL に含まれる全クエリパラメータがフィルタなしで伝播する。

---

### 1-E. `close_button.vue` — テンプレート内の `$route.query` 直接参照

- **ファイル:** `app/assets/javascripts/work_items/components/design_management/design_preview/close_button.vue`
- **行番号:** 21–24

```vue
<gl-button
  :to="{
    name: $options.ROUTES.workItem,
    query: $route.query,
  }"
/>
```

**危険性:**
テンプレート内で `$route.query` を直接 `:to` の `query` プロパティとして渡しているため、
URL の全クエリパラメータがナビゲーション先に伝播する。

---

### 1-F. `work_item_breadcrumb.vue` — パンくずリスト

- **ファイル:** `app/assets/javascripts/work_items/components/work_item_breadcrumb.vue`
- **行番号:** 88–92

```javascript
indexCrumb.to = {
  name: ROUTES.index,
  query: this.$route.query,
  params: { type: this.breadcrumbType },
};
```

**危険性:**
パンくずリンクの `to` に `$route.query` を丸ごと渡しているため、
攻撃者が URL に不正なクエリパラメータを含ませたリンクを共有すると、
パンくずリンク経由でそれが保持・伝播される。

---

## Finding 2: `$route.query` をコンポーネント Props として直接バインド

### 2-A. `work_item_description.vue` — `Object.fromEntries(URLSearchParams)`

- **ファイル:** `app/assets/javascripts/work_items/components/work_item_description.vue`
- **行番号:** 518–527

```javascript
const params = new URLSearchParams(this.$route?.query);
params.delete(paramName);
params.delete(oldParamNameFromPreWorkItems);
this.$router.replace({
  query: Object.fromEntries(params),
});
```

**危険性:**
`$route.query` を `URLSearchParams` に変換し、特定キーを2つだけ削除した後、
`Object.fromEntries` で再度オブジェクト化してルーターに渡している。
Allow-list ではなく Deny-list（2キーのみ削除）のため、それ以外の任意キーはすべて保持される。

---

## Finding 3: `v-bind="{ ...$props, ...$attrs }"` による無差別プロップ転送

以下のコンポーネントは、親から受け取った **すべての props と attrs** を子コンポーネント
（`GlFilteredSearchToken`）にスプレッドしている。これ自体は Vue のラッパーパターンとして一般的だが、
**親が `$route.query` 由来のフィルタートークンデータをバリデーションなしで渡している場合**、
攻撃者が URL パラメータを操作することで意図しないプロパティが `GlFilteredSearchToken` に注入される
リスクがある。

### 3-A. CI Jobs フィルタートークン群

| ファイル | 行番号 |
|---|---|
| `app/assets/javascripts/ci/common/private/jobs_filtered_search/tokens/job_status_token.vue` | 101 |
| `app/assets/javascripts/ci/common/private/jobs_filtered_search/tokens/job_runner_type_token.vue` | 58 |
| `app/assets/javascripts/ci/common/private/jobs_filtered_search/tokens/job_kind_token.vue` | 42 |
| `app/assets/javascripts/ci/common/private/jobs_filtered_search/tokens/job_source_token.vue` | 31 |

```vue
<gl-filtered-search-token v-bind="{ ...$props, ...$attrs }" v-on="$listeners">
```

### 3-B. CI Pipelines フィルタートークン群

| ファイル | 行番号 |
|---|---|
| `app/assets/javascripts/ci/pipelines_page/tokens/pipeline_trigger_author_token.vue` | 78 |
| `app/assets/javascripts/ci/pipelines_page/tokens/pipeline_status_token.vue` | 82 |
| `app/assets/javascripts/ci/pipelines_page/tokens/pipeline_branch_name_token.vue` | 66 |
| `app/assets/javascripts/ci/pipelines_page/tokens/pipeline_source_token.vue` | 30 |
| `app/assets/javascripts/ci/pipelines_page/tokens/pipeline_tag_name_token.vue` | 57 |

### 3-C. その他

| ファイル | 行番号 |
|---|---|
| `app/assets/javascripts/vue_shared/components/filtered_search_bar/tokens/date_token.vue` | 60 |
| `app/assets/javascripts/add_context_commits_modal/components/token.vue` | 28 |

**危険性（共通）:**
`v-bind="{ ...$props, ...$attrs }"` は親から渡されたすべてのプロパティを子に転送する。
これらのトークンコンポーネントは `FilteredSearchBar` から呼び出され、
`FilteredSearchBar` のトークンデータは URL クエリパラメータから構築されるケースが多い
（例: `board_filtered_search.vue` の `queryToObject(window.location.search)`、
`todos_filter_bar.vue` の `new URLSearchParams(window.location.search)` など）。
バリデーションなしのスプレッドにより、攻撃者が URL に不正なトークンパラメータを追加した場合、
`GlFilteredSearchToken` の想定外のプロパティ（例: `innerHTML`、イベントハンドラ等）に
値が注入される可能性がある。

---

## Finding 4: URL クエリ → フィルターパラメータの無検証変換

### 4-A. `board_filtered_search.vue` — `queryToObject` 全量パース

- **ファイル:** `app/assets/javascripts/boards/components/board_filtered_search.vue`
- **行番号:** 400–406

```javascript
formattedFilterParams() {
  const rawFilterParams = queryToObject(window.location.search, { gatherArrays: true });
  const filtersCopy = convertObjectPropsToCamelCase(rawFilterParams, {});
  this.filterParams = filtersCopy;
  return filtersCopy;
}
```

**危険性:**
`window.location.search` の全パラメータを `queryToObject` で JavaScript オブジェクトに変換し、
camelCase に変換した後、`filterParams` としてコンポーネントの状態に設定している。
Allow-list フィルタリングが存在しないため、攻撃者は URL に任意のキーを追加してフィルターパラメータを
汚染できる。この `filterParams` はイベント経由で親コンポーネントに送信される。

---

### 4-B. `abuse_reports_filtered_search_bar.vue` — `handleSort`

- **ファイル:** `app/assets/javascripts/admin/abuse_reports/components/abuse_reports_filtered_search_bar.vue`
- **行番号:** 99–102

```javascript
handleSort(sort) {
  const { page, ...query } = this.query;
  visitUrl(setUrlParams({ ...query, sort }, { url: window.location.href, clearParams: true }));
}
```

**危険性:**
`this.query` は `queryToObject(window.location.search)` から生成される（行 33–35）。
`page` のみを分割代入で除外し、残りを全てスプレッドして URL パラメータに設定している。
Deny-list（`page` のみ除外）であり Allow-list ではないため、任意のパラメータが保持される。

---

## Finding 5: `url_sync.vue` — 双方向 URL 同期コンポーネント

- **ファイル:** `app/assets/javascripts/vue_shared/components/url_sync.vue`
- **行番号:** 57–63 (ソース), 87–99 (シンク)

```javascript
// ソース: $route.query の変更を検知してイベント発行
'$route.query': {
  deep: true,
  handler(newQuery, oldQuery) {
    if (this.useRouter && JSON.stringify(newQuery) !== JSON.stringify(oldQuery)) {
      this.$emit('popstate', { state: { query: newQuery } });
    }
  },
},

// シンク: 受け取った query を丸ごとマージしてルーターに設定
updateQueryViaRouter(newQuery) {
  const currentQuery = this.$route?.query || {};
  const normalizedCurrentQuery = {};
  Object.keys(currentQuery).forEach((key) => {
    const normalizedKey = key.replace(/\[\]$/, '');
    normalizedCurrentQuery[normalizedKey] = currentQuery[key];
  });
  mergedQuery = { ...normalizedCurrentQuery, ...newQuery };
  // ...
  this.$router[navigationMethod]({ query: finalQuery });
}
```

**危険性:**
このコンポーネントは URL とコンポーネント状態の双方向同期を行う汎用ユーティリティである。
`popstate` イベントで `$route.query` 全体を発行し、`updateQueryViaRouter` では
`currentQuery` と `newQuery` を無検証でマージしている。
このコンポーネントを使用する親コンポーネントが query 内容を検証していない場合、
URL パラメータインジェクションの伝播経路となる。

---

## Finding 6: `$route.query.version` → GraphQL ID 構築

- **ファイル:** `app/assets/javascripts/work_items/components/design_management/design_version_dropdown.vue`
- **行番号:** 58–66

```javascript
hasValidVersion() {
  return (
    this.$route.query.version &&
    this.allVersions.some((version) => version.id.endsWith(this.$route.query.version))
  );
},
designsVersion() {
  return this.hasValidVersion
    ? convertToGraphQLId(TYPENAME_DESIGN_VERSION, this.$route.query.version)
    : null;
},
```

**危険性:**
`$route.query.version` の型検証（文字列であること、数値であること等）が行われていない。
`endsWith` による検証は部分一致であるため、例えば実際の ID が `123` の場合、
`version=xxx123` でもバリデーションを通過する可能性がある。
通過後、`convertToGraphQLId` で `gid://gitlab/DesignManagement::Version/xxx123` のような
GraphQL ID が構築され、GraphQL クエリに渡される。

---

## 除外事項

以下のパターンは検出対象から除外した:

1. **定数オブジェクトのスプレッド:** `v-bind="$options.staticConfig"` のように定数をスプレッドしているケース
2. **明示的 Pick/Omit:** `const { status, sort } = this.query` のように個別プロパティを分解して使用しているケース（ただし残余の `...rest` をスプレッドしている場合は除外対象外）
3. **`v-bind="$attrs"` のみの使用:** Vue の標準的な属性フォールスルーであり、外部データのスプレッドではない場合

---

## 推奨対策

1. **Allow-list パターンの適用:** `$route.query` や `window.location.search` からデータを取得する際、
   期待するキーのみを明示的に抽出する
   ```javascript
   // NG
   const query = { ...this.$route.query, page: newPage };
   // OK
   const { scope, sort } = this.$route.query;
   const query = { scope, sort, page: newPage };
   ```

2. **`v-bind` スプレッドの制限:** `v-bind="{ ...$props, ...$attrs }"` を使用する場合、
   受け取り側の props 定義を厳密に型チェックし、未知のプロパティを拒否する

3. **`queryToObject` のラッパー:** プロジェクト共通で Allow-list 付きの query パース関数を提供する
   ```javascript
   function safeQueryParams(allowedKeys) {
     const raw = queryToObject(window.location.search);
     return Object.fromEntries(
       Object.entries(raw).filter(([key]) => allowedKeys.includes(key))
     );
   }
   ```

4. **GraphQL ID の型検証:** `convertToGraphQLId` に渡す値は事前に型と形式を検証する
