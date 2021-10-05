## 構造
現在のサブシステムの構造はおおよそこのようになっている。

* subsystems
  * (任意の名前)
    * application - 型クラスとか
    * bukkit - Bukkitに密結合なメンバ
      * action - 下記に該当しないメンバ
      * command - コマンド
      * listener - `Listener`を格納する
    * domain - 扱うデータの型
    * infrastructure - データベースなどの永続化層など
    * (subsystems) - (再帰的な構造を取る; `breakcount`サブシステムなど)
    * `System.scala` - エントリポイントを格納、`SeichiAssist.scala`でロードされる