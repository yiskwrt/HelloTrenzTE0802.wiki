# リファレンスデザインをリビルドする

## 公式リソース

* 製品紹介: https://wiki.trenz-electronic.de/display/PD/TE0802+TRM
* リファレンスデザイン: https://wiki.trenz-electronic.de/display/PD/TE0802+Reference+Designs
  * 詳細解説:  https://wiki.trenz-electronic.de/display/PD/TE0802+Test+Board
  * アーカイブ: https://shop.trenz-electronic.de/de/Download/?path=Trenz_Electronic/Development_Boards/TE0802/Reference_Design/2018.3/test_board
    * ソースのみ(Referenz Design - nur Quellcode)
    * プレビルト入り(Reference Design - Quellcode und Konfigurationsdateien)

## リファレンスデザインをリビルドして動かす (Vivado 2018.3)

特殊電子回路で公開されている手続きに従う。すべての基本。

* ひつようなもの
    * Vivado 2018.3 (SDKも)
    * petalinux 2019.2
    * TE0802-test-board-vivado_2018.3-build_07_20190830103019.zip
* 手順参考：
    * http://nahitafu.cocolog-nifty.com/nahitafu/2020/04/post-b40042.html
* アーカイブを展開して、_create_linux_setup.shを実行する。
    ```sh
    $ unzip TE0802-test_board-vivado_2018.3-build_07_20190830103019.zip
    $ cd test_board
    $ bash _create_linux_setup.sh 

    ## アクションを訊かれる
    -- (c)  Go to CMD-File Generation (Manual setup)
    -- (d)  Go to Documentation (Web Documentation)
    -- (x)  Exit Batch (nothing is done!)
    -- (0)  Module selection guide, project creation...
    -- (1)  Create minimum setup of CMD-Files and exit Batch
    -- (2)  Create maximum setup of CMD-Files and exit Batch
    > c

    Select CMD Files (ex.:'min' for minimum setup, 'x' for exit):
    > max

    $ vi design_basic_settings.sh
    export XILDIR=/opt/Xilinxを、自環境のパスに合わせて変更する

    $ bash vivado_create_project_guimode.sh
    VIVADOが立ち上がって、リファレンスのブロックデザインが表示される
    ```
* 自動生成されたプロジェクトをビルドする (Run Synthesis→Run Implementation→Generate bitstream)
* SDKプロジェクトを生成する (File→Export Hardware (include bitstream); File→Launch SDK)
* 別のコンソールからpetalinuxプロジェクトを作成する
    ```sh
    $ cd test_board/vivado/test_board.sdk
    $ petalinux-create --type project --template zynqMP --name hello0802
    $ cd hello0802
    $ petalinux-config --get-hw-description=../
    ## 上記はget-hw-descriptionオプションでtest_board.sdkディレクトリを指すこと。
    ## もしくはhdfファイルの親ディレクトリ

    $ petalinux-config -c u-boot
    ## menuconfigのスイッチ切り替え
    ##  * CONFIG_ENV_IS_NOWHERE=y
    $ vi project-spec/meta-user/recipes-bsp/u-boot/files/platform-top.h
    $ vi project-spec/meta-user/recipes-bsp/device-tree/files/system-user.dtsi
    ## trenzのガイドに従ってファイルを書き換える (後述)

    $ petalinux-config -c kernel
    ## menuconfigのスイッチ切り替え
    ##  * CONFIG_CPU_IDLE=n
    ##  * CONFIG_CPU_FREQ=n

    $ petalinux-config -c rootfs
    ## menuconfigのスイッチ切り替え
    ##  * CONFIG_i2c-tools=y
    ##  * CONFIG_busybox-httpd=y
    ##  * CONFIG_packagegroup-petalinux-utils=y
    ##  * CONFIG_alsa-utils=y
    ##  * CONFIG_alsa-utils-aplay=y
    
    $ petalinux-build
    ## だいぶ待つ

    $ petalinux-package --boot --fsbl zynqmp_fsbl.elf --fpga system.bit --u-boot --force
    ## images/linux/{BOOT.bin, image.ub}を使う
    ```
* ファイル書き換えは、https://wiki.trenz-electronic.de/display/PD/TE0802+Test+Board#TE0802TestBoard-U-Boot を参照
* メモ：menuconfig中でコンフィグを検索するときは、"/"を打つ
* (ビルドをクリーンする場合)
    ```sh
    $ petalinux-build -x mrproper
    $ petalinux-build -x distclean
    ## ビルド生成物はすべて消える。project-spec以下の書き換えたファイルと、menuconfigの設定は残る
    ```
* microSDカードにimages/linux下のBOOT.binとimage.ubをコピーして、ボードの電源を入れる

### Tips

* _create_xxxx_setupのcオプションで出る選択肢は、OSによって異なる。
    * Windowsではbatchmodeなど、多くのスクリプトが生成されるが、linuxではguimodeしか作られない。
    * 多くの部分は_create_xxxx_setupの中で決め打ちで(not avalilable)と書いてあるので、要求しても生成されない。
* batchmodeとbashmodeの差異は、vivadoに渡す引数の差なので、以下の書き換えでbashmodeを作ることができる。
    ```
    $ diff vivado_create_project_bashmode.sh vivado_create_project_guimode.sh 
    36c36
    <   vivado -source ../scripts/script_main.tcl  -mode batch -notrace -tclargs --run 1 --gui 0 --clean 2 --boardpart ${PARTNUMBER}
    ---
    >   vivado -source ../scripts/script_main.tcl  -mode batch -notrace -tclargs --run 1 --gui 1 --clean 2 --boardpart ${PARTNUMBER}
    ``` 
* ssh越しにpetalinux-configを行う場合、gnome-terminalの引数がどうとかで失敗する場合がある。強制的にxtermを使わせて回避する
    * 参考：http://mickey-happygolucky.hatenablog.com/entry/2019/03/13/082634
    * petalinux-build -x distcleanすると、再設定しないといけないかもしれない。
   ```
   echo 'OE_TERMINAL = "xterm"' >> build/conf/local.conf
   ```

## リファレンスデザインをリビルドして動かす (パターンB： Vivado 2018.3)

_create_linux_setup.shでのアクションをcコマンドではなく、0コマンドにしてみる場合

* アーカイブを展開して_create_linux_setup.shを実行する。
    ```sh
    $ unzip TE0802-test_board-vivado_2018.3-build_07_20190830103019.zip
    $ cd test_board
    $ source _create_linux_setup.sh

    ## アクションを聞かれる
    -- (c)  Go to CMD-File Generation (Manual setup)
    -- (d)  Go to Documentation (Web Documentation)
    -- (x)  Exit Batch (nothing is done!)
    -- (0)  Module selection guide, project creation...
    -- (1)  Create minimum setup of CMD-Files and exit Batch
    -- (2)  Create maximum setup of CMD-Files and exit Batch
    > 0

    Vivado 2018.3 or SDSoC 2018.3 ?
      Press '0' for Vivado or '1' for SDSoC:
    > 0    
    
    ## DDR4の構成違い 1: 2cg_s1gb (Samsung) か 2: 2cg_i1gb (ISSI)を聞かれる
    > ID
    > 2 

    ## Vivadoのプロジェクトが自動構成される
    ```
* 以降は上記ケースと一緒。Vivadoのビルド、SDKプロジェクトの生成、Petalinuxのビルド・・・

## リファレンスデザインをリビルドして動かす (Vivado 2019.2)

特殊電子回路で公開されている手続き。Vivado 2019.2 / Vitis 2019.2を使う場合。

* 参考：
    * http://nahitafu.cocolog-nifty.com/nahitafu/2020/04/post-b40042.html
* インストーラの構成が変わった。VitisはVivadoを包含するインストーラになっている。以前はVivadoがSDKを包含していた。
* ツールのアーカイブを解凍して、_create_linux_setup.shを実行する
    * アクションは "c", "max"と実行してスクリプトを吐かせる
    * Linuxではbashモードは作られない。上記Tips参照。
* 2019.2環境に合わせた変更
    * design_basic_settings.sh: XILINXインストールパスと、Vivadoのバージョンを設定
    * vivado_create_project_guimode.sh: GUIを立ち上げたくないならば、--gui 1を--gui 0に書き換える
    * block_design/zusys_bd.tcl:
        * ツールのバージョンを2019.2に変える。そうしないとバージョンチェックではねられる
        * zynq_ultra_ps_eのバージョンを3.2から3.3に変える。
* Vivadoでのビルド
* プロジェクトのエクスポート→Vitisの立ち上げ（たぶん、helloworldくらいは作っておいた方が良いと思う)
* petalinuxプロジェクトの立ち上げ～ビルド
    * ハードウエアの情報がhdfファイルではなく、xsaファイルになった。
    ```
    ## コンフィグをこうすればいい？
    $ petalinux-config --get-hw-description=vitis_workspace/zusys_wrapper/hw
    ```
* ビルドしたBOOT.binとimage.ubをmicro SDカードに書く