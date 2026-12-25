# TemplateDispatchReceipt | XSLTの優先度変更を、XML実例の全経路で確認する

[配布ZIPをダウンロード](./TemplateDispatchReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


請求書・台帳・レポート等を生成する XSLT で、汎用テンプレートの priority を引き上げた結果、特定の項目向けテンプレートが選ばれなくなることがあります。同じ priority の競合は末尾の宣言が勝つ処理系があり、宣言順の変更だけでも振る舞いが変わります。また union の既定 priority は分岐別です。片方の分岐だけを直したつもりで priority を明示すると、もう片方まで変わり得ます。

TemplateDispatchReceipt は単一の XSLT 1.0 スタイルシートの旧候補を、**同一の合成・非機密XML実例**で比較。指定した要素・mode の旧ルールIDへの復元と、実例中にあるその他すべての要素・mode の候補の勝者・競合集合の維持を同時に満たす、明示許可された priority の有限組合せを選びます。成立時だけ priority 属性のバイト差分を新規ファイルとして出力します。

変換本体を動かさずに規則選択を事前点検する無料オフラインCLIです。入力スタイルシートの式、拡張、外部参照は実行しません。

## 使い方

Python 3.10以降、標準ライブラリだけで実行可能。ZIP展開後に TemplateDispatchReceipt ディレクトリで以下を実行してください。

    python dispatch.py inspect examples/01-wildcard-retarget/old.xsl examples/01-wildcard-retarget/witness.xml
    python dispatch.py inspect examples/01-wildcard-retarget/candidate.xsl examples/01-wildcard-retarget/witness.xml
    python dispatch.py policy examples/01-wildcard-retarget/old.xsl examples/01-wildcard-retarget/candidate.xsl examples/01-wildcard-retarget/witness.xml examples/01-wildcard-retarget/intent.json > policy.json
    python dispatch.py plan examples/01-wildcard-retarget/old.xsl examples/01-wildcard-retarget/candidate.xsl examples/01-wildcard-retarget/witness.xml policy.json > receipt.json
    python dispatch.py apply examples/01-wildcard-retarget/old.xsl examples/01-wildcard-retarget/candidate.xsl examples/01-wildcard-retarget/witness.xml policy.json receipt.json restored.xsl
    python dispatch.py undo restored.xsl receipt.json candidate-back.xsl

Windows は py -3 でも可。UTF-8のJSONリダイレクトが可能な cmd.exe または PowerShell 7+ を使用し、apply/undoの出力ファイルは新規名にしてください。終了コード0=成功、3=planのHOLD、2=不正・対象外・適用拒否。

### 選択の書き方

intent.json は select（守る要素・mode）と editable（変更を許すテンプレート名と具体的な priority 候補）のJSONです。

    {
      "select": [{"path": "/1/1", "mode": ""}],
      "editable": [{"name": "generic", "priorities": ["-0.5", null]}]
    }

path は1始まり要素子の序数で /1 が文書要素、/1/1 がその第1要素子。テキスト・コメントを数えません。mode は "" が既定、例えば名前空間付きは "{urn:invoice}export"。inspect が展開名や勝者・競合集合を表示します。policy は旧・候補・実例のSHA-256、選択した旧・候補の観察値、編集可能な候補タグのSHA-256を結び付けるため、必ず確認してから計画してください。

priority は文字列（0.25刻みの -4～4）、null は明示属性を除き既定の分岐priorityへ戻す意味です。現候補のpriorityも選択肢に含まれます。変更テンプレート数、置換・挿入バイト数、完成ファイルのバイト辞書順の順で最小化。旧選択が複数の同順位テンプレートを持つ曖昧な場合や、成立する許可組合せなしの場合はHOLDです。HOLDは出力を作りません。

READY レシートには選択後の値に加えて、非選択全問合せの前後の勝者・同順位集合・priority、編集位置と元バイト列が記録されます。apply は全計画再計算・レシート一致を照合し、undo は元候補のハッシュまで検証します。

## 例と対象範囲

examples/ 以下24例（20 READY、4 HOLD）。native-output.json は各合成スタイルシートを実 libxslt で変換した出力で、receipt.json は規則選択の証拠です。built-in の再帰処理は出力と直接ルールIDの違いがあるため、混同しないでください。

- 01: 汎用ルールによる専用ルールの横取り
- 02、15: union 分岐の既定 priority と明示値の違い
- 06、10: priority 属性除去と既定規則への復元
- 07: 曖昧な旧競合は保留
- 08、24: 他の候補ルールへの影響があるため保留
- 11: 勝者は同一でも新たな競合が発生
- 17: 名前空間接頭辞が違っても同じmode
- 20: 複数の許可編集が必要

対象は UTF-8 XML（DTD・外部エンティティ・PI・BOMなし）、単一の XSLT 1.0 スタイルシート、同一 import precedence。各ファイル256KiB以下、要素256以下、規則48以下、mode最大8、編集可能テンプレート最大6、追加priority候補最大4、有限作業の上限600万。XML全体の入れ子32、要素数4096上限。

要素にマッチする template は一意の ASCII name を必要とします。match は QName・接頭辞付きワイルドカード・*、直系/子孫のパス、文書要素へのアンカー、単一属性の有無/安全なASCIIリテラルとの等値、最大8のunion（最大6ステップ）に限定。node() や非要素の単純分岐を観察する場合でも、そのテンプレートの priority 編集を禁止。複雑な述語、id()/key()、位置述語、import/include、XSLT 2/3、任意の XPath、拡張テンプレートは対象外です。

**規則選択の有限証拠であり変換結果同値の証明ではありません。** 同名の旧候補テンプレートを同じIDとして比較するため、本文変更や変換内の制御フロー、実例に存在しない要素・mode、ルールに対する次の処理の副作用は検証しません。実例での現候補の同順位集合と末尾勝者は保護しますが、XSLT1.0は同順位競合をエラーとして扱う処理系も許容します。利用先の実変換テストも行ってください。入力本体の構文全体を検証するコンパイラではありません。

実データの秘密・個人情報・資格情報を入力しないでください。合成、非機密の資料だけを扱う想定です。SHA-256は誤操作防止の証拠であり電子署名ではありません。出力・レシートをネットへ送信しません。

## 検証

libxslt 1.1.43 と1.1.35の両方で、独立した実ルール選択オラクルの結果が一致。205契約、528選択、173 READY / 32 HOLD、100テンプレート変更、178変化した選択を復元、3,008非選択問合せ保護、173件の完全逆復元。3,849候補組合せの実ネイティブ探索、28,067マーカー変換、532,273ルール問合せ、実スタイルシート519変換・5,825直接ルールヒット、CLI231回。詳しくは METHODS.md / VERIFICATION.md / verification/*.json。市場需要や未検証のXSLT処理系は主張しません。

MIT。English: README.en.md。
