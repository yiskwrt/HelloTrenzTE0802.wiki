# 自前のブロックデザインで動かす

## リファレンスデザインから、既存の設計を削る

簡単にできる

* リファレンスデザインを含むVivadoプロジェクトを立ち上げる([[ReBuildingTrenzReference]])
* Open Block Designする
* Diagramの上でCtrl-A, Deleteして、全部のブロックを削除する
* 右クリック → Add IP → Zynq Ultrascaleで、Zynqモジュールインスタンスを作る
    * run automationできるようになってるので、ボード定義に従ってautomationする。
    * リファレンスデザインでのZynqモジュール定義が復活するので、Audioポートが出現するはず
    * ZynqMPモジュールの編集
        * Audioポートが要らない場合：PS-PL Configuration → General → Others → Live Audioを0にする。
        * たぶん色々ぶら下げたいと思うので: PS-PL Configuraiton → PS-PL Interfaces → Master Interface; AXI HPM0 LPDを削除、AXI HPM0 FPDを追加。
* 必要なIPを順次追加する
* 外部のピンにつなぐには、右クリック→Create Portする。ここで、ポート名をconstraintファイルで定義したものにする。
    * Block Design → Constraints → constrs_1 → _i_io.xdc に書かれている。
        * 例えば、DIPSWはUSER_SW、ボタンはUSER_BTN_{UP, RIGHT, DOWN, LEFT, OK}、LEDはLED 
* Validate Design (F6) する。問題があったら直す
* あとは、SynthesisしてImplしてBitstreamを生成する

## Vivado 2018.3にボード定義を追加する