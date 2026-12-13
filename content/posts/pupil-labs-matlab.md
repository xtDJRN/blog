---
title: "Pupil LabsをMATLABで使いたいときのメモ"
date: 2022-11-09T00:00:00+09:00
draft: false
tags: ["研究", "MATLAB", "Pupil Labs", "アーカイブ"]
summary: "Pupil Labs を MATLAB から制御するための pupil-helpers / matlab-zmq / matlab-msgpack 導入メモです。"
---

last update: 2022-11-09 ひとまずサンプルプログラムを動かすまで

## 1. pupil-helpers-master

[https://github.com/pupil-labs/pupil-helpers/tree/master/matlab](https://github.com/pupil-labs/pupil-helpers/tree/master/matlab)

pupil labsがpythonとmatlab用のパッケージを作っている。上からクローンorコピーして解凍しておく。

pupil-helper-master\\matlab\\README.mdより

```markdown
The provided scripts require the following packages to be installed:
- https://github.com/fagg/matlab-zmq
- https://github.com/bastibe/matlab-msgpack
```

とのことなので先にこの2つを導入する。

---

## 2. matlab-zmq

README.mdより

```markdown
Getting Started
---------------
+ Make sure you have ZMQ 4.0.x installed. Change settings in `config.m` to point to your installation.
+ Ensure you have mex configured [[1]](http://www.mathworks.com/help/matlab/matlab_external/what-you-need-to-build-mex-files.html) [[2]](http://www.mathworks.com/support/compilers/R2014b/index.html)
+ Run `make.m`
+ Make sure that the `lib` directory is on your MATLAB path.
+ Start hacking.
```

まず“Make sure you have ZMQ 4.0.x installed.” とのことなので、ZMQ 4.0.x (執筆当時4.0.4)をインストールしておく。

次にmatlab-zmq-masterの中にあるconfig.mの中身を書き換える。下のような感じ:

```matlab
% ZMQ library filename
ZMQ_COMPILED_LIB = 'libzmq-v120-mt-4_0_4.lib';
% ZMQ library path
ZMQ_LIB_PATH = 'C:\Program Files\ZeroMQ 4.0.4\lib';
% ZMQ headers path
ZMQ_INCLUDE_PATH = 'C:\Program Files\ZeroMQ 4.0.4\include';

```

zmqのインストール先をいじってなければ、config\_win.mのコピペでいい。

> Ensure you have mex configured [[1]](http://www.mathworks.com/help/matlab/matlab\_external/what-you-need-to-build-mex-files.html) [[2]](http://www.mathworks.com/support/compilers/R2014b/index.html)

についてはMinGWを入れればいいらしい。

“make.m”を実行する。MinGWを入れてないとmake.mで以下のようなエラーが出る。

```matlab
エラー: mex
サポートされているコンパイラが見つかりません。無償提供されている MinGW-w64 C/C++ コンパイラをイン
ストールできます。「Install MinGW-w64 Compiler」を参照してください。その他のオプションについて
は、https://www.mathworks.com/support/compilers を参照してください。

エラー: make>compile (行 213)
    mex('-largeArrayDims', '-O', flags{:}, deps{:}, file, '-output', outputfile);

エラー: make>@(file)compile(zmq_compile_flags,file,fullfile(lib_path,'+zmq/+core'))
(行 166)
  build_function = @(file) compile(zmq_compile_flags, file,
  fullfile(lib_path,'+zmq/+core'));

エラー: make>build (行 167)
  cellfun(build_function, COMPILE_LIST);

エラー: make (行 40)
    success = build;
```

> Make sure that the \`lib\` directory is on your MATLAB path.

これはmatlab-zmq-masterフォルダの中のlibかな？matlab-zmq-masterごとパスを通しておこう。

システム環境変数PATHにzmqのbinを設定。その後matlabで”make test”を実行してライブラリが全部動作することを確認。下のようになればOK。

```matlab
make test
Running test (1/18): test_context_cleanup...[PASS]
Running test (2/18): test_context_get...[PASS]
Running test (3/18): test_socket_bind...[PASS]
Running test (4/18): test_socket_connect...[PASS]
Running test (5/18): test_socket_get...[PASS]
Running test (6/18): test_socket_send_recv...[PASS]
Running test (7/18): test_socket_send_recv_multipart...[PASS]
Running test (8/18): test_socket_send_recv_string...[PASS]
Running test (9/18): test_socket_set...[PASS]
Running test (10/18): test_zmq_bind...[PASS]
Running test (11/18): test_zmq_connect...[PASS]
Running test (12/18): test_zmq_ctx_get...[PASS]
Running test (13/18): test_zmq_getsockopt...[PASS]
Running test (14/18): test_zmq_req_rep...[PASS]
Running test (15/18): test_zmq_req_rep_multipart...[PASS]
Running test (16/18): test_zmq_setsockopt...[PASS]
Running test (17/18): test_zmq_socket...[PASS]
Running test (18/18): test_zmq_version...[PASS]
経過時間は 1.287000 秒です。
18 tests passed, 0 failed
```

---

## 3. matlab-msgpack

matlab-msgpack-master.zipを解凍してmatlabのパス通せばok

---

## 4. pupil-helpers-master (再)

README.mdより

```markdown
## How to use

1. Clone/copy the matlab folder to your computer
2. Change the Matlab path to your local copy
3. Start Pupil Capture
4. Run one of the example scripts
    - `pupil_remote_control.m`: Example on how to interact with Pupil Remote
    - `filter_messages.m`: Example on how to subscribe to and receive messages
        of a specific topic
```

まずPupil labsデバイスを繋いでPupil Captureを起動しておく。その後にサンプルプログラムを実行する。”pupil\_remote\_control.m”が動けば良し。実行後、Pupil Captureで設定した保存先にとったデータ諸々が保存されている。
