Welcome to the mo_tracker wiki!

## コンパイル方法
### Ubuntu
- ROSをインストール
    - [Indigo](http://wiki.ros.org/indigo/Installation/Ubuntu)推奨
- FLTKを下記の手順でコンパイル
    - sudo apt-get install autoconf xutils-dev libncurses5-dev libglu1-mesa-dev libice-dev libjpeg62-dev libpng12-dev libx11-dev libxcursor-dev libxext-dev libxft-dev libxinerama-dev libxi-dev mesa-common-dev zlib1g-dev freeglut3
    - svn co http://seriss.com/public/fltk/fltk/trunk fltk-2.0
    - cd fltk-2.0
    - make
        - FCInitに関するエラーが出た場合は、makeincludeを開いて以下のようにLDLIBS, GLDLIBSを編集  
`LDLIBS =   -lX11 -lXi -lXinerama -lXft -ldl -lpthread -lm  -lXext -lsupc++ -lfontconfig -lXrender`  
`GLDLIBS =   -lGLU -lGL -lX11 -lXi -lXinerama -lXft -ldl -lpthread -lm  -lXext  -lsupc++ -lfontconfig -lXrender -lfreetype`  
        - 途中でエラーが出るが、lib/libfltk2.a, lib/libfltk2_gl.a lib/libfltk2_glut.a がコンパイルできていればOK
        - 環境変数FLTKDIRにfltk-2.0ディレクトリの絶対パスを指定
- catkin_make -DCMAKE_BUILD_TYPE=Release でmo_trackerをコンパイル
    - "-DCMAKE_BUILD_TYPE=Release"を付けないとパフォーマンスがでません
    - スタンドアローンでも起動しますが、コンパイル方法はcatkin以外に用意していません。

### Windows
- TBD
    - Boostのコンパイル
    - FLTKのコンパイル
    - OpenCVのコンパイル
    

## サンプル実行方法
### Ubuntu (ROS)
- UTM-30LXを１台接続
    - UTM-30LXのスキャン面が地上800-1000mmの高さになるように水平に設置してください。
    - このサンプルのモードではUTM-30LXは移動させないでください。
- roslaunch mo_tracker test_urg.launch
- 内部GUIが起動する他、rvizで/tracker_marker(MarkerArray)を表示させると追跡されている歩行者の位置・速度ベクトル・軌跡が表示されます。

### Ubuntu (Stand Alone)
- TBD

### Windows
- Visual Studioから直接実行すると、ログファイルを読み込んでサンプルが起動
    - GUI上でスペースキーを押すと開始、もう一度スペースキーを押すと一時停止