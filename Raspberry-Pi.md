## OSのセットアップ

### SDカードへの書き込み

  * Raspbianのイメージを[サイト](https://www.raspberrypi.org/downloads/raspbian/)からダウンロードする
      * [ミラーサイト](https://www.raspbian.org/RaspbianMirrors)を使ったほうが速い
  * SDカードの確認： `diskutil list`
  * アンマウント： `sudo diskutil umountDisk /dev/disk2`  # disk2を適宜書き換えること
  * （FAT32でフォーマット）
  * 書き込み： `sudo dd bs=1m if=2018-06-27-raspbian-stretch.img of=/dev/rdisk2`
      * [`rdisk2`と指定すると速く書き込めるとのこと](https://qiita.com/onlyindreams/items/acc70807b69b43e176bf)



//
