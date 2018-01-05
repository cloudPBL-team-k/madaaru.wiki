Welcome to the madaaru wiki!  

# DependencyServiceを呼び出す方法
DependencyServiceとは、Formsで実装できない機能を、iOS,Androidそれぞれにネイティブで実装して,それを同じコードで呼べるようにしたもの

## トースト通知
DependencyService.Get<IMyFormsToast>().Show("Write " + string + "Messege here");  

主にユーザにエラーを知らせたり、デバッグで使用することを想定  
*iOS版ではトースト表示が短くてすべて表示できないバグあり  
=>iOSのMyFormsToast.csの「トーストのサイズ(固定)」のところを動的に変えるように変更すれば良さそう（誰か！）
## ローカル通知
DependencyService.Get<INotificationService>().On("タイトル", "SubTitle", "本文");  

ちなみに、Androidでタイトルとサブタイトルがどのよな関係で表示されるかはやってみないとよくわかない

# 各ページの役割について

### Code_Scan_Test_by_ZXing
Mainページ  
アプリケーションが起動してメインで表示されるページ  
ログインしていなければログイン画面が開く  
ログイン後、このページに飛んで来るようになっている  
スタートページ的な役割で各機能へのボタンなどを載せると良いかと  
この名前変えたい...

### DevPage
それぞれの機能を試すためのボタンなどを配置するためのページ  
新規機能などを試したい場合はここに書きましょう

### ItemInfoEditPage
商品名をサーバで取得できなかった場合に商品名をユーザに編集してもらうためのUIページ  
不完全であり実装中

### ItemNumEdit
購入した商品をサーバに登録する際に必要な「買った個数」を選択してもらうためのUIページ  
くそデザイン

### LoginPage
ログインのUIページ  
アプリ起動して最初にこれが表示される

### SABpage
消耗品リストとその期限の一覧を表示するページ  
横にスワイプ(だっけ?)する形式のページ 



