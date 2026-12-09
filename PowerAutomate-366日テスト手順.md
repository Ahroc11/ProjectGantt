# 1日1列・最大366日のテスト手順
Power Appsは使いません。設定用アイテムの日付をPower Automateが読み取り、指定したガントビューの書式だけを更新します。この手順は共有ビュー向けです。フローの接続アカウントに対象ビューを編集する権限が必要です。

## 1. SharePoint
1. 「すべてのアイテム」でタイトルが **設定：表示範囲** のアイテムを1件作ります。開始（内部名 `GanttStart`）を **2026/12/01**、完了（`GanttEnd`）を **2026/12/31** にし、そのアイテムの数値IDを控えます。
2. 最初はガントを複製したテストビューを使います。ビュー設定で「タイトル ≠ 設定：表示範囲」のフィルターを追加し、既存フィルターがあれば AND でつなぎます。グループ列は `GanttGroup` のまま、既定は **展開**。担当者列 `GanttAssignee` もビューに含めます。
3. リストIDと対象ビューIDを控えます。ビュー設定URLの `List=` と `View=` で確認できる場合は GUID を使います。変更前のビュー書式はコピーして保管します。

設定行に列幅も持たせる場合は、次の4列を **数値・小数なし** で作ります。表示名は作成後に変更できます。工程行で入力する必要はありません。空欄なら既定値を使います。

| 内部名 | 表示名の例 | 既定値(px) |
| --- | --- | ---: |
| GanttItemWidth | 項目の幅 | 120 |
| GanttAssigneeWidth | 担当者の幅 | 76 |
| GanttStartWidth | 開始の幅 | 76 |
| GanttEndWidth | 完了の幅 | 76 |

## 2. Power Automate
1. 自動クラウドフローを作成し、SharePointの「アイテムまたはファイルが変更されたとき」または「アイテムが作成または変更されたとき」を選び、対象のリストを指定。トリガーの設定で同時実行数を1にし、次のトリガー条件を入れます。123 は設定行のIDに置き換えてください。
```text
@and(equals(string(triggerBody()?['ID']), '123'), equals(triggerBody()?['Title'], '設定：表示範囲'))
```
2. SharePoint の「項目の取得」を追加し、同じサイト・リストと設定行のIDを指定。アクション名は `GetRange`。日付が片方でも空ならそこで終了します。条件式：
```text
or(empty(body('GetRange')?['GanttStart']),empty(body('GetRange')?['GanttEnd']))
```
3. 「作成（Compose）」を使い、`StartDay` と `EndDay` を作ります。以下は日時値がUTCのISO表記で返る場合の式。日本時間の日付境界に合わせます。最初に実行履歴の「項目の取得」で元データと表示日が合うか確認してください。
```text
div(sub(ticks(addHours(body('GetRange')?['GanttStart'],9)),ticks('1970-01-01T00:00:00Z')),864000000000)
```
```text
div(sub(ticks(addHours(body('GetRange')?['GanttEnd'],9)),ticks('1970-01-01T00:00:00Z')),864000000000)
```
2026/12/01～12/31なら **20788～20818**、2026/01/01～12/31なら **20454～20818**。日数の条件は次のとおりです。偽ならビューを更新しません。
```text
and(greaterOrEquals(outputs('EndDay'),outputs('StartDay')),lessOrEquals(sub(outputs('EndDay'),outputs('StartDay')),365))
```
4. `DayList` という「作成」を追加し、次の式で日番号の一覧を作ります。
```text
join(range(0,add(sub(outputs('EndDay'),outputs('StartDay')),1)),',')
```
5. `Template` という「作成」に [SharePoint-Gantt-Range-366.template.json](./SharePoint-Gantt-Range-366.template.json) をそのまま登録します。これはSharePointの詳細モードに直接貼るファイルではありません。次の「作成」を `GanttJson` とし、式を設定します。
```text
replace(replace(replace(replace(replace(replace(replace(string(outputs('Template')),'__START_DAY__',string(outputs('StartDay'))),'__END_DAY__',string(outputs('EndDay'))),'__ITEM_WIDTH__',string(max(60,min(400,int(coalesce(body('GetRange')?['GanttItemWidth'],120)))))),'__PERSON_WIDTH__',string(max(60,min(400,int(coalesce(body('GetRange')?['GanttAssigneeWidth'],76)))))),'__START_WIDTH__',string(max(60,min(200,int(coalesce(body('GetRange')?['GanttStartWidth'],76)))))),'__END_WIDTH__',string(max(60,min(200,int(coalesce(body('GetRange')?['GanttEndWidth'],76)))))),'__DAY_LIST__',outputs('DayList'))
```
6. 「SharePoint に HTTP 要求を送信します」を追加し、対象のサイトを選択。メソッド `PATCH`、URI は以下です。GUIDの値だけを対象のものに置き換えます。
```text
_api/web/lists(guid'LIST_GUID')/views/GetById('VIEW_GUID')
```
ヘッダーの `Accept` と `Content-Type` は両方とも `application/json;odata=nometadata`。本文は［式］で次を指定し、ビューの書式だけを更新します。
```text
setProperty(json('{}'),'CustomFormatter',replace(replace(replace(outputs('GanttJson'),'&','&amp;'),'<','&lt;'),'>','&gt;'))
```
7. テストビューで設定行の保存後にページを再読み込みし、次を確認します。①まず12/1～31、次に2026年1/1～12/31の365日。横スクロールして12/31まで見えるか ②月またぎ (例：12/29～1/4) ③同じ日 ④開始日＞完了日なら前の表示を維持 ⑤担当者と工程日付が変わらない ⑥他の行を保存してもフローが走らない ⑦列幅を変えても見出しと工程行がそろう。このテストでは本番のビューIDに切り替えません。

列幅は項目・担当者を60～400px、開始・完了を60～200pxに収めます。画面が狭い場合は、広げすぎないようにしてください。

初版の範囲は開始・完了を含めて1～366日です。未入力・逆順・367日以上は更新しない設計です。フローを停止すれば以後の自動更新は止まり、元の書式を貼り戻せます。リストのデータを更新するアクションはありません。

参考：[SharePointのHTTPアクション](https://learn.microsoft.com/ja-jp/sharepoint/dev/business-apps/power-automate/guidance/working-with-send-sp-http-request)・[ビューのCustomFormatter](https://pnp.github.io/cli-microsoft365/cmd/spo/list/list-view-set/)
