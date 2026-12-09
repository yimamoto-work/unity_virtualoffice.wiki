# セットアップガイド

for Windows PC

## 1. 必要なもの

| 項目 | 用途 | 必須・任意 |
|---|---|---|
| Windows PC、インターネット接続 | Unityの導入、初回Package取得 | 必須 |
| Unity HubとUnity Editor **6000.6.9f1** | プロジェクトの起動・編集 | 必須 |
| Git for Windows | リポジトリの取得・ブランチ作成 | 必須 |
| Visual Studio Code | C#スクリプトの編集 | 必須 |
| VS CodeのC# Dev Kit拡張と.NET SDK | C#編集支援 | 必須 |
| VS CodeのUnity拡張 | Unity固有の補完・デバッグ | 推奨 |
| GitHub CopilotとCopilot Chat拡張、および利用権限 | 演習でAIに変更を依頼 | 必須 |
| PowerShell | Gitコマンドの実行 | Windows標準。追加導入不要 |

## 2. Git for Windowsをインストールする

1. [Git for Windows公式ダウンロード](https://git-scm.com/download/win)からインストーラーを取得します。
2. インストーラーを実行します。選択項目に迷った場合は、基本的に初期設定のまま進めてください。
3. PowerShellを開き、次のコマンドで確認します。

```powershell
git --version
```

バージョンが表示されれば準備完了です。`git`が見つからない場合はPowerShellを閉じて開き直し、それでも解決しなければGitを再インストールするか主催者に相談してください。

## 3. Unity Hubと指定Editorをインストールする

1. [Unity Hub公式ページ](https://unity.com/download)からUnity Hubをインストールします。
2. Unity HubにUnityアカウントでサインインし、画面の案内に従って利用ライセンスを有効にします。組織のPCでは、組織のライセンス手順を確認してください。
3. Unity Hubの **Installs** から **Install Editor** を選び、**Unity 6000.6.9f1**をインストールします。表示されない場合は、[Unity Editor Archive](https://unity.com/releases/editor/archive)からHub経由で該当バージョンを選びます。
4. WorkshopのC#演習だけなら追加のBuild Supportモジュールは不要です。
5. インストール後、Unity HubのInstallsに **6000.6.9f1** が表示されることを確認します。

## 4. VS Codeと拡張機能を用意する

1. [Visual Studio Code公式ページ](https://code.visualstudio.com/)からVS Codeをインストールします。
2. VS Codeを起動し、左側の **Extensions**（拡張機能）を開きます。
3. 次の拡張機能を検索してインストールします。
   - **C# Dev Kit**（Microsoft）
   - **Unity**（Microsoft、Unity Editor連携用）
   - **GitHub Copilot**（GitHub）
   - **GitHub Copilot Chat**（GitHub）
4. VS CodeでGitHubアカウントにサインインし、Copilotが利用可能なことを確認します。利用権限がない、または組織の承認が必要な場合は主催者に相談してください。
5. C# Dev Kitの初回セットアップ画面（Walkthrough）から、拡張機能が要求する.NET SDKをインストールします。C# Dev Kitの現行要件は.NET 10 SDKです。これはVS CodeのC#編集支援用であり、Unityプロジェクト自体のコンパイルは引き続きUnity Editorが行います。
6. Unityでプロジェクトを開いた後、Unityの **Edit → Preferences → External Tools** でExternal Script EditorにVS Codeを選びます（項目名はUnityの表示言語によって異なります）。

このリポジトリにはUnityの **Visual Studio Editor** パッケージが含まれています。VS Code連携のためにPackage Managerから別のEditor連携パッケージを追加したり、`Packages/manifest.json`を変更したりする必要はありません。

## 5. リポジトリを取得してUnityで開く

主催者から別のURLやブランチを指定された場合は、その案内を優先してください。特に指定がなければ、PowerShellで作業フォルダーへ移動し、次を実行します。

```powershell
git clone https://github.com/yimamoto-work/unity_virtualoffice.git
cd unity_virtualoffice
git status --short
```

次にUnity Hubでプロジェクトを登録します。

1. **Projects → Add project from disk** を選び、cloneしたリポジトリのルートフォルダーを指定します。`Assets`、`Packages`、`ProjectSettings`が見える階層がルートです。
2. Editor選択画面で**6000.6.9f1**を選んで開きます。
3. 初回はPackage取得とAsset Importが行われます。完了するまで待ちます。初回起動では`Library/`などのキャッシュが自動生成されます。
4. Unity EditorのConsoleを開き、赤いコンパイルエラーがないことを確認します。初回処理中は完了を待ってから判断してください。
5. 演習用にVS Codeで同じリポジトリのルートフォルダーを開きます。

<img width="1266" height="452" alt="image_20261209_01" src="https://github.com/user-attachments/assets/63399a66-e7d2-4efe-9a56-e2642e4b07c2" />

安定版Sceneを見学する場合は、`Assets/VirtualOffice/Scenes/OfficeOnlineFinalCandidate.unity`を開いてPlayできます。

## 6. Workshop開始前の最終確認

- [ ] Unity HubにUnity Editor **6000.6.9f1**がインストール済み
- [ ] Gitの`git --version`が動作する
- [ ] VS CodeでC# Dev Kitが有効
- [ ] C# Dev Kitの要求する.NET SDKがインストール済み
- [ ] GitHub CopilotとCopilot Chatにサインインし、利用権限がある
- [ ] リポジトリを指定されたブランチで開ける
- [ ] UnityのPackage取得・Asset Importが完了し、Consoleに赤いコンパイルエラーがない
- [ ] UnityのExternal Script EditorにVS Codeを指定済み

## うまくいかないとき

- **指定Editorが見つからない**：Unity HubのInstallsからUnity Editor Archiveを開き、6000.6.9f1を選んでください。
- **`git`コマンドが見つからない**：Gitのインストール完了後にPowerShellを開き直してください。
- **Copilotが使えない**：VS CodeのGitHubアカウントとCopilot利用権限を確認し、組織管理の場合は主催者に相談してください。
- **Package取得に失敗する／Consoleに赤エラーがある**：ネットワーク接続と処理完了を確認し、エラー全文を主催者に共有してください。`Packages/manifest.json`や`packages-lock.json`を自己判断で変更しないでください。

パスワード、アクセストークン、参加招待コードをGit、教材、Copilotの入力欄に貼り付けないでください。エラーを共有するときは、ユーザー名や個人パスなどの情報を取り除いてください。
