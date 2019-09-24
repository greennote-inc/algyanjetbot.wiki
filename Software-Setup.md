# ALGYANオリジナルJetbot ソフトウェアのセットアップ

ソフトウェアのセットアップ手順について説明します。セットアップは前半と後半に分かれており、前半はJetson nanoを車体シャーシに乗せる前に行います。これは、基本的な設定をできるだけ素の状態のJetson nanoで行うためです。

## Step 1 - JetbotイメージファイルをマイクロSDカードに書き込む

ALGYANオリジナルJetbotで使用するマイクロSDカードは本家と同じものです。

1. Download the expandable JetBot SD card image [jetbot_image_v0p3p2.zip](https://drive.google.com/open?id=1GF2D814hkViwluZ5SgNKW56cQu_5Ekt5)
    > The above expandable image should work on any SD card greater than or equal to 32GB.  If you run into issues please try the archived [63GB](https://drive.google.com/open?id=154LYkrFiBHFVV2kLTjRSwdV_vbZNdpxH) or [64GB](https://drive.google.com/open?id=1RgQ99QOqhcNxivSNJpetXdoOCqUWAWH_) images.

2. Insert an SD card into your desktop machine
3. Using [Etcher](https://www.balena.io/etcher/), select the ``jetbot_image_v0p3p0.zip`` image and flash it onto the SD card
4. Remove the SD card from your desktop machine

### Step 2 - Boot Jetson Nano

1. Insert the SD card into your Jetson Nano (the micro SD card slot is located 
   under the module)

2. 作業用PCとJetson nanoをUSB A-マイクロUSBケーブルで接続します。

3. ショートピンがJetson nanoのJ48端子に挿入されていることを確認します。
    * ハードウェアのセッティングをマニュアル通りに行っていれば問題ないはずです。

4. Jetson nanoの電源端子に製品付属の電源ケーブル（片方がUSB-A、反対側がDCプラグ）を接続し、反対側をUSBバッテリーに接続してください。接続が完了したらバッテリー横のボタンを押し、電源を投入してください。

### Step 3 - Jetson nanoの初期設定

Jetson nanoはマイクロUSB端子にPCを接続することで、簡易的なネットワーク接続を行うことができます。PCからは固定アドレス 192.168.55.1 でJetson nanoにアクセスすることができます。

1. SSHクライアントでJetson nanoに接続し、user ``jetbot`` 、password ``jetbot``でログインする
    ```sh
    $ ssh jetbot@192.168.55.1
    ```

2. nmtuiコマンドを使ってネットワーク接続の設定を行う
    ```sh
    $ sudo nmtui
    ```
    1. Edit a connection を選択
      <img src="images/nmtui-01.png" width="640">
    1. 右側のメニューから\<add\>を選択し、New ConnectionからWi-Fiを選択する
      <img src="images/nmtui-02.png" width="640">
    1. 管理者から与えられた接続情報に従い、以下の項目を入力する
        * Profile name
          * デフォルトのままでかまいません。
        * Device
          * （空白）
        * SSID
          * 管理者から指示されたWi-FiのSSID
        * Mode
            * \<Client\>
        * Security
          * WPA and WPA2 Personal　を選択
        * Password
          * 管理者から指示されたWi-Fiのパスワード
      <img src="images/nmtui-03.png" width="640">
    1. \<OK\>、\<Back\>を順に押してメインメニューに戻る
    1. Set system hostname を選択する
      <img src="images/nmtui-04.png" width="640">
    1. Jetson nanoのホストネームを入力する
        * 他の学習者と被らない名前にすること
        * 管理者から指示があればそれに従う
      <img src="images/nmtui-05.png" width="640">
    1. \<OK\>、\<Quit\>を順に押して設定終了

3. タイムゾーンを日本(Asia/Tokyo)に設定する
      ```sh
      $ sudo timedatectl set-timezone Asia/Tokyo
      ```
4. mDNS (avahi)の設定を行う
    Jetson nanoにアクセスする際、IPアドレスではなくホスト名でアクセスできるようにする設定です。
    1. エディタを使い、下記の内容のファイル /etc/avahi/services/ssh.service を作成する

      ```
      <?xml version="1.0" standalone='no'?>
      <!DOCTYPE service-group SYSTEM "avahi-service.dtd">
  
      <service-group>
        <name replace-wildcards="yes">%h</name>
        <service>
          <type>_ssh._tcp</type>
          <port>22</port>
        </service>
      </service-group>
      ```

    2. 設定ファイルを有効にする
      ```sh
      $ sudo systemctl restart avahi-daemon.service
      ```
5. Jetbotのプログラムを書き換える
　　1. プログラム一式を入手する
      ```sh
      $ git clone https://github.com/greennote-inc/algyanjetbot.git
      $ cd algyanjetbot
      $ sudo python3 setup.py install
      $ sudo apt-get install rsync
      $ rsync -r notebooks/ ~/Notebooks/
      $ cd patch
      $ sudo patch /usr/local/lib/python3.6/dist-packages/Adafruit_MotorHAT-1.4.0-py3.6.egg/Adafruit_MotorHAT/Adafruit_MotorHAT_Motors.py Adafruit_MotorHAT_Motors.patch
      ```
      * `sudo apt-get install rsync` の際に下記のようなエラーがでた場合はJetson nanoの自動アップデート中なので、しばらく待ってから再度実行する。
        ```
        E: Could not get lock /var/lib/dpkg/lock-frontend - open (11: Resource temporarily unavailable)
        E: Unable to acquire the dpkg frontend lock (/var/lib/dpkg/lock-frontend), is another process using it?
        ```
6. Wi-Fi接続を確認する
    1. 作業用PCがJetson nanoと同じWi-Fiに接続していることを確認する
    1. ホスト名でアクセスできることを確認する
      ```sh
      $ ssh jetbot@(自分で設定したホスト名).local
      ```
      * 少し時間が掛かります。しばらく待っても接続できない場合は設定を見直して下さい。
7. システムをシャットダウンする
    ```sh
    $ sudo shutdown -h now
    ````

これで設定の前半は終了です。ハードウェアのセッティングに戻ってください。

### Step 4 - Connect to JetBot from web browser

After your robot is connected to WiFi, you can connect to the robot from a web browser by performing the following steps

1. Shutdown JetBot using the Ubuntu GUI

2. Unplug your HDMI monitor, USB keyboard, mouse and power supply from Jetson Nano
3. Power the JetBot from the USB battery pack by plugging in the micro-USB cable
4. Wait a bit for JetBot to boot
2. Check the IP address of your robot on the *piOLED* display screen.  Enter this in place of ``<jetbot_ip_address>`` in the next command
3. Navigate to ``http://<jetbot_ip_address>:8888`` from your desktop's web browser

>  You shouldn't need to connect your robot to a monitor past this step! 

### Step 5 - Install latest software (optional)

The JetBot GitHub repository may contain software that is newer than that pre-installed
on the SD card image.  To install the latest software:

1. If you haven't already, connect to your robot by going to ``http://<jetbot_ip_address>:8888``

2. Click the ``+`` icon to open the Jupyter Lab launcher
3. Launch a new terminal
2. Get and install the latest JetBot repository from GitHub by entering the following commands
    ```bash
    git clone https://github.com/NVIDIA-AI-IOT/jetbot
    cd jetbot
    sudo python3 setup.py install
    ``` 
3. Replace the old notebooks with the new notebooks by entering
    ```bash
    sudo apt-get install rsync
    rsync jetbot/notebooks ~/Notebooks
    ```

### Step 6 - Configure power mode

To ensure that the Jetson Nano doesn't draw more current than the battery pack can supply,
place the Jetson Nano in ``5W`` mode by calling the following command

1. If you haven't already, connect to your robot by going to ``http://<jetbot_ip_address>:8888``

2. Click the ``+`` icon to open the Jupyter Lab launcher
3. Launch a new terminal
4. Select 5W power mode

    ```bash
    sudo nvpmodel -m1
    ```
5. Verify the Jetson Nano is in 5W power mode
    ```bash
    sudo nvpmodel -q
    ```

## Next

Follow the [examples](examples).


[![Analytics](https://ga-beacon.appspot.com/UA-135919510-1/jetbot/wiki/Software-Setup/?pixel)](https://github.com/igrigorik/ga-beacon)