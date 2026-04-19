# streamlit cloud
* pushすると自動デプロイされるっぽい
* Streamlit Cloudでは、requirements.txt に記載されたPythonパッケージが自動でインストールされます。
  * 書き方の基本(pip freezeでバージョン確認可能)
  1. streamlit==1.24.1
  2. pandas>=2.0
  3. numpy<=1.25.1
* Streamlit Cloudのログは、アプリ画面右下の「Manage app」をクリックし、表示されたサイドバーの「Logs」タブからリアルタイムに確認できます