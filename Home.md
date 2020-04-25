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

## はまりやすい点

* USB-UART/JTAGは、基板側から給電されている。よって、ACアダプタを外すと、USBシリアルターミナルが落ちてしまう
* FPGA CONFIG DONE LEDは無い。うっかりFPGAの書き込み忘れが無いように気を付けるべし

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

### リファレンスデザインをリビルドして動かす

[[ReBuildingTrenzReference]]

## オリジナルのプロジェクトを作る

[[BuildingMyDesign]]