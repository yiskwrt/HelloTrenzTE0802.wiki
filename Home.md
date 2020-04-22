# Trenz TE0802-02 の開梱からHelloworldまで

## ボード概要

see https://wiki.trenz-electronic.de/display/PD/TE0802+TRM

* FPGA: Xilinx Zynq Ultrascale+ MPSoC XCZU2CG
  * PS: CA53 x2(～1.3GHz), CR5 x2(～533MHz)
  * PL: 103k System Logic cells
* DRAM: LPDDR4 1GB (8Gb: 256M * 16 * 2) ISSI
* Flash: QSPI Flash 32MB (256Mb: 32M *8) 133MHz
* Interfaces:
  * Self-powered USB JTAG/UART for terminal/debugging/programming (digilent compatible) 
  * Ethernet
  * USB 3.0 Host TypeA
  * NVMe SSD (M.2 M-Key)
  * DisplayPort
  * VGA
  * PushSw x5
  * DipSw x8
  * 7Segment x4
  * LED x8
  * Pmod conn x2
  * Grove conn (I2C)

## さしあたって必要なもの

* ACアダプター: 2.1mm 標準ジャック。5V3A推奨、5V2Aでも動いた実績あり (TrenzのTRMには～3.5Wと書いてあるが5V1Aは未確認)
* USB A - microB (JTAG/UART用)
* microSDカード

## 公式リソース

* 製品紹介: https://wiki.trenz-electronic.de/display/PD/TE0802+TRM
* リファレンスデザイン: https://wiki.trenz-electronic.de/display/PD/TE0802+Reference+Designs
  * 詳細解説:  https://wiki.trenz-electronic.de/display/PD/TE0802+Test+Board
  * アーカイブ: https://shop.trenz-electronic.de/de/Download/?path=Trenz_Electronic/Development_Boards/TE0802/Reference_Design/2018.3/test_board
    * ソースのみ(Referenz Design - nur Quellcode)
    * プレビルト入り(Reference Design - Quellcode und Konfigurationsdateien)

## サンプルを動かす

### リファレンスデザインのバイナリを動かす

* 新品のmicro SDカードを用意する
* プレビルト入りリファレンスデザインから、トップディレクトリに以下のものを置く
    * BOOT.bin: test_board/prebuilt/boot_images/2cg_i1gb/u-boot/BOOT.bin
    * image.ub: test_board/prebuilt/os/petalinux/1GB/image.ub
    * ※2cg_i1gbと2cg_s2gbがある。前半はzynqデバイス名？後半はDDR4Lのサプライヤ(ISSIかSamsung)？
* micro SDカードを挿入してボードの電源を入れる
    * LEDと7segが時計っぽく動く (PLでそういうロジックにしているらしい)
    * USB UARTにu-bootとLinuxのコンソールが出る。
    * ※ USB UARTは、FTDIチップの電源をボードから取っているため、電源を切るとUSB UARTも消えてしまう。ターミナルエミュレータが自動再接続するように設定する必要がある。Windowsならteraterm推奨。

### リファレンスデザインをリビルドして動かす(Vivado 2018.3)

* 環境の準備
    * ひとまずUbuntu 16.04.6で動作確認した
    * Vivado 2018.3とpetalinux 2018.3をインストールしておく
        * board_fileやpetalinux BSPを特別に用意する必要はない
        * vivadoにパスを通しておく
    * プレビルト入りリファレンスデザインを用意する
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

### リファレンスデザインをリビルドする(2019.2)

* 特殊電子回路で公開されている手続きに従う
    * http://nahitafu.cocolog-nifty.com/nahitafu/2020/04/post-b40042.html
* ツールの構成が変わったので注意(VitisはVivadoを包含する形になっており、従来のVivadoにXSDKが付属する形式ではない)
* リファレンスのアーカイブを解凍して、_create_linux_setup.shを実行する。
    * アクションに"c"、"max"と指定して、プロジェクト生成用のスクリプトを吐かせる。
    * linux版は、vivado_create_project_bashmodeなどの生成が行われないので注意(Windows版と挙動が違う)
       * なお、bashmodeとguimodeの差は、vivadoをキックする際の引数の違いだけなので、手作業でスクリプトを修正できる。
* 環境に合わせた変更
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

### オリジナルのプロジェクトを作る

T.B.D