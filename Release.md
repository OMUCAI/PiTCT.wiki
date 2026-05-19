# PiTCT Release

## Release New Version

1. [Releaseページ](https://github.com/OMUCAI/PyTCT/releases)内のDraft a new releaseから新規リリースを作成する

![Untitled](https://github.com/OMUCAI/PyTCT/assets/22361873/20c7f634-b2bf-4e06-81fe-2a93ccbedec6)

2. Choose a tagから新しいVersionのタグを作成する(vx.x.xのセマンティックバージョニング)

![Untitled 1](https://github.com/OMUCAI/PyTCT/assets/22361873/1425e344-7703-48c6-ad6b-0ea429c5bbcf)

3. タイトル、リリースノートを記述する
![Untitled 2](https://github.com/OMUCAI/PyTCT/assets/22361873/ef3ee893-c6a9-4146-9553-e8488f39ae58)

4. Publish Release

![Untitled 3](https://github.com/OMUCAI/PyTCT/assets/22361873/33e81b40-114f-4fbc-ad85-493e2ab2992c)


5. ビルドを監視する

新しいReleaseを作成するとGitHub Actionを用いて自動的にビルドが行われる。
![Untitled 4](https://github.com/OMUCAI/PyTCT/assets/22361873/7ce12244-dcff-4ac7-bf74-796828c94fe9)

Actionタブよりビルドの進捗が確認できる

問題なくビルドが完了するとReleaseページ内のAssetにビルドが表示される
![Untitled 5](https://github.com/OMUCAI/PyTCT/assets/22361873/db51e2e6-5a79-47f6-a6ce-5a4575a3dc5a)

## リリース後のDocker Image更新

研究室で利用しているJupyter用の[Docker Imageリポジトリ](https://github.com/OMUCAI/jupyter-images)に移動し、上記手順と同様に新しいReleaseを作成してください。
自動的に新しいバージョンのPiTCTが含まれたDocker Imageのビルドが実施されます。
