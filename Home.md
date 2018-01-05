Welcome to the madaaru wiki!

# DependencyServiceを呼び出す方法

## トースト通知
DependencyService.Get<IMyFormsToast>().Show("Write " + string + "Messege here");

主にユーザにエラーを知らせたり、デバッグで使用することを想定
*iOS版ではトースト表示が短くてすべて表示できないバグあり
=>iOSのMyFormsToast.csの「トーストのサイズ(固定)」のところを動的に変えるように変更すれば良さそう（誰か！）
## ローカル通知
DependencyService.Get<INotificationService>().On("タイトル", "SubTitle", "本文");

ちなみに、Androidでタイトルとサブタイトルがどのよな関係で表示されるかはやってみないとよくわかない
