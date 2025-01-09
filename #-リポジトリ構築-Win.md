# WSL拡張のインストール

1. VSCodeの拡張機能の検索で`wsl`と検索 WSLという拡張機能をインストール

![image](https://github.com/user-attachments/assets/de68d95f-f41e-468e-8602-57acfeecdde4)

2. WSLを起動

  ubuntuと検索窓で検索し、起動
  `git config --global user.name 自分の学籍番号`、
  `git config --global user.email 自分のg.neecのメールアドレス`を実行

3. リポジトリのクローン

  `git clone https://github.com/shufu-mikata-neec/2024-pj.git`を実行

4. VSCodeを開く

  `code 2024-pj`を実行

5. docker composeを実行

  `ctrl+@`でターミナルを開く

  `docker compose up -d`を実行

  ブラウザで<localhost:8000>にアクセス