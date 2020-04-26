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
    * Board Filesにはポートの定義がないので、AXI GPIOなどをインスタンスしても、run automationで配線されない。手配線必須。 
* Validate Design (F6) する。問題があったら直す
* あとは、SynthesisしてImplしてBitstreamを生成する

## Vivado 2018.3にボード定義を追加する

まっさらにできる。ZyboやUltra96のやり方と一緒。Vivadoのディレクトリが汚れる。

* リファレンスデザインのアーカイブを展開する。以下のディレクトリを流用したい
    * board_files
    * constraints
* Vivadoをインストールしたディレクトリに、board_filesをコピーする
    ```sh
    $ sudo cp -r test_board/board_files/TE0802_2CG_1E ${XILINX}/Vivado/2018.3/data/boards/board_files/
    ```
* オプションなしでVivadoを立ち上げて、新規プロジェクトを作成する。
    * プロジェクト名は適当につける。hello_trenzとか
    * RTL Projectで、Do not specify sources at this timeにチェックを入れる
    * Default PartでBoardsを選んで、TE0802 rev02が見つかればOK。メモリに関係しそうなテキストがIS43LQであること。
* 空っぽのプロジェクトを編集する
    * ピン制約を足す。Souces → ConstraintsでAdd sourcesする。
        * Add or create constraintsを選ぶ。Add Filesを選ぶ。 
        * ファイルがどこか訊かれるので、リファレンスデザインのConstraints以下のファイルを全部選択
        * Copy constraints files into projectをチェックしてFinish
    * ブロックデザインを追加する。
        * IP INTEGRATOR → Create Block Design。適当な名前を付ける。hello_teとか。
        * Add IP → Zynq Ultrascaleを選択 → run automation。
    * ブロックデザインのWrapperを作成する
        * Sources → Design Sources で先ほど作ったblock designを選択。右クリック → Create HDL Wrapper → Let Vivado manage～
* あとは、SynthesisしてImplしてBitstreamを生成する

![screenshot of new design](images/my_new_design.png)